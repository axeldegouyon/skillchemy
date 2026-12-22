# Contributing to <Project>

Thanks for your interest in improving <Project>! Bug reports, fixes, docs and ideas are all welcome.

## Ways to contribute

- **Report a bug**: open an [issue](https://github.com/OWNER/REPO/issues) with steps to reproduce, expected vs. actual behaviour, and your environment.
- **Suggest a feature**: open an issue describing the problem it solves before writing code, so we can agree on the approach.
- **Fix something**: issues labelled `good first issue` are a good place to start.

> Found a security issue? Please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Development setup

<prerequisites, e.g. Node 20+, Python 3.11+>

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
<install command>
<test command>
```

## Making changes

1. Fork the repo and create a branch: `git checkout -b fix/short-description`.
2. Make your change, with tests for new behaviour.
3. Run `<test command>` and `<lint/format command>` before pushing.
4. Write clear commit messages (<Conventional Commits, if the history uses them>).
5. Open a pull request describing **what** changed and **why**, and link the related issue.

## Code style

<the formatter/linter actually configured: Prettier, ESLint, Ruff, Black, rustfmt, gofmt... and how to run it>

## License

By contributing, you agree that your contributions will be licensed under the [<License>](LICENSE) license.
