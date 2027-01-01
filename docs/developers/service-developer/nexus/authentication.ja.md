# リクエストの認証

DiscordからNexusに届く操作と、Nexusとサービスの間の通信では、検証に使う公開鍵が異なります。

| 通信 | 検証側が使う鍵 |
| --- | --- |
| Discord → Nexus | Developer PortalのPublic Key（`DISCORD_PUBLIC_KEY`） |
| Nexus → サービス | アップデーターがサービスに設定した `NEXUS_PUBLIC_KEY` |
| サービス → NexusのDiscord APIプロキシ | `X-Hiyocord-Manifest-Id` で特定したマニフェストの公開鍵 |

## 始める前に

[テンプレート](../getting-started/index.ja.md)の `packages/workers/src/index.ts` には、すでに署名検証が組み込まれています。既存のサービスを移行する場合は、サービスとテストで使用中のnexus-coreのバージョンを確認してください。Nexusから追加したサービスではアップデーターが鍵を設定するため、自分で秘密鍵をリポジトリに保存する必要はありません。

## サービスでNexusの署名を検証する

テンプレートではHonoのハンドラーより先にミドルウェアを登録します。`/health` はアップデーターから署名なしで確認できるようにします。

```ts
import { nexusVerifyMiddleware } from "@hiyocord/hiyocord-nexus-core";

app.use("/interactions", nexusVerifyMiddleware);
app.post("/interactions", c => handler.fetch(c.req.raw, c.env, c.executionCtx));
```

逆方向は[Discord APIプロキシのクライアント](index.ja.md#discord-api-proxy)を使うと、サービスの秘密鍵で署名できます。

## nexus-core 0.9.0への移行

以前のバージョンとは署名対象が異なります。サービス本体と配布・テスト用スクリプトの両方で、Nexusと互換性のある `@hiyocord/hiyocord-nexus-core` を使ってください。直接呼び出す場合は第3引数に実際の送信先を渡します。`Request` も渡せます。

```ts
const target = { method, url };
const signedHeaders = await signRequest(algorithm, privateKey, target, headers, body);
const valid = await verifyRequest(algorithm, publicKey, target, signedHeaders, body);
```

[署名処理](https://github.com/hiyocord/hiyocord-nexus/blob/master/packages/hiyocord-nexus-core/src/authentication/public-key-sign.ts)は、次の行をLFで連結し、空行の後に元の本文のバイト列を付けます。ヘッダー名は小文字で固定し、欠けている値は空文字列にします。

```text
<METHOD> <host><pathname><search>
x-hiyocord-algorithm:<アルゴリズム>
x-hiyocord-manifest-id:<サービスの登録ID>
x-hiyocord-timestamp:<Unix時刻（ミリ秒）>
x-signature-ed25519:<Discordの署名>
x-signature-timestamp:<Discordのタイムスタンプ>
```

HTTPメソッドは大文字にします。URLにはホスト、パス、クエリを含め、スキームは含めません。結果は `X-Hiyocord-Signature` に入ります。配布ファイルのSHA-256は破損の検出に使うもので、ここで説明した署名はリクエストごとに生成します。

## 署名の検証に失敗したら

- 送受信側で時刻が60秒を超えてずれていないか確認します。
- 署名後のURLの書き換え、クエリの並べ替え、JSONの再シリアライズがないか確認します。
- プロキシへの送信では、署名前に登録IDを設定します。配布用の短いIDと、デプロイ時に決まる `HIYOCORD_MANIFEST_ID` は異なります。
- 開発環境で鍵を差し替えた場合は、送信側の秘密鍵と検証側の公開鍵が同じ鍵ペアに由来するか確認します。秘密鍵やトークンをログに出力しないでください。
