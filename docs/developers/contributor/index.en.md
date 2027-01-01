# Contribute to Hiyocord

Choose a repository based on the feature you want to change. To publish your own bot feature, start with [Build a service](../service-developer/getting-started/index.en.md).

If you are unsure where to start, see [component responsibilities](../../architecture/index.en.md#code).

## Before you start

For [documentation changes](#docs), you can skip Node.js and Cloudflare setup. For code changes, install Git, Node.js, and npm. Check the repository README and CI configuration for supported versions.

You need a GitHub account to open a pull request. If you don't have write access, fork the repository and clone your fork.

## Repositories and checks

| Repository | Responsibilities | Run from the repository root |
| --- | --- | --- |
| [hiyocord-nexus](https://github.com/hiyocord/hiyocord-nexus) | Routing, dashboard, Discord API proxy, types, and signatures | `npm run build && npm test` |
| [hiyocord-updater](https://github.com/hiyocord/hiyocord-updater) | Installer, updater, loader, and shared code | `npm run check && npm test` |
| [hiyocord-service-workers](https://github.com/hiyocord/hiyocord-service-workers) | Service template and packaging scripts | `npm run build && npm run pack && npm run smoke` |
| [hiyocord-packages](https://github.com/hiyocord/hiyocord-packages) | Discord and GitHub API clients, interaction handling, and shared configuration | `npm run build`, `npm run lint`, `npm run eslint:check` |

Clone the repository and install its dependencies. See [GitHub Packages authentication](../service-developer/packages/index.en.md#npm-login) if needed. Updater development requires Node.js 22.19 or later and `npm ci`. Its tests mock the Cloudflare API and GitHub Releases.

## Open a pull request

1. Create a branch and add or update tests for your changes.
2. Run the checks above. For changes distributed to users, check the [release guide](release.en.md) to see if you need a changeset.
3. Explain the purpose of your changes and how you tested them. Describe any action existing users need to take for new settings or permissions.

## Improve the documentation {: #docs }

Use the edit button on a page to open its Markdown file in the [documentation repository](https://github.com/hiyocord/docs.hiyocord.org). Japanese is the source language. Keep each `.en.md` file beside its `.en.md` translation. Register new pages once in the `nav` section of `mkdocs.yml` using a language-neutral path such as `guide/index.md`. Add the English title under `nav_translations`.

Link to files in the same language. Keep explicit heading IDs consistent across languages, and translate diagram labels and explanatory comments. The **Check translations** PR workflow fails if a page lacks its counterpart. It warns when only the Japanese source changes. Contributors maintain the translations manually.

Install Git and Python for a local preview. CI uses Python 3.14. On macOS or Linux, run the following commands. If you already cloned the repository, start with the virtual environment step in your checkout.

```bash
git clone https://github.com/hiyocord/docs.hiyocord.org.git
cd docs.hiyocord.org
python3 -m venv .venv
source .venv/bin/activate
```

In Windows PowerShell, replace the last two lines with `py -m venv .venv` and `.\.venv\Scripts\Activate.ps1`. With the virtual environment active, install dependencies and check the site.

```bash
python -m pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```

Open the URL in your terminal (usually `http://127.0.0.1:8000/`). Check both languages, links, and language switching. Press **Ctrl+C** to stop the server. If the build stops on a warning, check the file, link target, and navigation path in the message.

## Related resources

- [How Nexus works](../service-developer/nexus/index.en.md)
- [Updater development](https://github.com/hiyocord/hiyocord-updater/blob/master/CONTRIBUTING.md)
- [Update locking, shared KV, and rollback](https://github.com/hiyocord/hiyocord-updater/blob/master/docs/design.md)
