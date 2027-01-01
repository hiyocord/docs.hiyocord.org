# Hiyocordの全体構成

Discordから見ると、Hiyocordは1つのBotです。Cloudflareでは、**Botの窓口を担当するNexus** と **機能を担当するサービス** が別々のWorkerとして動きます。Workerは、リクエストを受け取ってコードを実行するCloudflareの仕組みです。

この構成をマイクロサービスアーキテクチャと呼びます。例えば、同じBotに天気予報と投票のサービスを追加した場合、天気予報のコードだけを更新できます。投票のコードを再デプロイしたり、Discordに別のBotを追加したりする必要はありません。

## コマンドが届いてから応答するまで {: #runtime }

<figure class="hiyo-map" role="img" aria-label="DiscordからNexusに届いたコマンドは、天気予報か投票のどちらか一方に転送され、応答はNexus経由でDiscordに戻ります。">
  <div class="hiyo-node"><strong>Discord</strong>1つのBot</div>
  <div class="hiyo-edge">↓ コマンド　 ↑ 応答</div>
  <div class="hiyo-account">
    <div class="hiyo-label">自分のCloudflareアカウント</div>
    <div class="hiyo-node hiyo-main"><strong>Nexus</strong>署名を検証し、転送先を選ぶ</div>
    <div class="hiyo-pair">
      <div><div class="hiyo-edge">↓ /weather　↑</div><div class="hiyo-node"><strong>天気予報サービス</strong>予報を取得する</div></div>
      <div><div class="hiyo-edge">↓ /poll　↑</div><div class="hiyo-node"><strong>投票サービス</strong>投票を作成する</div></div>
    </div>
  </div>
</figure>

図の2つのサービスは説明用の例です。`/weather` を実行すると、次の順序で処理が進みます。

1. **Discord** がNexusの `/interactions` にコマンドを送ります。ボタンやモーダルの操作も同じ入口に届きます。
2. **Nexus** がDiscordの署名を検証します。登録情報（マニフェスト）から `/weather` を担当するサービスを探し、有効になっていることを確認します。
3. **Nexus** がリクエストに署名し、天気予報サービスに転送します。管理画面から追加したサービスには、Worker同士を直接接続するService Bindingを使います。接続が未設定の場合は登録済みのURLに送ります。
4. **天気予報サービス** がNexusの署名を検証し、天気情報を取得して応答を組み立てます。Nexusが応答をDiscordに返します。

投票サービスはこの処理に参加しません。天気情報の取得に失敗しても、投票サービスは独立して処理できます。一方、Nexusが停止すると、どちらのサービスにもDiscordの操作が届きません。

### サービスがDiscord APIを呼び出す場合

