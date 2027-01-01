# @hiyocord/tsconfig

TypeScript設定ファイルの共有パッケージです。

## 用途

- モノレポ全体で一貫したTypeScript設定を提供
- 環境別の設定（Node.js、Workers、Test）

## インストール

Node.jsとnpmが使えるTypeScriptプロジェクトを用意します。[GitHub Packagesにログイン](index.ja.md#npm-login)し、設定を使うプロジェクトの `package.json` と同じディレクトリで実行します。

```bash
npm install -D @hiyocord/tsconfig
```

## 設定ファイル

- `node/tsconfig.json` - Node.js環境用
- `shared/tsconfig.json` - 共通設定
- `test/tsconfig.json` - テスト環境用
- `workers/tsconfig.json` - Cloudflare Workers用

## 使用例

Node.js向けのプロジェクトでは、`tsconfig.json` に次のように指定します。既存の設定がある場合は `extends` の指定と競合しないか確認し、プロジェクト固有の `compilerOptions` は残してください。

```json
{
  "extends": "@hiyocord/tsconfig/node/tsconfig.json"
}
```
