---
name: generate-agents-md
description: プロジェクトを分析して AGENTS.md（AI コーディングエージェント向けの北極星ファイル）を生成・更新する。新規プロジェクト開始時、または構成・スタック・制約が大きく変わったときに使う。
---

# AGENTS.md 生成

このプロジェクトを分析して `AGENTS.md` を生成してください。

## 手順

### Step 1: プロジェクト構造を把握する

```bash
find . -maxdepth 4 \
  -not -path './.git/*' \
  -not -path './node_modules/*' \
  -not -path './.venv/*' \
  -not -path './target/*' \
  -not -path './dist/*' \
  -not -path './.next/*' \
  -type f | sort
```

### Step 2: マニフェストファイルを読む

存在するものだけ読む:

- `package.json` / `pyproject.toml` / `requirements.txt` / `Cargo.toml` / `go.mod`
- `README.md`
- 既存の `AGENTS.md`（実質的な内容が 10 行以上あれば上書き前に確認を取る）

### Step 3: 以下を特定する

| 項目 | 取得元 |
|------|--------|
| プロジェクト名・説明 | リポジトリ名 / `package.json` の name・description / README |
| テックスタック | マニフェスト（`react` → React、`three` → Three.js、`pyproject.toml` → Python、`Cargo.toml` → Rust、`go.mod` → Go、`Assets/` → Unity） |
| セットアップ・ビルド・テスト・lint コマンド | `package.json` scripts / Makefile / CI 設定 |
| 現在の状態 | `src/` にファイルあり → 実装開始済み、空 → 仕様書段階、`tests/` あり → テスト整備済み |
| 次のタスク | 最も優先度の高い未実装機能 |
| 制約 | 生成物ディレクトリ、秘密情報、テスト必須ルールなど |

### Step 4: AGENTS.md を生成する

**書くべきこと**（agents.md 標準 + このテンプレートの方針）:

- プロジェクト概要（1〜2 文）とスタック
- **コマンド**: セットアップ / ビルド / テスト / lint を**コピペで動く形**で
- **完了条件（Done when）**: 何が通れば「終わり」とみなすか
- 絶対守るべき制約（do-not ルール）
- ADR 駆動ワークフローとエージェント一覧（テンプレートの既定セクションを維持）
- Code Review Rules（レビュー時に必ず見る観点）

**書かないこと**:

- コードを読めば分かること（API 一覧、ファイルごとの説明）
- 言語の標準的な慣習
- 長い手順書 → `.agents/skills/` にスキルとして切り出し、参照だけ書く

**サイズ**: 200 行以内を目標にする。AI ツールは毎セッション先頭からこのファイルを読み込むため、長いほど遵守率が下がる。

テンプレート本文はリポジトリ直下の `AGENTS.md` の構造をそのまま使い、`{{...}}` プレースホルダーを実際の値に置き換える。

### Step 5: 品質チェック

- [ ] プレースホルダー `{{...}}` が残っていない
- [ ] コマンドが実際に存在する（`package.json` scripts 等と突き合わせた）
- [ ] 「現在の状態」がコードの実態と一致している（推測で書かない）
- [ ] 「次のステップ」が具体的（「実装」ではなく「XXX コンポーネントの実装」）
- [ ] 制約セクションに少なくとも 1 つの制約がある
- [ ] `Last Updated` が今日の日付になっている

### プロジェクト略称（エージェント名）の決定

- プロジェクト名の最初の 3〜4 文字を大文字に（例: `miro-like` → `@M3D`、`motion-agent` → `@MOTION`）
- ユーザーが指定した場合はそちらを優先
