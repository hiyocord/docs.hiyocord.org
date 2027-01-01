# Hiyocord Nexus

[Nexus](https://github.com/hiyocord/hiyocord-nexus)はDiscordからの操作を受け取るWorkerと、サービスを管理するWeb画面を提供します。初回のデプロイには[インストーラー](https://setup.hiyocord.org/)を使います。以降の[自動更新](../../../operations/updates.ja.md)はアップデーターが担当します。

[全体構成図](../../../architecture/index.ja.md)では、コマンドの実行経路とデプロイの流れを確認できます。ここでは、[サービスの追加](../../../operations/index.ja.md#add)を実行した後にNexusとアップデーターが何をするかを説明します。マニフェストは、サービス名やコマンド、必要な権限をまとめたデータです。KVは設定や依頼を保存するCloudflareのストレージ、Service BindingはWorker同士を直接つなぐ仕組みです。

## サービスの登録と有効化 {: #manifest-approval-workflow }

1. 管理者が配布元と権限を確認してサービスを追加すると、Nexusが確認画面に表示したバージョンを含む依頼を共有KVに保存し、Service Bindingの `UPDATER.notify` で通知します。通知が届かなかった依頼は次の定期実行で処理されます。
2. アップデーターがWorkerと必要なリソースを作成し、相互認証用の鍵を設定して動作確認を行います。
3. アップデーターが配布物のマニフェストにWorker名（登録ID）、URL、公開鍵、サービスのバージョンを補い、KVに保存します。Nexusの `POST /api/manifests/:id/register` は指定されたIDとハッシュに対応するKVの内容だけを登録します。
4. サービスは追加時に有効になり、NexusがコマンドをDiscordに同期します。更新で権限が増える場合は[管理画面での同意](../../../operations/updates.ja.md#pending)を待ちます。

!!! note "以前の登録方法からの移行"
    未認証の `POST /api/manifests` と承認・却下APIは廃止されました。従来のCLIからの登録を[GitHub Releasesでの配布](../getting-started/index.ja.md#step5-manifest)に切り替えてください。既存の承認済みサービスと状態記録のないサービスは有効、旧承認待ち・却下済みのサービスは無効として扱われます。

管理画面では認証済みの `GET /api/manifests` と `GET /api/manifests/:id` で `enabled` を確認します。`PUT /api/manifests/:id/enabled` に `{"enabled": false}` を送ると、Discordコマンドが再同期され、転送とプロキシ利用が止まります。Worker自体や保存済みのデータは残ります。

## Interactionの転送

Discordの `POST /interactions` を検証した後、NexusはKVから該当するマニフェストを検索します。

| 操作 | 検索方法 |
| --- | --- |
| コマンド、オートコンプリート | ギルドIDとコマンド名を優先し、見つからなければグローバルの同名コマンドを検索 |
| ボタン、セレクトメニュー | `custom_id` を `message_component_ids` と照合 |
| モーダル送信 | `custom_id` を `modal_submit_ids` と照合 |

Nexusは有効なサービスの `/interactions` 宛てに[署名付きリクエスト](authentication.ja.md)を作成します。対応するService Bindingがあればそれを使い、なければ `base_url` 経由で送信します。

「This interaction is not registered」と表示されたら、配布したマニフェストにコマンド名やIDが含まれるか確認します。「This service is disabled」と表示されたら、管理画面でサービスの状態を確認します。

## Discord APIプロキシと権限 {: #discord-api-proxy }

サービスからDiscord REST APIを使う場合はNexusの `/proxy/discord/api/v10/*` に送信します。Nexusが署名、有効状態、許可されたパスとHTTPメソッドを確認し、Botトークンを使ってDiscordに転送します。

例えばメッセージ送信だけを許可する場合、`manifest.ts` の `service.permissions` に次の配列を設定します。

```json
[
  {
    "type": "DISCORD_API_SCOPE",
    "scopes": { "/channels/:channel_id/messages": ["POST"] }
  }
]
```

`DISCORD_BOT` はプロキシの全経路を許可します。必要な操作だけを `DISCORD_API_SCOPE` に列挙してください。Discordサーバー側でもBotに該当の権限が必要です。

### サービスからの呼び出し

アップデーターが設定した環境変数からクライアントを作ります。

```ts
import { type AlgorithmName, createDiscordApiProxy } from "@hiyocord/hiyocord-nexus-core";

const client = createDiscordApiProxy(
  `${env.NEXUS_URL}/proxy/discord/api/v10`,
  env.HIYOCORD_PRIVATE_KEY,
  env.HIYOCORD_KEY_ALGORITHM as AlgorithmName,
  { headers: { "X-Hiyocord-Manifest-Id": env.HIYOCORD_MANIFEST_ID } },
);
```
