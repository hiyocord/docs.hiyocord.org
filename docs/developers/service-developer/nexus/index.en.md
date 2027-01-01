# Hiyocord Nexus

[Nexus](https://github.com/hiyocord/hiyocord-nexus) provides the Worker that receives Discord interactions and the web dashboard for managing services. Use the [installer](https://setup.hiyocord.org/) for the initial deployment. The updater handles [automatic updates](../../../operations/updates.en.md).

The [architecture diagrams](../../../architecture/index.en.md) show how requests and deployments move through Hiyocord. This page explains what happens after you [add a service](../../../operations/index.en.md#add). A **manifest** describes a service's name, commands, and permissions. **KV** stores settings and requests. **Service Bindings** connect Workers directly.

## Registration and activation {: #manifest-approval-workflow }

1. After an administrator reviews the publisher and permissions and adds a service, Nexus writes the request and reviewed version to shared KV. It calls `UPDATER.notify` over a Service Binding. The next scheduled run picks up requests if notification fails.
2. The updater provisions the Worker and resources, configures keys for mutual authentication, and checks the service's health.
3. The updater adds the Worker name (registration ID), URL, public key, and service version to the distributed manifest and saves it to KV. Nexus accepts only the KV entry matching the ID and hash supplied to `POST /api/manifests/:id/register`.
4. Nexus enables the service and syncs its commands to Discord. Updates that expand permissions wait for [approval in the dashboard](../../../operations/updates.en.md#pending).

!!! note "Migrating from the previous registration flow"
    The unauthenticated `POST /api/manifests` endpoint and the approval and rejection endpoints have been removed. Replace CLI registration with [distribution through GitHub Releases](../getting-started/index.en.md#step5-manifest). Previously approved services and services without a state record are enabled. Pending and rejected services are disabled.

The dashboard reads `enabled` through authenticated requests to `GET /api/manifests` and `GET /api/manifests/:id`. Sending `{"enabled": false}` to `PUT /api/manifests/:id/enabled` resyncs commands and blocks forwarding and proxy access. The Worker and stored data remain intact.

## Routing interactions

After verifying Discord's `POST /interactions` request, Nexus looks up the matching manifest in KV.

| Interaction | Lookup |
| --- | --- |
| Command or autocomplete | Try the guild ID and command name first, then the global command of the same name. |
| Button or select menu | Match `custom_id` against `message_component_ids`. |
| Modal submission | Match `custom_id` against `modal_submit_ids`. |

Nexus creates a [signed request](authentication.en.md) to the enabled service's `/interactions` endpoint. It uses the corresponding Service Binding when available and falls back to `base_url`.

For “This interaction is not registered”, check that the released manifest contains the command name or ID. For “This service is disabled”, check the service status in Nexus.

## Discord API proxy and permissions {: #discord-api-proxy }

Send Discord REST API calls to `/proxy/discord/api/v10/*` on Nexus. Nexus checks the signature, service status, path, and HTTP method before forwarding the request with the bot token.

To allow only message creation, set `service.permissions` in `manifest.ts` to this array.

```json
[
  {
    "type": "DISCORD_API_SCOPE",
    "scopes": { "/channels/:channel_id/messages": ["POST"] }
  }
]
```

`DISCORD_BOT` allows every proxy route. Use `DISCORD_API_SCOPE` to list only the operations you need. The bot also needs permission in the Discord server.

### Call the proxy from a service

Create a client using the environment variables set by the updater.

```ts
import { type AlgorithmName, createDiscordApiProxy } from "@hiyocord/hiyocord-nexus-core";

const client = createDiscordApiProxy(
  `${env.NEXUS_URL}/proxy/discord/api/v10`,
  env.HIYOCORD_PRIVATE_KEY,
  env.HIYOCORD_KEY_ALGORITHM as AlgorithmName,
  { headers: { "X-Hiyocord-Manifest-Id": env.HIYOCORD_MANIFEST_ID } },
);
```
