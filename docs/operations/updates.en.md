# Updates and recovery

To check updates, use a Discord account that can sign in to [your Nexus dashboard](../get-started/index.en.md). To restore automatic updates, you also need access to the Cloudflare account and the Nexus Worker name.

The updater checks for new stable versions once a day. Automatic updates exclude prereleases and major upgrades. If a health check fails, the updater rolls back the code. Applied D1 migrations remain in place.

See the [deployment diagram](../architecture/index.en.md#deployment) for the roles of Nexus, the updater, and the loader.

## Check update status

Open **Updater** (アップデーター) in Nexus for an overview. Each service's **Update log** (更新ログ) shows up to 20 recent updates and failures from the past 90 days.

| What you see | What to do |
| --- | --- |
| No results after setup | Results appear after the first scheduled run. To check sooner, [update manually](#manual). |
| Approval or input required | [Review the pending update](#pending). You can do this directly in Nexus. |
| Only one service fails | Check the time, version, and error in its update log. Correct any missing settings and try again. |
| Scheduled updates have stopped | Check for a pause or delay. If the problem persists, [restore automatic updates](#repair). |

## Resolve a pending update {: #pending }

Open the service details to see why the update is on hold. The current version keeps running until you take action.

| Reason | What to do |
| --- | --- |
| More permissions | Review the additional permissions and their purpose before accepting the update. |
| New required inputs | Enter the new values under **Settings** (設定), save, and update. |
| Both | Enter the values under **Settings**, review the new permissions, and accept them when you save and update. |

## Update a service manually {: #manual }

Select **Update now** (今すぐ更新する). This bypasses automatic update pauses and delays. You still need to approve any additional permissions.

Wait a few minutes, reopen the service details, and check the version and log. Test a familiar command. If the service was already current, you might see no new log entry.

## Restore automatic updates {: #repair }

1. Find the existing Nexus Worker under **Workers & Pages** in Cloudflare. For `hiyocord-nexus.example.workers.dev`, enter `hiyocord-nexus`. Use the Worker name even if you have a custom domain.
2. Open the [installer](https://setup.hiyocord.org/), select **Restore automatic updates** (自動更新を復旧する), and enter the Worker name.
3. Select **Sign in to Cloudflare and restore** (Cloudflareにログインして復旧する). Select only the account containing your existing Nexus Worker.
4. Check the completion screen for warnings and open Nexus. Check **Updater** after the next scheduled run.

Recovery preserves KV and your settings, redeploys the updater and loader, and reissues their tokens. It also updates Nexus if a newer version is available.
