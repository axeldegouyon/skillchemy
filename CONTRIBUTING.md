# Contributing to Skillchemy

Thanks for your interest in improving Skillchemy! Bug reports, fixes, docs and ideas are all welcome.

## Ways to contribute

- **Report a bug**: open an [issue](https://github.com/axeldegouyon/skillchemy/issues) describing the prompt you used, what the skill did, and what you expected.
- **Suggest a skill or improvement**: open an issue describing the problem it solves before writing it, so we can agree on the approach.
- **Fix something**: issues labelled `good first issue` are a good place to start.

> Found a security issue? Please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development setup

You need an AI agent that supports Agent Skills (Claude Code, Codex, OpenCode, Antigravity...) and Python 3 with PyYAML (`pip install pyyaml`) for the skill-creator scripts.

```bash
git clone https://github.com/axeldegouyon/skillchemy.git
cd skillchemy
python3 skills/skill-creator/scripts/quick_validate.py skills/<skill-name>
```

## Making changes

1. Fork the repo and create a branch: `git checkout -b fix/short-description`.
2. Each skill lives in `skills/<name>/` with a `SKILL.md` (YAML frontmatter with `name` and `description`) and optional `references/`, `scripts/` or `assets/`.
3. Validate the skill with `quick_validate.py` and try it in at least one agent before pushing; keep instructions agent-agnostic (no tool names specific to a single agent unless the skill requires it).
4. Write clear, short commit messages.
5. Open a pull request saying which agent(s) you tested with, describing **what** changed and **why**, and link the related issue.

## License

By contributing, you agree that your contributions will be licensed under the [MIT](LICENSE) license.
