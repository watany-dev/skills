# skills

Claude Code 用の Skill 置き場です。1 スキル = 1 ディレクトリで、各ディレクトリ直下に `SKILL.md` を配置しています。

## 収録スキル

| スキル | 説明 |
| --- | --- |
| [technical-writing-style](./technical-writing-style/SKILL.md) | 技術書「Agentic Coding」の執筆スタイルに従って文章を作成・レビューする |

## 使い方

利用したいスキルのディレクトリを、Claude Code のスキル読み込み先へ配置します。

```bash
# ユーザー全体で使う場合
cp -r technical-writing-style ~/.claude/skills/

# プロジェクト単位で使う場合
cp -r technical-writing-style /path/to/project/.claude/skills/
```

配置後に Claude Code を起動すると、`description` に合致する場面で自動的に読み込まれます。
