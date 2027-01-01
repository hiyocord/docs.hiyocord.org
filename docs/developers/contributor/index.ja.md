# Hiyocord本体の開発に参加する

変更したい機能に応じてリポジトリを選びます。独自のBot機能を配布する場合は[サービスの作成](../service-developer/getting-started/index.ja.md)を参照してください。

どのリポジトリを変更するか迷ったら、[コンポーネントごとの役割](../../architecture/index.ja.md#code)を確認してください。

## 始める前に

[ドキュメントだけを編集する場合](#docs)は、Node.jsやCloudflareのセットアップを省略できます。コードを変更する場合はGit、Node.js、npmを用意し、変更するリポジトリのREADMEとCI設定で対応バージョンを確認します。

GitHubでプルリクエストを作るにはアカウントが必要です。対象リポジトリに書き込み権限がなければ、先にフォークし、自分のフォークをクローンしてください。

## リポジトリと動作確認

| リポジトリ | 担当する機能 | ルートで実行する確認コマンド |
| --- | --- | --- |
| [hiyocord-nexus](https://github.com/hiyocord/hiyocord-nexus) | Interaction転送、管理画面、Discord APIプロキシ、型定義、署名ライブラリ | `npm run build && npm test` |
| [hiyocord-updater](https://github.com/hiyocord/hiyocord-updater) | インストーラー、アップデーター、アップデーターローダーと共通処理 | `npm run check && npm test` |
| [hiyocord-service-workers](https://github.com/hiyocord/hiyocord-service-workers) | サービスのテンプレートと配布用スクリプト | `npm run build && npm run pack && npm run smoke` |
| [hiyocord-packages](https://github.com/hiyocord/hiyocord-packages) | Discord、GitHubのAPIクライアント、Interaction処理、共通設定 | `npm run build`、`npm run lint`、`npm run eslint:check` |

各リポジトリをクローンして依存パッケージをインストールします。GitHub Packagesを使う場合は[認証手順](../service-developer/packages/index.ja.md#npm-login)を参照してください。アップデーターの開発にはNode.js 22.19以上と `npm ci` を使います。アップデーターのテストではCloudflare APIとGitHub Releasesをモックに置き換えます。

## プルリクエストを作成する

1. 変更するリポジトリで作業ブランチを作り、変更に対応するテストを追加または更新します。
2. 上の表の確認コマンドを実行します。利用者に配布する変更は、[リリース手順](release.ja.md)でChangesetが必要か確認します。
3. プルリクエストに変更の目的と確認方法を記載します。設定や権限が増える場合は、既存の利用者に必要な操作も説明してください。

## ドキュメントを改善する {: #docs }

各ページの編集ボタンから、[ドキュメントのリポジトリ](https://github.com/hiyocord/docs.hiyocord.org)にあるMarkdownファイルを開けます。日本語を原文として、同じフォルダーに `.ja.md` と `.en.md` を置きます。

- 新しいページは `mkdocs.yml` の `nav` に `guide/index.md` のように言語を省いたパスで1回登録し、`nav_translations` に英語のメニュー名を追加します。
- 本文のリンクは同じ言語のファイルに向け、見出しに指定したIDは日英でそろえます。図やサンプルの説明も翻訳してください。
- PRの「Check translations」は片方のファイルがないと失敗します。日本語だけを変更した場合は英訳の見直しを促す警告を表示します。翻訳は自動生成されません。

ローカルで確認する場合はGitとPythonを用意します。CIではPython 3.14を使用しています。以下はmacOSとLinuxの例です。すでにクローンした場合はそのフォルダーで仮想環境の作成から始めてください。

```bash
git clone https://github.com/hiyocord/docs.hiyocord.org.git
cd docs.hiyocord.org
python3 -m venv .venv
source .venv/bin/activate
```

WindowsのPowerShellでは、最後の2行を `py -m venv .venv` と `.\.venv\Scripts\Activate.ps1` に置き換えます。仮想環境を有効にしたら、依存パッケージをインストールして確認します。

```bash
python -m pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```

ターミナルに表示されたURL（通常は `http://127.0.0.1:8000/`）をブラウザで開き、日本語と英語の表示、リンク先、言語の切り替えを確認します。終了するときはターミナルで **Ctrl+C** を押します。ビルドが警告で止まった場合は、表示されたファイル名とリンク先、`nav` のパスを確認してください。

## 関連資料

- [Nexusの仕組み](../service-developer/nexus/index.ja.md)
- [アップデーターの開発手順](https://github.com/hiyocord/hiyocord-updater/blob/master/CONTRIBUTING.md)
- [更新時の排他制御、共有KV、ロールバック](https://github.com/hiyocord/hiyocord-updater/blob/master/docs/design.md)
