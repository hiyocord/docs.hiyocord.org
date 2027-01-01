# Add and configure services

Use the Nexus dashboard to choose which services your bot runs. If you haven't installed Hiyocord yet, follow [Get started](../get-started/index.en.md).

## Before you start

- Complete [setup](../get-started/index.en.md) and sign in to your Nexus URL with an allowed Discord account.
- Read the service's README. Check the required API keys, bot permissions, and Cloudflare features. For example, enable R2 in the target account before installing a service that uses it.
- Open the service's public GitHub repository. It must publish releases for Hiyocord. If the URL contains `/tree/` or `/releases/`, copy only the part through the repository name.

## Add a service {: #add }

1. Open **Add service** (サービスを追加), enter the public repository URL (`https://github.com/OWNER/REPO`), and select **Review** (内容を確認する).
2. Check the publisher and requested permissions. The code runs in your Cloudflare account and can receive automatic updates. Only install services from developers you trust.
3. Fill in the required settings. Optionally, assign a [custom domain](domains.en.md).
4. Select **Add** (追加する) and wait for confirmation (追加しました). Nexus enables the service and syncs its commands with Discord.

Check the version and status on the service details page. Try the service in Discord using its README. Some services have a setup command.

!!! tip "If installation fails"
    If the review step fails, check the URL and repository visibility. Contact the developer if the repository lacks `hiyocord-service.json` or the specified release lacks `release.json`.

    Installation stops if a Worker named `<Nexus name>-<service ID>` already exists. If Nexus already lists the service, open its details to configure or update it.

### Services developed by Hiyocord

| Service | What it does | Setup |
| --- | --- | --- |
| [Discord verification bot](https://github.com/hiyocord/discord-auth-service) | Checks Turnstile and the connecting IP address before granting a server role. | [Permissions and `/auth-init`](https://github.com/hiyocord/discord-auth-service#使い方) |

## Change an API key or another setting

1. Obtain the new key from the provider. If both keys can coexist, keep the old key active until you finish testing.
2. Open the service in Nexus. Under **Settings** (設定), enter only the values you want to change. Saved values stay hidden. Blank fields keep their current values.
3. Select **Save** (保存する). After you see “設定を保存しました。” (Settings saved), test the integration with a command.

Settings only appear for services with editable inputs. Wait for any update to finish before making changes. A failed health check restores the previous settings, but it can't reactivate a key revoked by the provider.

## Temporarily disable a service

Select **Disable** (無効にする) to remove the service's Discord commands and stop interaction forwarding and Discord API proxy access. The Worker and its data remain in place. Updates preserve the disabled state.

Select **Enable** (有効にする) to resume. If an update is on hold, [check what it needs](updates.en.md#pending).
