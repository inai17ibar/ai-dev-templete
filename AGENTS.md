# AGENTS.md — {{PROJECT_NAME}} AI エージェント向けインデックス

> **このファイルは北極星（North Star）です。**
> AI コーディングエージェント（Claude Code / Codex / GitHub Copilot / Cursor / Devin など）はこのファイルを起点にプロジェクトを把握します。
> **このファイルを最初に読み、ここに書かれたルールと制約に従ってください。**
> 200 行以内を維持すること。長い手順は `.agents/skills/` に切り出す。

> [!IMPORTANT]
> **{{PROJECT_STATUS_NOTE}}**
> 例: このプロジェクトはプロトタイプ・スペック・ファースト段階です。
> {{EDIT_PHILOSOPHY}}
> 例: 既存ファイルの破壊的変更をいとわない。より良い設計を根本から再考することを優先します。

---

## 📋 プロジェクト概要

**{{PROJECT_NAME}}** は、{{PROJECT_DESCRIPTION}}

- **スタック**: {{TECH_STACK}}
- **テストアセット**: {{TEST_ASSETS（例: `sample.glb` — 動作確認用）}}
- **対象**: {{TARGET_AUDIENCE（例: 社内ツール / セミナー参加者 / 個人利用）}}

現在の状態：
- {{CURRENT_STATE_1（例: 仕様書の段階 / 実装済み）}}
- {{CURRENT_STATE_2（例: フロントエンド骨格は実装済み）}}
- **{{NEXT_TASK（例: バックエンド API 実装が次のタスク）}}**

---

## 🛠 コマンド

エージェントが推測せずにそのまま実行できる形で書く。

```sh
{{SETUP_COMMAND      例: npm ci}}
{{BUILD_COMMAND      例: npm run build}}
{{TEST_COMMAND       例: npm test -- --run}}
{{LINT_COMMAND       例: npm run lint && npm run typecheck}}
```

- 変更を加えたら**変更に関係するテストだけ**を先に回し、最後に全体を 1 回通す
- テストが失敗したら根本原因を直す。テストを削除・skip・緩和して通すのは禁止

## ✅ 完了条件（Done when）

タスクを「完了」と報告する前に、以下をすべて満たし、**実行したコマンドと出力を提示**すること。

- [ ] lint / typecheck / test が通っている
- [ ] 変更が要求されたスコープに収まっている（無関係なリファクタなし）
- [ ] 新しい振る舞いにはテストがある
- [ ] アーキテクチャ上の決定をしたなら `ADR.md` に記録した
- [ ] 「絶対守るべき制約」に違反していない

---

## 🔄 ADR 駆動設計

複雑なアーキテクチャ決定が必要な場合、以下のワークフローで進めます。

**ワークフロー**:
```
1. [LANE:explore]   — @Explore: コンテキスト調査（読み取り専用）
2. [LANE:plan]      — @Plan: 複数アプローチを比較・提示
3. ★ ADR 検討       — ADR.md に候補・決定・根拠を記載
4. ✓ ADR 承認       — ユーザーと確認して決定を固める
5. [LANE:implement] — @Implementer: 決定に基づき実装
6. [LANE:verify]    — @Verification: lint / build / test 実行
7. [LANE:review]    — @Reviewer: 品質・ADR 整合性チェック
```

**ADR.md の役割**: アーキテクチャ決定の候補と根拠を記録する台帳。詳細は `ADR.md` を参照。

---

## 🤖 エージェント

| エージェント | 用途 | 呼び出しタイミング |
|------------|------|----------------|
| `@Main` | 自律フルパイプライン（explore→plan→implement→verify→review） | 高レベルタスク・フィーチャー追加 |
| `@Plan` | 設計・ADR 複数案提示 → @Implementer にハンドオフ | アーキテクチャ決定が必要な際 |
| `@Explore` | 読み取り専用調査・Q&A | コード理解・質問 |
| `@Implementer` | 承認済み計画の実行（@Plan 経由のみ） | Plan 承認後 |
| `@Reviewer` | 品質・セキュリティ・ADR 監査 | 実装後 |
| `@Verification` | lint / build / test 実行 | 実装後の動作確認 |

定義は `.github/agents/*.agent.md`（Copilot はそのまま読み込む。Claude Code / Codex は文脈として参照し同じ役割で振る舞う）。

**スキル**（`.agents/skills/`）: `generate-agents-md`（このファイルの生成・更新）、`generate-adr`（ADR 追記）

**プロンプトショートカット**（`.github/prompts/`）: Plan Change / Implement Change / Verify Workspace

---

## 📌 次のステップ

1. **ADR.md を確認** — アーキテクチャ決定の方針が記載されています
2. **{{NEXT_STEP_2（例: 初期スキャフォルド開始 — `@Plan` に構成を相談）}}**
3. **{{NEXT_STEP_3（例: ADR.md に決定を記入）}}**
4. **実装開始** — `@Implementer` を通じて決定に基づき実装

---

## 🚫 絶対守るべき制約

- {{CONSTRAINT_1（例: `dist/` は生成物 — 直接編集禁止）}}
- {{CONSTRAINT_2（例: テストなしでの機能追加禁止）}}
- {{CONSTRAINT_3（例: 外部 API キーをコードに直書き禁止）}}
- 秘密情報（`.env`、鍵、トークン）を読み取らない・コミットしない・ログに出さない
- `git push --force` / 履歴の書き換え / `main` への直接 push をしない

---

## 🔍 Code Review Rules

レビュー（`@Reviewer`、Codex / Copilot の PR レビュー）で必ず確認する観点。フォーマットや lint の指摘は CI に任せる。

- **制約違反**: 上記「絶対守るべき制約」に触れていないか
- **ADR 整合性**: 既存 ADR の決定に反する変更は、新しい ADR なしに入れない
- **セキュリティ**: 入力検証・認可・秘密情報の扱い（OWASP Top 10）
- **テスト**: 新しい振る舞いにテストがあるか。テストを弱めて通していないか
- **スコープ**: 要求と無関係な変更が混ざっていないか

---

## 📚 参考

- エージェント定義: `.github/agents/`
- コーディング規約（Copilot がパス別に自動適用）: `.github/instructions/`
- Claude Code 用パス限定ルール: `.claude/rules/`
- スキル（手順書・ドメイン知識）: `.agents/skills/<name>/SKILL.md`
- アーキテクチャ決定: `ADR.md`
- このテンプレート自体の棚卸し方針: `MAINTENANCE.md`

---

**Last Updated**: {{DATE}}
**Version**: 3.0
