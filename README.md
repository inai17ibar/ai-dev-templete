# ai-dev-template 使い方ガイド

AI コーディングエージェント（Claude Code / Codex / GitHub Copilot / Cursor）と協調して開発するためのプロジェクトテンプレートです。
このガイドを読めば、テンプレートの全機能を使いこなせます。

> [!NOTE]
> **このテンプレートは定期的に棚卸しします。** AI ツールの設定ファイル形式や推奨事項は数ヶ月単位で変わるため、
> 四半期ごと・主要モデルのリリースごとに見直す運用にしています。方針・チェックリスト・変更ログは [`MAINTENANCE.md`](MAINTENANCE.md) を参照。
> 最終棚卸し: **2026-09**（Claude Fable 5.1 / GPT-6 Astra 世代対応）

---

## 目次

1. [新プロジェクトの始め方](#1-新プロジェクトの始め方)
2. [初期セットアップ（最初の一回だけ）](#2-初期セットアップ最初の一回だけ)
3. [日常の使い方](#3-日常の使い方)
4. [Claude Code と GitHub Copilot の使い分け](#4-claude-code-と-github-copilot-の使い分け)
5. [エージェント早見表](#5-エージェント早見表)
6. [コマンド・ショートカット一覧](#6-コマンドショートカット一覧)
7. [よくある使い方パターン](#7-よくある使い方パターン)
8. [ファイル一覧と役割](#8-ファイル一覧と役割)
9. [テンプレートの棚卸し](#9-テンプレートの棚卸し)

---

## 1. 新プロジェクトの始め方

### Step 1: テンプレートをコピーする

```bash
cp -r /c/src/ai-dev-template /c/src/my-new-project
cd /c/src/my-new-project
rm -rf .git
git init
git add .
git commit -m "Initial commit from ai-dev-template"
```

### Step 2: AGENTS.md を自動生成する

Claude Code / Codex / Copilot のいずれかを開き、以下を実行します：

```
/generate-agents-md        # Claude Code
$generate-agents-md        # Codex（$ でスキルを呼び出す）
```

AI がプロジェクトを自動分析して `AGENTS.md` を生成します。
残った `{{PLACEHOLDER}}` は手動で埋めてください。

### Step 3: 残りのプレースホルダーを埋める

以下のファイルの `{{...}}` をすべてプロジェクトに合わせて書き換えます：

| ファイル | 主な変更箇所 |
|--------|------------|
| `AGENTS.md` | プロジェクト名・スタック・制約・次のタスク |
| `.github/copilot-instructions.md` | プロジェクト名・制約・ソース構成・検証コマンド |
| `.github/instructions/src-coding.instructions.md` | 命名規則・フォーマット・アーキテクチャパターン |
| `.github/instructions/testing.instructions.md` | テストコマンド・フレームワーク・カバレッジ目標 |
| `.github/agents/verification.agent.md` | lint/build/test の実際のコマンド |
| `.github/agents/implementer.agent.md` | 検証コマンド（self-correction ループ内） |
| `.claude/settings.json` | 保護したいディレクトリ・ファイル（`dist/` `.env` など）を実態に合わせる |
| `ADR.md` | ADR-001 の日付・決定者を実際の値に変更 |

### Step 4: 最初の ADR を記録する

重要な技術選定（フレームワーク・DB・言語など）を行ったら `/generate-adr` で記録します。
詳細は [ADR の使い方](#パターン3-アーキテクチャ決定を記録する) を参照。

---

## 2. 初期セットアップ（最初の一回だけ）

### ブラスト半径ゲートを設定する

`.github/agents/main.agent.md` の **Phase 2 — Plan** にある blast-radius gate を
プロジェクトの制約に合わせて書き換えます。

例（デフォルト）:
```
- Check AGENTS.md constraints — 違反があれば abort
- Plan touches > 10 files → pause and confirm
- Plan includes file deletion → pause and confirm
```

プロジェクト固有の追加例:
```
- dist/ を触るプランは即 abort
- DB マイグレーションを含むプランは必ず確認
- 認証系ファイルへの変更は必ず確認
```

### ドメインスキルを追加する（あれば）

`.agents/skills/` にプロジェクト固有の知識ファイルを追加すると、AI が必要なときだけ読み込んで正確な提案をできるようになります（毎回読まれる AGENTS.md を太らせずに済む）。

```
.agents/skills/
└── {ドメイン名}/
    └── SKILL.md   # frontmatter（name / description）+ 仕様・アルゴリズム・API 詳細
```

```markdown
---
name: 3dgs-rendering
description: 3D Gaussian Splatting のレンダリング仕様。シェーダー・ソート・タイル分割を実装・修正するときに使う。
---
（本文）
```

`name` はディレクトリ名と一致させ、`description` には「何をするか」と「いつ使うか」を両方書きます（AI はこの文だけを見て読み込むか決めます）。
Codex / Copilot はこのディレクトリを直接読みます。Claude Code にも見せたい場合は `.claude/skills/{ドメイン名}/SKILL.md` に
既存の `generate-adr` と同じ薄いラッパーを置いてください。

例: gaussian-splat プロジェクトでは `3dgs-rendering/SKILL.md` に
300 行のレンダリング仕様書を置き、AI がシェーダーの実装を正確に行えるようにしています。

---

## 3. 日常の使い方

### 何かを実装したいとき

**シンプルな変更**: そのまま Claude に頼む（@Main や @Plan は不要）

**複雑な変更**: 以下のどちらかを使う

```
# 方法A: フルオートで実装してもらう
@Main {やりたいこと}

# 方法B: まず計画を見てから実装する
@Plan {設計したいこと}
→ 計画を確認して承認
→ ハンドオフボタンで @Implementer に引き渡す
```

### コードについて質問したいとき

```
@Explore {知りたいこと}
例: @Explore ユーザー認証の処理はどのファイルで行っていますか？
```

`@Explore` は読み取り専用なのでファイルを変更しません。安心して何でも聞けます。

### テスト・ビルドを確認したいとき

```
@Verification {確認したい範囲}
例: @Verification src/api/ の変更が既存テストを壊していないか確認してください
```

### コードレビューしたいとき

```
@Reviewer {レビュー対象}
例: @Reviewer src/auth/ のセキュリティレビューをしてください
```

---

## 4. Claude Code と GitHub Copilot の使い分け

このテンプレートは **共通ルールを `AGENTS.md` に集約し、各ツール固有の設定はそのツールのディレクトリに置く**設計です。
どのツール単体でも使えますが、Claude Code（設計・分析）と Copilot（実装）を組み合わせると最も効果を発揮します。Codex も `AGENTS.md` と `.agents/skills/` をそのまま読みます。

### 担当する機能の範囲

```
このテンプレート
│
├── 全ツール共通
│   ├── AGENTS.md             ← 北極星。Codex / Copilot は直接、Claude Code は CLAUDE.md 経由で読む
│   ├── .agents/skills/       ← スキルの正本（Agent Skills 標準）。Codex / Copilot が直接読む
│   └── ADR.md                ← 人間と AI が共有する決定台帳
│
├── Claude Code が使う部分
│   ├── CLAUDE.md             ← @AGENTS.md を取り込み + Claude 固有の指示
│   ├── .claude/skills/       ← /generate-agents-md, /generate-adr（.agents/skills の本体を取り込む）
│   ├── .claude/rules/        ← パス限定ルール（tests/** 編集時のみ読まれる等）
│   └── .claude/settings.json ← 権限（.env 読取禁止、dist/ 編集禁止など）
│
└── GitHub Copilot が使う部分
    ├── .github/agents/       ← @Plan @Main など VS Code で実際に呼び出せる
    ├── .github/instructions/ ← src/** 編集中に自動適用されるコーディング規約
    ├── .github/prompts/      ← ワンクリックで実行できるプロンプト
    └── .github/copilot-instructions.md  ← Copilot 固有の指示
```

### 何が違うか

| 操作 | Claude Code | Codex | GitHub Copilot |
|---|---|---|---|
| `@Plan` と書く | 「Plan エージェントとして振る舞う」（文脈参照） | 同左 | VS Code で `plan.agent.md` が**実際にロードされて動く** |
| `generate-agents-md` スキル | ✅ `/generate-agents-md` | ✅ `$generate-agents-md` | ✅ 自動判定 / スキル一覧から |
| `.github/instructions/` | ❌（代わりに `.claude/rules/`） | ❌ | src/ 編集中に**自動で適用** |
| `AGENTS.md` | ✅ `CLAUDE.md` の `@AGENTS.md` 経由 | ✅ ネイティブ | ✅ ネイティブ |

ファイル別の対応表は [`MAINTENANCE.md`](MAINTENANCE.md#対応ツールと読み込まれるファイル2026-09-時点) にあります。

### 実用的な使い分け

**Claude Code（設計・分析フェーズ向き）**
- `/generate-agents-md` でプロジェクトを分析して AGENTS.md を生成
- `/generate-adr` でアーキテクチャ決定を記録
- 「この設計どう思う？」などの複雑な対話・相談

**GitHub Copilot（実装フェーズ向き）**
- VS Code の Copilot Chat で `@Main` `@Plan` などを呼び出す
- ファイルを編集するたびに `instructions/` が自動適用されコード品質が保たれる
- プロンプトショートカットで繰り返し作業を自動化

---

## 5. エージェント早見表

| エージェント | できること | できないこと | 典型的な使いどころ |
|------------|-----------|------------|-----------------|
| `@Main` | 探索→計画→実装→検証→レビューを自律実行 | — | 「〜機能を追加して」という高レベル指示 |
| `@Plan` | 実装計画の作成・比較・推奨 | コード編集 | 大きな変更の前に計画を立てる |
| `@Explore` | コード読み取り・説明・質問回答 | コード編集・実行 | 「〜はどこで処理してる？」という質問 |
| `@Implementer` | 承認済み計画の実装 | 計画の変更・スコープ外の変更 | @Plan のハンドオフ後に自動起動 |
| `@Verification` | lint / build / test の実行 | ソースコードの編集 | 変更後の動作確認 |
| `@Reviewer` | 品質・セキュリティ・ADR 整合性チェック | 新機能の実装 | 実装完了後のレビュー |

### レーンシグナルの読み方

エージェントが処理中に以下のシグナルを出力します：

```
▶ [LANE:explore]            → 探索フェーズ開始
✓ [LANE:explore:complete]   → 探索フェーズ完了
✗ [LANE:plan:blocked]       → 計画フェーズでブロック（制約違反など）
```

`✗` が出たら何かブロックされています。理由を読んで対処してください。

---

## 6. コマンド・ショートカット一覧

### Claude Code スラッシュコマンド

| コマンド | 何をする | いつ使う |
|--------|---------|---------|
| `/generate-agents-md` | プロジェクトを分析して AGENTS.md を生成・更新 | プロジェクト開始時、構成が大きく変わったとき |
| `/generate-adr` | ADR エントリを対話式で ADR.md に追記 | 技術的な決定をしたとき |

Codex では `$generate-agents-md` / `$generate-adr`、Copilot では会話内容から自動的に、同じスキルが呼ばれます。

### GitHub Copilot プロンプトショートカット（`.github/prompts/`）

VS Code で Copilot を使っている場合、以下のプロンプトがワンクリックで使えます：

| ショートカット | 何をする | いつ使う |
|-------------|---------|---------|
| **Plan Change** | 変更リクエストを実装計画に分解 | 実装前に計画を確認したいとき |
| **Implement Change** | @Main を使ってフルパイプライン実装 | 高レベルの変更依頼 |
| **Verify Workspace** | 最小スコープの検証を実行 | 変更後の動作確認 |

---

## 7. よくある使い方パターン

### パターン1: 新機能を追加する

```
1. @Explore で既存コードを把握
   → 「@Explore {新機能}に関係するモジュールを教えてください」

2. @Plan で実装計画を立てる
   → 「@Plan {機能名}の実装計画を立ててください」
   → 計画を確認・承認

3. ハンドオフボタンで @Implementer に引き渡す
   → 自動的に @Reviewer にもハンドオフされる

4. @Reviewer の指摘を確認して完了
```

または、すべて自動でやってもらいたい場合：

```
@Main {機能名}を追加してください。{要件の詳細}
```

---

### パターン2: バグを修正する

```
1. 症状を伝えて @Explore で原因を調査
   → 「@Explore {エラーメッセージ}の原因を探してください」

2. 原因が特定できたら直接修正を依頼
   → または @Plan でリスクを確認してから修正

3. @Verification で回帰テストを実行
   → 「@Verification 変更後のテストを実行してください」
```

---

### パターン3: アーキテクチャ決定を記録する

```
1. /generate-adr を実行
2. Claude に質問に答える:
   - どんな決定について記録しますか？
   - 検討した選択肢は？
   - 最終的にどれを選びましたか？
   - その理由は？
3. ADR が ADR.md に追記される
4. 制約に関わる決定は AGENTS.md の「🚫 絶対守るべき制約」にも反映される
```

**ADR を書くべきタイミング**:
- ✅ フレームワーク・DB・言語の選定
- ✅ アーキテクチャの分割方針（モノリス vs マイクロサービスなど）
- ✅ パフォーマンスとシンプルさのトレードオフ
- ✅ セキュリティ上の重要な制約
- ❌ 変数名・関数の内部ロジック（ADR 不要）
- ❌ バグ修正（ADR 不要）

---

### パターン4: プロジェクトの状況を AI に把握させる

```
# プロジェクトの構成が変わったとき
/generate-agents-md

# 「今どんな状態？」と聞きたいとき
@Explore AGENTS.md と最近の変更から現在の実装状況を教えてください
```

---

### パターン5: ドメイン知識をスキルとして追加する

AI に繰り返し同じ背景知識を説明している場合、`.agents/skills/` に書いておくと毎回説明しなくて済みます。

```
# ファイルを作成（frontmatter の name / description 必須）
.agents/skills/{ドメイン名}/SKILL.md

# Claude Code にも見せる場合はラッパーを追加
.claude/skills/{ドメイン名}/SKILL.md   ← 既存の generate-adr と同じ形式

# AGENTS.md の参考セクションにリンクを追記
## 📚 参考
- ドメイン知識は `.agents/skills/{ドメイン名}/SKILL.md` を参照
```

書く内容の例:
- API の仕様・エンドポイント一覧
- 独自のアルゴリズムや計算式
- 外部サービスとの連携方法
- ドメイン用語の定義

---

## 8. ファイル一覧と役割

```
ai-dev-template/
│
├── AGENTS.md                    ★ AI の北極星。最初に読まれる。概要・コマンド・完了条件・制約・レビュー観点を記載
├── ADR.md                       ★ アーキテクチャ決定の台帳。重要な技術選定を記録
├── CLAUDE.md                      Claude Code 用。@AGENTS.md を取り込み、Claude 固有の指示だけを追記
├── MAINTENANCE.md                 このテンプレート自体の棚卸し方針・チェックリスト・変更ログ
├── AGENTS_PROMPT.md               AI に貼り付けて AGENTS.md を生成するプロンプト（スキルが使えない環境向け）
│
├── .agents/skills/              ★ スキルの正本（Agent Skills 標準。Codex / Copilot が直接読む）
│   ├── generate-agents-md/SKILL.md
│   └── generate-adr/SKILL.md
│
├── .claude/
│   ├── skills/                  Claude Code 用ラッパー（.agents/skills の本体を取り込む）
│   │   ├── generate-agents-md/SKILL.md
│   │   └── generate-adr/SKILL.md
│   ├── rules/testing.md         パス限定ルールの例（tests/** 編集時のみ読み込まれる）
│   └── settings.json            権限設定（.env 読取禁止、dist/ 編集禁止、force push 禁止）
│
├── .github/
│   ├── copilot-instructions.md  GitHub Copilot へのグローバル指示（制約・構成を記載）
│   │
│   ├── agents/                  ★ エージェント定義（Claude & Copilot 両対応）
│   │   ├── main.agent.md        @Main: 自律フルパイプライン
│   │   ├── explore.agent.md     @Explore: 読み取り専用調査
│   │   ├── plan.agent.md        @Plan: 計画策定
│   │   ├── implementer.agent.md @Implementer: 実装（Plan 経由）
│   │   ├── verification.agent.md @Verification: lint/build/test
│   │   └── reviewer.agent.md    @Reviewer: 品質・セキュリティ監査
│   │
│   ├── instructions/            ★ コーディング規約（IDE が自動読み込み）
│   │   ├── src-coding.instructions.md  src/** に適用されるスタイルガイド
│   │   └── testing.instructions.md     tests/** に適用されるテスト規約
│   │
│   ├── prompts/                 プロンプトショートカット（Copilot でワンクリック実行）
│   │   ├── plan-change.prompt.md
│   │   ├── implement-change.prompt.md
│   │   └── verify-workspace.prompt.md
│   │
│   └── workflows/inventory-reminder.yml  四半期ごとに棚卸し Issue を自動作成
│
└── .gitignore                   CLAUDE.local.md など個人用ローカル設定を除外
```

### ★ マークのファイルは特に重要

| ファイル | 誰が読む | いつ更新する |
|--------|---------|-----------|
| `AGENTS.md` | すべての AI ツール（毎回） | 構成変更・制約追加のたびに |
| `ADR.md` | AI ツール・人間 | 技術的決定のたびに（`/generate-adr`） |
| `.github/agents/` | Copilot（Claude / Codex は文脈参照） | セットアップ時・エージェント動作を変えたいとき |
| `.github/instructions/` | Copilot（自動） | コーディング規約を変えたいとき |
| `.agents/skills/` | AI ツール（関連タスク時にオンデマンド） | ドメイン知識・手順を追加したいとき |
| `MAINTENANCE.md` | 人間（テンプレート管理者） | 四半期ごと・主要モデルリリースごと |

---

## よくある質問

**Q: `@Main` と直接 Claude に頼む違いは？**
A: `@Main` は必ず explore → plan → implement → verify → review の順に進み、各フェーズでブラスト半径チェックを行います。重要な変更には `@Main` を使うと安全です。小さな変更は直接頼んでも構いません。

**Q: `@Implementer` を直接呼ぶことはできる？**
A: できますが推奨しません。`@Implementer` は「承認済みの計画を実行する」役割なので、計画なしに呼ぶとスコープが曖昧になります。`@Plan` → ハンドオフ という流れが基本です。

**Q: スキルはいつ追加するべき？**
A: AI に同じ背景説明を 2〜3 回以上している場合がサイン。その知識を `.agents/skills/{topic}/SKILL.md` に書いて `AGENTS.md` に参照先を追記すると、以降は説明不要になります。

**Q: ADR は毎回書く必要がある？**
A: 「なぜこうしたのか」を 6 ヶ月後に説明できるかどうかが判断基準です。技術スタックの選定や大きなアーキテクチャ判断は記録し、バグ修正や細かい実装詳細は不要です。

**Q: AGENTS.md と CLAUDE.md の両方に同じことを書く必要がある？**
A: いいえ。共通ルールは `AGENTS.md` だけに書きます。`CLAUDE.md` は先頭の `@AGENTS.md` で取り込んでいるので、Claude Code 固有のこと（Plan mode の使い方、サブエージェント委譲など）だけを追記してください。

---

## 9. テンプレートの棚卸し

AI ツールの設定ファイルは陳腐化が早いため、このテンプレートは **四半期ごと（3/6/9/12 月）と主要モデルのリリース時** に棚卸しします。

- 方針・チェックリスト・対応ツール表・変更ログ: [`MAINTENANCE.md`](MAINTENANCE.md)
- リマインダー: `.github/workflows/inventory-reminder.yml` が四半期の初めに Issue を作成します（`workflow_dispatch` で手動実行も可）
- 派生プロジェクトで同じ修正を 2 回したら、テンプレートに逆輸入してください
