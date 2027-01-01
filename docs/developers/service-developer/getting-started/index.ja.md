# サービスを作って配布する

このガイドでは、テンプレートの `/sample` を `/hello` に変更し、自分のNexusに追加します。配布済みのサービスを使う場合は[サービスの追加と設定](../../../operations/index.ja.md#add)を参照してください。

## 始める前に

| 作業 | 用意するもの |
| --- | --- |
| コードの編集とテスト | Git、Node.jsとnpm、GNU tar、テキストエディター。CIと同じNode.js 26を使うと環境の違いを減らせます |
| パッケージの取得 | GitHubアカウントと、[GitHub Packagesの読み取り権限](../packages/index.ja.md#npm-login) |
| サービスの公開 | 公開リポジトリを作成できるGitHubアカウント。GitHub Actionsでリリースの作成が許可されていること |
| Discordでの動作確認 | [セットアップ済みのNexus](../../../get-started/index.ja.md)と、Botを追加済みのテスト用サーバー |

ローカルテストまではNexusやBotのトークンを用意する必要はありません。ターミナルで次のコマンドを実行し、それぞれバージョンが表示されることを確認します。

```bash
git --version
node --version
npm --version
tar --version
```

配布スクリプトはGNU tarのオプションを使います。`tar --version` に `bsdtar` と表示される場合は、GNU tarを `tar` コマンドで実行できる環境を使ってください。

## 1. 公開リポジトリを作る

[hiyocord-service-workers](https://github.com/hiyocord/hiyocord-service-workers)の **Use this template** から公開リポジトリを作ります。以下のコマンドでは `OWNER` と `REPO` を自分の所有者名とリポジトリ名に置き換えます。既定ブランチはテンプレートのCIが監視する `master` に合わせます。別の名前を使う場合は `.github/workflows/ci.yaml` のpush対象も変更してください。

[GitHub Packagesにログイン](../packages/index.ja.md#npm-login)した後、作成したリポジトリを手元にコピーします。

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
npm install
```

以降のコマンドは `hiyocord-service.json` があるフォルダーで実行します。インストール時に401や403が出たら、[認証とアクセス権](../packages/index.ja.md#npm-login)を確認してください。

## 2. 配布用のIDを決める

ルートの `hiyocord-service.json` を編集します。`id` はWorker名とバージョン別のタグに、`channel` はNexusが追加時に参照するReleaseに使われます。**公開後は両方とも変更しないでください。**

```json
{
  "schema_version": 1,
  "id": "hello",
  "channel": "hello-stable"
}
```

IDは1〜30文字で、小文字の英数字とハイフンが使えます。先頭と末尾は英数字にします。チャンネル名には英数字、アンダースコア、ピリオド、`@`、ハイフンが使えます。

## 3. コマンドを書く

`packages/workers/src/sample.ts` を次の内容に置き換えます。ファイル名を維持すると、既存の `register.ts` の登録をそのまま使えます。

```ts
import { type ApplicationCommandHandler, createBuilder } from "@hiyocord/discord-interaction-client";
import { MessageFlags } from "discord-api-types/v10";

export default {
  name: "hello",
  description: "挨拶します",
  guildIds: [],
  handle: async c => createBuilder(c)
    .reply()
    .content("こんにちは！")
    .flags(MessageFlags.Ephemeral)
    .build()
} satisfies ApplicationCommandHandler;
```

`packages/workers/src/manifest.ts` の `service.name` と `service.description` も変更します。この例はリクエストに応答するだけなので `permissions: []` のままで動きます。

## 4. 配布するファイルをテストする

変更を保存し、リポジトリのルートで実行します。3つの処理は順に実行され、途中で失敗すると後続の処理は実行されません。

```bash
npm run build && npm run pack && npm run smoke
```

`pack` は `release/release.json` と `release/bundle.tar.gz` を生成します。`smoke` はその成果物を起動して、`/health` と必須引数のないコマンドへの応答を確認します。自動生成する設定値があれば `Setup` も呼び出します。

失敗した場合は、最初にエラーが出たコマンドを単独で実行します。

| コマンド | 確認する場所 |
| --- | --- |
| `npm run build` | ファイル名を変更した場合は `register.ts` のimport先も変更したか |
| `npm run pack` | GNU tarを使っているか、`wrangler.jsonc` に個人のKV IDや未対応の設定を含めていないか |
| `npm run smoke` | `/health` がバージョンIDを返すか、必須引数のないコマンドで応答が返るか |

コードを直したら、古い配布ファイルをテストしないようにビルドからやり直します。

## 5. GitHub Releasesで公開する {: #step5-manifest }

1. `packages/workers/package.json` の `version` を未公開の安定版（例 `0.3.0`）に上げ、変更を既定ブランチにマージします。
2. Actionsの成功後に、`hello@0.3.0` に両ファイルがあり、`hello-stable` の `release.json` が同じバージョンを指すことを確認します。既に公開済みのバージョンではCIは配布をスキップします。
3. [Nexusでサービスを追加](../../../operations/index.ja.md#add)し、作成したリポジトリのURLを指定します。Discordで `/hello` を実行して、自分だけに「こんにちは！」と表示されれば完了です。

リリースが見つからないときは、GitHubの **Actions** で対象のコミットを開き、`build` と `release` の結果を確認してください。プルリクエストの段階ではビルドとテストだけが実行されます。

次に、[入力欄やストレージを追加する方法](../service-workers/index.ja.md)と[Discord APIの権限設定](../nexus/index.ja.md#discord-api-proxy)を確認してください。
