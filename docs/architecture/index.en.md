# Hiyocord architecture

Discord sees one bot. In your Cloudflare account, **Nexus handles incoming interactions** and **individual services implement features**. Each runs as a separate Worker, a program that Cloudflare runs in response to a request or event.

This is a microservices architecture. Imagine a bot with a weather service and a poll service. You can update the weather code independently. The poll service keeps its deployment, and your server members keep using the same bot.

## How a command reaches a service {: #runtime }

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 44, "padding": 8, "diagramPadding": 4}}}%%
flowchart TD
    accTitle: Discord command routing
    accDescr: Nexus routes each command to its service and returns the reply to Discord.
    D["Discord Bot"]
    N["Nexus"]
    W["Weather service"]
    P["Poll service"]
    N -->|/weather| W
    N -->|/poll| P
    W -.-> N
    P -.-> N
    D -->|Command| N
    N -.->|Reply| D
```

Nexus and both services run in your Cloudflare account. Solid arrows show requests and dashed arrows show replies. The two services are examples. Here's what happens when someone runs `/weather`.

1. **Discord** sends the command to `/interactions` on Nexus. Button clicks and modal submissions use the same endpoint.
2. **Nexus** verifies Discord's signature. It looks up the service registered for `/weather` in the service metadata (manifest) and checks that the service is enabled.
3. **Nexus** signs the request and forwards it to the weather service. A Service Binding connects Workers directly for services installed through the dashboard. If no binding exists, Nexus uses the registered URL.
4. **The weather service** verifies the Nexus signature, fetches the forecast, and builds a response. Nexus returns it to Discord.

The poll service sits outside this request path. If the weather provider fails, people can still vote. If Nexus goes down, neither service receives Discord interactions.

### When a service needs the Discord API

Suppose the weather service also needs to post a forecast to a different channel later. It sends a signed request to the [Discord API proxy](../developers/service-developer/nexus/index.en.md#discord-api-proxy) on Nexus. Nexus checks that the service is enabled and authorized for that operation, then uses the bot token to call Discord.

Nexus holds the bot token. Each service gets its own signing key and a set of allowed operations. The bot also needs the corresponding permissions in the Discord server.

## Which component deploys what? {: #deployment }

Start with the [installer](https://setup.hiyocord.org/). Once setup finishes, use your own Nexus dashboard to install and configure services.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 44, "padding": 8, "diagramPadding": 4}}}%%
flowchart TD
    accTitle: Setup and automatic updates
    accDescr: The installer creates the environment. The loader updates the updater, which deploys Nexus and services.
    I["Installer"]
    subgraph CF["Your Cloudflare account"]
        direction TB
        L["Updater loader"]
        U["Updater<br/>Fetches GitHub releases"]
        N["Nexus"]
        S["Services"]
        L -->|Update| U
        U -->|Deploy and update| N
        U -->|Install and update| S
    end
    I -->|Set up or restore| CF
```

### Initial setup

After you sign in to Cloudflare, the installer creates the Nexus Worker, shared storage, updater, and updater loader. The updater deploys the Nexus application. Each service gets its own Worker when you add it in the dashboard.

The installer revokes its login authorization after setup. Nexus can route commands without contacting the installer or GitHub Releases.

### Installing a service

1. **Nexus** reads the description, version, requested permissions, and inputs from the GitHub repository and shows them for review.
2. When you select **Add**, Nexus saves an installation request with the version you reviewed in shared storage and notifies the updater.
3. **The updater** fetches that version and provisions a Worker, any required storage, and authentication keys. After a successful health check, it registers the manifest with Nexus and connects the Workers. The manifest includes the service's commands and permissions.
4. **Nexus** syncs the commands with Discord. The new commands now follow the [request path](#runtime) above.

### Automatic updates and recovery

**The updater** checks for stable versions daily. It checks the health of a new Nexus or service version before switching traffic. If an update needs more permissions or new required inputs, the current version stays active until you [respond in the dashboard](../operations/updates.en.md#pending).

**The updater loader** updates the updater itself. Running separately lets it deploy a fix even if the updater has a bug. The loader does not update itself. Use [Restore automatic updates](../operations/updates.en.md#repair) to redeploy it or reissue tokens.

## Identify your Workers in Cloudflare {: #workers }

If you named Nexus `my-bot` and installed the [sample](../get-started/index.en.md#sample), look for these names in **Workers & Pages**.

| Worker | Responsibility | Permissions and data |
| --- | --- | --- |
| `my-bot` | Nexus handles Discord interactions and hosts the dashboard. | Holds the bot token and service registrations. It has no Cloudflare deployment token. |
| `my-bot-sample` | The sample service responds to `/sample`. | Has its own signing key. Other services can also use provider API keys or databases as needed. |
| `my-bot-updater` | Installs services, changes settings, and updates Nexus and services. | Uses a Cloudflare token that can create and modify Workers and storage across your account. |
| `my-bot-updater-loader` | Updates the updater. | Its Cloudflare token can modify only the updater Worker. |

The updater and loader have no public URLs. Cloudflare Workflows runs their update jobs.

### Where data lives

- **Shared KV** stores routing information, enabled states, deployment requests, and update results for Nexus, the updater, and the loader.
- **Worker secrets** hold keys and tokens. The dashboard doesn't display saved secret values.
- **Per-service resources** depend on the feature. A poll service might store votes in its own D1 database. [Disabling a service](../operations/index.en.md) leaves its Worker and data in place.

## Where to make changes {: #code }

| Goal | Where to look |
| --- | --- |
| Add a command or handle a button | Start a separate service with the [service template](../developers/service-developer/getting-started/index.en.md). |
| Change routing, permissions, or dashboard behavior | Read about [Nexus](../developers/service-developer/nexus/index.en.md) and [request authentication](../developers/service-developer/nexus/authentication.en.md). |
| Change setup, deployment, or updates | See `packages/installer`, `packages/updater`, and `packages/loader` in [hiyocord-updater](https://github.com/hiyocord/hiyocord-updater). |
| Share code across services | [Hiyocord Packages](../developers/service-developer/packages/index.en.md) provides libraries bundled into each Worker. They require no separate deployment. |

Check the [test commands for each repository](../developers/contributor/index.en.md) before you make changes.
