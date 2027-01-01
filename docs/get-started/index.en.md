# Get started

Add a bot to your Discord server and test it with `/sample`. You only need a browser and Discord. You can follow this guide without writing code, creating a GitHub account, or buying a domain.

Already have access to the Hiyocord dashboard (Nexus)? Go straight to [Add a service](../operations/index.en.md#add).

After setup, Nexus receives Discord interactions and passes them to the services you install. See [the architecture and Worker names](../architecture/index.en.md#workers) to identify what runs in your Cloudflare account.

## Before you start {: #requirements }

| What you need | What to check |
| --- | --- |
| Discord account | Sign in to the [Discord Developer Portal](https://discord.com/developers/applications) and check that you can create an application. |
| Discord server | You must own the server or have **Manage Server** permission. Consider creating a test server for your first installation. |
| [Cloudflare account](https://dash.cloudflare.com/) | You need permission to create Workers and authorize the installer to create account API tokens. For a shared account, check with your administrator. |

Open **Workers & Pages** in the Cloudflare account you plan to use. If you haven't registered a `workers.dev` subdomain, follow the prompts to choose one. It becomes part of your Nexus URL. For example, in `hiyocord-nexus.example.workers.dev`, the subdomain is `example`.

## 1. Collect your Discord credentials {: #discord }

1. In the [Discord Developer Portal](https://discord.com/developers/applications), select **New Application**, enter a name for the bot, and create the application.
2. In Discord, enable **User Settings → Advanced → Developer Mode**.
3. Right-click your username and select **Copy User ID**. On mobile, open the menu on your profile.
4. Leave the Developer Portal open. In another tab, open the [installer](https://setup.hiyocord.org/) and select **New setup** (新規セットアップ).

**The Application ID identifies the bot application. Your user ID identifies the person who can sign in to Nexus.** Both are numbers, so check which field you're filling in.

| Installer field | Where to find it |
| --- | --- |
| Application ID | Developer Portal → General Information → Application ID |
| Public Key | General Information → Public Key |
| Client Secret | OAuth2 → Client Secret |
| Bot token (Botのトークン) | Bot → Reset Token. Copy the token when Discord displays it. |
| Allowed user IDs (管理画面へのログインを許可するユーザーID) | Paste the ID you copied in step 3. Separate multiple numeric IDs with commas. |

!!! warning "Protect your credentials"
    Keep your bot token and client secret out of chat messages and screenshots. Resetting a token invalidates the previous one. Use a new application if you have a bot in production.

## 2. Install Hiyocord {: #install }

1. Enter a Worker name in **Nexus name** (nexusの名前). The default is `hiyocord-nexus`. If that name is taken in your account, try a unique name such as `hiyocord-test`.
2. Enter the values from the table above. You can leave **Custom domain** (独自ドメイン) blank. To use your own hostname, check the [domain requirements](../operations/domains.en.md) first.
3. Select **Sign in to Cloudflare and set up** (Cloudflareにログインしてセットアップする). Select **only the account** where you checked the subdomain. Review and grant the requested permissions.
4. Keep this tab open until setup finishes. It may take a few minutes. Save the Nexus URL and Worker name, and keep the two URLs on the completion screen handy for the next step.

!!! note "How does Hiyocord use Cloudflare permissions?"
    The installer revokes its login authorization after setup. It issues a separate token for installing and updating services. This token can manage Workers, KV, D1, R2, Queues, and Workflows across the account. Nexus does not hold this token.

## 3. Connect Discord to Nexus {: #connect }

Open the application you created in the Developer Portal. Copy each URL from the installer's completion screen into the corresponding field.

| Setting | URL ending | Purpose |
| --- | --- | --- |
| General Information → Interactions Endpoint URL | `/interactions` | Receive Discord commands |
| OAuth2 → Redirects → Add Redirect | `/callback` | Return to Nexus after signing in with Discord |

Paste the **entire URL starting with https://** and select **Save Changes** before leaving each page. Avoid adding a trailing slash.

## 4. Add the bot to your server {: #invite }

1. In the Developer Portal, open **Installation** and enable **Guild Install**.
2. Set **Install Link** to **Discord Provided Link**. Under **Default Install Settings → Guild Install**, select the `bot` and `applications.commands` scopes and save. The sample works without Administrator permission.
3. Copy the install link and open it in your browser. Select **Add to Server**, choose your server, and authorize the bot.
4. Look for the bot in the server's member list. Even if it appears offline, you can test a command in the next step.

## 5. Try your first command {: #sample }

1. On the installer's completion screen, select **Open dashboard** (管理画面を開く). Sign in with the Discord account whose ID you entered.
2. In Nexus, open **Add service** (サービスを追加) and paste this URL into **GitHub repository URL** (GitHubリポジトリのURL).

    ```text
    https://github.com/hiyocord/hiyocord-service-workers
    ```

3. Select **Review** (内容を確認する). Check the description and permissions, select **Add** (追加する), and wait for the confirmation (追加しました).
4. In a text channel on the server, type `/sample`, select the command belonging to your bot, and send it.

**You're done when you see “サービスは正常に動いています。” (“The service is working.”)** Only you can see this reply. Use your saved Nexus URL to add more services.

## Troubleshooting {: #troubleshooting }

| Symptom | What to check |
| --- | --- |
| The installer can't identify the Cloudflare account | Sign in again and select exactly one account. |
| Discord won't save the Interactions Endpoint URL | Check the URL against the completion screen and confirm you copied the public key from the same application. A custom domain's certificate may take a few minutes to issue. |
| Your server is missing from the list | Check which Discord account you're using and its Manage Server permission. |
| You can't sign in to Nexus | Compare your Discord user ID with the allowed IDs. For redirect errors, check the full URL under OAuth2 → Redirects, including `/callback`. |
| `/sample` is missing | Check that the service is enabled in Nexus and that you're in the correct server and can use application commands in the channel. If you just installed the service, wait briefly and try again. |
| A command gets no response | Check the [Discord connection](#connect) and the [service status in Nexus](../operations/index.en.md). |

## Next steps

- [Add a published service](../operations/index.en.md#add)
- [Build your own command](../developers/service-developer/getting-started/index.en.md)
