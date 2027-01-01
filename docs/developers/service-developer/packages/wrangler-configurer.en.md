# @hiyocord/wrangler-configurer

A command-line tool for generating Wrangler configuration files.

## Overview

The tool merges `wrangler.config.ts` with environment variables and writes `wrangler.jsonc`. This keeps environment-specific settings such as binding IDs out of version control and lets users deploy the same code in different accounts.

## Features

- Type-safe configuration in TypeScript
- Environment variable overrides
- Automatic Wrangler configuration generation

## Installation

Install Node.js and npm. Run this command in the directory containing the Worker's `package.json`. Back up or commit any existing `wrangler.jsonc` before generating a new one. The [service template](../getting-started/index.en.md) includes its own configuration, so you can try the sample without this tool.

```bash
npm install -D @hiyocord/wrangler-configurer
```

## Usage

Create `wrangler.config.ts` at the project root.

```ts
// wrangler.config.ts
import type { WranglerConfigurerOptions } from '@hiyocord/wrangler-configurer'

export default {
  params: {
    name: "my-worker",
    main: "./src/index.ts",
    compatibility_date: "2025-10-08",
    compatibility_flags: ["nodejs_compat"],
    observability: {
      enabled: true,
      logs: {
        enabled: true,
        head_sampling_rate: 1,
        persist: true,
        invocation_logs: true
      }
    }
  }
} satisfies WranglerConfigurerOptions
```

Run `wrangler-configurer` to generate `wrangler.jsonc`.

```bash
npx wrangler-configurer
```

Open the generated file and verify the Worker name and the entry point in `main`. This step only generates configuration. It does not deploy to Cloudflare.

## Override settings with environment variables

Set `VITE_WRANGLER_ARGS` to a JSON string to override configuration at build time.

```bash
export VITE_WRANGLER_ARGS='{"kv_namespaces":[{"binding":"KV","id":"your-kv-id"}]}'
npx wrangler-configurer
```

## Hiyocord Nexus example

```ts
// wrangler.config.ts
import type { WranglerConfigurerOptions } from '@hiyocord/wrangler-configurer'

export default {
  params: {
    name: "hiyocord-nexus",
    main: "./src/index.ts",
    compatibility_date: "2025-10-08",
    compatibility_flags: ["nodejs_compat"],
    preview_urls: true,
    workers_dev: false,
    observability: {
      enabled: true
    },
    upload_source_maps: true,
    kv_namespaces: [{
      binding: "KV",
      id: process.env["HIYOCORD_NEXUS_KV_ID"]
    }]
  }
} satisfies WranglerConfigurerOptions
```

Pass the KV namespace ID through an environment variable.

```bash
export HIYOCORD_NEXUS_KV_ID="your-kv-namespace-id"
npx wrangler-configurer
wrangler deploy
```

## Benefits

- Keep environment-specific values such as binding IDs out of Git.
- Catch configuration errors at compile time with TypeScript.
- Share a template that users can deploy to their own accounts.

## Package details

- Version v1.0.1
- Peer dependency `wrangler@^4.43.0`
- npm registry
- [Source repository](https://github.com/hiyocord/wrangler-configurer)
