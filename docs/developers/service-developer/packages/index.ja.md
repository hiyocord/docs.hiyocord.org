# Hiyocord Packages

Hiyocord Packagesは、Hiyocordエコシステムで使用される共有ライブラリとAPIラッパーのコレクションです。OpenAPI仕様から自動生成された型安全なクライアントと、Discord interaction処理のための高レベルユーティリティを提供します。

## GitHub Packagesにログインする {: #npm-login }

`@hiyocord` のパッケージをGitHub Packagesから取得する手順です。GitHubアカウントとnpmを用意します。配布済みのサービスをNexusに追加するだけなら、この作業は不要です。

1. GitHubの [Personal access tokens (classic)](https://github.com/settings/tokens) を開き、**Generate new token (classic)** を選びます。
2. 用途と有効期限を指定し、読み取り用の `read:packages` を選んでトークンを発行します。値は再表示できないので安全な場所に保存します。
3. 自分の開発環境で次のコマンドを実行します。ユーザー名にはGitHubのユーザー名、パスワードには発行したトークンを入力します。

    ```bash
    npm login --scope=@hiyocord --registry=https://npm.pkg.github.com --auth-type=legacy
    ```

4. `npm config get @hiyocord:registry` の結果が `https://npm.pkg.github.com` を指すことを確認し、作業中のプロジェクトで `npm install` を実行します。

401の場合はトークンの有効期限とログイン先、403の場合は `read:packages` と対象パッケージへのアクセス権を確認します。トークンの値をコマンド、リポジトリ、Issueに貼り付けないでください。

## パッケージ一覧

### [@hiyocord/tsconfig](tsconfig.ja.md)

TypeScript設定ファイルの共有パッケージです。モノレポ全体で一貫したTypeScript設定を提供します。

### [@hiyocord/wrangler-configurer](wrangler-configurer.ja.md)

Wrangler設定ファイルを生成するためのコマンドラインユーティリティです。環境固有の設定をバージョン管理から分離します。

### [@hiyocord/discord-rest-api](discord-rest-api.ja.md)

Discord REST API v10の型安全なTypeScriptクライアントです。公式OpenAPI仕様から自動生成された型定義を使用します。

### [@hiyocord/github-rest-api](github-rest-api.ja.md)

GitHub REST APIの型安全なTypeScriptクライアントです。GitHub OpenAPI仕様から自動生成された型定義を使用します。

### [@hiyocord/discord-interaction-client](discord-interaction-client.ja.md)

Discord bot interactionの処理とレスポンス構築のための高レベルクライアントです。ハンドラーレジストリと型安全なレスポンスビルダーを提供します。

## 共有ライブラリ本体をビルドする

パッケージを利用するだけなら、このセクションは省略できます。ライブラリを変更して動作確認する場合は、Gitでソースコードを取得します。

### 前提条件

- Node.js 22以上
- npm

### セットアップ

```bash
# リポジトリのクローン
git clone https://github.com/hiyocord/hiyocord-packages.git
cd hiyocord-packages

# 依存関係のインストール
npm install

# ビルド
npm run build

# フォーマットチェック
npm run lint

# フォーマットを自動修正する場合のみ実行します。作業中のファイルが変更されます
npm run fixlint
```

## モノレポ構造

```
hiyocord-packages/
├── packages/
│   ├── tsconfig/              # 共有TypeScript設定
│   ├── discord-rest-api/       # Discord APIクライアント
│   ├── github-rest-api/        # GitHub APIクライアント
│   └── discord-interaction-client/  # Interaction処理
├── package.json               # ワークスペース設定（workspaces）
└── .github/workflows/
    └── build_and_release.yml  # CI/CDパイプライン
```

!!! note
    リポジトリには`packages/rest-api-core`ディレクトリも存在しますが、ルートの`package.json`の`workspaces`には含まれておらず、他パッケージからも参照されていません。実質的に使用されていないため、このドキュメントの対象パッケージからは除外しています。

## ビルドシステム

すべてのパッケージはViteでビルドされます:

- **入力**: `src/index.ts`
- **出力**: `dist/` (ESM形式)
- **型定義**: `vite-plugin-dts`で自動生成
- **パス解決**: `vite-tsconfig-paths`でエイリアスサポート

## CI/CD

GitHub Actionsワークフロー:

1. **Buildジョブ**: すべてのパッケージをビルド
2. **Lintジョブ**: Prettierでコードフォーマットをチェック
3. **Testジョブ**: （未実装）
4. **Publishジョブ**: Changesetsでバージョン管理とGitHub Packagesへの公開

## パッケージ公開

すべてのパッケージはGitHub Packages Registryに公開されます:

```bash
# .npmrc設定
@hiyocord:registry=https://npm.pkg.github.com
```

## ベストプラクティス

### 1. 型安全性の活用

OpenAPI生成型を活用して、コンパイル時にAPIエラーを検出します:

```ts
// 型エラー: 存在しないパスパラメータ
await discord.GET("/guilds/{guild.id}", {
  params: { path: { invalid_param: "123" } }  // ❌ エラー
});

// 正しい使い方
await discord.GET("/guilds/{guild.id}", {
  params: { path: { "guild.id": "123" } }  // ✅ OK
});
```

### 2. ハンドラーの分離

各コマンドハンドラーを個別のファイルに分離します:

```ts
// handlers/ping.ts
export default {
  name: "ping",
  description: "Responds with pong",
  handle: async (c) => { /* ... */ }
} satisfies ApplicationCommandHandler;

// register.ts
import pingHandler from "./handlers/ping";
registry.register(InteractionType.ApplicationCommand, pingHandler);
```

### 3. エラーハンドリング

適切なエラーハンドリングを実装します:

```ts
const handler: ApplicationCommandHandler = {
  name: "data",
  description: "Fetches data",
  handle: async (interaction) => {
    try {
      const data = await fetchData();
      return createBuilder(interaction)
        .reply()
        .content(`Data: ${data}`)
        .build();
    } catch (error) {
      return createBuilder(interaction)
        .reply()
        .content("An error occurred while fetching data.")
        .flags(MessageFlags.Ephemeral)
        .build();
    }
  }
};
```

### 4. レスポンスビルダーの活用

ビルダーパターンで可読性の高いコードを書きます:

```ts
// ❌ 生のオブジェクト
return {
  type: 4,
  data: {
    content: "Hello",
    flags: 64
  }
};

// ✅ ビルダー使用
return createBuilder(interaction)
  .reply()
  .content("Hello")
  .flags(MessageFlags.Ephemeral)
  .build();
```

## トラブルシューティング

### GitHub Packagesからのインストールエラー

`.npmrc`ファイルに正しいレジストリ設定があることを確認してください:

```
@hiyocord:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

### OpenAPI型生成エラー

最新の`openapi-typescript`を使用していることを確認してください:

```bash
npm install -D openapi-typescript@latest
```

### ビルドエラー

依存関係を再インストールしてみてください:

```bash
npm run clean
rm -rf node_modules
npm install
npm run build
```

## リソース

- [openapi-fetch Documentation](https://openapi-ts.pages.dev/openapi-fetch/)
- [Discord API Types](https://discord-api-types.dev/)
- [Vite Plugin DTS](https://github.com/qmhc/vite-plugin-dts)
