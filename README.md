<div align="center">

# Skillchemy

**A curated collection of Agent Skills for any AI coding agent.**

Drop-in skills that give your agent repeatable, expert workflows,<br>
from software design and coding to marketing, e-commerce and research.

## Why Skillchemy

AI agents are capable, but without guidance they reinvent its method on every task, and results vary from one session to the next.

Skillchemy packages proven methods as Agent Skills: plain Markdown instructions, with optional references and scripts, that any agent supporting the `SKILL.md` format loads only when a task needs them. MIT-licensed, nothing to build or release: copy a folder and it works.

## Features

- 🧩 **Self-contained skills**: each skill is one folder under `skills/` with a `SKILL.md` and its own references, scripts or assets.
- 🤝 **Agent-agnostic**: standard `SKILL.md` folders work with Claude Code, Codex, OpenCode, Antigravity and other agents that read Agent Skills.
- 🎯 **Automatic triggering**: every skill's frontmatter `description` tells the agent when to use it, so you just describe your task.
- 🛠️ **Build your own**: includes tooling to create, validate, benchmark and package new skills (`skills/skill-creator/scripts/`).
- 🌐 **Wide coverage**: workflows span engineering, open-source publishing, web, ads, e-commerce, content and research.

## Quick start

You need an AI agent that supports Agent Skills (Claude Code, Codex, OpenCode, Antigravity...).

```sh
git clone https://github.com/axeldegouyon/skillchemy.git
cp -r skillchemy/skills/* <your-agent-skills-dir>/   # e.g. ~/.claude/skills
```

Copy the folders into the skills directory your agent reads (see its documentation). In a new session the skills are available and trigger on matching tasks.

## Contribution

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get involved.

## Security

If you discover a security vulnerability, please report it privately by following the instructions in [SECURITY.md](SECURITY.md).

## License

Skillchemy is distributed under the [MIT License](LICENSE).
