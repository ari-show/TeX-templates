# TeX Templates

東京都市大学の卒業論文向け LaTeX テンプレートです．upLaTeX，BibTeX，VS Code Dev Containers，textlint を使える構成にしています．

## ディレクトリ構成

```
.
├── Dockerfile
├── compose.yaml
├── docs/ : 初期準備と日常の使い方
├── contents/
│   ├── 01_introduction.tex : 序論
│   ├── 02_preparation.tex : 準備
│   ├── 03_default_method.tex : 関連研究
│   ├── 04_propose_method.tex : 提案手法
│   ├── 05_experiment.tex : 実験
│   ├── 06_consideration.tex : 考察
│   ├── 07_conclusion.tex : 結論
│   ├── 08_acknowledgements.tex : 謝辞
│   ├── appendix.tex : 付録
│   └── cover.tex : 表紙
├── images/ : 図を配置する
├── src/ : ソースコードを配置する
├── latexmkrc : LaTeX 環境やコンパイルなどの設定ファイル
├── proceedings.bib : 学会名などの BibTeX マクロ
├── ref.bib : 参考文献を記述する
└── thesis.tex : メインファイル
```

## ドキュメント

- [初期準備](docs/setup.md)：必要なツールの導入，GHCR の認証，イメージの取得
- [日常の使い方](docs/usage.md)：論文の編集，PDF 生成，参考文献，textlint

## 環境について

- Ubuntu 26.04
- TeX Live
- upLaTeX
- latexmk
- textlint

## 依存関係の更新とセキュリティ

Dependabot は npm パッケージ，GitHub Actions，Docker ベースイメージの更新を毎週確認し，更新用 PR を作成します．脆弱性のある依存関係は Dependabot alerts で検知し，修正可能な場合はセキュリティ更新 PR を作成します．

GitHub Actions は PR，main ブランチへの push，毎週の定期実行で `npm audit --package-lock-only` と CodeQL による Python・GitHub Actions の解析を実行します．CodeQL の結果は GitHub の Security タブで確認できます．Dockerfile 内でインストールする apt パッケージや NodeSource のセットアップスクリプトは Dependabot の更新対象には含まれません．

## 参考文献

文献は [ref.bib](./ref.bib) に記述します．

```bib
@article{example2023,
  author    = {John Doe and Jane Smith},
  title     = {An Example Article},
  journal   = {Journal of Examples},
  year      = {2023},
  volume    = {42},
  number    = {1},
  pages     = {1--10},
  month     = jan,
  note      = {An optional note},
  doi       = {10.1234/example.2023.42.1},
}
```

本文中では BibTeX のキーを指定して引用します．

```tex
\cite{example2023}
```

## textlint

```bash
npx textlint "contents/**/*.tex" thesis.tex
```

日本語の工学系論文向けルールプリセットを使用し，句読点を「，」「．」に統一する設定にしています．
