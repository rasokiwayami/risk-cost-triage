# risk-cost-triage

AIコーディングエージェント（Codex CLI・Claude Code など）が作業を広げすぎないようにするためのスキルです。

## できること

- 追加の対策・調査・検証を、失敗の頻度・損害・対策の負担から採用・見送り・観測待ちに分ける
- 作業中に見つけた不具合や指摘を「必須・重大・残件」に分け、完了条件の外の修正を残件として報告に回す
- レビュー指摘への修正の繰り返しや、修正が新しい不具合を生み続ける状態で作業を止める

## 使い方

1. このリポジトリをスキルのフォルダに置きます。

   ```bash
   # Codex CLI
   git clone https://github.com/rasokiwayami/risk-cost-triage ~/.codex/skills/risk-cost-triage
   # Claude Code
   git clone https://github.com/rasokiwayami/risk-cost-triage ~/.claude/skills/risk-cost-triage
   ```

2. 作業を始めるときに毎回使わせたい場合は、`AGENTS.md` や `CLAUDE.md` に [references/workflow-entry.md](references/workflow-entry.md) の参照文を書き足します。

## ライセンス

Apache-2.0。Anthropic のスキルをもとに改変しています。詳細は [NOTICE](NOTICE) を参照してください。
