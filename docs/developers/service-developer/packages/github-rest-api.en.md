# @hiyocord/github-rest-api

A type-safe TypeScript client for the GitHub REST API.

## Overview

The client uses types generated from GitHub's official OpenAPI specification and follows the same pattern as the Discord REST API client.

## Features

- GitHub REST API types
- Automatic token authentication
- ESM and CommonJS support

## Installation

[Sign in to GitHub Packages](index.en.md#npm-login) and run the command in the directory containing your project's `package.json`.

```bash
npm install @hiyocord/github-rest-api
```

## Basic usage

```ts
import { getClient } from "@hiyocord/github-rest-api";

const github = getClient("YOUR_GITHUB_TOKEN");

// Fetch a repository
const { data: repo } = await github.GET("/repos/{owner}/{repo}", {
  params: {
    path: {
      owner: "hiyocord",
      repo: "hiyocord-nexus"
    }
  }
});

// Create an issue
const { data: issue } = await github.POST("/repos/{owner}/{repo}/issues", {
  params: {
    path: {
      owner: "hiyocord",
      repo: "hiyocord-nexus"
    }
  },
  body: {
    title: "New feature request",
    body: "Description of the feature"
  }
});
```

## Regenerate OpenAPI types

```bash
npm run openapi
```

Run this command in the package source directory to download the latest GitHub OpenAPI specification and regenerate `github-api-spec.gen.ts`.

## TODO

- Support GitHub App authentication
- Implement personal access token (PAT) support

## Package details

- Version v1.0.3
- Dependency `openapi-fetch@^0.15.0`
- GitHub Packages registry
- Generated file `github-api-spec.gen.ts` (5.7 MB)
