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

GitHub Actions は PR，main ブランチへの push，毎週の定期実行で `npm audit --package-lock-only` を実行します．Dockerfile 内でインストールする apt パッケージや NodeSource のセットアップスクリプトは Dependabot の更新対象には含まれません．
