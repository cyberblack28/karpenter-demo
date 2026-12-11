# 99. トラブルシューティング（よくあるハマりどころ）

デモ当日に慌てないための、代表的な症状と対処です。

## karpenter Pod が Running にならない

```bash
kubectl get pods -n karpenter
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=100
```

- **IAM の不一致**：Helm の `namespace` / `serviceAccount` と、ポリシーの
  `request.principal.namespace` / `service_account` / `cluster_id` が一致しているか。
- **`apiserverEndpoint` 間違い**：API サーバーのプライベート IP を再確認。
  ```bash
  kubectl get endpoints kubernetes -o jsonpath='{.subsets[0].addresses[0].ip}'
  ```

## IAM ポリシーまわりの確認・運用

### 既存ポリシーが現在のクラスタを指しているか確認する

クラスタを作り直したあとは、ポリシー内の OCID が古いままのことがあります。
`[要更新]` が出たら書き換えが必要です。

```bash
oci iam policy list --compartment-id "$CLUSTER_COMPARTMENT_ID" --all --query 'data[].statements[]' --raw-output 2>/dev/null | grep -iE 'karpenter|CLUSTER_JOIN|workload' | while read -r s; do case "$s" in *"$CLUSTER_OCID"*) echo "[OK]     $s" ;; *ocid1.cluster*) echo "[要更新] $s" ;; *) echo "[OCID非依存] $s" ;; esac; done
```

| 表示 | 意味 |
| --- | --- |
| `[OK]` | 現在のクラスタ OCID を参照 → **作業不要** |
| `[要更新]` | **別のクラスタ OCID** を参照 → 書き換えが必要 |
| `[OCID非依存]` | `where` 無しなど → **作り直しの影響を受けない** |

### 動的グループがインスタンスを拾えているか確認する

名前が `member-` で始まるものなど、**ユーザーを対象にした動的グループ**だと
Karpenter が作るインスタンスを拾えません。

```bash
export TENANCY_OCID=$(grep -E '^tenancy' ~/.oci/config | head -1 | cut -d= -f2 | tr -d ' \r')
oci iam dynamic-group list --compartment-id "$TENANCY_OCID" --all --query 'data[].{name:name,rule:"matching-rule"}' --output table
```

| ルールの例 | 判定 |
| --- | --- |
| `ALL {instance.compartment.id = 'ocid1.compartment...'}` | ⭕ インスタンス対象 |
| `ANY {resource.type = 'user'...}` など | ❌ インスタンスを拾わない |

### 既存ポリシーを「上書き」しないこと

`oci iam policy update --statements` は **追記ではなく全置換**です。
既存ポリシーに Karpenter と無関係な文が含まれていた場合、**その権限も消えます**。

OCI のポリシーは**複数あっても権限が加算される**ので、**別名で新規作成する**のが安全です。

どうしても既存を更新する場合は、必ずバックアップを取ってマージします。

```bash
oci iam policy get --policy-id "$POLICY_ID" --query 'data.statements' --output json > policy-backup.json
jq -s 'add | unique' policy-backup.json kpo-policy.json > policy-merged.json && cat policy-merged.json
oci iam policy update --policy-id "$POLICY_ID" --statements file://policy-merged.json --force
```

戻す場合：

```bash
oci iam policy update --policy-id "$POLICY_ID" --statements file://policy-backup.json --force
```

### 権限が無い環境（`NotAuthorizedOrNotFound`）

ポリシー／動的グループの作成には **IAM の管理権限（テナンシ管理者相当）** が必要です。
企業テナンシで特定コンパートメントのみ権限がある場合などは、次のいずれかで対応します。

- 自分のコンパートメントに作成する（`--compartment-id "$CLUSTER_COMPARTMENT_ID"`）
- 生成した `kpo-policy.json` の中身をコンソールに貼る
- テナンシ管理者に `kpo-policy.json` を渡して依頼する

