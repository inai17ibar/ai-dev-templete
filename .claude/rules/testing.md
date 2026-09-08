---
paths: tests/**
---

# テスト編集時のルール（Claude Code）

`tests/**` を編集するときだけ読み込まれます。内容は `.github/instructions/testing.instructions.md`（Copilot 用）と揃えてください。

- テストコマンド・フレームワーク・カバレッジ目標は `AGENTS.md` の「コマンド」セクションに従う
- タイミング依存の値や浮動小数の完全一致をアサートしない
- ビルド生成物ではなく `src/` から直接 import する
- flaky なテストを黙って skip しない（修正するか理由を書く）
- 実装の詳細ではなく観測可能な振る舞いをテストする
