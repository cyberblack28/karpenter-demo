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

### Qiita の Web エディタに貼る場合

`---` で囲まれた**先頭の front matter を削除**し、本文のみを貼り付けます。
タイトルとタグは Qiita の UI 側で設定してください。

- タイトル：front matter の `title` の値
- タグ：`OracleCloud` / `Kubernetes` / `OKE` / `OCI` / `Karpenter`（Qiita の上限は 5 個）

### qiita-cli を使う場合

front matter 込みでそのまま使えます。`public/` 配下に配置します。

```bash
npx qiita init
```

```bash
cp qiita/karpenter-oke-tutorial.md public/
```

```bash
npx qiita preview
```

```bash
npx qiita publish karpenter-oke-tutorial
```

> 初回公開時は `id` が `null` のままで構いません。公開後に qiita-cli が記事 ID を書き戻します。

## 記事中の図について

本文の図は原則 **Mermaid** と**アスキーアート**で表現しており、そのままでも成立します。

ただし 2 箇所だけ、**発表スライド（`karpenter.pptx`）の図を貼る前提のプレースホルダー**を
HTML コメントとして埋め込んでいます。投稿前に対応してください。

### 画像の挿入チェックリスト

| # | 挿入位置 | 元ネタ | 目印 |
| --- | --- | --- | --- |
| ① | 1-3「Consolidation とは」の 3 パターン冒頭 | スライド **5**（Consolidation における 3 つのパターン） | `<!-- ▼画像①` |
| ② | 1-5「全体の構成」 | スライド **6**（KPO デモ概要） | `<!-- ▼画像②` |

該当箇所は以下で探せます。

```bash
grep -n '▼画像' karpenter-oke-tutorial.md
```

### 手順

1. PowerPoint で対象スライドを開き、**右クリック →「図として保存」**（またはファイル → エクスポート → PNG）
2. Qiita のエディタに **ドラッグ＆ドロップ**してアップロード
3. 生成された `![](https://qiita-image-store...)` を、該当の HTML コメント行と置き換える

:::note
HTML コメントのままでも**表示上は何も出ない**ので、貼り忘れても記事が崩れることはありません。
:::

### 補足：リポジトリ内の SVG について

`docs/images/` の SVG（`demo-overview.svg` / `consolidation-patterns.svg`）は
**スライド／GitHub 表示用**です。Qiita に貼る場合は PNG 化が必要（Qiita は SVG 表示に制約あり）なため、
本記事では上記のとおり PowerPoint からの画像を使う方針にしています。
