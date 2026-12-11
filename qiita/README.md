# Qiita 記事

このディレクトリは、本リポジトリのデモシナリオを **Qiita 記事向けに再構成**したものです。

| ファイル | 内容 |
| --- | --- |
| [karpenter-oke-tutorial.md](karpenter-oke-tutorial.md) | OKE + KPO のチュートリアル記事（1 ファイル完結） |

## `docs/` との違い

| | `docs/` | `qiita/` |
| --- | --- | --- |
| 想定読者 | **発表者**（デモを実演する人） | **記事の読者**（自分で手を動かす人） |
| 文体 | 「〜を見せます」「見せ場のトーク」 | 「〜を実行します」「〜が表示されます」 |
| 構成 | 00〜06 に分割（画面を行き来する前提） | **1 ファイルで上から順に完結** |
| 実行結果 | 省略ぎみ | **実機の出力を掲載** |
| 図 | SVG 画像 | **Mermaid**（Qiita がネイティブ対応） |

内容を変更したときは、**両方を更新するか、どちらを正とするか決めて**運用してください。

## 投稿方法

本文は **Markdown 本体のみ**（front matter なし）です。Qiita の Web エディタにそのまま貼り付けてください。

タイトルとタグは Qiita の UI 側で設定します。

| 項目 | 設定値 |
| --- | --- |
| タイトル | 【チュートリアル】OKE + Karpenter Provider for OCI (KPO) でワーカーノードを自動増減させる |
| タグ | `OracleCloud` / `Kubernetes` / `OKE` / `OCI` / `Karpenter`（Qiita の上限は 5 個） |

> qiita-cli を使う場合は、`public/` に配置したうえで `title` / `tags` などの front matter を
> ファイル先頭に付け直してください。

## 記事中の図について

本文の図は **PNG 2 枚**と、**Mermaid／アスキーアート**の組み合わせです。

### 埋め込み済みの画像

| # | 掲載位置 | ファイル | 出自 |
| --- | --- | --- | --- |
| ① | 1-3「Consolidation とは」 | [images/consolidation-patterns.png](images/consolidation-patterns.png) | 発表スライド **5** からエクスポート |
| ② | 1-5「全体の構成」 | [images/demo-overview.png](images/demo-overview.png) | [docs/images/demo-overview.svg](../docs/images/demo-overview.svg) から変換 |

②は `docs/` 側の SVG が原本です。**SVG を修正したら PNG を再生成してください**
（`raw.githubusercontent.com` は SVG を `text/plain` で返すため、SVG のままでは Qiita で表示されません）。

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu `
  --user-data-dir="$env:TEMP\edge-svg2png" --hide-scrollbars --allow-file-access-from-files `
  --default-background-color=FFFFFFFF --force-device-scale-factor=2 --window-size=1280,720 `
  --virtual-time-budget=5000 --screenshot="qiita\images\demo-overview.png" `
  "file:///<リポジトリの絶対パス>/wrap.html"
```

`wrap.html` は SVG を `<img>` で 1280×720 に固定表示するだけの HTML です
（SVG ファイルを直接スクリーンショットすると失敗するため、ラッパーが必要）。
出力は **2560×1440 / RGB（白背景）** になります。

> `images/kpo-demo-overview.png`（スライド 6 由来）は②に差し替えたため、
> 現在は本文から参照されていません。スライド側で使う可能性があるため残してあります。

記事中では **`raw.githubusercontent.com` の URL で参照**しています。
PNG は正しい content-type で配信されるため、**この本文をそのまま Qiita に貼れば画像も表示されます**
（Qiita へのアップロード作業は不要）。

```
https://raw.githubusercontent.com/cyberblack28/karpenter-demo/main/qiita/images/<ファイル名>
```

### Qiita にアップロードし直したい場合

外部参照をやめて Qiita 側でホストしたい場合は、画像をエディタにドラッグ＆ドロップし、
生成された `![](https://qiita-image-store...)` で該当行を置き換えてください。
記事を長期公開する場合は、こちらの方がリンク切れのリスクがありません。

:::note warn
2 枚とも**背景が透過（RGBA）**です。Qiita のライトテーマでは問題ありませんが、
**ダークテーマでは濃い色の文字が読みにくくなる可能性**があります。
気になる場合は、PowerPoint から**白背景で再エクスポート**してください。
:::

### 補足：`docs/images/` の SVG について

`docs/images/` の SVG（`demo-overview.svg` / `consolidation-patterns.svg`）は
**スライド／GitHub 表示用**です。raw URL の SVG は `text/plain` で配信され画像として表示されないため、
Qiita 記事では使っていません。
