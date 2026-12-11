## はじめに

Kubernetes を運用していると、「ワーカーノードを何台・どのスペックで用意するか」という悩みが必ず出てきます。少なすぎれば Pod がスケジュールできず、多すぎれば使われないノードに課金され続けます。

この悩みを解決するのが **Karpenter** です。そして OCI 向けの実装である **Karpenter Provider for OCI（KPO）** は Oracle 公式から提供され、**すでに GA 済み**です。

この記事では、OKE（OCI Kubernetes Engine）に KPO を導入し、**Pod を増やすとノードが自動で増え、Pod を減らすとノードが自動で消える**ところまでを、手を動かしながら確認します。

:::note info
本記事の手順は、実機（OKE / Kubernetes **1.36.1** / リージョン `uk-london-1` / **OCI VCN-Native Pod Networking**）で検証したものです。掲載しているコマンド出力は実際の実行結果を元にしています。
:::

## この記事のゴール

最終的に、以下が自分の手で確認できる状態になります。

- `kubectl scale` で Pod を増やすと、**数十秒〜数分でワーカーノードが自動追加**される
- Pod を減らすと、**不要なノードが自動で削除・統合（Consolidation）**される
- 事前にノードプールのシェイプや台数を固定しなくてよくなる

```mermaid
flowchart LR
    A["kubectl scale<br/>Pod を増やす"] --> B["Pod が Pending<br/>(載る場所がない)"]
    B --> C["karpenter controller<br/>が検知"]
    C -->|"OCI API"| D["Compute インスタンス<br/>を起動"]
    D --> E["ノードとして Join<br/>Pod が Running"]
    E -->|"Pod が減る"| F["Consolidation<br/>不要ノードを削除"]
```

## 対象読者

- `kubectl` で Pod / Deployment を操作したことがある方
- OKE を触ったことがある、または触れる環境がある方
- Karpenter は名前を聞いたことがある程度でOK

所要時間は、OKE クラスタが既にあれば **40〜60 分**程度です。

---

# 1. Karpenter とは

Karpenter（カーペンター）は、ワークロードの要求に応じて Kubernetes ノードを動的に起動・削除する、**ノードオートスケーラー／ライフサイクル管理基盤**です。

スケジュールできない Pod の **CPU・メモリ、Zone、Affinity、Toleration** などの条件を評価し、要件に合うノードを直接プロビジョニングします。

**AWS が 2021 年に開発・OSS 化**し、現在はベンダー中立の **Kubernetes SIG Autoscaling** のもとで開発されています。複数クラウド向けの実装（プロバイダー）が提供されており、OCI 向けが **Karpenter Provider for OCI（KPO）** です。KPO は **Oracle が提供およびサポート**しています。

## 1-1. Cluster Autoscaler との違い

Kubernetes には従来から **Cluster Autoscaler（CA）** というノード自動増減の仕組みがあります。まず押さえておきたいのは、**両者の目的は同じ**だという点です。

> どちらも、スケジュールできない Pod を検出してノードを追加し、不要になったノードを削除・統合します。

違うのは**そこに至るアプローチ**です。

| | 仕組み |
| --- | --- |
| **Cluster Autoscaler** | 「**既存のノードグループの台数を増減する**」仕組み |
| **Karpenter** | 「**Pod の要件に合うノードを動的に設計・作成し、ライフサイクルまで管理する**」仕組み |

まず要点だけ掴むなら、この 4 行で十分です。

| 観点 | Cluster Autoscaler | Karpenter |
| --- | --- | --- |
| **ノード構成** | 事前定義したプールを増減 | 必要なノードを都度作成 |
| **スケール単位** | ノードプール単位 | インスタンス単位 |
| **起動の速さ** | 遅め（プール経由） | 速い（直接起動） |
| **余剰の削除** | 削除のみ | **削除＋統合＋小型化**（Consolidation） |

もう少し踏み込むと、以下のようになります。

| 観点 | Cluster Autoscaler | Karpenter |
| --- | --- | --- |
| **基本モデル** | 事前に作成したノードグループのサイズを変更 | NodePool の制約から、必要な個別ノードを動的に作成 |
| **ノード選択** | 複数の既存ノードグループから最適なものを選択 | Pod の CPU・メモリ、Affinity、Taint/Toleration、Zone、アーキテクチャなどから適切なノードを選択 |
| **スケールイン** | 不要なノードをノードグループから削除 | 空ノード削除、集約、**より安価なノードへの置換** |
| **ライフサイクル管理** | 基本的にスケーリングのみ | Consolidation、Drift、Expiration、中断対応なども管理 |
| **クラウド対応** | 対応プロバイダーが多い | Provider 実装が必要で、成熟度が Provider ごとに異なる |
| **主な特徴** | Group-based autoscaling | **Group-less / auto-provisioning** |

実務で一番効いてくるのは「**ノードグループを何種類も作らなくて済む**」点です。

CA では「シェイプ × サイズ × オンデマンド/Spot」の組み合わせごとにノードグループが必要で、`E5.Flex / E4.Flex` × `1 OCPU / 2 OCPU` × `オンデマンド / Spot` だけで **8 グループ**になります。そして **Kubernetes のバージョンアップやイメージ更新のたびに、全グループへ同じ作業を繰り返す**ことになります。

Karpenter なら、候補を列挙した **NodePool 1 つ**で済みます。

:::note warn
**よくある誤解：「CA は空のノードしか消せない」は正確には誤りです。**
CA も使用率が閾値未満（既定 50%）のノードは、Pod を退避させたうえで削除します。ただし `kube-system` の Pod（PDB 無し）、ローカルストレージを使う Pod、コントローラーに属さない単体 Pod などが載っていると削除がブロックされるため、**運用実感としては「空にならないと消えない」状態になりやすい**、というのが実情です。

本質的な差は「**より安いノードへの置き換えができるか**」です。CA は事前定義したノードグループの台数を増減させるだけなので、「8 CPU のノードに Pod が 1 つだけ」という状態を「2 CPU のノードに置き換える」ことができません（既に空きのあるノードが稼働していれば寄せられますが、**そのために新しくノードを作ることはできません**）。
:::

## 1-2. 注意：どちらも「Pod の数」は増減させません

混同されやすい点です。CA も Karpenter も **ノードを増減させるだけ**で、Deployment のレプリカ数は変更しません。

```
HPA             … Pod の数を増減させる
CA / Karpenter  … Pod を載せるノードを増減させる
```

また、ノード追加・統合の判断は主に Pod の **`resources.requests`** に基づいており、**実際の CPU・メモリ使用率は見ていません**。そのため、適切な Resource Request の設定が前提になります。

## 1-3. Consolidation（統合）とは

Karpenter が**継続的にクラスタを監視し、「今のノード構成には無駄がある」と判断したら自動でノードを整理する仕組み**です。スケールアウトの**逆方向**、つまりコストを切り詰める側の機能で、後半のチュートリアル②の主役になります。

3 パターンあります。

