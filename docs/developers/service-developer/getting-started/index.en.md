# Build and publish your first service

Turn the template's `/sample` command into `/hello` and install it in your own Nexus instance. To use an existing service, see [Add and configure services](../../../operations/index.en.md).

## Before you start

| Task | What you need |
| --- | --- |
| Edit and test | Git, Node.js, npm, GNU tar, and a text editor. Node.js 26 matches the template's CI environment. |
| Download dependencies | A GitHub account with [read access to GitHub Packages](../packages/index.en.md#npm-login). |
| Publish | Permission to create a public GitHub repository and allow GitHub Actions to publish releases. |
| Test in Discord | [A running Nexus instance](../../../get-started/index.en.md) and a test server where you installed the bot. |

Local tests work without Nexus or a bot token. Run these commands in a terminal and check that each prints a version.

```bash
git --version
node --version
npm --version
tar --version
```

The packaging script uses GNU tar options. If `tar --version` shows `bsdtar`, use an environment where `tar` runs GNU tar.

## 1. Create a public repository

On [hiyocord-service-workers](https://github.com/hiyocord/hiyocord-service-workers), choose **Use this template** and create a public repository. Use `master` as the default branch or adjust the push branch in `.github/workflows/ci.yaml` to match your branch.

[Sign in to GitHub Packages](../packages/index.en.md#npm-login), then clone your repository. Replace `OWNER` and `REPO` with the owner and repository name.

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
npm install
```

Run subsequent commands from the directory containing `hiyocord-service.json`. For 401 or 403 errors, [check your credentials and access](../packages/index.en.md#npm-login).

## 2. Choose a service ID and release channel

Edit `hiyocord-service.json` at the repository root. The `id` forms part of the Worker name and version tags. The `channel` identifies the release Nexus checks when you add the service. **Keep both values stable after publishing.**

```json
{
  "schema_version": 1,
  "id": "hello",
  "channel": "hello-stable"
}
```

The ID must contain 1–30 lowercase ASCII letters, digits, or hyphens. Start and end with a letter or digit. Channel names can use letters, digits, underscores, periods, `@`, and hyphens.

## 3. Write the command

Replace the contents of `packages/workers/src/sample.ts` with the following code. Keeping the filename lets you reuse the import in `register.ts`.

```ts
import { type ApplicationCommandHandler, createBuilder } from "@hiyocord/discord-interaction-client";
import { MessageFlags } from "discord-api-types/v10";

export default {
  name: "hello",
  description: "Say hello",
  guildIds: [],
  handle: async c => createBuilder(c)
    .reply()
    .content("Hello!")
    .flags(MessageFlags.Ephemeral)
    .build()
} satisfies ApplicationCommandHandler;
```

Update `service.name` and `service.description` in `packages/workers/src/manifest.ts`. This command only replies to an interaction, so leave `permissions: []` in place.

## 4. Test the release files

Save your changes and run these commands from the repository root. The sequence stops at the first failure.

```bash
npm run build && npm run pack && npm run smoke
```

The pack step creates `release/release.json` and `release/bundle.tar.gz`. The smoke test runs that bundle, checks `/health`, and tests commands without required arguments. It invokes `Setup` for generated settings.

If a step fails, run it individually to isolate the problem.

| Command | What to check |
| --- | --- |
| `npm run build` | If you renamed the file, update the import in `register.ts`. |
| `npm run pack` | Check for GNU tar and remove account-specific KV IDs or unsupported settings from `wrangler.jsonc`. |
| `npm run smoke` | Check that `/health` returns a version ID and commands without required arguments respond. |

After fixing the code, start again from the build step so you test the latest files.

## 5. Publish on GitHub Releases {: #step5-manifest }

1. Set `version` in `packages/workers/package.json` to an unpublished stable version such as `0.3.0`. Merge the changes into the default branch.
2. After Actions succeeds, check that `hello@0.3.0` includes both files and that `release.json` on `hello-stable` points to the same version. CI skips publication for an existing version.
3. [Add your repository in Nexus](../../../operations/index.en.md#add). Run `/hello` in Discord. You should see a private reply saying “Hello!”

If the release is missing, find your commit under **Actions** and check the `build` and `release` jobs. Pull requests only run the build and tests.

Next, learn how to [add settings and storage](../service-workers/index.en.md) or [request Discord API permissions](../nexus/index.en.md#discord-api-proxy).