**アイデンティティ・ドメイン**を使っているテナンシでは `oci iam dynamic-group create` が
通らないことがあります。その場合はコンソール
（**アイデンティティとセキュリティ → ドメイン → （ドメイン選択）→ 動的グループ**）で作成してください。

## Pod は Pending のままでノードが増えない

```bash
kubectl describe nodeclaim
kubectl get events --sort-by=.lastTimestamp | tail -n 30
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=100
```

チェック：

- **NodePool の `limits` に到達**：`cpu` / `memory` の上限で頭打ちになっていないか。
- **`requirements` が厳しすぎる**：指定シェイプがそのリージョン/AD で在庫切れ、など。
  一時的にシェイプ候補を増やす。
- **IAM 権限不足**：`manage instance-family` / `manage volume-family` /
  `manage virtual-network-family` が付いているか。
- **サブネット/NSG の OCID 誤り**：`OCINodeClass` の値を再確認。
- **サービス制限（クォータ）不足**：下記の「NodeClaim が `Unknown` のまま」を参照。

## NodeClaim が `Unknown` のまま滞留する（★実際に遭遇した事例）

`kubectl get nodeclaims` で **`NODE` 列が空**、**`READY` が `Unknown`** のまま
数分以上動かない場合、**サービス制限（クォータ）不足**の可能性が高いです。

```
NAME            TYPE                             CAPACITY    ZONE              NODE   READY     AGE
default-5qxql   VM.Standard.E4.Flex.2o.16g       on-demand   AP-SEOUL-1-AD-1          Unknown   8m40s
default-c4dl5   VM.Standard.E4.Flex.1o.8g        on-demand   AP-SEOUL-1-AD-1          Unknown   8m40s
```

Karpenter は NodeClaim を作り `LaunchInstance` も呼んでいるのに、
**OCI 側でインスタンスを起動できていない**状態です。

### 確認

**OCI のコンピュート制限は AD ごと**に設定されています。該当 AD の空きを確認します。

```bash
oci limits resource-availability get --service-name compute --limit-name standard-e4-core-count --compartment-id <compartment-ocid> --availability-domain <availability-domain> --query 'data.{available:available,quota:"effective-quota-value",used:used}'
```

実際に遭遇した例：

```json
{
  "available": 1,
  "effective-quota-value": 4.0,
  "used": 3
}
```

上限 4 コアに対し既存ノードで 3 コア使用済み、**空きは 1 コア**。
Karpenter は 1 OCPU と 2 OCPU の計 3 コアを要求していたため起動できませんでした。

> **`--region` の指定漏れに注意**
> OCI CLI のデフォルトリージョンとクラスタのリージョンが違うと
> `Invalid parameter 'availabilityDomain'` になります。`--region <region>` を付けてください。

### 対処

| # | 方法 | 即効性 |
| --- | --- | --- |
| 1 | 既存ノードプールを縮小して空きを作る | ⭕ 即時 |
| 2 | 空きのある別シェイプに寄せる（シェイプごとにクォータは別枠） | ⭕ 即時 |
| 3 | `inflate` の `cpu` 要求や `replicas` を下げる | ⭕ 即時 |
| 4 | サービス制限の引き上げ申請 | ✕ 時間がかかる |
| 5 | 空きのある AD / リージョンを使う | △ 要確認 |

**予防策**：`NodePool` の `limits.cpu` を、クォータの空きコア数 × 2（vCPU 換算）以下にしておきます。
NodePool の `requirements` に複数シェイプを列挙しておくと、KPO が制限超過を検知して
別のシェイプにフォールバックします。

## ノードは起動したが `NotReady` のまま（★実際に遭遇した事例）

**最も遭遇しやすいトラブル**です。ノードが `kubectl get nodes` に**出てくる**のに
`NotReady` が続く場合、CLUSTER_JOIN は成功しており、原因は **CNI** にあります。

### 症状