![Consolidation における 3 つのパターン：空ノードの削除・統合・小型化](https://raw.githubusercontent.com/cyberblack28/karpenter-demo/main/qiita/images/consolidation-patterns.png)

**① 空のノードを削除**

```
Node A [ Pod Pod ]     Node B [ 空 ]
                          ↓ 削除
```

**② Pod を寄せてノードを削除**

```
Node A [ Pod     ]     Node B [ Pod ]
          ↓ Pod を A に寄せられると判断
Node A [ Pod Pod ]     Node B → 削除
```

**③ より小さい（安い）ノードに置き換え**

```
Node [ 4 OCPU の大きいノード / Pod は 1 つだけ ]
          ↓ 新しい小さいノードを作成 → Pod 移動 → 旧ノード削除
Node [ 1 OCPU の小さいノード / Pod 1 つ ]
```

③ は「既存ノードのスペックを変更する」のではなく、**新しいノードを作ってから古いノードを消す**という置き換えです。リサイズではない点に注意してください。

:::note info
**「空」の定義**
Pod がゼロという意味ではなく、**中断コストがゼロの Pod しか無い**状態です。DaemonSet（`csi-oci-node` / `kube-proxy` など）が載っていても「空」と判定されます。
:::

動作は NodePool の `disruption` で制御します。

軸は「**コスト削減**」と「**Pod の中断**」のトレードオフです。下にいくほど安くなり、下にいくほど Pod が止まります。

| `consolidationPolicy` | 対象にするノード | ① 空ノード削除 | ② 統合 | ③ 小型化 |
| --- | --- | --- | --- | --- |
| `WhenEmpty` | **空のノードのみ** | ✅ | ❌ | ❌ |
| `Balanced` | **削減効果 > 中断コスト** のノード | ✅ | ⭕ | ⭕ |
| `WhenEmptyOrUnderutilized` | **コストを下げられるノードすべて** | ✅ | ✅ | ✅ |

- **`WhenEmpty`** … 最も保守的。中断コストがゼロの Pod しか追い出しません
- **`Balanced`** … 中間。空・明らかに余ったノードは消しますが、**割に合わない入れ替えはしません**
- **`WhenEmptyOrUnderutilized`** … 最安を狙う設定。相応の Pod 中断を受け入れます

本記事では変化が見えやすい `WhenEmptyOrUnderutilized` を使いますが、**本番では `Balanced` が現実的な落としどころ**になります。

:::note info
`Balanced` は比較的新しい選択肢です。お使いの KPO で使えるかは、クラスタに直接聞くのが確実です。

```bash
kubectl explain nodepool.spec.disruption.consolidationPolicy
```
:::

:::note alert
②③では Pod の退避（drain）が発生し、**Pod は別ノードで起動し直します**（IP も変わります）。本番環境では、停止させたくないワークロードを `PodDisruptionBudget` や `karpenter.sh/do-not-disrupt: "true"` アノテーションで保護してください。
:::

## 1-4. 覚えておきたい 2 つの CRD

KPO を使うときに書くのは、主に次の 2 つです。

| リソース | API グループ | 役割 | たとえるなら |
| --- | --- | --- | --- |
| **OCINodeClass** | `oci.oraclecloud.com/v1beta1` | OCI 固有の「ノードの作り方」。イメージ・ブートボリューム・サブネット・VNIC | **どんなマシンを作るか**（部品表） |
| **NodePool** | `karpenter.sh/v1` | スケール・統合の運用ルール。シェイプ候補・上限・Consolidation ポリシー | **いつ・どれだけ作る／消すか**（運用ルール） |

重要なのは、**この 2 つは「設定」であり、実際に動くのは karpenter コントローラー Pod** だという点です。

```
OCINodeClass ＋ NodePool   ← 設定（宣言）
        ↓ 読み取る
karpenter コントローラー Pod  ← 実行者
        ↓ 作る / 消す
   NodeClaim → Node / OCI インスタンス
```

:::note info
**OCINodeClass / NodePool はどの Namespace にも属しません**（クラスタスコープ）。`-n` を付けても無視されます。実体として動く Pod は `karpenter` Namespace のコントローラーだけです。
:::

## 1-5. 全体の構成

このチュートリアルで作る構成と、これから起きることの全体像です。**既存ノードプール**（karpenter コントローラーを動かす土台）と、**Karpenter が動的に作るノード**が併存する形になります。

![OKE × Karpenter デモ概要：Pod の増減に応じてワーカーノードが自動で増減する流れ](https://raw.githubusercontent.com/cyberblack28/karpenter-demo/main/qiita/images/demo-overview.png)

図中の ① 〜 ④ が、この記事で実際に手を動かす流れです。

| | 内容 | 対応する章 |
| --- | --- | --- |
| ① | `kubectl scale` で Pod を増やし、載る場所がなく **Pending** になる | 5 章 |
| ② | Karpenter が検知し、最適なシェイプを選んで **OCI API** を実行 | 5 章 |
| ③ | インスタンスが **BYON としてクラスタに Join** し、Pod が Running に | 5 章 |
| ④ | Pod を減らすと **Consolidation** で不要ノードを自動削除 | 6 章 |

押さえておきたいのは次の 3 点です。

- `karpenter` Namespace に **Karpenter Controller** が動く（既存ノードプール上）
- `default` Namespace のアプリ Pod が増えると、**Karpenter 管理ノード**が追加される
- Pod を 0 にスケールすると、Karpenter 管理ノードは自動削除される

---

# 2. 環境準備

## 2-1. 必要なツール

| ツール | 用途 | 確認コマンド |
| --- | --- | --- |
| OCI CLI | OCID の確認・OCI 操作 | `oci --version` |
| kubectl | クラスタ操作 | `kubectl version --client` |
| helm | KPO インストール | `helm version` |

## 2-2. OKE クラスタ

**Kubernetes バージョンと KPO バージョンの対応**を先に確認します。

| Kubernetes | 必要な KPO バージョン |
| --- | --- |
| 1.31 – 1.34 | v1.0.0 以降 |
| 1.35 | v1.1.0 以降 |
| 1.36 | v1.3.0 以降 |

そして **既存の管理対象ノードプールが最低 1 つ必要**です。

:::note warn
KPO コントローラー（karpenter Pod）を動かす「土台」が必要なためです。ここは**小さめのノード 2 台**（例：`VM.Standard.E4.Flex` / 1 OCPU・8 GB）で十分です。

**2 台必要な理由**は、karpenter がデフォルト 2 レプリカで、Pod アンチアフィニティにより**別々のノードに分散する**ためです。1 台だと片方が Pending のままになります（`replicas: 1` にすれば 1 台でも可）。

このノードプールは、以降のチュートリアルで**自動追加されるノードとは別物**です。混同しやすいので意識しておいてください。
:::

接続確認をしておきます。

```bash
kubectl get nodes
```

## 2-3. 【最重要】自分のクラスタの CNI を確認する

:::note alert
**ここを間違えるとノードが `NotReady` のままになります。** 必ず最初に確認してください。筆者も実際にここでハマりました。
:::

```bash
kubectl get ds -n kube-system
```

実行結果の例（検証環境の実際の出力）：

```
NAME                                DESIRED   CURRENT   READY   NODE SELECTOR
csi-oci-node                        2         2         2       <none>
kube-proxy                          2         2         2       beta.kubernetes.io/os=linux
proxymux-client                     2         2         2       node.info.ds_proxymux_client=true
vcn-native-ip-cni                   2         2         2       <none>
```

| 出力にあるもの | CNI | この記事での扱い |
| --- | --- | --- |
| `vcn-native-ip-cni` | **VCN-Native Pod Networking** | **本記事の手順どおり**（セカンダリ VNIC が必須） |
| `kube-flannel-ds` | **Flannel** | 後述の「Flannel の場合」を参照 |

ノードプールの設定からも確認できます（`cni-type` を見ます）。こちらは次の 2-4 で `NODEPOOL_ID` を設定したあとに実行してください。

```bash
oci ce node-pool get --node-pool-id "$NODEPOOL_ID" --query 'data."node-config-details"."node-pool-pod-network-option-details"'
```

VCN-Native の場合の出力例：

```json
{
  "cni-type": "OCI_VCN_IP_NATIVE",
  "max-pods-per-node": 31,
  "pod-nsg-ids": [],
  "pod-subnet-ids": ["ocid1.subnet.oc1..."]
}
```

## 2-4. 使う値を環境変数に設定する

本記事では、**マニフェストを `cat` で生成**します。そのために必要な値を環境変数に入れますが、**OCID はすべてコマンドで導出できる**ので、手入力は不要です。

| 環境変数 | 意味 | 取得元 |
| --- | --- | --- |
| `CLUSTER_OCID` | OKE クラスタの OCID | **kubeconfig** |
| `OCI_CLI_REGION` | クラスタのリージョン | CLUSTER_OCID から切り出し |
| `CLUSTER_COMPARTMENT_ID` | クラスタのコンパートメント OCID | クラスタ |
| `VCN_COMPARTMENT_ID` | VCN のコンパートメント OCID | クラスタ → VCN |
| `WORKER_SUBNET_OCID` | ワーカーノード用サブネット OCID | 既存ノードプール |
| `WORKER_NSG_OCID` | ワーカーノード用 NSG OCID（任意） | 既存ノードプール |
| `POD_SUBNET_OCID` | Pod 用サブネット OCID（VCN-Native で必須） | 既存ノードプール |
| `APISERVER_IP` | API サーバーのプライベート IP | クラスタ |

**起点は `kubectl` が向いているクラスタ**です。2-2 で `kubectl get nodes` が通っていれば、あとは順に実行するだけです。

### ① クラスタ OCID とリージョン（kubeconfig から）

```bash
export CLUSTER_OCID=$(kubectl config view --minify -o json | grep -o 'ocid1\.cluster\.[a-z0-9._-]*' | head -1)
export OCI_CLI_REGION=$(echo "$CLUSTER_OCID" | cut -d. -f4)
echo "CLUSTER_OCID=$CLUSTER_OCID"; echo "OCI_CLI_REGION=$OCI_CLI_REGION"
```

:::note warn
**`OCI_CLI_REGION` の設定は重要です。**
OCI CLI のデフォルトリージョンとクラスタのリージョンが食い違っていると、以降のコマンドが
別リージョンを見に行き、「0 件」や `Invalid parameter 'availabilityDomain'` といった
**原因の分かりにくいエラー**になります。

ここで OCID から切り出してセットしておけば、以降の `oci` コマンドは自動的に正しいリージョンを使います。
:::

### ② コンパートメントと VCN（クラスタから）

```bash
export CLUSTER_COMPARTMENT_ID=$(oci ce cluster get --cluster-id "$CLUSTER_OCID" --query 'data."compartment-id"' --raw-output)
export VCN_ID=$(oci ce cluster get --cluster-id "$CLUSTER_OCID" --query 'data."vcn-id"' --raw-output)
export VCN_COMPARTMENT_ID=$(oci network vcn get --vcn-id "$VCN_ID" --query 'data."compartment-id"' --raw-output)
```

### ③ サブネットと NSG（既存ノードプールから）

まずノードプールを特定します。

```bash
export NODEPOOL_ID=$(oci ce node-pool list --compartment-id "$CLUSTER_COMPARTMENT_ID" --cluster-id "$CLUSTER_OCID" --query 'data[0].id' --raw-output)
echo "NODEPOOL_ID=$NODEPOOL_ID"
```

:::note info
ノードプールが**複数ある場合**は `data[0]`（1 つ目）が意図したものとは限りません。一覧で確認して選んでください。

```bash
oci ce node-pool list --compartment-id "$CLUSTER_COMPARTMENT_ID" --cluster-id "$CLUSTER_OCID" --query 'data[].{name:name,id:id}' --output table
```
:::

ノードプールから 3 つの値を取り出します。

```bash
export WORKER_SUBNET_OCID=$(oci ce node-pool get --node-pool-id "$NODEPOOL_ID" --query 'data."node-config-details"."placement-configs"[0]."subnet-id"' --raw-output)
export WORKER_NSG_OCID=$(oci ce node-pool get --node-pool-id "$NODEPOOL_ID" --query 'data."node-config-details"."nsg-ids"[0]' --raw-output 2>/dev/null || true)
export POD_SUBNET_OCID=$(oci ce node-pool get --node-pool-id "$NODEPOOL_ID" --query 'data."node-config-details"."node-pool-pod-network-option-details"."pod-subnet-ids"[0]' --raw-output)
```

:::note info
**`WORKER_NSG_OCID` は空でも問題ありません。** NSG を使わず、サブネットのセキュリティリストで
制御している構成では空になります。その場合の扱いは 4-1 で自動的に処理されます。

また `POD_SUBNET_OCID` が `WORKER_SUBNET_OCID` と**同じ OCID になることもあります**。
OKE ではワーカーと Pod で同一サブネットを使う構成が正式にサポートされており、問題ありません
（検証環境も同一でした）。ただしその場合、ノードと Pod で IP を食い合います
（1 ノードあたりの消費 IP は `1 + ipCount`）。
:::

### ④ API サーバーの IP（クラスタから）

```bash
export APISERVER_IP=$(kubectl get endpoints kubernetes -o jsonpath='{.subsets[0].addresses[0].ip}')
```

### 設定内容の確認

次に進む前に、**`WORKER_NSG_OCID` 以外がすべて埋まっていること**を確認してください。

```bash
for v in CLUSTER_OCID OCI_CLI_REGION CLUSTER_COMPARTMENT_ID VCN_ID VCN_COMPARTMENT_ID WORKER_SUBNET_OCID WORKER_NSG_OCID POD_SUBNET_OCID APISERVER_IP; do printf '%-26s %s\n' "$v" "${!v:-★未設定}"; done
```

`★未設定` が出た場合は、その値を取得するコマンドでエラーが出ていないか確認してください。多くは **リージョン違い**か、**ノードプールの選択ミス**です。

## 2-5. IAM ポリシー

ここで作るのは **2 種類**です。役割が違うので、両方必要です。

| # | 誰に与える権限か | 何ができるようになるか |
| --- | --- | --- |
| **①** | **karpenter Pod**（ワークロードアイデンティティ） | OCI API を叩いて**インスタンスを作成／削除**する |
| **②** | **Karpenter が作ったインスタンス**（インスタンスプリンシパル） | 自分自身を **OKE クラスタに登録（Join）** する |

:::note info
**なぜ②が要るのか（既存ノードプールは動いているのに）**

Karpenter が作るノードは **BYON（自己管理ノード）** です。起動時にインスタンス自身が `/etc/oke/oke-install.sh` を実行し、**自分でクラスタに登録しにいきます**。そのため「このインスタンスは参加してよい」という認可が別途必要になります。

マネージドノードプールのノードは **OKE サービスが代行して登録**してくれるので、この権限は要りません。既存ノードプールが問題なく動いているのはそのためです。②が無いと、**インスタンスは起動するのに `kubectl get nodes` に出てこない**という、原因の分かりにくい状態になります。
:::

### 準備：名前と変数を揃える

```bash
export COMPARTMENT_NAME=$(oci iam compartment get --compartment-id "$CLUSTER_COMPARTMENT_ID" --query 'data.name' --raw-output)
export TENANCY_OCID=$(grep -E '^tenancy' ~/.oci/config | head -1 | cut -d= -f2 | tr -d ' \r')
export DYN_GROUP_NAME=kpo-nodes-dyn-grp
echo "COMPARTMENT_NAME=$COMPARTMENT_NAME"; echo "DYN_GROUP_NAME=$DYN_GROUP_NAME"
```

### ① 動的グループを作成

Karpenter が作るインスタンスを「コンパートメント内のインスタンス」という条件で拾います。ポリシーがこの名前を参照するので、先に作成します。

```bash
oci iam dynamic-group create --name "$DYN_GROUP_NAME" --description "Karpenter provisioned nodes" --matching-rule "ALL {instance.compartment.id = '$CLUSTER_COMPARTMENT_ID'}"
```

### ② ポリシーを作成

ポリシー文を生成します。①②の権限をまとめて 1 つのポリシーにします。

```bash
cat <<EOF > kpo-policy.json
[
  "Allow any-user to manage instance-family in compartment ${COMPARTMENT_NAME} where all {request.principal.type = 'workload', request.principal.namespace = 'karpenter', request.principal.service_account = 'karpenter', request.principal.cluster_id = '${CLUSTER_OCID}'}",
  "Allow any-user to manage volume-family in compartment ${COMPARTMENT_NAME} where all {request.principal.type = 'workload', request.principal.namespace = 'karpenter', request.principal.service_account = 'karpenter', request.principal.cluster_id = '${CLUSTER_OCID}'}",
  "Allow any-user to manage virtual-network-family in compartment ${COMPARTMENT_NAME} where all {request.principal.type = 'workload', request.principal.namespace = 'karpenter', request.principal.service_account = 'karpenter', request.principal.cluster_id = '${CLUSTER_OCID}'}",
  "Allow any-user to inspect compartments in compartment ${COMPARTMENT_NAME} where all {request.principal.type = 'workload', request.principal.namespace = 'karpenter', request.principal.service_account = 'karpenter', request.principal.cluster_id = '${CLUSTER_OCID}'}",
  "Allow dynamic-group ${DYN_GROUP_NAME} to {CLUSTER_JOIN} in compartment ${COMPARTMENT_NAME}"
]
EOF
cat kpo-policy.json
```

**テナンシ（ルート）に作成**します。ポリシー文が `in compartment <名前>` の形なので、その親にアタッチする必要があります。

```bash
oci iam policy create --compartment-id "$TENANCY_OCID" --name kpo-karpenter-policy --description "Policies for Karpenter Provider for OCI" --statements file://kpo-policy.json
```

### ③ 確認

```bash
oci iam policy list --compartment-id "$TENANCY_OCID" --all --query "data[?name=='kpo-karpenter-policy'].statements | [0]" --output json
```

5 つの文が返ってくれば完了です。

:::note alert
**クラスタを作り直したら、ポリシー内の `cluster_id` を更新してください。**
古い OCID のままだと、ノードは起動しても **OKE に Join できません**（`kubectl get nodes` に現れないまま、NodeClaim が `Unknown` のまま滞留します）。
:::

:::note info
**うまくいかない場合**

`NotAuthorizedOrNotFound` になる場合は IAM の管理権限が不足しています。権限が無い環境での代替手段（自分のコンパートメントへの作成、コンソールでの作成、ID ドメイン利用時の注意など）は [トラブルシューティング](https://github.com/cyberblack28/karpenter-demo/blob/main/docs/99-troubleshooting.md) にまとめています。

ポリシーの詳細や他の構成パターンは公式ドキュメントを参照してください。

- [Configure IAM Policies（KPO 公式）](https://github.com/oracle/karpenter-provider-oci/blob/main/docs/guide/configure-iam-policies.md)
- [Karpenter Provider for OCI (KPO) の使用](https://docs.oracle.com/ja-jp/iaas/Content/ContEng/Tasks/conteng-kpo.htm)
:::

---

# 3. KPO をインストールする

## 3-1. Helm リポジトリを追加

```bash
helm repo add karpenter-provider-oci https://oracle.github.io/karpenter-provider-oci/charts
helm repo update karpenter-provider-oci
```

利用可能なバージョンを確認し、2-2 の対応表に合うものを選びます。

```bash
helm search repo karpenter-provider-oci/karpenter --versions
```

## 3-2. values.yaml を作成

2-4 で設定した環境変数が展開されるので、**そのまま実行**できます。

```bash
cat <<EOF > values.yaml
settings:
  clusterCompartmentId: "${CLUSTER_COMPARTMENT_ID}"
  vcnCompartmentId: "${VCN_COMPARTMENT_ID}"
  # VCN-Native Pod Networking の場合は true
  ociVcnIpNative: true
  # API サーバーのプライベート IP
  apiserverEndpoint: "${APISERVER_IP}"

# 困ったときは debug にすると原因を追いやすい
logLevel: info
EOF
```

生成された内容を確認します。

```bash
cat values.yaml
```

:::note alert
**`ociVcnIpNative` は実際の CNI と必ず一致させてください。**

| クラスタの CNI | 設定値 |
| --- | --- |
| VCN-Native | `true` |
| Flannel | `false` |

ここが食い違うと、ノードは起動して**クラスタ参加まで成功する**のに、**CNI が初期化されず `NotReady` のまま**になります。2-3 で確認した結果に合わせてください。
:::

## 3-3. インストール

```bash
helm install karpenter karpenter-provider-oci/karpenter \
  --version <chart-version> \
  --values values.yaml \
  --namespace karpenter \
  --create-namespace
```

後から `values.yaml` を変更した場合は `upgrade` で反映します。

```bash
helm upgrade karpenter karpenter-provider-oci/karpenter \
  --values values.yaml \
  --namespace karpenter
```

## 3-4. 起動確認

```bash
kubectl get pods -n karpenter
```

実際の出力：

```
NAME                         READY   STATUS    RESTARTS   AGE
karpenter-66cc7cb555-n7ndp   1/1     Running   0          26s
karpenter-66cc7cb555-xzj98   1/1     Running   0          27s
```

:::note info
デフォルトで **2 レプリカ**（HA 構成）で起動します。片方がリーダーになり、もう片方は待機します。
:::

ログも確認します。

```bash
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=50
```

**ここで注目すべきは次の 3 点**です。

```
"message":"ListAvailabilityDomains success","duration_ms":71
"message":"ListShapes success","duration_ms":201
"message":"refresh cluster version done","version":"1.36.1"
```

- `ListAvailabilityDomains success` / `ListShapes success` … **OCI API 呼び出しが成功**しています。つまり **2-5 の IAM 設定が正しく効いている**証拠です
- `refresh cluster version done` … クラスタに正しく接続できています
- `ERROR` レベルのログが**出ていない**こと

さらに、利用可能なシェイプの一覧もログに出ます。後で NodePool に書くシェイプが**そのリージョンに存在するか**を事前に確認できます。

```
"message":"available shapes of ad","shapes":[...,"VM.Standard.E5.Flex","VM.Standard.E4.Flex",...]
```

:::note warn
**`Running` にならない / `CrashLoopBackOff` になる場合**

- IAM ポリシーの `namespace` / `service_account` / `cluster_id` が Helm のインストール先と一致しているか
- `apiserverEndpoint` が正しいプライベート IP か

この 2 つがほとんどの原因です。
:::

---

# 4. OCINodeClass と NodePool を作成する

## 4-1. OCINodeClass（ノードの作り方）

2-4 で設定した環境変数が展開されます。

```bash
cat <<EOF > ocinodeclass.yaml
apiVersion: oci.oraclecloud.com/v1beta1
kind: OCINodeClass
metadata:
  name: default
spec:
  # 起動できるシェイプのサイズ候補（Flex シェイプの OCPU / メモリ）
  shapeConfigs:
    - ocpus: 1
      memoryInGbs: 8
    - ocpus: 2
      memoryInGbs: 16

  # ブートボリューム & イメージ（OKE 対応イメージを自動選択）
  volumeConfig:
    bootVolumeConfig:
      sizeInGBs: 50
      imageConfig:
        imageType: OKEImage
        imageFilter:
          osFilter: "Oracle Linux"
          osVersionFilter: "8"

  networkConfig:
    # ワーカーノード本体の VNIC
    primaryVnicConfig:
      subnetConfig:
        subnetId: ${WORKER_SUBNET_OCID}
      networkSecurityGroupConfigs:
        - networkSecurityGroupId: ${WORKER_NSG_OCID}

    # Pod 用のセカンダリ VNIC（VCN-Native では必須）
    secondaryVnicConfigs:
      - subnetConfig:
          subnetId: ${POD_SUBNET_OCID}
        ipCount: 16
EOF
```

NSG を使っていない環境（`WORKER_NSG_OCID` が空）では、該当する 2 行を取り除きます。**空でなければ何も起きない**ので、そのまま実行して問題ありません。

```bash
[ -z "$WORKER_NSG_OCID" ] && sed -i '/networkSecurityGroupConfigs/,+1d' ocinodeclass.yaml; echo done
```

OCID が正しく展開されたか確認します。

```bash
cat ocinodeclass.yaml
```

:::note warn
`subnetId:` の行が**空になっていないか**必ず確認してください。空のまま適用すると、
`OCINodeClass` の `READY` が `False` になります（4-3 で検出できます）。
:::

適用します。

```bash
kubectl apply -f ocinodeclass.yaml
```

### 主なフィールド

| フィールド | 意味 |
| --- | --- |
| `shapeConfigs` | Flex シェイプの OCPU / メモリの候補 |
| `volumeConfig.bootVolumeConfig.imageConfig` | 使う OS イメージ |
| `networkConfig.primaryVnicConfig` | **ノード本体**を置くサブネット / NSG |
| `networkConfig.secondaryVnicConfigs` | **Pod 用**のセカンダリ VNIC。VCN-Native では**必須** |

:::note info
**イメージ OCID は自動で解決されます。**
`imageType: OKEImage` と `imageFilter` の条件だけ書けば、KPO が**クラスタのバージョンに合う実際のイメージ OCID を探して解決**します。イメージ OCID を調べて書く必要はありません。

一方、**サブネットと NSG の OCID は手動指定が必須**です。環境依存のためです。
:::

:::note alert
**最大のハマりどころ：`secondaryVnicConfigs` の設定漏れ**
VCN-Native クラスタでこれを書き忘れると、ノードは起動して**クラスタ参加まで成功する**のに、CNI が乗らず **`NotReady` のまま**になります。
:::

### `ipCount` の決め方

そのノードで Pod に割り当てる IP の数です（2 の累乗、最大 256）。既存ノードプールの `max-pods-per-node` と同程度にしておくと揃った挙動になります（例：`31` なら `32`）。チュートリアル用途なら `16` で十分です。

## 4-2. NodePool（スケールの運用ルール）

こちらは環境依存の値がないので、そのままコピペできます。変数展開が不要なので、`EOF` を**クォートして**います。

```bash
cat <<'EOF' > nodepool.yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      # チュートリアルでは自動失効させない
      expireAfter: Never

      # どの OCINodeClass を使うか
      nodeClassRef:
        group: oci.oraclecloud.com
        kind: OCINodeClass
        name: default

      requirements:
        # オンデマンドのみ（Spot/Preemptible は使わない）
        - key: karpenter.sh/capacity-type
          operator: In
          values:
            - on-demand
        # 使ってよいシェイプの候補
        - key: oci.oraclecloud.com/instance-shape
          operator: In
          values:
            - VM.Standard.E4.Flex

  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m

  # 暴走防止の安全弁
  limits:
    cpu: 8
    memory: 32Gi
EOF
```

:::note info
**`cat <<EOF` と `cat <<'EOF'` の使い分け**

| 書き方 | 変数展開 | 使う場面 |
| --- | --- | --- |
| `<<EOF` | **する** | OCID などを埋め込むとき（`values.yaml` / `ocinodeclass.yaml`） |
| `<<'EOF'` | **しない** | 変数が不要なとき（`nodepool.yaml` / `inflate.yaml`） |

クォートしないと、YAML 内の `$` が意図せず展開されてしまうことがあります。**変数を使わないファイルはクォートする**のが安全です。
:::

```bash
kubectl apply -f nodepool.yaml
```

### ポイント

| 設定 | 値 | 意味 |
| --- | --- | --- |
| `requirements`（capacity-type） | `on-demand` | オンデマンドのみ |
| `requirements`（instance-shape） | `E4.Flex` | 使ってよいシェイプ候補（増やす場合はここに追記） |
| `disruption.consolidationPolicy` | `WhenEmptyOrUnderutilized` | 空 or 低使用率のノードを統合 |
| `disruption.consolidateAfter` | `1m` | 1 分様子を見てから統合（チュートリアル用に短め） |
| `limits.cpu` | `8` | この NodePool 全体で最大 8 CPU（＝4 OCPU）まで |

:::note alert
**`limits` は必ず入れてください。** 設定ミスや想定外の Pod 増加で、ノードが無制限に増えて課金が膨らむのを防ぐ安全弁です。

値は**テナンシのサービス制限（クォータ）に合わせて**決めます。OCI のコンピュート制限は **AD ごと**に設定されているため、空きコア数を確認しておくと確実です。

全 AD の空きを一覧します（AD の一覧も自動取得します）。

```bash
for AD in $(oci iam availability-domain list --compartment-id "$CLUSTER_COMPARTMENT_ID" --query 'data[].name' --raw-output | tr -d '[]", ' | grep -v '^$'); do printf '%-26s ' "$AD"; oci limits resource-availability get --service-name compute --limit-name standard-e4-core-count --compartment-id "$CLUSTER_COMPARTMENT_ID" --availability-domain "$AD" --query 'data.{available:available,quota:"effective-quota-value",used:used}'; done
```

`1 OCPU = 2 vCPU` なので、**空きが 4 コアなら `limits.cpu` は `8`** が上限の目安です。ここがクォータを超えていると、Karpenter が NodeClaim を作っても**インスタンスを起動できず `Unknown` のまま滞留**します。
:::

### 「選べる範囲」は 2 つのファイルの掛け算で決まる

ここは理解しておくと後で効いてきます。

```
nodepool.yaml     : シェイプの種類（E4.Flex）           … 1 通り
ocinodeclass.yaml : サイズ（1 OCPU/8GB, 2 OCPU/16GB）  … 2 通り
                                              ↓
                               1 × 2 = 2 通りから選択
```

Karpenter はこの範囲内で、Pod の要求に合うものを選びます。

ここで `nodepool.yaml` に `VM.Standard.E5.Flex` を**1 行足すだけ**で、選択肢は `2 × 2 = 4 通り`に増えます。同じことを Cluster Autoscaler でやるには、**ノードグループを 4 つ**作る必要があります。この差が、ワークロードが多様になるほど効いてきます。

## 4-3. 作成確認

```bash
kubectl get ocinodeclass
kubectl get nodepool
```

実際の出力：

```
NAME      READY   AGE
default   True    94s

NAME      NODECLASS   NODES   READY   AGE
default   default     0       True    44s
```

**ここで確認すべき 3 点**です。

1. `ocinodeclass` の **`READY` が `True`** … サブネット OCID とイメージフィルタの解決に成功しています。OCID を間違えていると `False` になるので、**重要な合格サイン**です
2. `nodepool` の **`NODECLASS` が `default`** … 参照が正しく解決できています
3. `nodepool` の **`NODES` が `0`** … **これが正しい状態**です。未スケジュールの Pod がまだ無いので、ノードは増えません

解決されたイメージを目視したい場合：

```bash
kubectl get ocinodeclass default -o yaml
```

`status` セクションに、解決済みのイメージ OCID が入っています。

## 4-4. （参考）Flannel クラスタの場合

本記事は VCN-Native 前提です。CNI が **Flannel** の場合、Pod はノードの overlay ネットワークを使うため**セカンダリ VNIC は不要**です。次の 2 点を変更してください。

1. `OCINodeClass` から `secondaryVnicConfigs` ブロックを**削除**
2. `values.yaml` を `settings.ociVcnIpNative: false` に変更して `helm upgrade`

---

# 5. チュートリアル① Pod を増やしてノードを自動追加する

いよいよ本番です。

## 5-1. 監視用のターミナルを用意する

変化が見えるよう、ターミナルを 3 つ開いておきます（`tmux` や Windows Terminal の分割が便利です）。

```bash
# ターミナル A：ノードの動き
kubectl get nodes -L karpenter.sh/nodepool -w
```

```bash
# ターミナル B：Karpenter が作るノード要求（NodeClaim）
kubectl get nodeclaims -w
```

ターミナル C は操作用です。以降のコマンドはここで実行します。

## 5-2. デモ用 Deployment を投入する

1 Pod で CPU 1 つを要求するダミー Deployment です。意図的にリソースを「膨らませて」ノード追加を誘発します。

```bash
cat <<'EOF' > inflate.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inflate
spec:
  replicas: 0
  selector:
    matchLabels:
      app: inflate
  template:
    metadata:
      labels:
        app: inflate
    spec:
      terminationGracePeriodSeconds: 0
      containers:
        - name: inflate
          image: registry.k8s.io/pause:3.9
          resources:
            requests:
              cpu: "1"
              memory: "256Mi"
EOF
```

:::note warn
**イメージ名は必ず完全修飾名（レジストリ込み）で指定してください。**
OKE のノードは **cri-o の short-name モード**により、`pause` や `nginx` といった短縮名を拒否します（`ImageInspectError` になります）。`registry.k8s.io/pause:3.9` のように書く必要があります。
:::

```bash
kubectl apply -f inflate.yaml
```

`replicas: 0` なので、この時点では何も起きません。

## 5-3. Pod を一気に増やす

既存ノードに載り切らない状況を作ります。

```bash
kubectl scale deployment/inflate --replicas=5
```

## 5-4. 何が起きるか観察する

数十秒で、以下が順番に起こります。

**① Pod が Pending になる**（載せる場所がない）

```bash
kubectl get pods -l app=inflate
```

**② Karpenter が NodeClaim を作成する**（ターミナル B に新しい行が出ます）

```bash
kubectl get nodeclaims
```

**③ OCI 上でインスタンスが起動し、ノードとして Join する**（ターミナル A に新ノードが出ます）

**④ Pending だった Pod が新ノードで `Running` になる**

Karpenter が「なぜそのノードを選んだか」はイベントで確認できます。

```bash
kubectl describe nodeclaim
```

## 5-5. 【重要】2 つの「ノードプール」は別物

ここが最も混乱しやすいポイントです。

| 用語 | 実体 | 管理者 |
| --- | --- | --- |
| **OKE ノードプール** | OCI のリソース。固定シェイプ・台数を定義 | OKE |
| **Karpenter NodePool** | Kubernetes の CRD（`karpenter.sh/v1`） | Karpenter |

Karpenter が作ったノードは **BYON（Bring Your Own Node／自己管理ノード）** としてクラスタに直接登録されるため、**既存の OKE ノードプールには所属しません**。

```bash
kubectl get nodes -L karpenter.sh/nodepool
```

ラベル列に `default` が入るのが Karpenter ノード、**空欄が既存ノードプール**のノードです。

NodeClaim とノードの対応はこちらで確認できます。

```bash
kubectl get nodeclaims -o custom-columns='NODECLAIM:.metadata.name,NODE:.status.nodeName,SHAPE:.metadata.labels.oci\.oraclecloud\.com/instance-shape,READY:.status.conditions[?(@.type=="Ready")].status'
```

:::note info
**ノード名 ≠ NodeClaim 名です。** NodeClaim は `default-xxxxx` という名前ですが、OKE に登録されるノード名は**インスタンスのプライベート IP**（例: `10.0.10.41`）になります。`kubectl get node default-xxxxx` は `NotFound` になるので、上の `NODE` 列の値を使ってください。
:::

ノードのラベルでも確認できます。NodeClaim からノード名を引いてくるので、手入力は不要です。

```bash
for n in $(kubectl get nodeclaims -o jsonpath='{.items[*].status.nodeName}'); do echo "=== $n ==="; kubectl get node $n -o jsonpath='{.metadata.labels}' | tr ',' '\n' | grep -E "byon|karpenter"; echo; done
```

`oci.oraclecloud.com/node.info.byon=true` が付いていれば、マネージドノードプール外のノードです。

:::note info
`kubectl get nodes` の `ROLES` 列でも見分けられます。既存の OKE ノードプールのノードは `node`、Karpenter が作った BYON ノードは `<none>` になります。
:::

:::note warn
OCI コンソールで見ると、**Compute のインスタンス一覧には表示されますが、OKE のノードプールのノード数は増えません**。そのため**後片付けの方法も変わります**（後述）。
:::

## 5-6. （応用）上限に当ててみる

`limits` が効いていることも確認できます。

```bash
kubectl scale deployment/inflate --replicas=30
```

一部の Pod が Pending のまま残り、イベントに上限到達のメッセージが出ます。

```bash
kubectl get events --sort-by=.lastTimestamp | tail -n 30
```

確認できたら戻しておきます。

```bash
kubectl scale deployment/inflate --replicas=5
```

---

# 6. チュートリアル② Pod を減らしてノードを自動削除する

Karpenter の真骨頂、**Consolidation** を確認します。

## 6-1. Pod を減らす

```bash
kubectl scale deployment/inflate --replicas=1
```

## 6-2. 何が起きるか観察する

`consolidateAfter: 1m` の設定により、**約 1 分後**に統合が始まります。

1. 使われなくなったノードが**空 or 低使用率**と判定される
2. Karpenter が残った Pod を別ノードへ**退避（drain）**する
3. 不要になったノードの NodeClaim が削除され、**OCI インスタンスが終了**する
4. ターミナル A からノードが消えていく

### まずは Events を見る（おすすめ）

Karpenter は判断の経緯を**ノードの Events に平文で書き出します**。JSON ログより圧倒的に読みやすいので、最初に見るべきはこちらです。

```bash
kubectl get nodes -l karpenter.sh/nodepool=default -o name | xargs -I{} sh -c 'echo "=== {} ==="; kubectl describe {} | sed -n "/^Events/,\$p"'
```

筆者の環境での実際の出力です。

```
Events:
  Type     Reason                  Age    From       Message
  ----     ------                  ----   ----       -------
  Normal   DisruptionBlocked       23m    karpenter  Node isn't initialized
  Normal   Unconsolidatable        21m    karpenter  Can't replace with a cheaper node
  Normal   DisruptionBlocked       6m8s   karpenter  Node is nominated for a pending pod
  Normal   ConsolidationCandidate  4m47s  karpenter  Consolidation candidate: replace: [10.0.10.247] -> [1 replacement] (savings: $0.04)
  Normal   DisruptionTerminating   70s    karpenter  Disrupting Node: Underutilized
  Warning  FailedDraining          70s    karpenter  Failed to drain node, 2 pods are waiting to be evicted
  Normal   DisruptionBlocked       62s    karpenter  Node is deleting or marked for deletion
```

各イベントの意味はこうです。

| Reason / Message | 意味 |
| --- | --- |
| `DisruptionBlocked: Node isn't initialized` | 起動直後でまだ対象外 |
| `Unconsolidatable: Can't replace with a cheaper node` | **これ以上安くできない**（最適化済み） |
| `DisruptionBlocked: Node is nominated for a pending pod` | Pending Pod の配置先に予約済みなので消せない |
| `ConsolidationCandidate` | **削除候補に選ばれた**。`savings` に削減額が出る |
| `DisruptionTerminating` | 実行開始。理由（`Underutilized` / `Empty`）が付く |
| `DisruptionBlocked: Node is deleting or marked for deletion` | 削除処理が進行中 |

`Unconsolidatable` → `ConsolidationCandidate` → `DisruptionTerminating` と**判断が変わっていく過程**が時系列で追えます。「なぜ今は消えないのか」が分からないときは、ここを見れば必ず理由が書いてあります。

:::note warn
**`Warning FailedDraining` が出ても失敗ではありません。**

```
Warning  FailedDraining  70s  karpenter  Failed to drain node, 2 pods are waiting to be evicted
```

退避は**リトライ前提**の処理で、1 回目で全 Pod を追い出せないとこの警告が出ます。上の例では 8 秒後に `Node is deleting or marked for deletion` へ進み、正常に削除されました。赤い `Warning` ですがデモ中に出ても問題ありません。
:::

### ログで詳細を追う

Events で足りない場合はログを見ます。

:::note warn
**`consolidation` では grep できません。** Consolidation を実行するのは `disruption` コントローラーで、ログのメッセージは `disrupting node(s)`、判定理由は `Underutilized` / `Empty` です。「consolidation」という単語はログに出てこないので、次のワードで絞ってください。
:::

```bash
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=200 --prefix | grep -Ei "disrupt|underutilized|empty|terminat"
```

読むべきは `message` と `command` の 2 つです。実際の出力（長いので抜粋・整形）はこうなります。

```json
{
  "message": "disrupting node(s)",
  "controller": "disruption",
  "command": "Underutilized/5b4abfe3-...: replace: nodepools=[default]: [10.0.10.41] -> [1 replacement] (savings: $0.04)",
  "decision": "replace",
  "disrupted-nodes":   [{ "instance-type": "VM.Standard.E4.Flex.2o.16g.1_1b" }],
  "replacement-nodes": [{ "instance-types": "VM.Standard.E4.Flex.1o.8g.1_1b" }]
}
```

`Underutilized` → `replace` で、**2 OCPU / 16 GB から 1 OCPU / 8 GB に small 化**されたことが読み取れます。この後は次の順序で進みます。

| ログの `message` | 意味 |
| --- | --- |
| `created nodeclaim` | 先に**新しい（小さい）ノード**を作る |
| `tainted node` | 旧ノードに `karpenter.sh/disrupted:NoSchedule` を付けて退避開始 |
| `deleting oci instance for node claim` → `TerminateInstance success` | 旧インスタンスを終了 |
| `deleted node` | Node オブジェクトを削除 |

**新ノードが Ready になってから旧ノードに taint が付く**のがポイントです。インプレースのリサイズではないことが、ここで確認できます。

:::note info
インスタンスタイプ名の `2o.16g` / `1o.8g` は **KPO が `shapeConfigs` を名前に埋め込んでいる**ものです。`node.kubernetes.io/instance-type` を見るだけで、シェイプとサイズの両方が分かります。
:::

:::note info
**削除は 1 台ずつ進むことがあります。**
`disruption.budgets` を明示していないため、Karpenter のデフォルト（同時に 10%）が適用されます。台数が少ないと 1 台ずつ順番に削除されるので、同時に消えなくても正常です。
:::

:::note warn
入れ替えの最中に次の `ERROR` が出ることがありますが、**無害**です。ノードの入れ替えでクラスタ内部のキャッシュが一時的に追いつかないだけで、処理はそのまま継続します。

```
"level":"ERROR","message":"cluster is waiting on sync for extended duration","controller":"disruption"
```
:::

## 6-3. 0 まで減らして全部片付く様子を見る

```bash
kubectl scale deployment/inflate --replicas=0
```

しばらくすると、Karpenter が作ったノードは**すべて削除**され、最初の「土台」ノードだけが残ります。

```bash
kubectl get nodes -L karpenter.sh/nodepool
```

:::note info
**Cluster Autoscaler の `min-nodes` に相当する設定は Karpenter にありません。**
必要がなければ遠慮なく 0 まで落ちます。これが「必要な分だけ払う」の実体です。

なお、ノードには `csi-oci-node` / `kube-proxy` / `vcn-native-ip-cni` などの DaemonSet Pod が残り続けますが、**DaemonSet の Pod は「空」判定を妨げません**。「Pod が 4 つ乗っているのに消えるの？」となりやすいポイントです。
:::

## 6-4. 3 パターンのどれが見えるか

| パターン | ログ上の見え方 | 主に起きる操作 |
| --- | --- | --- |
| ① 空ノードの削除 | `Empty/...: delete:`（`pod-count: 0`） | `--replicas=0` |
| ② Pod を寄せて削除 | `Underutilized/...: delete:` | `--replicas=1` |
| ③ 小型化（置き換え） | `Underutilized/...: replace:` | `--replicas=1` |

本チュートリアルの `shapeConfigs` は **1 OCPU / 8 GB** と **2 OCPU / 16 GB** の 2 サイズを許可しているため、`--replicas=1` にすると **③ が起きやすい**設定になっています。筆者の環境では ③ → ① が連続して観測できました。

```
05:09:19  Underutilized/...: replace: [10.0.10.41] -> [1 replacement]   ← ③ 小型化
05:14:11  deleted node 10.0.10.41
05:14:35  Empty/...: delete: [10.0.10.86] (pod-count: 0)                ← ① 空ノード削除
```

③ で作られた小さいノード（`10.0.10.86`）が、その後 ① で消えています。退避された `inflate` Pod が既存ノードプール側の空きに載ったため、作ったばかりのノードが空になったからです。

:::note info
どのパターンが出るかは**既存ノードの空き・許可したシェイプのサイズ・Pod の requests** で決まるため、毎回同じ順番にはなりません。`command` の文字列（`Empty` / `Underutilized`、`delete` / `replace`）を読めば、そのときどれが起きたのか必ず判別できます。
:::

## 6-5. Consolidation は一度で終わらない

別の実行では、2 OCPU / 16 GB のノードが 1 OCPU / 8 GB に置き換わり、最終的にこうなりました。

```
$ kubectl get nodes -L karpenter.sh/nodepool
NAME          STATUS   ROLES    AGE    VERSION   NODEPOOL
10.0.10.170   Ready    node     23h    v1.36.4             ← 既存ノードプール
10.0.10.44    Ready    <none>   4m6s   v1.36.4   default   ← Karpenter（1 OCPU / 8 GB）
10.0.10.98    Ready    node     23h    v1.36.4             ← 既存ノードプール

$ kubectl get nodeclaims
NAME            TYPE                             CAPACITY    ZONE               NODE         READY   AGE
default-p96q6   VM.Standard.E4.Flex.1o.8g.1_1b   on-demand   UK-LONDON-1-AD-2   10.0.10.44   True    5m45s
```

このとき**複数のノードが順番に入れ替わりました**。Karpenter は「一度統合したら終わり」ではなく、**条件が変わるたびに繰り返し最適化を試みます**。`Unconsolidatable: Can't replace with a cheaper node` が出るまで、安くできる余地を探し続けるイメージです。

:::note info
裏を返すと、Pod の増減が激しいワークロードではノードの入れ替えが頻発します。本番では `disruption.budgets` で同時に中断できる台数を制限したり、`consolidateAfter` を長めにして様子見の時間を増やしたりして調整します。
:::

---

# 7. 後片付け

:::note alert
**課金が続かないよう、必ず実施してください。**
:::

## 7-1. デモ用アプリを削除

```bash
kubectl delete -f inflate.yaml
```

## 7-2. NodePool を削除（Karpenter 管理ノードを撤収）

NodePool を消すと、その NodePool が作ったノードもすべて片付きます。

:::note alert
**片付けは必ず `kubectl` から行ってください。**
Karpenter のノードは BYON で **OKE ノードプールには所属しない**ため、OCI コンソールでノードプールを操作しても消えません。また、コンソールからインスタンスを直接終了させるのも非推奨です（Karpenter の管理状態とズレます）。
:::

```bash
kubectl delete -f nodepool.yaml
```

:::note info
**このコマンドはすぐには返ってきません。** NodePool には finalizer（`karpenter.sh/termination`）が付いており、**配下の NodeClaim がすべて撤収されるまで削除が完了しません**。ノードの退去とインスタンス終了を待つため、数分かかります。
:::

撤収できたかを確認します。

```bash
kubectl get nodepool,nodeclaims
```

`No resources found` と表示されれば完了です。

```
No resources found
```

ノード側も確認します。

```bash
kubectl get nodes -L karpenter.sh/nodepool
```

`NODEPOOL` 列が空欄のノード（＝既存の OKE ノードプール）だけが残っていれば、Karpenter 管理ノードの撤収は完了です。

:::note warn
**`kubectl get nodeclaims -w` は使わないでください。**

`-w`（watch）は**監視対象がゼロ件だと何も表示せずに待機します**。初期リストも出ないため、「撤収完了で空になった」のか「コマンドが固まった」のか区別できません。終了したかどうかを見たいだけなら、上の `-w` なしのコマンドを数回実行するのが確実です。

経過を眺めたい場合は `watch` を使うと、ゼロ件でも表を描画してくれます。

```bash
watch -n 5 'kubectl get nodepool,nodeclaims 2>&1; echo; kubectl get nodes -L karpenter.sh/nodepool'
```
:::

削除が進んでいるか止まっているか迷ったときは、`deletionTimestamp` を見ます。

```bash
kubectl get nodepool default -o jsonpath='{"deletionTimestamp: "}{.metadata.deletionTimestamp}{"\nfinalizers:        "}{.metadata.finalizers}{"\n"}'
```

| 結果 | 意味 |
| --- | --- |
| `NotFound` エラー | **削除完了** |
| `deletionTimestamp` に日時が入っている | 削除処理中（NodeClaim の撤収待ち） |

## 7-3. OCINodeClass を削除

```bash
kubectl delete -f ocinodeclass.yaml
```

## 7-4. KPO 本体をアンインストール（任意）

```bash
helm uninstall karpenter -n karpenter
kubectl delete namespace karpenter
```

## 7-5. 最終確認

OCI コンソールの **Compute → インスタンス**一覧に、Karpenter が作ったインスタンスが残っていないことを目視確認しておくと安心です。

---

# 8. まとめ

このチュートリアルで確認できたことを整理します。

- **Pod を増やすだけでノードが自動追加**される。事前にシェイプや台数を固定する必要がない
- **Pod を減らすとノードが自動で削除・統合**される。`min-nodes` の概念がないので 0 まで落ちる
- 設定は **OCINodeClass（作り方）** と **NodePool（運用ルール）** の 2 つだけ。実行するのは karpenter コントローラー
- Cluster Autoscaler との本質的な差は「**より安いノードへの置き換えができるか**」と「**ノードグループを何種類も作らなくて済むか**」

導入時に気をつける点は 2 つに集約されます。

1. **CNI の確認**（`kubectl get ds -n kube-system`）— VCN-Native なら `ociVcnIpNative: true` ＋ `secondaryVnicConfigs` が必須
2. **`limits` の設定** — ノードが無制限に増えないための安全弁

### 選択の目安

| 状況 | おすすめ |
| --- | --- |
| 少数の標準化されたノード構成を安定運用したい | **Cluster Autoscaler** |
| ワークロードが多様で、インスタンス選択やコスト最適化を動的に行いたい | **Karpenter** |
| 固定的なシステム用ノードと、変動するアプリ用ノードを分けたい | **固定ノードプール ＋ Karpenter の併用** |

本記事の構成はまさに 3 番目です。KPO コントローラーを動かす既存ノードプール（固定）と、Karpenter が動的に作るノード（変動）を併用しています。実運用でも、この組み合わせが現実的な出発点になると思います。

## 参考リンク

### 登壇動画・スライド（Oracle Cloud Hangout Cafe）

本記事の内容は、Oracle Cloud Hangout Cafe での登壇「**OKE の進化 ～ Oracle Cloud Infrastructure Kubernetes Engine の現在地 ～**」で扱ったデモをもとにしています。

- [登壇動画（Karpenter パートは 51:00 から）](https://youtu.be/7GGvVSpc8uw?t=3060)
- [登壇スライド（Karpenter パートは 74 ページ目から）](https://speakerdeck.com/oracle4engineer/oke-no-shinka-oracle-cloud-infrastructure-kubernetes-engine-no-genzaichi?slide=74)

### Oracle 公式ドキュメント（日本語）

- [Karpenter Provider for OCI (KPO) の使用](https://docs.oracle.com/ja-jp/iaas/Content/ContEng/Tasks/conteng-kpo.htm)
- [OCINodeClass リファレンス](https://docs.oracle.com/ja-jp/iaas/Content/ContEng/Tasks/conteng-kpo.htm#conteng-kpo-ocinodeclass)
- [スケジューリング、ラベルおよびテイント](https://docs.oracle.com/ja-jp/iaas/Content/ContEng/Tasks/conteng-kpo.htm#conteng-kpo-scheduling)
- [KPO サポート リリースノート](https://docs.oracle.com/en-us/iaas/releasenotes/conteng/conteng-Karpenter-Support-Release-Note.htm)

### Karpenter 公式

- [Karpenter 公式サイト](https://karpenter.sh/)
- [Disruption（Consolidation / Drift / Expiration）](https://karpenter.sh/docs/concepts/disruption/)
- [NodePool の概念](https://karpenter.sh/docs/concepts/nodepools/)

### GitHub

- [oracle/karpenter-provider-oci](https://github.com/oracle/karpenter-provider-oci)
- [KPO のドキュメント一覧（docs/guide）](https://github.com/oracle/karpenter-provider-oci/tree/main/docs/guide)
  - `scheduling-labels.md` … `requirements` に使えるラベル一覧
  - `ocinodeclass.md` … OCINodeClass の全パラメータ
  - `advanced-use-cases.md` … Spot・キャパシティ予約・配置グループ
- [本記事のデモ資材（cyberblack28/karpenter-demo）](https://github.com/cyberblack28/karpenter-demo)