上の例で、後から別のチャンネルにも予報を投稿するには、Discord APIへの追加のリクエストが必要です。サービスは署名付きでNexusの[Discord APIプロキシ](../developers/service-developer/nexus/index.ja.md#discord-api-proxy)を呼びます。Nexusはサービスの有効状態と許可された操作を確認し、Botトークンを使ってDiscordに送信します。

BotトークンはNexusが保持します。各サービスには署名用の鍵があり、サービスごとに要求できる操作を制限できます。Discordサーバー側でもBotに必要な権限を付与してください。

## 誰が何をデプロイするのか {: #deployment }

初回は[インストーラー](https://setup.hiyocord.org/)を開きます。セットアップが終わったら、サービスの追加や設定には自分のNexusの管理画面を使います。

<figure class="hiyo-map" role="img" aria-label="インストーラーが初期環境を作成します。利用者のアカウント内ではローダーがアップデーターを更新し、アップデーターがGitHub ReleasesからNexusと各サービスを取得してデプロイします。">
  <div class="hiyo-node"><strong>インストーラー</strong>setup.hiyocord.org</div>
  <div class="hiyo-edge">↓ 初期環境を作成・復旧</div>
  <div class="hiyo-account">
    <div class="hiyo-label">自分のCloudflareアカウント</div>
    <div class="hiyo-node"><strong>アップデーターローダー</strong></div>
    <div class="hiyo-edge">↓ アップデーターを更新</div>
    <div class="hiyo-node hiyo-main"><strong>アップデーター</strong>GitHub Releasesから配布物を取得</div>
    <div class="hiyo-pair">
      <div><div class="hiyo-edge">↓ 初回・更新</div><div class="hiyo-node"><strong>Nexus</strong></div></div>
      <div><div class="hiyo-edge">↓ 追加・更新</div><div class="hiyo-node"><strong>各サービス</strong></div></div>
    </div>
  </div>
</figure>

### 初回セットアップ

インストーラーはCloudflareへのログイン後、Nexus用のWorkerと共有ストレージ、アップデーター、アップデーターローダーを作成します。続いてアップデーターがNexus本体をデプロイします。各サービスは、管理画面から追加した時点で作成されます。

インストーラーは処理後にログイン時の権限を失効させます。Nexusはコマンドを受け取るたびにインストーラーやGitHub Releasesに問い合わせる必要はありません。

### サービスの追加

1. **Nexus** が指定されたGitHubリポジトリからサービスの説明、バージョン、要求する権限、入力項目を取得して表示します。
2. 管理者が「追加する」を選ぶと、Nexusが確認画面のバージョンを含む依頼を共有ストレージに保存し、アップデーターに通知します。
3. **アップデーター** が指定のバージョンを取得し、専用のWorker、必要なストレージ、認証用の鍵を用意します。動作確認が成功したら、コマンドと権限を含むマニフェストをNexusに登録し、Worker同士を接続します。
4. **Nexus** がDiscordにコマンドを同期します。これで、新しいコマンドが[実行時の経路](#runtime)で処理されます。

### 自動更新と復旧

**アップデーター** は1日1回、新しい安定版を確認します。Nexusやサービスを更新するときは、新しいバージョンの動作を確認してからリクエストの転送先を切り替えます。権限の追加や必須入力がある場合は、[管理画面で対応](../operations/updates.ja.md#pending)するまで現在のバージョンを使い続けます。

**アップデーターローダー** はアップデーター専用の更新役です。アップデーターに不具合があっても、別のWorkerから修正版を適用できます。ローダー自身は自動更新の対象外です。ローダーの再デプロイやトークンの再発行には、インストーラーの[自動更新を復旧する](../operations/updates.ja.md#repair)を使います。

## Cloudflareで確認できるコンポーネント {: #workers }

Nexusの名前を `my-bot` にして、[サンプル](../get-started/index.ja.md#sample)を追加した場合の例です。Cloudflareの **Workers & Pages** で、次の名前と役割を照合できます。

| Worker名 | 役割 | 扱う権限・データ |
| --- | --- | --- |
| `my-bot` | Nexus。Discordの窓口と管理画面 | Botトークン、サービスの登録情報。Cloudflareのデプロイ用トークンは持ちません |
| `my-bot-sample` | サンプルサービス。`/sample` に応答 | サービス専用の署名鍵。外部APIキーやデータベースは必要なサービスだけが使用します |
| `my-bot-updater` | アップデーター。サービスの追加、設定変更、Nexusとサービスの更新 | アカウント内のWorkerやストレージを作成・変更できるCloudflareトークン |
| `my-bot-updater-loader` | アップデーターローダー。アップデーターの更新 | アップデーターのWorkerだけを変更できるCloudflareトークン |

アップデーターとローダーに公開URLはありません。更新処理はCloudflare Workflowsで実行します。

### データの保存先

- **共有KV** はNexus、アップデーター、ローダーが使うストレージです。コマンドの転送先、サービスの有効状態、デプロイ依頼、更新結果などを保存します。
- **WorkerのSecret** には鍵やトークンを保存します。サービスの設定画面では、保存済みの秘密の値を再表示できません。
- **サービスごとのリソース** は機能に応じて作成されます。例えば、投票結果は投票サービス専用のD1データベースに保存できます。Nexusで[サービスを無効にする](../operations/index.ja.md)操作をしても、Workerとデータは残ります。

## 開発するときに見る場所 {: #code }

| 変更したいこと | 参照先 |
| --- | --- |
| 新しいコマンドやボタンの処理 | [サービスのテンプレート](../developers/service-developer/getting-started/index.ja.md)を使って、個別のサービスとして実装します |
| 転送先の決定、権限の確認、管理画面 | [Nexusの仕組み](../developers/service-developer/nexus/index.ja.md)と[リクエストの認証](../developers/service-developer/nexus/authentication.ja.md) |
| 初期セットアップ、デプロイ、更新 | [hiyocord-updater](https://github.com/hiyocord/hiyocord-updater)の `packages/installer`、`packages/updater`、`packages/loader` |
| 複数のサービスが利用する共通処理 | [Hiyocord Packages](../developers/service-developer/packages/index.ja.md)。各Workerに組み込むライブラリなので、単独でデプロイする必要はありません |

コードを変更する前に[リポジトリごとのテスト手順](../developers/contributor/index.ja.md)を確認してください。
