# Engrams Skills for Claude Code

Memory-powered skills that make AI workflows persistent. Research compounds across sessions, decisions survive context switches, code reviews remember past feedback.

Requires [Engrams](https://engrams.app) for persistent memory. Setup takes 30 seconds: [engrams.app/start](https://engrams.app/start)

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| [Research Assistant](research-assistant.md) | `/research` | Research that compounds. Findings survive across sessions and tools. |
| [Project Manager](project-manager.md) | `/pm` | Persistent project state. Tasks, decisions, and context across sessions. |
| [Code Reviewer](code-reviewer.md) | `/review` | Reviews that learn. Past feedback persists across PRs. |

## Install

```bash
# Install all skills
mkdir -p .claude/skills && for f in research-assistant.md project-manager.md code-reviewer.md; do curl -sL -o .claude/skills/$f https://raw.githubusercontent.com/gustavkall/engrams-skills/main/$f; done
```

Or install individually:
```bash
mkdir -p .claude/skills
curl -sL -o .claude/skills/research-assistant.md https://raw.githubusercontent.com/gustavkall/engrams-skills/main/research-assistant.md
```

## Create your own

Use [TEMPLATE.md](TEMPLATE.md) as a starting point. Skills are markdown files with frontmatter — drop them in `.claude/skills/` and they're available as slash commands.

## License

MIT
