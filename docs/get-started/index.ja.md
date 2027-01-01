# はじめに

このガイドでは、自分のDiscordサーバーにBotを追加し、`/sample` コマンドで応答を確認します。ブラウザとDiscordだけで進められます。GitHubアカウント、プログラミングの知識、独自ドメインは不要です。

すでにHiyocordの管理画面（Nexus）にログインできる場合は、[サービスの追加](../operations/index.ja.md#add)に進んでください。

セットアップ後は、NexusがDiscordの操作を受け取り、追加したサービスが応答します。Cloudflareに作成されるWorkerは[全体構成とWorker名の一覧](../architecture/index.ja.md#workers)で確認できます。

## 始める前に {: #requirements }

| 用意するもの | 確認すること |
| --- | --- |
| Discordアカウント | [Discord Developer Portal](https://discord.com/developers/applications)にログインして、アプリケーションを作成できること |
| Botを追加するDiscordサーバー | 自分がサーバーの所有者か、「サーバーの管理」権限があること。初めて試す場合は自分でテスト用サーバーを作ると安心です |
| [Cloudflareアカウント](https://dash.cloudflare.com/) | Workersを作成でき、セットアップ時にアカウントのAPIトークン作成などを許可できること。組織のアカウントを使う場合は、管理者に権限を確認してください |

Cloudflareでは、使用するアカウントの **Workers & Pages** を開き、`workers.dev` のサブドメインが設定されているか確認します。未設定なら、画面の案内に従って名前を決めます。この名前はNexusのURL（例 `hiyocord-nexus.example.workers.dev` の `example`）に使われます。

## 1. Discordの情報を用意する {: #discord }

1. [Discord Developer Portal](https://discord.com/developers/applications)で **New Application** を選び、Botの名前を入力してアプリケーションを作成します。
2. Discordアプリで「ユーザー設定」→「詳細設定」→「開発者モード」をオンにします。
3. 自分のユーザー名を右クリックし、「ユーザーIDをコピー」を選びます。スマートフォンでは自分のプロフィールのメニューからコピーできます。
4. Developer Portalを開いたまま、別のタブで[インストーラー](https://setup.hiyocord.org/)を開き、「新規セットアップ」を選びます。

**Application IDはBotのアプリケーションを、ユーザーIDは管理画面にログインする人を識別します。** どちらも数字なので、入力先を確認してください。

| インストーラーの入力欄 | コピーする場所 |
| --- | --- |
| Application ID | Developer Portal → General Information → Application ID |
| Public Key | General Information → Public Key |
| Client Secret | OAuth2 → Client Secret |
| Botのトークン | Bot → Reset Token で発行し、表示された値をコピーします |
| 管理画面へのログインを許可するユーザーID | 手順3でコピーした自分のID。複数人に許可する場合は、数字のIDを半角カンマで区切ります |

!!! warning "トークンとClient Secretの取り扱い"
    BotのトークンとClient Secretは、チャットやスクリーンショットで共有しないでください。既存のBotでトークンを再発行すると、それまでのトークンは失効します。稼働中のBotに影響を与えたくない場合は、新しいアプリケーションを使ってください。

## 2. Hiyocordをセットアップする {: #install }

1. 「nexusの名前」にCloudflare上のWorker名を入力します。初めてなら既定の `hiyocord-nexus` を使えます。同じアカウントで使われている場合は、`hiyocord-test` など別の名前を選んでください。
2. 上の表の値を入力します。「独自ドメイン」は空欄のまま進められます。自分のドメインを使う場合は[割り当ての条件](../operations/domains.ja.md)を確認してください。
3. 「Cloudflareにログインしてセットアップする」を選びます。Cloudflareの画面では、先ほどサブドメインを確認したアカウントを**1つだけ**選び、要求される権限を確認して許可します。
4. 完了するまでタブを閉じずに待ちます。数分かかることがあります。完了したら、次の手順で使う2つのURLを確認し、NexusのURLとWorker名を控えます。

!!! note "Cloudflareの権限は何に使われますか？"
    インストーラーはセットアップ後にログイン時の権限を失効させます。サービスの追加と自動更新には別のトークンを発行します。このトークンはアカウント内のWorker、KV、D1、R2、Queue、Workflowを操作できます。Nexusはこのトークンを持ちません。

## 3. DiscordからNexusに接続する {: #connect }

Developer Portalで手順1のアプリケーションを開きます。インストーラーの完了画面から、次の2つのURLをそれぞれコピーしてください。

| 設定場所 | URLの末尾 | 用途 |
| --- | --- | --- |
| General Information → Interactions Endpoint URL | `/interactions` | Discordからコマンドを受け取る |
| OAuth2 → Redirects → Add Redirect | `/callback` | Discordでログインした後にNexusに戻る |

それぞれ **https:// から始まるURL全体** を貼り付け、ページを移動する前に **Save Changes** を選びます。末尾に余分な `/` を付けないでください。

## 4. Botをサーバーに追加する {: #invite }

1. Developer Portalで **Installation** を開き、**Guild Install** を有効にします。
2. **Install Link** で **Discord Provided Link** を選びます。**Default Install Settings** の **Guild Install** で、**Scopes** に `bot` と `applications.commands` を指定して保存します。サンプルを試すためにBotに管理者権限を付ける必要はありません。
3. **Install Link** のURLをコピーしてブラウザで開きます。「サーバーに追加」を選び、追加先のサーバーを確認して認証します。
4. Discordのサーバーのメンバー一覧でBotを確認します。Botがオフライン表示でも、次の手順でコマンドへの応答を確認できます。

## 5. 最初のコマンドを試す {: #sample }

1. インストーラーの完了画面で「管理画面を開く」を選びます。手順1でユーザーIDを指定したDiscordアカウントでログインします。
2. Nexusで「サービスを追加」を開き、「GitHubリポジトリのURL」に次のURLを貼り付けます。

    ```text
    https://github.com/hiyocord/hiyocord-service-workers
    ```

3. 「内容を確認する」を選び、サンプルの説明と権限を確認して「追加する」を選びます。「追加しました」と表示されるまで待ちます。
4. Botを追加したサーバーのテキストチャンネルで `/sample` と入力し、候補から自分のBotのコマンドを選んで送信します。

**「サービスは正常に動いています。」と自分だけに表示されたら完了です。** 今後サービスを追加するときは、保存したNexusのURLを開いてください。

## うまくいかないとき {: #troubleshooting }

| 症状 | 確認すること |
| --- | --- |
| Cloudflareのアカウントを特定できない | 再度ログインし、デプロイ先を1つだけ選びます |
| Interactions Endpoint URLを保存できない | 完了画面のURLとPublic Keyが同じアプリケーションのものか確認します。独自ドメインでは証明書の発行に数分かかることがあります |
| 追加先のサーバーが候補にない | Discordで使用中のアカウントと、そのサーバーの「サーバーの管理」権限を確認します |
| Nexusにログインできない | ログイン中のユーザーIDと許可したIDを照合します。リダイレクトのエラーなら、OAuth2のRedirectsに登録したURLの末尾が `/callback` か確認します |
| `/sample` が候補に出ない | Nexusでサンプルが有効か、Botを追加したサーバーを開いているか、チャンネルでアプリコマンドを使えるか確認します。追加直後なら少し待って再度試してください |
| コマンドを送信できても応答がない | [Discordの接続設定](#connect)と、Nexusに表示される[サービスの状態](../operations/index.ja.md)を確認します |

## 次のステップ

- [公開されているサービスを追加する](../operations/index.ja.md#add)
- [自分のコマンドを作る](../developers/service-developer/getting-started/index.ja.md)
