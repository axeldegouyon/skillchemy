# [Project name] – Architecture

## Informations

![Class diagram](../images/class-diagram.png)

### Languages

| Language | Where |
|---|---|
| [Language] | [Parts of the software written in it] |

### Users

| User | Who | What they can do |
|---|---|---|
| [Role] | [Who this person is] | [Main actions, and limits if any] |

## Interactions

### Actors

![Architecture](../images/architecture.png)

| Actor | Kind | Direction | How they communicate |
|---|---|---|---|
| [Web app, module or service] | [Internal / Third party] | [Calls us / Called by us / Both] | [Protocol, format, authentication] |

### Security

| Boundary | Between | Main controls |
|---|---|---|
| TB1 | [Untrusted side] and [trusted side] | [Authentication, validation, limits, encryption] |

### Modules

**Internal modules**

| Module | Role | Main classes | Stories |
|---|---|---|---|
| [Module] | [What it is responsible for] | `[Class]`, `[Class]` | US-01 |

**Packages**

| Package | Use |
|---|---|
| `[package]` | [What it does for us] |

**External**

| Application | Use |
|---|---|
| [Database, provider or service] | [What it does for us] |

### Patterns

| Pattern | Where | Why |
|---|---|---|
| [Pattern] | `[Class or folder]` | [Problem it solves here] |

## Structure

```
[project]/
  [folder]/        [what it contains]
    [subfolder]/   [what it contains]
  [file]           [what it is for]
```

<!--
Rules (delete once the architecture is written)
1. Describe the software as it is: no dates, no history, no "we decided" or "we replaced".
2. No version numbers: they live in the lockfile and config files. Exceptions: a minimum version needed to install, or a version that is part of a name or URL (/v1).
3. Every actor that crosses a trust boundary is covered by a TB line, and every TB has at least one control.
4. Every story of the backlog appears in at least one module, and every module serves at least one story.
5. A pattern is listed only if it solves a real problem here: a second implementation, a test substitute, an isolated external system or a security boundary.
6. Names are identical in the tables, the diagrams and the code.
7. Structure stops at the folders that matter: no file-by-file list.
8. Entities and personal data go in database.md, stories in backlog.md. Link, don't repeat.
-->
