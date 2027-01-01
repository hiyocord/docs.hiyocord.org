# Releases and manual deployment

## Before you start

Run the [checks for your repository](index.en.md) before proposing changes. Each project has its own release process. Routine contributions require no production access or manual deployment.

## Publish changes

- **Nexus and the updater** use Changesets. Run `npx changeset` and include the generated file in your PR. After merging into `master`, merge the **Version Packages** PR to publish a GitHub release. The updater distributes it to individual installations.
- **The service template** uses the version in `packages/workers/package.json`. Increment it directly and follow the [publishing guide](../service-developer/getting-started/index.en.md#step5-manifest). Check both the versioned release and the channel used for new installations.
- **The installer** deploys on merges to `master` in `hiyocord-updater`. The loader updates the updater. The loader itself requires manual redeployment.
- **Shared libraries** use Changesets and GitHub Packages. When changing the signature format, verify [Nexus and service compatibility](../service-developer/nexus/authentication.en.md) and smoke-test the release bundle.

## Manual deployment

For a standard installation, use the [installer](https://setup.hiyocord.org/). For development or testing with locally built components, follow the relevant repository guide.

Check the Cloudflare account and Worker name first. Use a separate test environment to avoid overwriting a live bot's settings.

- [Deploy the installer in your Cloudflare account](https://github.com/hiyocord/hiyocord-updater/tree/master/packages/installer#公開する). You need permission to create an OAuth client and deploy a Worker. Register a redirect URL matching the deployment.
- [Deploy the updater and loader to an existing Nexus installation](https://github.com/hiyocord/hiyocord-updater/blob/master/docs/deploy.md). Prepare Node.js 22.19 or later, the Nexus Worker name, URL, KV namespace ID, and Cloudflare account ID.
