# README.md

## If a README already exists

Refresh it, don't erase it. Read it fully first. Keep every piece of real information (API reference, configuration tables, FAQ, acknowledgements, sponsors, screenshots) and move it into the structure below; sections that don't map cleanly stay as extra sections after Quick start or before License. Remove only what's stale or contradicted by the code, and say what you removed. If the existing README is very long and reference-heavy, keep the README to the structure below and suggest moving the reference material to `docs/`, rather than doing it unasked.

## Structure

Keep it scannable: someone should understand what the project is and how to try it within 30 seconds. Follow this template's section order, headings and formatting exactly. Replace every `<...>` with facts from the project, and leave the HTML comments out of the final file.

The template is in `assets/README.md`.

## Writing guidance

- **Tagline**: one sentence, under ~12 words, what it is plus the payoff. "Type-safe environment variables for Node, validated at startup" beats "A blazing-fast, next-generation config solution".
- **Description**: two short lines under the tagline, joined by `<br>`, in plain words. They expand the tagline rather than repeat it.
- **Status callout**: keep the `> [!IMPORTANT]` block only when the project really is early (the existing README says so, there is no release yet, or listed features are unfinished). Drop it entirely for a stable project. If Features lists anything not built yet, the callout must say so.
- **Why**: two short paragraphs, the problem and then the answer. Tell the problem honestly. If you can't tell why the project exists from the code and docs, write a short neutral version and flag it for the user to sharpen; they know the motivation, you don't.
- **Features**: benefits stated plainly, each traceable to something in the code. 4–8 bullets, fewer if the project is small. Start each bullet with one emoji that fits the feature, a different one each time, then the bold name, a colon and the benefit. No emoji anywhere else in the README.
- **Quick start**: one sentence of prerequisites, one `sh` block from nothing to running, then one or two sentences on the result and where to read next. Under ~15 lines of code total. For a library or CLI, add a second block with the smallest example that produces a visible result. Copy the commands, ports, import path, CLI name and function names from the project so the snippet actually runs. Drop the guide link if no such guide exists.
- **Documentation**: one sentence with one link, to `docs/README.md` when it exists. Otherwise point the same sentence at the docs site or the `docs/` folder. Only real links. If there are no docs yet, link to the most useful existing thing (`examples/`, the API source, the CLI `--help`) and flag that docs are missing.
- Use HTML only for the centered header, including its `<br>` (GitHub sanitises most other HTML). No horizontal rules between sections. Leave a blank line after `<div align="center">` and before `</div>` so the Markdown inside renders.
- Relative links (`LICENSE`, `CONTRIBUTING.md`, `docs/`) so they work on forks and branches.

## Badges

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
