---
title: 技術スタック
description: OpenCode V2 プラグインの開発に用いる言語、開発ツールチェーン、パッケージ管理、依存関係と検証手段を記録する。
date: 2026-09-28
updated: 2026-12-15
---

## 言語

TypeScript。OpenCode V2 Plugin API が TypeScript / JavaScript を前提としているため、追加の言語ランタイムや FFI は持ち込まない。

## 開発ランタイム / ツールチェーン

現在は Deno を使用する。Deno 採用の目的は開発 DX であり、JSR への公開を目的としない。プラグイン本体（`src/`）には Deno 固有のランタイム API を持ち込まず、主に以下の開発・検証用途に利用する。

- dependency installation
- task runner
- TypeScript 実行
- type checking
- testing
- formatting
- linting

> [!NOTE]
> Deno の開発終了方針を受け、開発・検証環境は将来的に Deno から他ランタイム（Bun を移行候補）へ移行する予定である。移行後も TypeScript ソースをそのまま npm へ公開する配布方針は維持し、具体的な移行範囲や手順の検討は [Issue #23](https://github.com/wizaman/opencode-mcp-config-importer/issues/23) で管理する。

## Package manifest

`package.json` をパッケージメタデータの正本とする。管理対象は以下のとおり。

- `name`
- `version`
- `type`
- `exports`
- dependencies
- npm publish metadata

Deno は `package.json` を直接利用する。`deno.json` には Deno 固有の設定と開発タスクを置き、パッケージメタデータを二重管理しない。公開物の確認とバージョン運用の流れは [リリースフロー](./release-flow.md) に記録する。

## Package manager

Deno のパッケージ管理機能を使用する。OpenCode Plugin API 等の npm dependencies は通常の npm package として解決する。`deno.lock` をコミットし、CI と公開時の依存解決を固定する。

## Dependencies

runtime dependencies は最小化する。

`.mcp.json` と Codex MCP 設定の型検証には Valibot を使用する。ファイル単位で検証し、成功後に変数展開や opt-in などの方針を適用する。

Codex の `.codex/config.toml` 対応には TOML パーサーとして npm package の `smol-toml` を使用する。OpenCode の実行環境でも使う依存関係として `package.json` に置き、Deno の設定と二重管理しない。パーサーの出力に対する MCP 定義の検証は、既存の JSON 入力と同様にプラグイン側で行う。

## Testing

Deno 標準の test runner を使用し、`deno.json` で必要な権限を付けたタスクから実行する。

```bash
deno task test
```

変換ロジックは OpenCode 本体と分離し、純粋な unit test を中心にする。実接続のスモークテストは [手動動作確認](./manual-testing.md) に分け、単体テストや CI には含めない。

## Lint / Format / Check

Deno 標準ツールを使用し、`deno.json` に定義したタスクで型検査・lint・対象ファイルの整形確認を実行する。

```bash
deno task check
deno task lint
deno task fmt
```

独立した formatter / linter toolchain は、必要性が出るまで導入しない。
