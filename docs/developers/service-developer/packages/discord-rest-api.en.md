# @hiyocord/discord-rest-api

A type-safe TypeScript client for Discord REST API v10.

!!! note "Calling Discord from a Hiyocord service"
    Use the [Nexus Discord API proxy](../nexus/index.en.md#discord-api-proxy) and keep the bot token in Nexus. The direct API examples below apply to applications that manage their own bot token.

## Overview

The client uses types generated from Discord's official OpenAPI specification and handles bot token authentication.

## Features

- Discord API v10 type definitions
- Automatic bot token injection
- Type generation from OpenAPI

## Installation

[Sign in to GitHub Packages](index.en.md#npm-login) and run the command in your project's `package.json` directory.

```bash
npm install @hiyocord/discord-rest-api
```

## Basic usage

```ts
import { getClient } from "@hiyocord/discord-rest-api";

const discord = getClient("YOUR_BOT_TOKEN");

// Fetch a guild
const { data: guild } = await discord.GET("/guilds/{guild.id}", {
  params: { path: { "guild.id": "123456789" } }
});

// Send a message
const { data: message } = await discord.POST(
  "/channels/{channel.id}/messages",
  {
    params: { path: { "channel.id": "987654321" } },
    body: {
      content: "Hello from Hiyocord!"
    }
  }
);

// Register an application command
const { data: command } = await discord.POST(
  "/applications/{application.id}/commands",
  {
    params: { path: { "application.id": "your-app-id" } },
    body: {
      name: "ping",
      description: "Responds with pong",
      type: 1
    }
  }
);
```

## Regenerate OpenAPI types

```bash
npm run openapi
```

Run this command in the package source directory to download the latest Discord OpenAPI specification and regenerate `discord-api-spec.gen.ts`.

## TODO

- Implement rate limit handling

## Package details

- Version v2.2.1
- Dependency `openapi-fetch@^0.15.0`
- GitHub Packages registry
- Generated file `discord-api-spec.gen.ts` (575 KB)
