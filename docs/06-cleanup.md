# 06. 後片付け

デモ後の掃除です。**課金され続けないよう**、Karpenter が作ったノードを確実に消します。

## 1. デモ用アプリを削除

```bash
kubectl delete -f manifests/inflate.yaml
```

## 2. NodePool を削除（＝Karpenter 管理ノードを撤収）

NodePool を消すと、その NodePool が作ったノードもすべて片付きます。

> **⚠️ 片付けは必ず `kubectl` から**
> Karpenter のノードは BYON（自己管理ノード）で、**OKE ノードプールには所属しません**。
> そのため OCI コンソールでノードプールを操作しても消えません。
> また、コンソールからインスタンスを直接終了させるのも非推奨です
> （Karpenter の管理状態とズレます）。必ず下記の `kubectl delete` を使ってください。

```bash
kubectl delete -f manifests/nodepool.yaml
```

> **このコマンドはすぐには返ってきません。**
> NodePool には finalizer（`karpenter.sh/termination`）が付いており、
> **配下の NodeClaim がすべて撤収されるまで削除が完了しません**。数分かかります。

撤収できたかを確認します。

```bash
kubectl get nodepool,nodeclaims
kubectl get nodes -L karpenter.sh/nodepool
```

`No resources found` が出て、`NODEPOOL` 列が空欄のノード（＝既存の OKE ノードプール）
だけが残っていれば撤収完了です。

> **⚠️ `kubectl get nodeclaims -w` は使わないこと。**
> `-w`（watch）は**監視対象がゼロ件だと何も表示せずに待機します**。初期リストも出ないため、
> 「撤収完了で空になった」のか「コマンドが固まった」のか区別できません。
> 経過を眺めたいなら `watch` を使うと、ゼロ件でも表を描画してくれます。
>
> ```bash
> watch -n 5 'kubectl get nodepool,nodeclaims 2>&1; echo; kubectl get nodes -L karpenter.sh/nodepool'
> ```

進行中か止まっているか迷ったら `deletionTimestamp` を見ます。

```bash
kubectl get nodepool default -o jsonpath='{"deletionTimestamp: "}{.metadata.deletionTimestamp}{"\nfinalizers:        "}{.metadata.finalizers}{"\n"}'
```

| 結果 | 意味 |
| --- | --- |
| `NotFound` エラー | 削除完了 |
| `deletionTimestamp` に日時あり | 削除処理中（NodeClaim の撤収待ち） |

Karpenter 管理ノードが 0 になったのを確認してから次へ進みます。

## 3. OCINodeClass を削除

```bash
kubectl delete -f manifests/ocinodeclass.yaml
```

## 4.（必要なら）KPO 本体をアンインストール

```bash
helm uninstall karpenter -n karpenter
kubectl delete namespace karpenter
```

## 5. OCI 側の後片付け（任意）

- デモ用に作った **IAM ポリシー / 動的グループ**（[01](01-prerequisites.md)）を残すか消すか判断
- OKE クラスタ自体を消す場合は OCI コンソール or `oci ce cluster delete`

> **確認**
> OCI コンソールの Compute → インスタンス一覧に、Karpenter が作ったインスタンスが
> 残っていないことを最後に目視確認しておくと安心です。

## 次へ

うまくいかなかった場合 → [99. トラブルシューティング](99-troubleshooting.md)
