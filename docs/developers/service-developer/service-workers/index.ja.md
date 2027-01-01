# Service Workersの実装と配布

[テンプレート](https://github.com/hiyocord/hiyocord-service-workers)では、実行時の処理と配布用の情報を同じレジストリから作ります。初めて作る場合は[コマンドの作成と公開](../getting-started/index.ja.md)から始めてください。

## 始める前に

[テンプレートを使った開発環境](../getting-started/index.ja.md)で、変更前に `npm run build && npm run pack && npm run smoke` が成功することを確認します。以降のファイルパスはリポジトリのルートからの相対パスです。コマンドだけを作る場合は、入力欄やストレージの設定は不要です。

## コマンドとボタンを登録する

`packages/workers/src/register.ts` でハンドラーを登録します。例えば、コマンドとボタンを組み合わせる場合は、それぞれのハンドラーを次のように登録します。

```ts
import { SimpleInteractionHandlerRegistry, SimpleInteractionHandlerResolver } from "@hiyocord/discord-interaction-client";
import { InteractionType } from "discord-api-types/v10";
import confirmButton from "./confirm-button";
import confirmCommand from "./confirm-command";

export const registry = new SimpleInteractionHandlerRegistry();
registry.register(InteractionType.ApplicationCommand, confirmCommand);
registry.register(InteractionType.MessageComponent, confirmButton);
export const resolver = new SimpleInteractionHandlerResolver(registry);
```

コマンドの `guildIds` が空または未指定ならグローバルコマンドになります。特定のサーバーに限定する場合はIDを配列で指定します。コマンドのオプション、選択肢、サブコマンドも配布用マニフェストに含まれます。

ボタンやセレクトメニューは、Discordに送る `custom_id`、ハンドラーの `customId`、`src/manifest.ts` の `service.messageComponentIds` を一致させます。上の例では `messageComponentIds: [confirmButton.customId]` と指定します。モーダルは `InteractionType.ModalSubmit` と `modalSubmitIds` の組み合わせです。

実装例は[ハンドラーとレスポンスビルダー](../packages/discord-interaction-client.ja.md)を参照してください。

## 入力欄を定義する

`packages/workers/package.json` の `inputs` で、サービスごとに異なる値の取得方法を指定します。

```json
{
  "inputs": [
    { "name": "API_KEY", "label": "APIキー", "help": "連携先の管理画面で発行します", "secret": true },
    { "name": "REGION", "label": "リージョン", "required": false },
    { "name": "JWT_KEY", "setup": true }
  ]
}
```

- 通常の入力は既定で必須です。必須項目を追加すると、既存の利用者が入力するまで更新が止まります。省略できる項目には `required: false` を指定します。
- `setup: true` の値はサービスが生成します。管理者にも変更を許可する場合だけ `editable: true` を加えます。通常入力で `editable: false` にすると設定手段がなく、デプロイできません。
- 値はWorkerの環境変数として読みます。`HIYOCORD_` で始まる名前、`NEXUS_URL`、`NEXUS_PUBLIC_KEY` はアップデーター用に予約されています。

設定だけを変更した場合も、アップデーターは現在のコードと新しい値の組み合わせをテストします。動作確認に失敗すれば前の設定に戻ります。

## 動作確認とSetup

`healthPath` に指定した公開エンドポイント（既定のテンプレートは `/health`）は、準備ができたらHTTP 200と `{"version_id":"…"}` を返します。IDには `env.CF_VERSION_METADATA.id` を使います。

自動生成する値が足りなければHTTP 503と `{"version_id":"…","missing":["JWT_KEY"]}` を返します。任意入力の未設定は `missing` に含めません。

`packages/workers/src/index.ts` から次のように名前付きエントリーポイントを公開します。ここでの `Env` はサービスの環境変数の型、`createValues` はサービス側で実装する生成処理です。

```ts
import { WorkerEntrypoint } from "cloudflare:workers";

export class Setup extends WorkerEntrypoint<Env> {
  override async fetch(request: Request) {
    const { names } = await request.json<{ names: string[] }>();
    const values = await createValues(names, this.env);
    return Response.json({ version_id: this.env.CF_VERSION_METADATA.id, values });
  }
}
```

アップデーターは公開URLを持たない一時WorkerからService Bindingで `Setup` を呼び、受け取った値をSecretに保存して再確認します。要求された名前だけに空でない値を返してください。再試行しても外部に重複登録が起きないように実装し、公開レスポンスやエラーには秘密の値を含めないでください。

## ストレージと定期実行

テンプレートでKVを使う場合、`packages/workers/wrangler.jsonc` に次の項目を加えます。IDは指定せず、デプロイ先でアップデーターが作成します。

```json
{ "kv_namespaces": [{ "binding": "DATA" }] }
```

[アップデーターが扱えるリソース](https://github.com/hiyocord/hiyocord-updater/blob/master/docs/design.md#使えるリソース)にはD1、Queue、R2、Workflow、Durable Object、定期実行もあります。テンプレートの `scripts/release/pack.mjs` はKVとバージョン情報だけを出力するため、他のリソースには配布処理の対応も必要です。

- D1を使う場合、`migrations/<binding名>/*.sql` はファイル名順に適用されます。公開済みのSQLは変更せず、以前のバージョンでも動く変更を新しいファイルに追加してください。コードを戻してもSQLは戻りません。
- R2は利用者側で事前に有効化が必要です。Durable Objectはサービスの初回追加時にのみ作成できます。
- Queueの受信は `worker.queue_consumers`、Workerの定期実行は `worker.crons`、Workflowのスケジュールは各bindingの `schedules` に指定します。

### ハンドラーからKVを使う

例えば、サーバーごとに案内文を返すコマンドは、次のように第2引数の `env` からKVを読み取れます。テスト時などにデータがなくても応答できるようにします。

```ts
import { type ApplicationCommandHandler, createBuilder } from "@hiyocord/discord-interaction-client";

export default {
  name: "guide",
  description: "このサーバーの案内を表示します",
  guildIds: [],
  handle: async (c, { env }) => {
    const { DATA } = env as { DATA: KVNamespace };
    const guide = c.guild_id ? await DATA.get(`guide:${c.guild_id}`) : null;
    return createBuilder(c).reply().content(guide || "案内は未設定です。").build();
  }
} satisfies ApplicationCommandHandler;
```

この例ではWorkersの型定義の `KVNamespace` を使います。

## 公開後の更新

アップデーターは `<id>@<version>` の安定版を比較し、現在より新しいバージョンを取得します。`release.json` に記録されたSHA-256で `bundle.tar.gz` の破損を確認します。圧縮後20MB、展開後50MBが上限です。

権限と入力を確認した後、アップデーターは新しいバージョンへのトラフィックを0%にしてデプロイします。新しいバージョンを指定して動作を確認し、応答したバージョンIDが一致してから100%に切り替えます。不具合を修正するときは、新しいバージョンを公開してください。
