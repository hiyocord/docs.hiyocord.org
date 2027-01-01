# @hiyocord/tsconfig

Shared TypeScript configuration files.

## Use cases

- Keep TypeScript settings consistent across a monorepo.
- Choose a configuration for Node.js, Cloudflare Workers, or tests.

## Installation

Prepare a TypeScript project with Node.js and npm. [Sign in to GitHub Packages](index.en.md#npm-login), then run this command in the directory containing the project's `package.json`.

```bash
npm install -D @hiyocord/tsconfig
```

## Configuration files

- `node/tsconfig.json` for Node.js
- `shared/tsconfig.json` for shared settings
- `test/tsconfig.json` for tests
- `workers/tsconfig.json` for Cloudflare Workers

## Example

For a Node.js project, add this setting to `tsconfig.json`. Check for conflicts with an existing `extends` entry and preserve project-specific `compilerOptions`.

```json
{
  "extends": "@hiyocord/tsconfig/node/tsconfig.json"
}
```
