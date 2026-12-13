# 4Y4T4-AIDD-Foundation
AI駆動開発基盤

[Claude Code](https://claude.com/claude-code) を使って「スペック駆動開発」を進めるためのテンプレートリポジトリです。
ドキュメント（何を作るか）→ 作業計画（今回何をするか）→ 実装 → 検証の流れを、Claude Code のスキル・コマンド・サブエージェントで支援します。

## 前提

- Claude Code がインストールされていること
- このリポジトリをテンプレートとして新しいリポジトリを作成すること

## まず読むもの

| ドキュメント | 内容 |
|---|---|
| [CLAUDE.md](CLAUDE.md) | 開発の基本原則・フロー、ディレクトリの役割、Git運用ルール（コミットメッセージ・AIによるGit操作）。**最初に必ず読んでください** |
| [docs/ideas/initial-requirements.md](docs/ideas/initial-requirements.md) | 壁打ちで作るアイデアメモのサンプル（TaskBoard）。`/setup-project` の入力になります |

## はじめ方

1. このテンプレートから新しいリポジトリを作成する
2. `docs/ideas/` にアイデアメモを置く（自分のプロダクトの内容に書き換える）
3. Claude Code で `/setup-project` を実行し、永続ドキュメントを1つずつ作成・承認する
4. `/add-feature [機能名]` で機能を実装する

各ステップの詳細は [CLAUDE.md の「開発プロセス」](CLAUDE.md#開発プロセス) を参照してください。

## ディレクトリ構成

```
.
├── CLAUDE.md          # プロジェクトメモリ（Claude Code が常に読み込む）
├── docs/              # 永続ドキュメント（/setup-project で作成）
│   └── ideas/         # 下書き・アイデアメモ
├── .steering/         # 作業単位のドキュメント（作業ごとに作成）
└── .claude/
    ├── settings.json  # Claude Code の権限設定
    ├── commands/      # スラッシュコマンド
    ├── skills/        # スキル（ドキュメント作成ガイドとテンプレート）
    └── agents/        # サブエージェント
```

`docs/` と `.steering/` に置くドキュメントの種類と役割は [CLAUDE.md の「ディレクトリ構造」](CLAUDE.md#ディレクトリ構造) を参照してください。

## Claude Code の拡張機能一覧

### コマンド（[.claude/commands/](.claude/commands/)）

| コマンド | 用途 |
|---|---|
| [`/setup-project`](.claude/commands/setup-project.md) | 初回セットアップ。6つの永続ドキュメントを対話的に作成する |
| [`/add-feature [機能名]`](.claude/commands/add-feature.md) | ステアリングファイルの作成から実装・検証までを自動で実行する |
| [`/review-docs [パス]`](.claude/commands/review-docs.md) | `doc-reviewer` サブエージェントでドキュメントを詳細レビューする |

### スキル（[.claude/skills/](.claude/skills/)）

会話の内容に応じて Claude Code が自動で読み込みます。

| スキル | 用途 | 作成するドキュメント |
|---|---|---|
| [prd-writing](.claude/skills/prd-writing/SKILL.md) | プロダクト要求定義書の作成・更新 | `docs/product-requirements.md` |
| [functional-design](.claude/skills/functional-design/SKILL.md) | 機能設計書の作成 | `docs/functional-design.md` |
| [architecture-design](.claude/skills/architecture-design/SKILL.md) | 技術仕様書の作成 | `docs/architecture.md` |
| [repository-structure](.claude/skills/repository-structure/SKILL.md) | リポジトリ構造定義書の作成 | `docs/repository-structure.md` |
| [development-guidelines](.claude/skills/development-guidelines/SKILL.md) | 開発ガイドラインの作成、実装時の規約参照 | `docs/development-guidelines.md` |
| [glossary-creation](.claude/skills/glossary-creation/SKILL.md) | 用語集の作成 | `docs/glossary.md` |
| [steering](.claude/skills/steering/SKILL.md) | 作業計画・実装・振り返り時のステアリングファイル管理 | `.steering/[YYYYMMDD]-[タスク名]/` |

### サブエージェント（[.claude/agents/](.claude/agents/)）

| エージェント | 用途 |
|---|---|
| [doc-reviewer](.claude/agents/doc-reviewer.md) | ドキュメントの品質を5つの観点で評価し、改善提案を行う |
| [implementation-validator](.claude/agents/implementation-validator.md) | 実装コードの品質とスペックとの整合性を検証する |

## Git運用

コミットメッセージ（絵文字コミット）、AIによるGit操作のルールは [CLAUDE.md の「Git運用ルール」](CLAUDE.md#git運用ルール) を参照してください。
