---
name: "open-source-kit"
description: "Make a repo open-source ready: create CONTRIBUTING.md, SECURITY.md and LICENSE if missing, and create or refresh a polished GitHub-style README.md from the actual project."
---

# Open Source Kit

Turn the current project into a repo that looks credible on GitHub: four community files, all grounded in what the project actually is.

The job is: **create the three policy files only if they are missing, and always create or refresh the README**. Never overwrite an existing CONTRIBUTING, SECURITY or LICENSE file: those are often legal or team decisions, and someone wrote them on purpose.

## The one rule that matters most

Everything you write must come from the project itself: its manifests, code, scripts, CI and existing docs. Do not invent features, commands, URLs, emails, version numbers or badges. A README that promises things the code doesn't do, or shows a badge that renders as "not found", is worse than a plain one. When a fact you need is missing, write a clearly marked placeholder (`<!-- TODO: ... -->`) and list it in your final report, so the user can fill it in.

## Step 1: Inspect the project

Read before writing. Gather:

- **Identity**: name, one-line description, version, author, homepage. Look in `package.json`, `pyproject.toml` / `setup.cfg` / `setup.py`, `Cargo.toml`, `go.mod`, `composer.json`, `pom.xml` / `build.gradle`, `*.csproj`, `Gemfile` / `*.gemspec`, `pubspec.yaml`, `mix.exs`.
- **GitHub coordinates**: `git remote get-url origin`, parsed into `OWNER/REPO`. Badges and links depend on this. If there is no remote, check the manifest's `repository` field; failing that, use `OWNER/REPO` placeholders and report it.
- **Is it published?** `"private": true` in package.json, or no publishing config, means no registry badge.
- **Commands**: install, build, test, lint, run. Take them from manifest scripts, `Makefile`, `justfile`, `Taskfile`, CI workflows. These feed both the Quick start and CONTRIBUTING.
- **CI**: `.github/workflows/*.yml`. Note the file name and workflow purpose for the CI badge.
- **Features**: skim the entry points, public API, CLI help, routes or modules to understand what the project really does. The existing README and docstrings help, but verify against code.
- **Docs**: `docs/` folder, a docs site URL (manifest `homepage`, `mkdocs.yml`, `docusaurus.config.*`, GitHub Pages), wiki, `CHANGELOG.md`, `examples/`.
- **Visuals**: a logo or banner in the repo (`logo.*`, `assets/`, `.github/`, `docs/img/`). Use it in the header if it exists; never link an external image you can't verify.
- **Existing community files**: GitHub recognises them in the repo root, `.github/` and `docs/`, in any case and with or without `.md` / `.txt`. Also treat `COPYING` and `LICENCE` as an existing license.

## Step 2: LICENSE (only if missing)

1. **Choose the license.**
   - If a manifest declares one (`license` field, classifiers), use that SPDX id: the project already decided.
   - Otherwise this is the owner's legal call, so ask the user once, offering MIT (permissive, simplest), Apache-2.0 (permissive, with a patent grant) and GPL-3.0 (copyleft). If no one is there to answer, use MIT and say so prominently in the report.
2. **Copyright holder and year**: manifest author → `git config user.name` → ask/placeholder. Year = current year.
3. **Use the exact canonical text.** License text is legal text, so never write it from memory or paraphrase it. Get it from GitHub's licenses API, then fill in year and holder:
   ```bash
   gh api /licenses/mit --jq .body        # or: curl -s https://api.github.com/licenses/mit | jq -r .body
   ```
   Replace `year` / `fullname` (MIT, BSD) or the equivalent markers. Apache-2.0 and GPL texts are used as-is (no holder in the body). If the API is unreachable and the license is MIT, the text below is canonical; for anything else, stop and tell the user you couldn't fetch it rather than guessing.
4. If a manifest's `license` field is missing or disagrees with the file, mention it in the report; don't silently edit manifests.

Canonical MIT text (fallback only):

