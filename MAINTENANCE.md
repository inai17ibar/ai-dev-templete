# MAINTENANCE.md — このテンプレートの棚卸し方針

> **このリポジトリは「書いたら終わり」ではなく、定期的に棚卸しする前提で運用します。**
>
> AI コーディングツール（Claude Code / Codex / Copilot / Cursor …）の設定ファイルの形式・置き場所・推奨事項は
> 数ヶ月単位で変わります。前提モデルも入れ替わります（2026-09 時点: Claude Fable 5.1 / GPT-6 Astra）。
> 放置すると「古い形式のファイルが読み込まれない」「非推奨の書き方が新プロジェクトにコピーされ続ける」状態になるため、
> **このテンプレートから派生したプロジェクトの品質は、このテンプレート自体の鮮度に依存する**という認識で管理します。

---

## 棚卸しのタイミング

| トリガー | 何をするか |
|---------|-----------|
| **四半期ごと（3 月 / 6 月 / 9 月 / 12 月の初め）** | 下のチェックリストを一通り実施。`.github/workflows/inventory-reminder.yml` が Issue を自動作成する |
| **主要モデルのメジャーリリース**（Claude 6 系、GPT-7 系など） | プロンプト指針・推奨設定の変更点を調査し、CLAUDE.md / AGENTS.md に反映 |
| **ツールの設定ファイル形式が変わったとき**（ファイル名・ディレクトリ・frontmatter） | 旧形式を残さず移行。README のファイル一覧を更新 |
| **派生プロジェクトで同じ修正を 2 回した** | その修正をテンプレートに逆輸入する |

---

## 棚卸しチェックリスト

```
[ ] 各ツールの公式ドキュメントで「設定ファイルの置き場所・形式」に変更がないか確認
      - Claude Code: https://code.claude.com/docs/en/memory  /  /skills  /  /sub-agents
      - Codex:       https://developers.openai.com/codex/guides/agents-md  /  /codex/skills
      - Copilot:     https://docs.github.com/en/copilot (custom instructions / agents / skills)
      - AGENTS.md:   https://agents.md   Agent Skills: https://agentskills.io/specification
[ ] 最新モデルのプロンプト指針（"Prompting <model>" / "What's new" ページ）を読み、
    CLAUDE.md / AGENTS.md の「作業の進め方」に反映すべき差分がないか確認
[ ] 非推奨になった形式・ファイルを削除した（例: .claude/commands → .claude/skills）
[ ] AGENTS.md が 200 行以内、CLAUDE.md が 200 行以内
[ ] .github/agents/*.agent.md の frontmatter（tools / agents / user-invocable）が現行仕様で有効
[ ] .github/instructions/*.instructions.md の applyTo が有効
[ ] .claude/settings.json の permissions 記法が現行仕様で有効
[ ] .agents/skills/*/SKILL.md の frontmatter（name = ディレクトリ名、description）が仕様に適合
[ ] README のファイル一覧・ツール対応表が実体と一致
[ ] 派生プロジェクトから逆輸入すべき改善がないか確認
[ ] このファイルの「棚卸しログ」に記録し、AGENTS.md の Version を上げる
```

---

## 対応ツールと読み込まれるファイル（2026-09 時点）

| ファイル | Claude Code | Codex | Copilot (VS Code / CLI) | 備考 |
|---------|:-:|:-:|:-:|------|
| `AGENTS.md` | ○（`CLAUDE.md` から `@AGENTS.md` で取り込み） | ○ | ○ | 共通ルールはここに集約 |
| `CLAUDE.md` | ○ | – | ○ | Claude Code 固有の指示のみ |
| `.claude/settings.json` | ○ | – | – | 権限 / フック |
| `.claude/rules/*.md` | ○（`paths:` でパス限定） | – | – | Copilot の `.github/instructions/` と同じ役割 |
| `.claude/skills/<name>/SKILL.md` | ○ | – | ○ | `.agents/skills/` 本体を取り込む薄いラッパー |
| `.agents/skills/<name>/SKILL.md` | –（未対応） | ○ | ○ | **スキルの正本**（Agent Skills 標準） |
| `.github/copilot-instructions.md` | – | – | ○ | Copilot 固有の指示のみ |
| `.github/instructions/*.instructions.md` | – | – | ○ | `applyTo` でパス限定 |
| `.github/agents/*.agent.md` | – | – | ○ | カスタムエージェント |
| `.github/prompts/*.prompt.md` | – | – | ○（VS Code） | プロンプトショートカット |
| `ADR.md` | 参照 | 参照 | 参照 | 人間向け台帳 |

Claude Code が `.agents/skills/` を読まないため、スキルは `.agents/skills/` を正本にし、
`.claude/skills/` 側は `` !`cat .agents/skills/<name>/SKILL.md` `` で本体を取り込む構成にしている。
Claude Code が `.agents/skills/` を公式サポートしたら、ラッパーを削除して 1 箇所にまとめる（棚卸し項目）。

---

