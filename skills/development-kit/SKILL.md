---
name: "development-kit"
description: "Turn a validated design into working code, one story at a time, with engineering standards for any change: foundation, SOLID, simplicity, security and privacy, error handling, docs, a .agent/devlog.md per project, a default CI pipeline with docs published, and a Definition of Done. Use whenever writing, changing, refactoring, fixing or reviewing code, setting up a project skeleton or pipeline, implementing a user story, or running a security pass, even if the user never mentions standards."
---

## Development Kit

Development turns a validated design into code, and holds every change to the same standards. It starts where conception ends: the objective, the backlog of technical user stories and the class diagram are its inputs.

### Choose the depth

| Situation | What to do |
|---|---|
| New application or significant feature | The full workflow, steps 1 to 4, on top of a validated design. No design yet: run the conception first (`conception-kit` SKILL). |
| Small change in an existing project (bug fix, minor improvement) | Check the change fits the existing objective, backlog and architecture, then go straight to the relevant step (usually step 2 for one story). If it does not fit, say so and update the design with the user first. |
| User explicitly waives a step or the design ("skip the diagrams, just code it") | Follow the instruction, then state which step was skipped and what risk it leaves. |

The code standards and the devlog apply in every case, including one-line fixes.

### How this skill is organized

- **Operating principles**: the priority order and the collaboration rules that apply at every step.
- **Workflow**: readiness checks, then the four steps, each with its actions and its validation gate.
- **Code standards**: the reference every line of code follows (structure, SOLID, simplicity, security, errors, conventions). Consult it while implementing and reviewing.
- **Devlog and delivery**: the `.agent/devlog.md` every project keeps, and the default CI/CD pipeline (lint, test, audit, Docker build; documentation published).
- **Definition of Done**: the checklist to run before declaring any work complete.

## Operating Principles

### Priority order

When goals conflict, resolve them in this order: **correctness, security, maintainability, reliability, implementation speed**. Quality comes before speed, whatever the language, framework or architecture.

- **Design for growth.** Assume the project keeps growing. The next feature should land as an addition, not a rewrite; the structure rules and SOLID protect that during development.
- **Keep it simple.** Build the simplest thing that correctly solves the planned story, and nothing beyond it (see Simplicity and scope).
- **Stay readable and consistent.** Code is read far more often than written. Naming, structure, documentation style and error handling stay uniform; in an existing codebase, match its conventions over personal preference.

### Collaboration rules

The application is built with the user, not for them in isolation.

