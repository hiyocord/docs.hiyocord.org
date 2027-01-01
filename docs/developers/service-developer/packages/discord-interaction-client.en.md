# @hiyocord/discord-interaction-client

A high-level client for handling Discord interactions and building responses.

!!! note "Template version"
    The object-style handlers below target version 0.3.x, used by the [service template](../getting-started/index.en.md). For other versions, check the [changelog](https://github.com/hiyocord/hiyocord-packages/blob/master/packages/discord-interaction-client/CHANGELOG.md) and your installed type definitions.

## Overview

Register interaction handlers, resolve incoming interactions, and build Discord responses.

## Features

- A registry for interaction handlers
- Type-safe response builders
- A Fetch API-compatible handler

## Installation

[Sign in to GitHub Packages](index.en.md#npm-login) and run this command in the directory containing your project's `package.json`.

```bash
npm install @hiyocord/discord-interaction-client@^0.3.1 discord-api-types
```

## Core concepts

### 1. Interaction Types

Discord API v10 defines these interaction types.

```ts
import {
  InteractionType,
  ApplicationCommandType
} from "discord-api-types/v10";

// InteractionType
// - Ping (1)
// - ApplicationCommand (2)
// - MessageComponent (3)
// - ApplicationCommandAutocomplete (4)
// - ModalSubmit (5)
```

### 2. Handler Registry

Register each handler under its interaction type.

```ts
import {
  SimpleInteractionHandlerRegistry
} from "@hiyocord/discord-interaction-client";
import { InteractionType } from "discord-api-types/v10";

const registry = new SimpleInteractionHandlerRegistry();

// Register a command handler
registry.register(InteractionType.ApplicationCommand, {
  name: "ping",
  description: "Responds with pong",
  handle: async (interaction) => {
    return {
      type: 4,
      data: { content: "Pong!" }
    };
  }
});
```

### 3. Handler Resolver

A resolver selects a registered handler for an incoming interaction.

```ts
import {
  SimpleInteractionHandlerResolver,
  DelegatingTypedInteractionHandlerResolver
} from "@hiyocord/discord-interaction-client";

const resolver = new SimpleInteractionHandlerResolver(registry);

// Alternatively, use a more advanced resolver
const delegatingResolver = new DelegatingTypedInteractionHandlerResolver(registry);
```

### 4. Response Builders

Chain builder methods to construct a response.

```ts
import {
  createBuilder
} from "@hiyocord/discord-interaction-client";
import { MessageFlags } from "discord-api-types/v10";

// Send a message in the channel
const response = createBuilder(interaction)
  .reply()
  .content("Hello from Hiyocord!")
  .flags(MessageFlags.Ephemeral)  // Visible only to the person who invoked the command
  .build();

// Defer the reply
const deferred = createBuilder(interaction)
  .deferReply()
  .flags(MessageFlags.Ephemeral)
  .build();

// Update a message
const updated = createBuilder(interaction)
  .updateMessage()
  .content("Updated content")
  .build();

// Open a modal
const modal = createBuilder(interaction)
  .modal()
  .customId("feedback_modal")
  .title("Feedback Form")
  .components([
    {
      type: 1,
      components: [
        {
          type: 4,
          custom_id: "feedback_text",
          label: "Your Feedback",
          style: 2,
          required: true
        }
      ]
    }
  ])
  .build();
```

## Complete example

```ts
import {
  SimpleInteractionHandlerRegistry,
  SimpleInteractionHandlerResolver,
  fetchHandler,
  createBuilder,
  ApplicationCommandHandler
} from "@hiyocord/discord-interaction-client";
import { MessageFlags, InteractionType } from "discord-api-types/v10";

// 1. Create the registry
const registry = new SimpleInteractionHandlerRegistry();

// 2. Define and register a handler
const pingHandler: ApplicationCommandHandler = {
  name: "ping",
  description: "Responds with pong",
  handle: async (interaction) => {
    return createBuilder(interaction)
      .reply()
      .content("Pong!")
      .flags(MessageFlags.Ephemeral)
      .build();
  }
};

registry.register(InteractionType.ApplicationCommand, pingHandler);

// 3. Create the resolver
const resolver = new SimpleInteractionHandlerResolver(registry);

// 4. Create the Fetch API handler
const handler = fetchHandler(resolver);

// 5. Verify the signature in Hono before invoking the handler
import { Hono } from "hono";
import { nexusVerifyMiddleware } from "@hiyocord/hiyocord-nexus-core";

const app = new Hono<{ Bindings: { NEXUS_PUBLIC_KEY: string } }>();
app.use("/interactions", nexusVerifyMiddleware);
app.post("/interactions", c => handler.fetch(c.req.raw, c.env, c.executionCtx));
export default app;
```

## Application Command Handler

Handle a slash command.

```ts
import type { ApplicationCommandHandler } from "@hiyocord/discord-interaction-client";

const commandHandler: ApplicationCommandHandler = {
  name: "greet",
  description: "Greets a user",
  options: [
    {
      name: "user",
      description: "User to greet",
      type: 6,  // USER type
      required: true
    }
  ],
  handle: async (interaction) => {
    const userId = interaction.data.options?.[0]?.value;
    return createBuilder(interaction)
      .reply()
      .content(`Hello <@${userId}>!`)
      .build();
  }
};
```

## Message Component Handler

Respond to a button or select menu.

```ts
import type { MessageComponentHandler } from "@hiyocord/discord-interaction-client";

const buttonHandler: MessageComponentHandler = {
  customId: "confirm_button",
  handle: async (interaction) => {
    return createBuilder(interaction)
      .updateMessage()
      .content("Confirmed!")
      .components([])  // Remove the buttons
      .build();
  }
};

registry.register(InteractionType.MessageComponent, buttonHandler);
```

## Modal Submit Handler

Process a submitted modal.

```ts
import type { ModalSubmitHandler } from "@hiyocord/discord-interaction-client";

const modalHandler: ModalSubmitHandler = {
  customId: "feedback_modal",
  handle: async (interaction) => {
    const feedback = interaction.data.components?.[0]?.components?.[0]?.value;
    return createBuilder(interaction)
      .reply()
      .content(`Thanks for your feedback: ${feedback}`)
      .flags(MessageFlags.Ephemeral)
      .build();
  }
};

registry.register(InteractionType.ModalSubmit, modalHandler);
```

## Autocomplete Handler

Return autocomplete suggestions.

```ts
import type { AutocompleteHandler } from "@hiyocord/discord-interaction-client";

const autocompleteHandler: AutocompleteHandler = {
  commandName: "search",
  handle: async (interaction) => {
    const focusedOption = interaction.data.options?.find(opt => opt.focused);
    const query = focusedOption?.value || "";

    // Search for matches
    const choices = await searchDatabase(query);

    return {
      type: 8,  // APPLICATION_COMMAND_AUTOCOMPLETE_RESULT
      data: {
        choices: choices.map(c => ({
          name: c.name,
          value: c.value
        }))
      }
    };
  }
};

registry.register(InteractionType.ApplicationCommandAutocomplete, autocompleteHandler);
```

## Response builders

| Builder | Purpose | Response type |
|---------|------|-----------------|
| `reply()` | Send a new message | CHANNEL_MESSAGE_WITH_SOURCE (4) |
| `deferReply()` | Acknowledge now and reply later | DEFERRED_CHANNEL_MESSAGE_WITH_SOURCE (5) |
| `updateMessage()` | Edit an existing message | UPDATE_MESSAGE (7) |
| `deferUpdate()` | Defer a message edit | DEFERRED_UPDATE_MESSAGE (6) |
| `modal()` | Open a modal | MODAL (9) |
| `pong()` | Respond to a ping | PONG (1) |

## Example with an embedded message

```ts
const handler: ApplicationCommandHandler = {
  name: "info",
  description: "Shows bot information",
  handle: async (interaction) => {
    return createBuilder(interaction)
      .reply()
      .embeds([
        {
          title: "Hiyocord Bot",
          description: "Powered by Cloudflare Workers",
          color: 0x5865F2,
          fields: [
            {
              name: "Version",
              value: "1.0.0",
              inline: true
            },
            {
              name: "Uptime",
              value: "99.9%",
              inline: true
            }
          ],
          timestamp: new Date().toISOString(),
          footer: {
            text: "Hiyocord"
          }
        }
      ])
      .build();
  }
};
```

## Package details

- [Version and dependencies](https://github.com/hiyocord/hiyocord-packages/blob/master/packages/discord-interaction-client/package.json)
- GitHub Packages registry