## 棚卸しログ

### 2026-09 — Claude Fable 5.1 / GPT-6 Astra 世代への更新

**調査結果（推奨事項の要点）**

- **指示ファイルは短く、検証可能に**（Anthropic / OpenAI 両社が同じ方向）
  - CLAUDE.md / AGENTS.md は 200 行以内。「これを消したら AI が間違えるか？」で残す行を決める
  - 「Format code properly」ではなく「2 スペースインデント」「`npm test` を commit 前に実行」のように具体的に
  - 手順や時々しか使わない知識は **スキル**（オンデマンド読込）へ。毎回読まれる本文を太らせない
  - Codex は AGENTS.md の合計 32 KiB で読込を打ち切る（`project_doc_max_bytes`）
- **検証手段を必ず与える**: テスト / ビルド / lint / スクリーンショット比較など「合否が機械的に出る」チェックを用意し、
  「完了と主張する前に実行して結果を示す」と書く（AGENTS.md に「完了条件」セクションを追加した理由）
- **探索 → 計画 → 実装** を分ける。大きな変更は Plan mode で計画を確認してから実装（両ツール共通の推奨）
- **AGENTS.md が事実上の共通標準**: Codex はネイティブ、Copilot も読む。Claude Code は `CLAUDE.md` から `@AGENTS.md` で取り込む方式が公式推奨
- **`.claude/commands/` はスキルに統合済み**: `.claude/skills/<name>/SKILL.md` に移行。
  スキル形式は **Agent Skills 標準**（agentskills.io: `name` はディレクトリ名と一致、`description` に「何をするか + いつ使うか」）。Codex は `.agents/skills/`、Copilot は `.github/skills` / `.claude/skills` / `.agents/skills` を読む
- **`.claude/rules/`**（パス限定ルール）と **`.claude/settings.json`**（権限）が Claude Code 側の標準的な整理手段
- **Claude Fable 5.1 の挙動差**: 長いツール呼び出し中のユーザー向け進捗報告が Fable 5 より減る → 「区切りごとに進捗を 1 行報告」を CLAUDE.md に明記。
  1M コンテキスト・adaptive thinking 常時オン・effort レベル（low〜max）が主要ノブ。強制 tool_choice は不可
- **GPT-6 Astra / Codex**: 1M コンテキスト、`reasoning_effort` は low〜max の 5 段階。AGENTS.md に「repo 構成 / 実行方法 / build・test・lint / 規約 / 制約 / Done の定義」を書くのが推奨。
  PR レビュー用の `## Code Review Rules` セクションを AGENTS.md に置くと Codex のレビューが従う

**このリポジトリに加えた変更**

- `Claude.md` → `CLAUDE.md` にリネーム（大文字小文字を区別する OS で読まれない問題を回避）し、`@AGENTS.md` 取り込み + Claude 固有指示のみに縮小
- `.claude/commands/` と `skills/` を統合し、正本を `.agents/skills/` に。`.claude/skills/` は薄いラッパー
- `.claude/settings.json`（秘密情報・生成物の保護）、`.claude/rules/testing.md`（パス限定ルールの例）、`.gitignore`（`CLAUDE.local.md` 等）を追加
- `AGENTS.md` に「コマンド」「完了条件」「Code Review Rules」セクションを追加、対応ツールに Codex / Devin を明記
- `MAINTENANCE.md`（このファイル）と四半期リマインダー用 workflow を追加

**参照したソース**

- https://code.claude.com/docs/en/best-practices — Best practices for Claude Code
- https://code.claude.com/docs/en/memory — CLAUDE.md / .claude/rules / AGENTS.md の取り込み
- https://code.claude.com/docs/en/skills — commands のスキル統合、置き場所
- https://code.claude.com/docs/en/sub-agents — サブエージェント
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1 — Prompting Claude Fable 5.1
- https://platform.claude.com/docs/en/models/fable-5-1/whats-new-fable-5-1 — What's new in Claude Fable 5.1
- https://developers.openai.com/codex/guides/agents-md — Codex の AGENTS.md 探索順序・サイズ上限
- https://developers.openai.com/codex/learn/best-practices — Codex best practices
- https://developers.openai.com/codex/skills — Codex のスキル置き場所
- https://openai.com/index/safety-overview-gpt-6-astra/ — GPT-6 Astra
- https://agents.md — AGENTS.md 標準
- https://agentskills.io/specification — Agent Skills 仕様
- https://docs.github.com/en/copilot/concepts/agents/about-agent-skills — Copilot のスキル置き場所
- https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions — Copilot が読む指示ファイル一覧

**次回（2026-12）に確認すること**

- Claude Code が `.agents/skills/` を読むようになったか（→ ラッパー削除）
- Claude Code の `.claude/rules/` の `paths:` frontmatter 記法（YAML リスト形式の不具合報告あり。現状はカンマ区切り 1 行で書く）
- Copilot の `.github/agents/*.agent.md` の frontmatter 仕様に変更がないか
