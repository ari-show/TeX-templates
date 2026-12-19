# 初期準備

## 必要なもの

- Git
- Docker Engine と Docker Compose（Docker Desktop でも利用できます）
- VS Code と Dev Containers 拡張機能（VS Code で開発コンテナを使う場合）

Docker を起動し，リポジトリを取得して移動します．

```bash
git clone https://github.com/tcu-mikawalab/TeX-templates.git
cd TeX-templates
docker compose version
```

## GHCR の認証とイメージの取得

このテンプレートは GitHub Actions が GitHub Container Registry（GHCR）に公開する `ghcr.io/ari-show/tex-templates:latest` を使用します．ワークフローはリポジトリの所有者の名前空間（`ghcr.io/<owner>/tex-templates`）に公開するため，フォークした場合は環境変数 `TEX_IMAGE` で使用するイメージを指定できます（例：`TEX_IMAGE=ghcr.io/<owner>/tex-templates:latest docker compose pull texlive`）．イメージが公開されている場合，取得に認証は不要です．非公開の場合は，パッケージの読み取り権限を持つ GitHub アカウントで認証します．

1. パッケージの管理者に，自分のアカウントへの読み取り権限を確認します．
2. GitHub の設定で `read:packages` 権限を持つ personal access token（classic）を作成します．組織で SSO が必要な場合はトークンを組織に対して承認します．
3. 以下を実行し，パスワードを求められたらトークンを入力します．`GITHUB_USER` は自分の GitHub ユーザー名に置き換えてください．

```bash
docker login ghcr.io --username GITHUB_USER
```

認証後，または公開イメージの場合はそのまま，イメージを取得します．

```bash
docker compose pull texlive
```

取得できない場合は，イメージが GitHub Actions で公開済みであること，パッケージの公開設定とアカウントの権限を確認してください．管理者はパッケージの設定で公開範囲とアクセス権を確認できます．GitHub Actions からの公開にはワークフローの `GITHUB_TOKEN` を使用するため，ローカルのトークンを登録する必要はありません．

詳しくは [GitHub Container Registry の認証](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#authenticating-to-the-container-registry)と[パッケージのアクセス設定](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)を参照してください．

## 論文の初期設定

1. `thesis.tex` のタイトル，氏名，学籍番号，提出日を変更します．
2. `contents/cover.tex` の表紙情報を変更します．
3. 本文は `contents/`，図は `images/`，参考文献は `ref.bib` に追加します．

以降の操作は[日常の使い方](usage.md)を参照してください．
