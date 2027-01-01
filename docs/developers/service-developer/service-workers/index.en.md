# Implement and publish a service

The [service template](https://github.com/hiyocord/hiyocord-service-workers) uses a single registry for runtime handlers and release metadata. If you're new to Hiyocord, start with [Your first command](../getting-started/index.en.md).

## Before you start

In your [local template checkout](../getting-started/index.en.md), run `npm run build && npm run pack && npm run smoke` before making changes. Paths below are relative to the repository root. A simple command can work without inputs or storage.

## Register commands and buttons

Register handlers in `packages/workers/src/register.ts`. For example, register both a command and its confirmation button.

```ts
import { SimpleInteractionHandlerRegistry, SimpleInteractionHandlerResolver } from "@hiyocord/discord-interaction-client";
import { InteractionType } from "discord-api-types/v10";
import confirmButton from "./confirm-button";
import confirmCommand from "./confirm-command";

export const registry = new SimpleInteractionHandlerRegistry();
registry.register(InteractionType.ApplicationCommand, confirmCommand);
registry.register(InteractionType.MessageComponent, confirmButton);
export const resolver = new SimpleInteractionHandlerResolver(registry);
```

Commands with empty or omitted `guildIds` are global. Supply an array of server IDs to restrict a command. The release manifest includes options, choices, and subcommands.

For buttons and select menus, match the outgoing Discord `custom_id`, the handler's `customId`, and `service.messageComponentIds` in `src/manifest.ts`. For this example, use `messageComponentIds: [confirmButton.customId]`. For modals, pair `InteractionType.ModalSubmit` with `modalSubmitIds`.

See [handlers and response builders](../packages/discord-interaction-client.en.md) for examples.

## Define inputs

Use `inputs` in `packages/workers/package.json` to describe how to obtain settings for each installation.

```json
{
  "inputs": [
    { "name": "API_KEY", "label": "API key", "help": "Create a key in your provider dashboard.", "secret": true },
    { "name": "REGION", "label": "Region", "required": false },
    { "name": "JWT_KEY", "setup": true }
  ]
}
```

- User inputs are required by default. Adding a required input pauses updates for existing installations until the user provides it. Set `required: false` for optional fields.
- The service generates values with `setup: true`. Add `editable: true` only if administrators can override them. A regular input with `editable: false` has no source and blocks deployment.
- Read the values as Worker environment variables. The updater reserves names starting with `HIYOCORD_`, plus `NEXUS_URL` and `NEXUS_PUBLIC_KEY`.

For a settings-only change, the updater tests the current code with the new values and restores the old settings if the health check fails.

## Health checks and Setup

The public endpoint at `healthPath` (the template uses `/health`) should return HTTP 200 and `{"version_id":"…"}` when ready. Use `env.CF_VERSION_METADATA.id` for the ID.

If a generated value is missing, return HTTP 503 with `{"version_id":"…","missing":["JWT_KEY"]}`. Omit unset optional inputs from `missing`.

Export a named entry point from `packages/workers/src/index.ts`. Define `Env` for your bindings and implement `createValues` for your service.

```ts
import { WorkerEntrypoint } from "cloudflare:workers";

export class Setup extends WorkerEntrypoint<Env> {
  override async fetch(request: Request) {
    const { names } = await request.json<{ names: string[] }>();
    const values = await createValues(names, this.env);
    return Response.json({ version_id: this.env.CF_VERSION_METADATA.id, values });
  }
}
```

The updater uses a temporary Worker with no public URL to call `Setup` through a Service Binding. It saves the returned values as secrets and checks health again. Return nonempty values for exactly the requested names. Make retries safe so they don't create duplicate external registrations. Keep secrets out of public responses and errors.

## Storage and scheduled jobs

To use KV, add this field to `packages/workers/wrangler.jsonc`. Omit the ID so the updater can create a namespace in the target account.

```json
{ "kv_namespaces": [{ "binding": "DATA" }] }
```

The [resources supported by the updater](https://github.com/hiyocord/hiyocord-updater/blob/master/docs/design.md#使えるリソース) include D1, Queues, R2, Workflows, Durable Objects, and scheduled jobs. The template's `scripts/release/pack.mjs` only emits KV and version metadata bindings. Extend the packaging script to support additional resources.

- D1 applies `migrations/<binding-name>/*.sql` in filename order. Leave published SQL files unchanged and add new migrations compatible with the previous version. Rolling back code leaves applied SQL in place.
- Users must enable R2 in advance. Durable Objects can only be provisioned on initial installation.
- Use `worker.queue_consumers` for queue consumers, `worker.crons` for Worker schedules, and `schedules` on each Workflow binding.

### Read KV in a handler

This command reads a server-specific guide from KV using the second argument's `env`. It also replies when no data is available, including during testing.

```ts
import { type ApplicationCommandHandler, createBuilder } from "@hiyocord/discord-interaction-client";

export default {
  name: "guide",
  description: "Show the server guide",
  guildIds: [],
  handle: async (c, { env }) => {
    const { DATA } = env as { DATA: KVNamespace };
    const guide = c.guild_id ? await DATA.get(`guide:${c.guild_id}`) : null;
    return createBuilder(c).reply().content(guide || "No guide has been set.").build();
  }
} satisfies ApplicationCommandHandler;
```

The example uses the Workers type `KVNamespace`.

## Updates after publication

The updater compares stable `<id>@<version>` releases and fetches a newer version when available. It verifies `bundle.tar.gz` against the SHA-256 digest in `release.json` to detect corruption. Limits are 20 MB compressed and 50 MB unpacked.

After checking permissions and inputs, the updater deploys the new version with 0% of traffic. It targets the new version for a health check and switches to 100% only after the returned version ID matches. Publish fixes under a new version number.