```bash
kubectl describe node <ノード名>
```

`Conditions` の `Ready` にこのメッセージが出ます。

```
Ready  False  KubeletNotReady
  container runtime network not ready: NetworkReady=false
  reason:NetworkPluginNotReady
  message:Network plugin returns error: no CNI configuration file in /etc/cni/net.d/.
```

`/etc/cni/net.d/` に設定を置くのは **CNI の DaemonSet Pod** の仕事なので、
「**CNI Pod がこのノードに乗っていない**」ことを意味します。

### 切り分け手順

**① そのノードに何が乗っているか**（`describe node` の `Non-terminated Pods` でも可）

```bash
kubectl get pods -A -o wide | grep <ノード名>
```

`csi-oci-node` / `kube-proxy` / `proxymux-client` はあるのに **CNI Pod が無い**なら確定です。

**② CNI DaemonSet の配置状況を見る（決定的）**

```bash
kubectl get ds -n kube-system
```

`DESIRED` の数を比べます。

```
NAME                 DESIRED   CURRENT   READY
csi-oci-node             4         4       4     ← 全ノードに乗っている
vcn-native-ip-cni        2         2       2     ← Karpenter ノードに乗っていない！
```

`csi-oci-node` が 4 なのに `vcn-native-ip-cni` が 2 → **Karpenter ノード 2 台が CNI の対象外**。

### 原因と対処

| クラスタの CNI | 必要な設定 |
| --- | --- |
| `vcn-native-ip-cni` がある（**VCN-Native**） | Helm values `ociVcnIpNative: true` ＋ `OCINodeClass` に `secondaryVnicConfigs` |
| `kube-flannel-ds` がある（**Flannel**） | Helm values `ociVcnIpNative: false` ＋ `secondaryVnicConfigs` は**不要** |

**VCN-Native なのに設定漏れだった場合**の修正手順：

```bash
# 1. values.yaml を ociVcnIpNative: true に修正して反映
helm upgrade karpenter karpenter-provider-oci/karpenter --values values.yaml --namespace karpenter
```

```bash
# 2. OCINodeClass に secondaryVnicConfigs を追加して適用
kubectl apply -f manifests/ocinodeclass.yaml
```

```bash
# 3. 詰まったノードを作り直させる
kubectl delete nodeclaims --all
```

`vcn-native-ip-cni` の `DESIRED` が既存ノード数から増えれば成功のサインです。

## ノードが OKE に Join しない（`kubectl get nodes` に出てこない）

こちらは上とは別の問題です。ノードが**そもそも一覧に現れない**場合：

- **CLUSTER_JOIN ポリシー漏れ**：動的グループとその
  `{CLUSTER_JOIN}` ポリシー（[01](01-prerequisites.md) の 4-2）を確認。
- **サブネットのセキュリティルール**：ワーカー ⇔ API サーバー間の通信が許可されているか。

## Pod が ImageInspectError / イメージを取得できない

OKE ノードは **cri-o の short-name モード** により、**完全修飾イメージ名** を要求します。

- ❌ `nginx` / `pause` などの短縮名
- ⭕ `registry.k8s.io/pause:3.9`、`docker.io/library/nginx:1.27` のように **レジストリ込み** で指定

本リポジトリの [manifests/inflate.yaml](../manifests/inflate.yaml) は `registry.k8s.io/pause:3.9` を
使っているので、独自マニフェストを持ち込むときは同様に完全修飾名にしてください。

## Consolidation（統合）が起きない

**まず Events を見ること。** 理由が必ず平文で書かれています。

```bash
kubectl get nodes -l karpenter.sh/nodepool=default -o name | xargs -I{} sh -c 'echo "=== {} ==="; kubectl describe {} | sed -n "/^Events/,\$p"'
```

