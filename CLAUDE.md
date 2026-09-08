@AGENTS.md

## Claude Code 固有の指示

このファイルは Claude Code が毎セッション先頭で読み込みます。
共通ルールは `AGENTS.md` に書き、ここには **Claude Code だけに関係すること** のみを書きます（200 行以内を維持）。

### 作業の進め方

- 実装前に **探索 → 計画 → 実装 → 検証** の順で進める。3 ファイル以上を触る変更は Plan mode（`Shift+Tab`）で計画を出してから着手する。
- 調査・大量のファイル読み込みは `Explore` サブエージェントに委譲し、メイン会話のコンテキストを汚さない。
- 「動いた」と主張する前に、AGENTS.md の **検証コマンド** を実行して結果（コマンドと出力）を示す。
- 長いツール呼び出し連鎖の途中でも、区切りごとに 1 行の進捗を報告する。
- 同じ指摘を 2 回受けたら、その内容を `AGENTS.md`（全ツール共通）か `.claude/rules/`（Claude Code のみ・パス限定）に追記する提案をする。

### スキル

| スキル | 用途 |
|--------|------|
| `/generate-agents-md` | プロジェクトを分析して `AGENTS.md` を生成・更新 |
| `/generate-adr` | ADR を `ADR.md` に対話式で追記 |

スキル本体は `.agents/skills/<name>/SKILL.md`（Agent Skills 標準の置き場所。Codex / Copilot も同じファイルを読む）。
`.claude/skills/` にあるのは本体を取り込む薄いラッパーなので、編集は `.agents/skills/` 側で行う。

### 設定ファイル

- `.claude/settings.json` — チーム共通の権限設定（生成物・秘密情報の読み書き禁止）
- `.claude/rules/` — パス限定ルール（例: `tests/**` 編集時のみ読み込まれるテスト規約）
- `CLAUDE.local.md` — 個人用メモ（`.gitignore` 済み。ローカル URL やテストデータなど）
