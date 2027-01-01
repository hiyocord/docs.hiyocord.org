# Request authentication

Each direction of communication uses a different verification key.

| Request | Public key used by the receiver |
| --- | --- |
| Discord → Nexus | Public Key from the Developer Portal (`DISCORD_PUBLIC_KEY`) |
| Nexus → service | `NEXUS_PUBLIC_KEY` configured by the updater |
| Service → Nexus Discord API proxy | Public key from the manifest identified by `X-Hiyocord-Manifest-Id` |

## Before you start

The [template](../getting-started/index.en.md) already verifies signatures in `packages/workers/src/index.ts`. When migrating an existing service, check the nexus-core version in both the service and its tests. The updater configures keys during installation. Keep private keys out of the repository.

## Verify requests from Nexus

Register the middleware before the Hono handler. Leave `/health` accessible for unsigned health checks from the updater.

```ts
import { nexusVerifyMiddleware } from "@hiyocord/hiyocord-nexus-core";

app.use("/interactions", nexusVerifyMiddleware);
app.post("/interactions", c => handler.fetch(c.req.raw, c.env, c.executionCtx));
```

In the other direction, the [Discord API proxy client](index.en.md#discord-api-proxy) signs requests with the service's private key.

## Migrate to nexus-core 0.9.0

The signed payload changed in 0.9.0. Use a compatible version of `@hiyocord/hiyocord-nexus-core` in your service, release scripts, and tests. When calling these functions directly, pass the actual request target as the third argument. A `Request` also works.

```ts
const target = { method, url };
const signedHeaders = await signRequest(algorithm, privateKey, target, headers, body);
const valid = await verifyRequest(algorithm, publicKey, target, signedHeaders, body);
```

The [signing implementation](https://github.com/hiyocord/hiyocord-nexus/blob/master/packages/hiyocord-nexus-core/src/authentication/public-key-sign.ts) joins the following lines with LF, appends a blank line, then adds the original body bytes. Header names use lowercase in this order. Missing values become empty strings.

```text
<METHOD> <host><pathname><search>
x-hiyocord-algorithm:<algorithm>
x-hiyocord-manifest-id:<service registration ID>
x-hiyocord-timestamp:<Unix timestamp in milliseconds>
x-signature-ed25519:<Discord signature>
x-signature-timestamp:<Discord timestamp>
```

Use an uppercase HTTP method. Include the host, path, and query string and omit the URL scheme. The signature goes in `X-Hiyocord-Signature`. Each request has its own signature. The SHA-256 digest in a release serves a separate purpose, detecting bundle corruption.

## Troubleshoot verification failures

- Check that the sender and receiver clocks are within 60 seconds of each other.
- Look for URL rewrites, reordered query parameters, or JSON reserialization after signing.
- Set the registration ID before signing proxy requests. The short distribution ID differs from the deployed `HIYOCORD_MANIFEST_ID`.
- If you changed keys in development, verify that the sender's private key and receiver's public key belong to the same pair. Keep private keys and tokens out of logs.
