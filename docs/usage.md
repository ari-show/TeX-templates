# 日常の使い方

[初期準備](setup.md)を完了してから，リポジトリのルートで以下を実行します．Compose は起動時に GHCR の最新イメージを取得します．

## PDF の生成

```bash
docker compose run --rm texlive latexmk thesis.tex
```

生成された `thesis.pdf` はリポジトリのルートに保存されます．コンテナ内で複数の操作を行う場合は，次のようにシェルを起動できます．

```bash
docker compose run --rm texlive bash
# 以下はコンテナ内で実行
latexmk thesis.tex
exit
```

VS Code Dev Containers を使う場合は，このフォルダを開き「Reopen in Container」を実行してください．開発コンテナ内では `thesis.tex` の保存時に LaTeX Workshop がビルドします．

## 参考文献

文献を `ref.bib` に追加します．

```bib
@article{example2023,
  author  = {John Doe and Jane Smith},
  title   = {An Example Article},
  journal = {Journal of Examples},
  year    = {2023},
}
```

本文中では BibTeX のキーを指定して `\cite{example2023}` のように引用します．

## textlint

初回はコンテナ内で依存パッケージをインストールし，その後 textlint を実行します．リポジトリは `/work` にマウントされるため，インストールした `node_modules` はローカルに保存されます．

```bash
docker compose run --rm texlive npm ci
docker compose run --rm texlive npm run lint
```

依存関係を更新した場合は `npm ci` を再実行してください．日本語の工学系論文向けルールを使用し，句読点を「，」「．」に統一します．