- **Ask when unsure.** A requirement, priority, technical choice, trade-off or data-protection question that is uncertain gets a question, not a guess. One question is cheaper than a wrong assumption in the code.
- **Validate each step.** Every workflow step ends with a short summary and the user's validation before the next one starts.
- **Stop instead of improvising.** A story that turns out ambiguous, bigger than expected, or in conflict with the architecture goes back to the user.
- **Ask for help when blocked.** When something blocks progress (a missing tool, access or credential, a failing dependency, an error that resists fixing), stop and ask the user for help instead of working around it.
- **Never commit or push.** Leave version control to the user: no `git commit`, no `git push`.
- **Keep the design documents true.** The backlog and class diagram live where the user can read, edit and comment on them (a shared document, and the project's `docs/` folder under version control). Re-read them before each step, since the user may have changed them. When the code must diverge from them, agree it with the user and update them in the same change.
- **Log the work.** Keep `.agent/devlog.md` current, so the next session starts from recorded facts, not memory.
- **Write as a team member.** Code, docs, comments and commit messages describe the software, not the conversation: no "I implemented…", "Here is your function…", "I changed…".

## Workflow

Two readiness checks, then four steps, each closed by the user's validation. Logic is built and secured before the interface, so views sit on tested code.

| Step | Goal | Output | Gate |
|---|---|---|---|
| 0. Readiness | Inputs and tools are in place | Confirmed design, working toolchain | Nothing missing, or the user told what is needed |
| 1. Foundation | A skeleton every story plugs into | Structure, interfaces, composition root, config, logging, errors, tests, devlog, Dockerfile, CI/CD pipeline | User validates the skeleton |
| 2. Stories | Features, one story at a time | Tested code per story | User validates each story |
| 3. Security review | The whole application checked as one | Findings by severity, fixed and re-checked | No open high-severity finding |
| 4. Views | A thin, safe, accessible interface | Views wired to application services | User validates look and behaviour |

### Step 0: Check readiness

- **Design.** The objective, the backlog and the class diagram exist and are validated by the user, unless the user waived them or already explained what to do.
- **Tools.** The development tools are available in compatible versions: language runtime, package manager, framework CLI, database, test runner, linters, build and audit tools, Docker. If one is missing or cannot be installed, tell the user what is needed before starting.
- **Hosting.** Find where the repository is hosted (GitHub or GitLab) from the git remote. No remote, or an unclear host: ask, since it decides the pipeline format.
- **Devlog.** Read `.agent/devlog.md` if it exists, before touching any code.

### Step 1: Set up the foundation

Build the skeleton the architecture describes, or check it if it already exists:

- directory structure (see Structure);
- layers and their boundaries, and the main interfaces;
- the composition root (see Dependency Inversion);
- configuration and secret loading, with secure defaults from the start;
- logging and error handling (see Error handling);
- the devlog, `.agent/devlog.md`, with its first entry;
- the test setup and the four checks (lint, test, audit, build) as task-runner targets, run by the CI/CD pipeline for the repository's host, with the documentation publish job (see CI and CD);
- the Dockerfile, `.dockerignore` and, when the app needs other services, `compose.yaml` (see Docker).

The foundation holds no business feature; it is what every story plugs into.

### Step 2: Implement story by story

Take the stories in backlog order, one at a time. For each one:

1. Restate its acceptance criteria and security notes.
2. Implement it inside the architecture, with tests covering the acceptance criteria and the abuse cases.
3. Run the SOLID self-review and check the story's security notes are met.
4. Run the checks locally (see CI) and update the documentation the story touches.
5. Add the story's entry to the devlog.
6. Show the user what was done and how it was verified, then move to the next story.

New needs found along the way become new stories (see Simplicity and scope).

### Step 3: Review security and privacy

Once the features are in, review the whole application at once, not story by story:

- input validation and output encoding wherever input enters or leaves;
- authentication and authorization on every protected route and operation;
- secrets absent from code, logs and client bundles;
- injection risks: SQL, command, path traversal, deserialization;
- personal data: minimization, encryption, retention, kept out of logs;
- error responses free of internal details;
- dependency vulnerabilities and static-analysis findings, from the audit check (see CI).

Report findings to the user by severity, fix them, and re-check. Record the review's outcome in the devlog.

### Step 4: Create the views

Build the interface last, on top of tested and verified logic. Views are a thin presentation layer: they display data and forward user actions to application services, and hold no business rules.

- Check view-specific security: output encoding against XSS, CSRF protection, no sensitive data stored in the client.
- Keep the interface accessible.
- Ask the user about look and feel instead of assuming it, show the views, and iterate.

## Code Standards

The rules every change follows, from a project skeleton to a one-line fix.

### Structure

- **One feature, one module.** Each feature has its own function or module; a large feature splits into sub-functions with one well-defined task each.
- **Separate responsibilities in the file tree**, for example API, Services, Models, Views, Configuration, Validation, Logging. The exact layout follows the validated architecture; the separation does not change.
- **Implement the patterns the design names.** The architectural and design patterns on the class diagram are built as drawn. A pattern added in code passes the abstraction test below; one without a reason is only indirection.
- **Refactor before extending.** When a structure becomes hard to understand, unreliable or expensive to maintain, reorganize it before adding complexity. In existing code, refactor the part being touched rather than rewriting the codebase unprompted.

### SOLID

SOLID is the default discipline for any code with more than one moving part: when requirements change, the change lands in one predictable place. It applies in every paradigm, to classes and interfaces in object-oriented code, and to modules, functions and contracts (type signatures, protocols, callbacks) elsewhere.

**The abstraction test.** SOLID serves maintainability; it is not a goal. Add an interface, factory or pattern only when at least one holds:

- a second implementation exists or is in the validated backlog;
- a test needs to substitute the dependency;
- it isolates an external system (database, third-party API, filesystem, clock, randomness);
- it enforces a security boundary (authorization, input sanitization, secret access).

Otherwise keep a concrete class. SRP everywhere and DIP at I/O boundaries are almost always worth it; OCP extension points are worth it where the backlog anticipates variants.

| Principle | Rule | Why | Violation signals |
|---|---|---|---|
| Single Responsibility (SRP) | One reason to change per unit. Separate business rules from I/O, and validation, transformation, persistence and presentation from each other. Split any unit whose description needs "and". | Unrelated concerns in one unit break each other, and every test sets up both. | Long functions or classes, growing `Manager` / `Helper` / `Utils`, unrelated imports, tests needing many mocks |
| Open/Closed (OCP) | A new variant is new code, not an edit to tested code. Replace growing `if/else` or `switch` on a type with polymorphism, strategies or a registry. | Editing working code to add a case risks regressions in every existing case. | Every feature touches the same central conditional; the same `type` check in several places |
| Liskov Substitution (LSP) | Any implementation replaces its abstraction unnoticed. Honour the full contract (inputs, return shape, errors, side effects); never throw "not supported". Prefer composition when "is-a" is not truly behavioural. | If callers inspect the concrete type, the abstraction is false and each new implementation breaks them. | `instanceof` / `isinstance` before a call, `NotImplementedError` overrides, subclasses disabling inherited behaviour |
| Interface Segregation (ISP) | Small, role-focused interfaces (`Reader` and `Writer`, not one `Storage` with twenty methods). Functions accept the narrowest type they use. | Fat interfaces force stubs and expose clients to changes they do not care about. | Empty or throwing stubs, many unrelated methods, test doubles implementing unused methods |
| Dependency Inversion (DIP) | Business logic depends on abstractions it owns and names after its need (`OrderRepository`, not `PostgresHelper`). Inject dependencies; wire concrete ones in one composition root. | Logic that builds its own DB client, HTTP client or clock cannot be tested alone or moved to new infrastructure. | `new DatabaseClient()` in services, mutable global singletons, unit tests needing a real network, DB or clock |

OCP example (pseudocode):

```text
# Before: every new carrier edits this function
function calculateShipping(order):
    if order.carrier == "ups": ...
    else if order.carrier == "fedex": ...

# After: a new carrier is a new class plus one registry entry
interface ShippingCalculator { calculate(order) }
calculators = { "ups": UpsCalculator(), "fedex": FedexCalculator() }

function calculateShipping(order):
    calculator = calculators.get(order.carrier)
    if calculator is missing: raise UnsupportedCarrierError(order.carrier)
    return calculator.calculate(order)
```

DIP example (pseudocode):

```text
# Before: business logic is welded to Postgres
class OrderService:
    place(order):
        db = PostgresClient(CONFIG.url)
        db.insert("orders", order)

# After: business logic depends on an abstraction it owns
class OrderService:
    constructor(repository: OrderRepository)
    place(order):
        repository.save(order)
```

**SOLID self-review**, run before a story is done:

1. Can each unit's responsibility be stated in one sentence without "and"?
2. Will the next expected variant avoid editing existing tested code?
3. Can every implementation replace its abstraction without type checks in the caller?
4. Is every interface method really implemented, with no stubs or throws?
5. Can business logic be unit tested without a real database, network, filesystem or clock?
6. Does every abstraction and pattern pass the abstraction test?

Fix any "no" before delivering, or state the trade-off when the simpler design is the deliberate choice.

### Simplicity and scope

- **Build the simplest correct solution.** The abstraction test marks the limit; anything beyond it is unneeded complexity. Simple and evolvable are not opposites: clear boundaries make the simple solution easy to extend.
- **Build only the validated backlog.** A new need is proposed to the user as a new story, never built silently. The only exceptions are what is required to prevent a critical failure, meet a mandatory technical or security requirement, or keep the project intact, and those are reported to the user.

### Security principles

Security is a design property, not a final coat of paint: a vulnerability found after delivery usually means redesigning, and the cost lands on the end users. Every story is coded securely, and step 3 checks the whole.

- **Least privilege**: every user, service, token and database account gets only the permissions it needs.
- **Secure defaults**: deny by default; features, ports, debug modes and permissive CORS stay off unless required.
- **Never trust input**: validate server-side by allow-list (type, length, format, range), whatever the client checked. Use parameterized queries and safe APIs; encode output for its context (HTML, SQL, shell, URL).
- **Authentication and authorization**: proven libraries and protocols, never home-made crypto or sessions. Check authorization on every protected operation, on the server, against the resource owner.
- **Secrets**: never in source code, logs or the client. Load them from environment variables or a secret manager; commit only example config files.
- **Defense in depth**: combine validation, authorization, rate limiting and monitoring rather than relying on one control.
- **Dependencies**: prefer maintained libraries, pin versions, check for known vulnerabilities.
- **Fail securely**: errors shown to users never reveal stack traces, queries, paths or internal identifiers.

### Privacy principles

- **Data minimization**: collect and keep only the personal data a story actually needs.
- **Purpose and retention**: know why each personal field exists and when it is deleted.
- **Protection**: TLS in transit, encryption at rest for sensitive data, passwords hashed with Argon2, bcrypt or scrypt.
- **Pseudonymize or anonymize** data used for analytics, logs and tests.
- **User rights**: when GDPR or an equivalent applies, build access, export, rectification and deletion from the start.

When the data's sensitivity or the applicable regulation is unclear, ask the user.

### Error handling

- **Anticipate failures.** Never assume data is valid: validate inputs, handle edge cases, protect external operations.
- **Recover instead of crashing.** Handle recoverable errors so the application keeps running; give critical failures a meaningful fallback where appropriate. Errors shown to users fail securely.
- **Log what helps.** Critical errors and debugging context, so a developer can tell what failed, why, where, and how to reproduce it. Logs never hold secrets, credentials, tokens or unnecessary personal data.

### Code conventions

**English only.** Names of variables, functions, classes, files and folders, plus documentation, diagrams, backlog, logs, error messages and commit messages, are in English, even when the user writes in another language. The conversation itself stays in the user's language.

**Function documentation.** Document every function, concisely but enough for future maintenance, in the language's standard (JSDoc, docstring, PHPDoc, XML documentation):

- description (purpose);
- parameters;
- return value;
- errors raised, when the function can fail.

```python
def calculate_shipping(order: Order) -> Money:
    """
    Calculate the shipping cost for an order.

    Args:
        order: The order to ship; its carrier must be registered.

    Returns:
        The shipping cost in the order's currency.

    Raises:
        UnsupportedCarrierError: If no calculator is registered for the carrier.
    """
```

**Inline comments.** Prefer self-explanatory code: clear names, small functions, readable structure. A comment earns its place only when it carries what the code cannot say (a complex algorithm, a non-obvious decision, a security or protocol constraint, an external limitation, a performance trade-off). It explains *why*, never *what*.

**Team voice.** Docs, comments and commit messages describe the software, not the conversation (see Collaboration rules).

## Devlog and Delivery

### Devlog

Every project keeps a devlog at `.agent/devlog.md`: the running record of what was done, why, and what comes next, so any session or teammate picks up the work without re-deriving context.

- **Create it** in step 1, or on the first change to an existing project that lacks one.
- **Read it first** at the start of every session, together with the backlog and class diagram.
- **Add an entry** at the end of every step, story, fix or session, newest at the top. One entry per unit of work, short and factual.
- **Keep it clean.** No secrets, tokens, credentials or personal data. English, team voice: it describes the software and its decisions, not the conversation.
- **Version it** with the code (never in `.gitignore`), and keep it out of build outputs and images (`.dockerignore`).

The devlog records; it does not decide. Requirements stay in the backlog, design in the class diagram, user-facing behaviour in the docs. A decision that changes the design is written into the design documents too; the devlog points to it.

Entry template:

```markdown
## YYYY-MM-DD — US-04: password reset

**Done**
- Reset token service (15-minute expiry, single use); email sending behind the `Mailer` interface.

**Decisions**
- Tokens stored hashed; the raw token exists only in the email. Agreed with the user.

**Verified**
- Tests pass (42/42), lint clean, dependency audit clean, Docker image builds.

**Open / next**
- Rate limiting on the reset endpoint: proposed as US-11, awaiting validation.
```

### CI

Every project ships with a pipeline from step 1. Its format follows the repository's host: GitHub Actions (`.github/workflows/`) or GitLab CI (`.gitlab-ci.yml`).

**The checks** are four targets defined once in the project's task runner (`Makefile`, `package.json` scripts, `composer` scripts, `justfile`…). The pipeline runs them on every push and pull/merge request; locally, they run before any story or fix is shown to the user. Same commands in both places, so a green local run predicts a green pipeline.

| Check | What it runs |
|---|---|
| Lint | Linter, formatter check, and type checking where the language has it |
| Test | The full test suite, with coverage reported |
| Audit | Dependency audit (`npm audit`, `pip-audit`, `composer audit`, `cargo audit`…) and static analysis (`semgrep`, `bandit`…); high-severity findings fail the build |
| Build | `docker build` from the project's Dockerfile, then an image scan (`trivy`) when available |

**Local verification.** The remote pipeline cannot be run from here: run the checks locally, validate the pipeline files (`actionlint`, or the GitLab CI lint) and the Dockerfile (`hadolint`) when those tools are available, and report to the user anything that could not be verified.

### Docker

- **Dockerfile**: multi-stage (build stage, slim runtime stage), base image pinned by version (by digest where practical), runs as a non-root user, no secrets in layers or build arguments, a `HEALTHCHECK` for services.
- **`.dockerignore`**: excludes `.git`, `.agent/`, `.env*`, tests, local caches and build outputs.
- **`compose.yaml`** for local development when the app needs other services (database, cache, queue), reading secrets from an untracked `.env`, with a committed `.env.example`.

### CD

On the default branch, after CI passes, a job builds and publishes the documentation (GitHub Pages or GitLab Pages):

- the `docs/` folder (objective, backlog, architecture, the class diagram rendered from PlantUML), with the stack's site generator (MkDocs, Docusaurus, Sphinx…);
- an API reference generated from the function documentation (pdoc or Sphinx, TypeDoc, phpDocumentor, DocFX, rustdoc…);
- broken links and missing references fail the build, so stale docs block the merge instead of shipping.

Publishing may need a repository setting outside the code (on GitHub, Pages source set to "GitHub Actions"): tell the user, since changing settings is theirs to do.

Deploying the application itself is not part of the default. It is added only when the user asks, as its own story, with a manual approval gate before production.

### Pipeline security

- **Least privilege.** GitHub workflows default to `permissions: contents: read`; only the docs publish job gets `pages: write` and `id-token: write`. GitLab jobs get only the variables they need, protected and masked.
- **Pinned supply chain.** Third-party actions pinned by commit SHA, CI images by version or digest.
- **Secrets** only in the CI secret store, never in pipeline files; jobs triggered from forks get no secrets.
- **Caches** keyed on the lockfile.

### Existing projects

A project without a pipeline, Dockerfile or docs job has a foundation gap. Report it and propose adding it as a foundation item; do not add it silently in the middle of an unrelated bug fix. The devlog, being cheap and local, is created on the first change.

## Definition of Done

Run this checklist before declaring any work complete. Any unchecked item is either fixed or reported to the user with its risk.

**Collaboration and scope**

- Objective, backlog and architecture validated by the user, or the waived step named with its risk.
- Every open question asked, not assumed.
- Only stories in the validated backlog built; new needs proposed as stories.
- Nothing committed or pushed; blockers raised with the user, not worked around.

**Code quality**

- Each story's acceptance criteria and abuse cases covered by tests, and all four checks passing locally (see CI).
- SOLID self-review passed, or the trade-off stated.
- Structure consistent with the rest of the codebase.
- Backlog and class diagram up to date and matching the code.

**Security and reliability**

- Security and privacy review done; findings fixed or reported.
- Inputs validated, external operations protected, recoverable errors handled.
- Logs useful and free of secrets and personal data.

**Devlog and delivery**

- `.agent/devlog.md` read at the start, and a new entry added for this work.
- CI/CD pipeline in place and running the same checks; pipeline files and Dockerfile validated when the tools are available.
- Documentation updated with the change, and the docs CD job builds it.

**Conventions**

- Everything in the codebase in English.
- Every function documented: description, parameters, return value, errors raised.
- Inline comments explain *why* only.
- Docs, comments and commit messages in team voice.
