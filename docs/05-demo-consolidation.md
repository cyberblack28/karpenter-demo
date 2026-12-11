# 05.【デモ②】Pod を減らしてノード自動削除・統合（スケールイン / Consolidation）

Karpenter の真骨頂、**無駄なノードの自動片付け（Consolidation）** を見せます。

## おさらい：Consolidation とは

Karpenter が継続的にクラスタを監視し、**無駄なノードを自動で整理する仕組み**です。3 パターンあります。

| # | パターン | 内容 |
| --- | --- | --- |
| ① | 空のノードを削除 | Pod が居なくなったノードを消す（**本デモで主に見えるのはこれ**） |
| ② | Pod を寄せて削除 | Pod を他ノードに退避できるなら、まとめてノードを消す |
| ③ | 小さいノードへ置換 | 過剰スペックのノードを、より小さく安いノードに交換 |

本デモの NodePool は `consolidationPolicy: WhenEmptyOrUnderutilized` なので **①②③すべて**が対象です。
詳しい解説は [00-overview.md](00-overview.md#consolidation統合とは) にあります。

## デモの筋書き

> 「負荷が下がって Pod が減ると、ノードがガラ空きになります。
> Cluster Autoscaler 時代は『空いてるのに残ったまま』が起きがちでした。
> Karpenter は空き・低使用率のノードを検知して、**自動で削除・統合** し、
> コストの無駄を減らします。」

## 0. 監視（デモ①の監視をそのまま使ってOK）

```bash
# ターミナルA
kubectl get nodes -L karpenter.sh/nodepool -w
# ターミナルB
kubectl get nodeclaims -w
```

現状、デモ①で 5 Pod が動き、Karpenter ノードが数台ある状態を前提とします。

```bash
kubectl get nodes -L karpenter.sh/nodepool
```

## 1. Pod を大きく減らす

```bash
kubectl scale deployment/inflate --replicas=1
```

## 2. 何が起きるか観察する

NodePool の `consolidateAfter: 1m` の設定により、**約 1 分後** に統合が始まります。

1. 使われなくなったノードが **空 or 低使用率** と判定される
2. Karpenter が残った Pod を別ノードに **退避（drain）**
3. 不要になったノードの NodeClaim が削除され、**OCI インスタンスが終了**
4. ターミナルA からノードが消えていく

### まず Events を見る（デモ中はこちらが読みやすい）

Karpenter は判断の経緯を**ノードの Events に平文で**書き出します。
スクリーンに出すなら JSON ログよりこちらです。

```bash
kubectl get nodes -l karpenter.sh/nodepool=default -o name | xargs -I{} sh -c 'echo "=== {} ==="; kubectl describe {} | sed -n "/^Events/,\$p"'
```

実測の出力:

```
Events:
  Type     Reason                  Age    From       Message
  Normal   DisruptionBlocked       23m    karpenter  Node isn't initialized
  Normal   Unconsolidatable        21m    karpenter  Can't replace with a cheaper node
  Normal   DisruptionBlocked       6m8s   karpenter  Node is nominated for a pending pod
  Normal   ConsolidationCandidate  4m47s  karpenter  Consolidation candidate: replace: [10.0.10.247] -> [1 replacement] (savings: $0.04)
  Normal   DisruptionTerminating   70s    karpenter  Disrupting Node: Underutilized
  Warning  FailedDraining          70s    karpenter  Failed to drain node, 2 pods are waiting to be evicted
  Normal   DisruptionBlocked       62s    karpenter  Node is deleting or marked for deletion
```

| Reason / Message | 意味 |
| --- | --- |
| `DisruptionBlocked: Node isn't initialized` | 起動直後でまだ対象外 |
| `Unconsolidatable: Can't replace with a cheaper node` | これ以上安くできない（最適化済み） |
| `DisruptionBlocked: Node is nominated for a pending pod` | Pending Pod の配置先に予約済み |
| `ConsolidationCandidate` | 削除候補に選ばれた。`savings` に削減額 |
| `DisruptionTerminating` | 実行開始（理由は `Underutilized` / `Empty`） |
| `DisruptionBlocked: Node is deleting or marked for deletion` | 削除処理が進行中 |

> **`Warning FailedDraining` は失敗ではありません。**
> 退避はリトライ前提で、1 回目で全 Pod を追い出せないとこの警告が出ます。
> 実測では 8 秒後に削除処理へ進みました。**デモ中に赤字が出ても慌てないこと。**
> 事前に「これは出ます」と言っておくと安心です。

> 「なぜ今は消えないのか」を聞かれたら、この Events を見せれば理由が必ず書いてあります。

### ログで詳細を追う

> **`consolidation` では grep できません。**
> 実行主体は `disruption` コントローラーで、メッセージは `disrupting node(s)`、
> 判定理由は `Underutilized` / `Empty` です。ログに「consolidation」は出てきません。

```bash
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=200 --prefix | grep -Ei "disrupt|underutilized|empty|terminat"
```

読むのは `message` と `command` の 2 つだけでよいです。

```json
{
  "message": "disrupting node(s)",
  "command": "Underutilized/...: replace: nodepools=[default]: [10.0.10.41] -> [1 replacement] (savings: $0.04)",
  "decision": "replace",
  "disrupted-nodes":   [{ "instance-type": "VM.Standard.E4.Flex.2o.16g.1_1b" }],
  "replacement-nodes": [{ "instance-types": "VM.Standard.E4.Flex.1o.8g.1_1b" }]
}
```

その後の流れ（`message` を順に追う）:

| `message` | 意味 |
| --- | --- |
| `created nodeclaim` | 先に新しい（小さい）ノードを作る |
| `tainted node` | 旧ノードに `karpenter.sh/disrupted:NoSchedule` → 退避開始 |
| `deleting oci instance for node claim` → `TerminateInstance success` | 旧インスタンス終了 |
| `deleted node` | Node オブジェクト削除 |

> インスタンスタイプ名の `2o.16g` / `1o.8g` は KPO が `shapeConfigs` を
> 名前に埋め込んだものです。シェイプとサイズが一目で分かります。

> **入れ替え中に出る `ERROR` は無害です。**
> `"cluster is waiting on sync for extended duration"` はクラスタ内部キャッシュの
> 一時的な遅れで、処理はそのまま継続します。デモ中に出ても慌てないでください。

### どのパターンが出たかの見分け方

| パターン | `command` の文字列 |
| --- | --- |
| ① 空ノードの削除 | `Empty/...: delete:`（`pod-count: 0`） |
| ② Pod を寄せて削除 | `Underutilized/...: delete:` |
| ③ 小型化（置き換え） | `Underutilized/...: replace:` |

本シナリオの `shapeConfigs` は 1 OCPU/8 GB と 2 OCPU/16 GB の 2 サイズを許可しているため、
`--replicas=1` では **③ が起きやすい**です。実測では ③ → ① が連続して観測できました。

```
05:09:19  Underutilized/...: replace: [10.0.10.41] -> [1 replacement]   ← ③
05:14:35  Empty/...: delete: [10.0.10.86] (pod-count: 0)                ← ①
```

### Consolidation は一度で終わらない

実測では、複数のノードが順番に入れ替わり、最終的に 1 OCPU / 8 GB の 1 台に収束しました。

```
NAME          STATUS   ROLES    AGE    VERSION   NODEPOOL
10.0.10.170   Ready    node     23h    v1.36.4             ← 既存ノードプール
10.0.10.44    Ready    <none>   4m6s   v1.36.4   default   ← Karpenter（1 OCPU / 8 GB）
10.0.10.98    Ready    node     23h    v1.36.4             ← 既存ノードプール
```

Karpenter は「一度統合したら終わり」ではなく、**条件が変わるたびに繰り返し最適化を試みます**。
`Unconsolidatable: Can't replace with a cheaper node` が出るまで安くできる余地を探し続けます。

> **トーク**: 「放っておくと**勝手に安くなり続けます**。
> もう安くできないところまで来ると `Can't replace with a cheaper node` と言って止まります」

> **本番での注意**: Pod の増減が激しいとノード入れ替えが頻発します。
> `disruption.budgets` で同時中断台数を制限、`consolidateAfter` を長めにして調整します。

## 3. 0 まで減らして「全部片付く」様子も見せる

```bash
kubectl scale deployment/inflate --replicas=0
```

しばらくすると、Karpenter が作ったノードは **すべて削除** され、
最初の「Karpenter を動かす土台ノード」だけが残ります。

```bash
kubectl get nodes -L karpenter.sh/nodepool
```

## 4. 見せ場のトーク

- 「Pod を減らしただけで、**誰も手を動かさずに** ノードが減りました」
- 「`consolidationPolicy: WhenEmptyOrUnderutilized` は、空だけでなく
  『使用率が低くて 1 台にまとめられる』ケースも統合します」
- （`replace` が出たら）「**2 OCPU のノードを消して 1 OCPU のノードに作り替えました。**
  インプレースのリサイズではなく、*新しく作ってから消す* のが Karpenter の流儀です」
- 「起動＝速く、片付け＝自動。**必要な分だけ払う** を実現できます」

> **補足：drain されたくない Pod がある場合**
> 本番では `PodDisruptionBudget` や `karpenter.sh/do-not-disrupt: "true"` アノテーションで
> 統合対象から守れます。デモでは触れずに「守る手段もあります」と一言添えるとよいです。

## 次へ

→ [06. 後片付け](06-cleanup.md)
