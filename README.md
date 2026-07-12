# react-hands-on
A hands-on React tutorial repository to master the basics.

## 動作確認環境

このリポジトリのセットアップ手順は以下の環境で動作確認しています。

| 項目 | 値 |
|---|---|
| OS | Ubuntu 26.04 LTS (Resolute Raccoon) |
| アーキテクチャ | x86_64 |
| CPU | AMD Ryzen 7 7735HS with Radeon Graphics |
| メモリ | 25GiB |
| モニタ | 5120x2880 (HDMI接続) |

## 環境設定

開発を始める前に、以下のツールを導入してください。

| No | Tool | Version | Installation | Description |
|----|------|---------|--------------|-------------|
| 1  | task | >=3.52.0 | [Install guide](https://taskfile.dev/docs/installation) | `Taskfile.yml` に定義されたタスクを実行するためのタスクランナー |
| 2  | Node.js / npm | Node.js >=22 | [Install guide](https://nodejs.org/ja/download) | commitlintなど開発ツールの実行に使用 |
| 3  | pnpm | Latest | [Install guide](https://pnpm.io/installation) | パッケージマネージャ |

導入後、以下を実行してください。

```bash
npm install
```

`npm install` 実行時に`lefthook install`が自動実行され、commitメッセージ検証フックが有効化さる。各自で `npx lefthook install` 実行は不要。

commitメッセージは `<type>(<scope>): <subject> (#<issue番号>)` 形式(1行)で記述してください。
例: `feat: READMEに環境設定セクションを追加 (#5)`