```
MIT License

Copyright (c) [`year`] [`name`]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Step 3: CONTRIBUTING.md (only if missing)

Short, practical, and specific to this project. A contributor should be able to go from clone to green tests by copy-pasting. Use the real commands found in Step 1; omit a section rather than fill it with generic advice.

````markdown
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
````

Check the commit history (`git log --oneline -20`) before recommending a commit convention: match what the project does.

## Step 4: SECURITY.md (only if missing)

````markdown
# Security Policy

## Supported versions

| Version | Supported          |
| ------- | ------------------ |
| <current major/minor>.x | :white_check_mark: |
| < <current>   | :x:                |

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Report them privately through [GitHub Security Advisories](https://github.com/OWNER/REPO/security/advisories/new)<, or by email to <security contact> if one exists>.

Please include:

- a description of the issue and its impact,
- steps to reproduce or a proof of concept,
- affected versions and configuration.

We aim to acknowledge reports within <3 business days> and to keep you informed until a fix is released. Once resolved, we'll credit you in the release notes unless you prefer to stay anonymous.
````

Notes:
- Only include an email address you found in the project (manifest, existing docs). Never invent `security@domain`.
- Private vulnerability reporting must be enabled in the repo settings (Settings → Code security → Private vulnerability reporting). Remind the user in the report.
- Before 1.0, or with no releases, a single row "latest release / `main` → supported" is more honest than a version table.
- Response times are commitments the maintainer makes; use a placeholder or soft wording ("we aim to"), and flag it in the report.

## Step 5: README.md (create or update)

### If a README already exists

Refresh it, don't erase it. Read it fully first. Keep every piece of real information (API reference, configuration tables, FAQ, acknowledgements, sponsors, screenshots) and move it into the structure below; sections that don't map cleanly stay as extra sections after Quick start or before License. Remove only what's stale or contradicted by the code, and say what you removed. If the existing README is very long and reference-heavy, keep the README to the structure below and suggest moving the reference material to `docs/`, rather than doing it unasked.

### Structure

Keep it scannable: someone should understand what the project is and how to try it within 30 seconds. Follow this template's section order, headings and formatting exactly. Replace every `<...>` with facts from the project, and leave the HTML comments out of the final file.

````markdown
<div align="center">

<img src="path/to/logo.svg" alt="<Project> logo" width="120">   <!-- only if a logo exists in the repo -->

# <Project>

**<Tagline: one line, what it is and its payoff, no buzzwords.>**

<Description, first line: what the user gets,><br>
<second line: how it works or what else it covers.>

<CI badge>
<version badge>
<license badge>

[Quick start](#quick-start) · [Documentation](#documentation) · [Contributing](CONTRIBUTING.md)

</div>

> [!IMPORTANT]   <!-- only if the project is not production-ready -->
> <Project> is in early development and not ready for production. <What works today or what is still being built, with a link to the roadmap or backlog if the repo has one.>

## Why <Project>

<Paragraph 1, 1–2 sentences: who has the problem, what they need, and why existing options fall short.>

<Paragraph 2, 1–2 sentences: what this project does differently, its license, and how it runs or installs. Concrete over grand.>

## Features

- <emoji> **<Feature>**: <one line of benefit, with the concrete detail that makes it credible>.
- <emoji> **<Feature>**: <...>.
- ... (4–8 items, each backed by real code)

## Quick start

You need <prerequisites in one sentence: runtime or tools with versions, minimum hardware if it matters>.

```sh
<clone or install>
<configure, with a short trailing comment if the user must edit something>
<start or run>
```

<What the user sees now: the local URL, the output or the first result.> The [<guide name>](docs/<guide>.md) covers <the next things they will need, such as configuration or deployment>.

## Documentation

For more information about the project, refer to the [README.md](docs/README.md).

## Contribution

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get involved.

## Security

If you discover a security vulnerability, please report it privately by following the instructions in [SECURITY.md](SECURITY.md).

## License

<Project> is distributed under the [<License name, e.g. MIT License>](LICENSE).
````

### Writing guidance

- **Tagline**: one sentence, under ~12 words, what it is plus the payoff. "Type-safe environment variables for Node, validated at startup" beats "A blazing-fast, next-generation config solution".
- **Description**: two short lines under the tagline, joined by `<br>`, in plain words. They expand the tagline rather than repeat it.
- **Status callout**: keep the `> [!IMPORTANT]` block only when the project really is early (the existing README says so, there is no release yet, or listed features are unfinished). Drop it entirely for a stable project. If Features lists anything not built yet, the callout must say so.
- **Why**: two short paragraphs, the problem and then the answer. Tell the problem honestly. If you can't tell why the project exists from the code and docs, write a short neutral version and flag it for the user to sharpen; they know the motivation, you don't.
- **Features**: benefits stated plainly, each traceable to something in the code. 4–8 bullets, fewer if the project is small. Start each bullet with one emoji that fits the feature, a different one each time, then the bold name, a colon and the benefit. No emoji anywhere else in the README.
- **Quick start**: one sentence of prerequisites, one `sh` block from nothing to running, then one or two sentences on the result and where to read next. Under ~15 lines of code total. For a library or CLI, add a second block with the smallest example that produces a visible result. Copy the commands, ports, import path, CLI name and function names from the project so the snippet actually runs. Drop the guide link if no such guide exists.
- **Documentation**: one sentence with one link, to `docs/README.md` when it exists. Otherwise point the same sentence at the docs site or the `docs/` folder. Only real links. If there are no docs yet, link to the most useful existing thing (`examples/`, the API source, the CLI `--help`) and flag that docs are missing.
- Use HTML only for the centered header, including its `<br>` (GitHub sanitises most other HTML). No horizontal rules between sections. Leave a blank line after `<div align="center">` and before `</div>` so the Markdown inside renders.
- Relative links (`LICENSE`, `CONTRIBUTING.md`, `docs/`) so they work on forks and branches.

### Badges

Include only badges that will render with real data. Aim for three: CI, one version badge (the registry version if the package is published, otherwise the language version), and the license. Put each on its own line in the Markdown source; GitHub renders them side by side. Use this order:

| Badge | Markdown | Include when |
|---|---|---|
| CI | `[![CI](https://github.com/OWNER/REPO/actions/workflows/FILE.yml/badge.svg)](https://github.com/OWNER/REPO/actions/workflows/FILE.yml)` | a workflow file exists (use the real file name) |
| npm | `[![npm](https://img.shields.io/npm/v/PKG.svg)](https://www.npmjs.com/package/PKG)` | package.json, not private |
| PyPI | `[![PyPI](https://img.shields.io/pypi/v/PKG.svg)](https://pypi.org/project/PKG/)` | Python package with a name |
| crates.io | `[![crates.io](https://img.shields.io/crates/v/PKG.svg)](https://crates.io/crates/PKG)` | Cargo.toml, `publish` not false |
| Go library | `[![Go Reference](https://pkg.go.dev/badge/MODULE.svg)](https://pkg.go.dev/MODULE)` | go.mod with a public module path, meant to be imported |
| Go version | `[![Go version](https://img.shields.io/github/go-mod/go-version/OWNER/REPO)](go.mod)` | go.mod in the repo root, for an app or service |
| License | `[![License: X](https://img.shields.io/badge/license-X-blue.svg)](LICENSE)` | always (static badge, works even for private repos) |

CI, Go version and registry badges only render publicly once the repo is public; that's expected if the user is preparing a private repo for release. Escape `-` as `--` inside static shields.io badge text (e.g. `Apache--2.0`). Registry badges may show "not found" until the first release; mention that in the report rather than dropping them, if the package is clearly meant to be published.

## Step 6: Report

Finish with a short summary the user can act on:

- A table of the four files: **created / updated / skipped (already existed)**, with the path.
- The license chosen and why (from manifest, user's choice, or MIT default).
- Every placeholder left (`TODO`) and what's needed to fill it.
- Follow-ups worth doing: enable private vulnerability reporting, add repo description and topics on GitHub, add a `license` field to the manifest, publish docs.

Don't commit or push unless the user asks.
