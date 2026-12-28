# Skills

My personal skills for Claude Code and other AI coding agents.

| Skill | What it does |
|---|---|
| [article-artifact](article-artifact/SKILL.md) | Builds a quiet, one-column HTML article that explains a branch, feature, PR or system |
| [explaining-in-plain-language](explaining-in-plain-language/SKILL.md) | Explains technical findings to non-technical readers without losing the cause or the caveats |
| [line-by-line-debugging](line-by-line-debugging/SKILL.md) | Traces a bug through the code, hop by hop, to the first line where the data goes wrong |
| [minimal-code](minimal-code/SKILL.md) | Keeps code changes to the smallest one that does what was asked |

## Install

Copy the skill folder you want into `~/.claude/skills/`:

```bash
git clone https://github.com/nyamkamunhjin/skills.git
mkdir -p ~/.claude/skills
cp -R skills/minimal-code ~/.claude/skills/
```
