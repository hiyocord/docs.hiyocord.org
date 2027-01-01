# Hiyocord documentation

Run multiple services behind one Discord bot in your own Cloudflare account. **Nexus** receives interactions from Discord and routes each command to the right **service**. Each service runs in its own Worker. The **updater** deploys and updates them independently.

[Get started with your first Discord command](get-started/index.en.md){ .md-button .md-button--primary }

[Explore the architecture diagrams](architecture/index.en.md){ .md-button }

Check the [accounts and permissions you need](get-started/index.en.md#requirements) before you start. If you get stuck, find your symptom in the [troubleshooting guide](get-started/index.en.md#troubleshooting).

## Use Hiyocord

<div class="grid cards" markdown>

-   **[Add and configure services](operations/index.en.md)**

    Add a service from a GitHub URL, rotate API keys, or turn a service on or off.

-   **[Updates and recovery](operations/updates.en.md)**

    Find out why an update is on hold and restore automatic updates.

-   **[Custom domains](operations/domains.en.md)**

    Assign your own hostname to Nexus or a service.

</div>

## Build a service

Follow [Your first command](developers/service-developer/getting-started/index.en.md) to build a service from the template and publish it on GitHub Releases.

- [Implement and publish a service](developers/service-developer/service-workers/index.en.md)
- [Nexus and permissions](developers/service-developer/nexus/index.en.md)
- [Package reference](developers/service-developer/packages/index.en.md)

## Contribute

[Contribute to Hiyocord](developers/contributor/index.en.md) explains where to make changes, how to run tests, and how to improve this documentation.
