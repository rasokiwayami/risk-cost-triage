# risk-cost-triage

設計や追加対策を選ぶときに、失敗の損害と実装・運用の負担を比べるスキルです。たとえば原本を消す恐れがある同期処理なら、削除を避ける方法と復旧策を比べます。指定されたリンクを直すだけなら採点しません。

[判断手順](SKILL.md)では、調べれば採否が変わることだけを調べ、依頼の途中で見つけた問題を必須・重大・残件に分けます。[10件の例](references/decision-cases.md)で、どこまで直すかを確認できます。

## 導入

使う環境のコマンドを一つ選びます。すでに置いてある場合は、そのコピーを確認してください。

```sh
# Codex CLI
git clone https://github.com/rasokiwayami/risk-cost-triage ~/.codex/skills/risk-cost-triage

# Claude Code
git clone https://github.com/rasokiwayami/risk-cost-triage ~/.claude/skills/risk-cost-triage
```

共通指示から呼び出す場合は、`AGENTS.md` または `CLAUDE.md` に[参照文](references/workflow-entry.md)を使えます。

## ライセンス

[Apache-2.0](LICENSE)。Anthropicのスキルをもとに改変しています。詳細は[NOTICE](NOTICE)を参照してください。