| Event の Message | 原因と対処 |
| --- | --- |
| `Node isn't initialized` | 起動直後。数分待つ |
| `Can't replace with a cheaper node` | **これ以上安くできない。正常** |
| `Node is nominated for a pending pod` | Pending Pod の配置先に予約済み。その Pod が解決するまで消えない |
| `Node is deleting or marked for deletion` | すでに削除処理中。待つ |
| （何も出ない） | `consolidateAfter` 待ち、または NodePool の設定を確認 |

設定側のチェックポイント:

- `consolidateAfter` の時間だけ待つ（本デモは `1m`）。
- `consolidationPolicy` が `WhenEmpty` だと「完全に空」でないと消えません。
  低使用率でも統合したいなら `WhenEmptyOrUnderutilized`。
- 対象 Pod に `karpenter.sh/do-not-disrupt` や PDB が付いていないか。

### `grep -i consolidat` ではログが引けない（★実際に遭遇した事例）

Consolidation を実行するのは `disruption` コントローラーで、
ログのメッセージは `disrupting node(s)`、判定理由は `Underutilized` / `Empty` です。
**ログ中に「consolidation」という単語は出てきません。**

```bash
# ✗ 何もヒットしない
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=50 | grep -i consolidat

# ○ これで引ける
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=200 --prefix | grep -Ei "disrupt|underutilized|empty|terminat"
```

### `Warning FailedDraining` は失敗ではない（★実際に遭遇した事例）

```
Warning  FailedDraining  70s  karpenter  Failed to drain node, 2 pods are waiting to be evicted
```

退避はリトライ前提の処理で、1 回目で全 Pod を追い出せないとこの警告が出ます。
実測では 8 秒後に `Node is deleting or marked for deletion` へ進み、正常に削除されました。
**赤い `Warning` ですが対処不要です。**

本当に止まっている場合は、残っている Pod を確認します。

```bash
kubectl get pods -A -o wide --field-selector spec.nodeName=<退避中のノード名>
```

DaemonSet（`csi-oci-node` / `kube-proxy` / `proxymux-client` / `vcn-native-ip-cni`）**だけ**なら正常です。
それ以外の Pod が残っている場合は PDB か `do-not-disrupt` を確認してください。

### ノードが減るどころか増えた（★実際に遭遇した事例）

パターン③（小型化）は **replace** なので、**必ず新しいノードを先に作ります**。

```
created nodeclaim        ← 新しい（小さい）ノードを作る
  ↓
tainted node             ← 新ノードが Ready になってから旧ノードに taint
  ↓
TerminateInstance        ← 旧インスタンス終了
  ↓
deleted node             ← Node オブジェクト削除
```

この途中で `kubectl get nodes` を見ると「増えた」ように見えます。
数分待つと旧ノードが消えて差し引きで減るので、**異常ではありません**。
入れ替え中かどうかは taint で判別できます。

```bash
kubectl get nodes -o custom-columns='NODE:.metadata.name,NODEPOOL:.metadata.labels.karpenter\.sh/nodepool,TAINTS:.spec.taints[*].key'
```

`karpenter.sh/disrupted` が付いているノードが、これから消えるノードです。

## 便利な確認コマンド集

```bash
# Karpenter 関連リソースの一覧
kubectl get ocinodeclass,nodepool,nodeclaims

# ノードと所属 NodePool
kubectl get nodes -L karpenter.sh/nodepool

# 直近のイベント
kubectl get events --sort-by=.lastTimestamp | tail -n 30

# Karpenter ログをレベル debug で詳しく見る（values.yaml の logLevel: debug + helm upgrade）
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter -f
```

## 参考リンク

- Karpenter Provider for OCI（GitHub）: https://github.com/oracle/karpenter-provider-oci
- OKE で KPO を使う（Oracle 公式ドキュメント）: https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/conteng-kpo.htm
- KPO サポート リリースノート: https://docs.oracle.com/en-us/iaas/releasenotes/conteng/conteng-Karpenter-Support-Release-Note.htm
