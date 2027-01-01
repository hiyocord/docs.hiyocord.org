# Hiyocord ドキュメント

Hiyocordでは、1つのDiscord Botに複数のサービスを追加できます。自分のCloudflareアカウントでは、**Nexus** がDiscordからの操作を受け取り、コマンドごとに担当の **サービス** に転送します。各サービスは独立したWorkerとして動き、**アップデーター** が個別にデプロイ・更新します。

[はじめに — Discordで最初のコマンドを試す](get-started/index.ja.md){ .md-button .md-button--primary }

[図で見るマイクロサービスの全体構成](architecture/index.ja.md){ .md-button }

初めての方は[必要なアカウントと権限](get-started/index.ja.md#requirements)を確認してください。途中で困ったときは、[症状別の確認方法](get-started/index.ja.md#troubleshooting)から該当する手順に戻れます。

## Hiyocordを使う

<div class="grid cards" markdown>

-   **[サービスの追加と設定](operations/index.ja.md)**

    GitHubのURLからサービスを追加し、APIキーや有効・無効の設定を変更します。

-   **[アップデートと復旧](operations/updates.ja.md)**

    更新が保留された理由を調べたり、自動更新を復旧したりできます。

-   **[独自ドメイン](operations/domains.ja.md)**

    Nexusやサービスに自分のドメインを割り当てます。

</div>

## サービスを開発する

[はじめてのコマンド](developers/service-developer/getting-started/index.ja.md)では、テンプレートから自分のサービスを作り、GitHub Releasesで配布します。

- [サービスの実装と配布](developers/service-developer/service-workers/index.ja.md)
- [Nexusの仕組みと権限](developers/service-developer/nexus/index.ja.md)
- [パッケージリファレンス](developers/service-developer/packages/index.ja.md)

## コントリビュートする

[Hiyocord本体の開発に参加する](developers/contributor/index.ja.md)には、変更するリポジトリとテスト手順を確認してください。ドキュメントの改善方法も紹介しています。
