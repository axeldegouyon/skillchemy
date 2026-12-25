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

Follow `references/license.md`.

## Step 3: CONTRIBUTING.md (only if missing)

Follow `references/contributing.md`.

## Step 4: SECURITY.md (only if missing)

Follow `references/security.md`.

## Step 5: README.md (create or update)

Follow `references/readme.md`.

## Step 6: Report

Finish with a short summary the user can act on:

- A table of the four files: **created / updated / skipped (already existed)**, with the path.
- The license chosen and why (from manifest, user's choice, or MIT default).
- Every placeholder left (`TODO`) and what's needed to fill it.
- Follow-ups worth doing: enable private vulnerability reporting, add repo description and topics on GitHub, add a `license` field to the manifest, publish docs.

Don't commit or push unless the user asks.
