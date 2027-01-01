# リリースと手動デプロイ

## 始める前に

変更を提案する場合は、[対象リポジトリでのテスト](index.ja.md)を済ませてください。プルリクエストに含める変更と、マージ後にCIが行う処理はリポジトリごとに異なります。通常のコントリビュートでは、本番環境へのアクセスや手動デプロイは不要です。

## 変更を配布する

- **Nexus、アップデーター** では配布する変更のPRに `npx changeset` で作ったファイルを含めます。`master` へのマージ後、バージョンを上げる「Version Packages」PRをマージすると、CIがGitHub Releaseを作成します。各利用者の環境への反映はアップデーターが担当します。
- **サービスのテンプレート** では `packages/workers/package.json` のバージョンを直接上げます。[配布手順](../service-developer/getting-started/index.ja.md#step5-manifest)に沿って、バージョン別のReleaseと追加時に参照するReleaseの両方を確認します。
- **インストーラー** は `hiyocord-updater` の `master` へのマージ時にデプロイされます。アップデーターローダーはアップデーターを更新します。ローダー自体は自動更新の対象外です。
- **共有ライブラリ** はChangesetsでバージョンを管理してGitHub Packagesに公開します。署名形式を変更する場合は、[Nexusとサービス間の互換性](../service-developer/nexus/authentication.ja.md)と配布物のスモークテストも確認してください。

## 手動デプロイ

通常の導入には[インストーラー](https://setup.hiyocord.org/)を使います。開発や検証のために自分でビルドしたコンポーネントをデプロイする場合は、各リポジトリの手順を参照してください。

作業前にCloudflareで対象アカウントとWorker名を照合します。テストには利用中のBotから独立した環境を使うと、設定の上書きを避けられます。

- [インストーラーを自分のCloudflareアカウントにデプロイする](https://github.com/hiyocord/hiyocord-updater/tree/master/packages/installer#公開する) — CloudflareでOAuthクライアントの作成とWorkerのデプロイができることを確認し、公開先URLに合わせてリダイレクト先を登録します。
- [既存のNexusにアップデーターとアップデーターローダーをデプロイする](https://github.com/hiyocord/hiyocord-updater/blob/master/docs/deploy.md) — Node.js 22.19以上、デプロイ済みのNexusのWorker名・URL・KVのID、対象のCloudflareアカウントIDを用意します。
