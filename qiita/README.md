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

本文の図は **Mermaid** と**アスキーアート**で表現しており、画像アップロードは不要です。

`docs/images/` にある SVG（`demo-overview.svg` / `consolidation-patterns.svg`）を記事に使いたい場合は、
**PNG に変換して Qiita にアップロード**してください（Qiita は SVG の表示に制約があります）。
スライド用途にはそのまま SVG が使えます。
