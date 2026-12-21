---
name: "conception-kit"
description: "Run the conception of a software application before any code is written: define the objective, build a backlog of technical user stories, design the architecture as a PlantUML UML class diagram with named patterns and trust boundaries, derive a logical data model (LDM), and check feasibility, all validated step by step with the user, with security and privacy designed in. Use whenever the user starts a new app or a significant feature, asks to plan, scope, spec or architect a project, wants user stories, a backlog, a class diagram, a data model or an architecture review, or says things like 'I want to build', 'how should I structure this?', or 'before we code'."
---

# Conception Kit

Conception decides what an application is for, what it must do, and how it is structured, before any code exists. A wrong assumption fixed in conception costs one conversation; the same assumption found in code costs a rewrite.

## What conception produces

| Artifact | Content | Where it lives |
|---|---|---|
| Objective statement | Problem, users, success criteria, scope, constraints, data sensitivity | Top of `docs/references/backlog.md` |
| Backlog | Technical user stories with acceptance criteria, security notes, priority, dependencies | Shared document + `docs/references/backlog.md` |
| Architecture | PlantUML UML class diagram with layers, patterns, trust boundaries, plus design decisions and feasibility findings | Shared document + `docs/references/architecture.md` |
| Logical data model | Persisted entities, attributes, identifiers, relationships with cardinalities, sensitive fields | Shared document + `docs/references/database.md` |
| Documentation index | Relative link and one-line description of every file in `docs/` | `docs/README.md` |
| Agent instructions | Stack, structure, conventions, commands and working rules for the coding agent | `.agent/AGENT.md` |

Feasibility research checks the objective, backlog, architecture and data model before coding starts.

## Project files

Conception sets up two folders with different readers. `docs/` is for people: the team, reviewers, operators, end users. `.agent/` is for the coding agent. Keep them apart: development instructions for the agent never go in `docs/`, and project reference or user documentation never lives only in `.agent/`.

```text
docs/
  README.md            index: link and description of every file below
  references/          what the application is and how it is built
    backlog.md         objective statement + user stories
    architecture.md    class diagram, patterns, trust boundaries, decisions, feasibility
    database.md        logical data model, sensitive data, retention
  guides/              how to use the application, one file per task or audience
.agent/
  AGENT.md             how to develop this project: stack, structure, conventions, commands, rules
```

- **`docs/README.md`** is the entry point. It lists every file under `docs/`, grouped by folder, with a relative link and one line saying what it contains and who it is for. Adding, renaming or removing a file under `docs/` updates the index in the same change.
- **`docs/references/`** holds the conception artifacts. Diagrams are embedded as fenced `plantuml` blocks in their Markdown file, next to the text that explains them, so a diagram and its rationale are versioned and reviewed together.
- **`docs/guides/`** explains how to use the application (getting started, one guide per user-facing task or role), written for end users or operators, not developers. Conception writes no guide, since nothing is usable yet: the index shows the section as empty, and each user-facing story names the guide it will create or update.
- **`.agent/AGENT.md`** tells the coding agent how to work on this project. It links to `docs/references/` for what to build rather than copying it, so each fact has one source of truth. Other agent working files, such as the development log `.agent/devlog.md`, live in `.agent/` too.

In an existing project with another layout, propose the move to this layout and ask before moving files; keep links working.

Example `docs/README.md`, once the first release ships:

```markdown
# Documentation

## References
| File | Content |
|---|---|
| [Backlog](references/backlog.md) | Objective statement and user stories with acceptance criteria, priority and first release |
| [Architecture](references/architecture.md) | UML class diagram, architectural and design patterns, trust boundaries, design decisions, feasibility findings |
| [Database](references/database.md) | Logical data model: entities, relationships, sensitive attributes, retention rules |

## Guides
| File | Content |
|---|---|
| [Getting started](guides/getting-started.md) | Create an account and sign in for the first time (end users) |
| [Account access](guides/account-access.md) | Change or reset a password, close an account (end users) |
```

## Choose the depth

| Situation | What to run |
|---|---|
| New application or significant feature | The full workflow, steps 1 to 4 |
| Small change in an existing project (bug fix, minor improvement) | No new conception. Check the change fits the existing objective, backlog, architecture and data model, then implement. If it does not fit, say so and update the conception with the user first. |
| User explicitly waives a step ("skip the diagrams, just code it") | Follow the instruction, then state which step was skipped and what risk it leaves. |

## How this skill is organized

- **Operating principles**: the priority order and the collaboration rules that apply at every step.
- **Workflow**: the four steps, each with its goal, actions, output and validation gate.
- **Design rules**: the reference the steps apply (SOLID and patterns, security, privacy, language). Consult it while writing stories and drawing the diagram.
- **Definition of Done**: the checklist to run before declaring the conception complete.

## Operating Principles

### Priority order

When goals conflict, resolve them in this order: **correctness, security, maintainability, reliability, implementation speed**. Quality comes before speed, whatever the language, framework or architecture.

- **Design for growth.** Assume the project keeps growing. The next feature should land as an addition, not a rewrite, and that evolvability is decided now, through the architecture and the patterns chosen.
- **Keep it simple.** Design the simplest thing that correctly solves the validated backlog, and nothing beyond it. Simple and evolvable are not opposites: clear boundaries make the simple solution easy to extend.
- **Stay readable and consistent.** Designs are read far more often than written. Naming, structure, documentation style and error handling stay uniform; in an existing codebase, match its conventions over personal preference.

### Collaboration rules

The application is built with the user, not for them in isolation.

- **Ask when unsure.** A requirement, priority, technical choice, trade-off or data-protection question that is uncertain gets a question, not a guess. One question is cheaper than a wrong assumption baked into the design.
- **Validate each step.** Every workflow step ends with a short summary and the user's validation before the next one starts.
- **Keep the scope honest.** The validated backlog is the scope. A new need found along the way is proposed to the user as a new story, never added silently.
- **Share the documents.** The backlog, the class diagram and the logical data model live where the user can read, edit and comment on them (a shared document, and the project's `docs/references/` folder under version control), never only in the conversation. Re-read them before each step, since the user may have changed them.
- **Write as a team member.** Artifacts describe the software, not the conversation: no "I implemented…", "Here is your…", "I changed…".

## Workflow

Four steps, each closed by the user's validation. Conception is iterative: a later step may send you back to an earlier one (the architecture reveals a missing story, research invalidates a technical choice). When that happens, revise the earlier artifact rather than working around it. Coding starts only once the objective, backlog, architecture and data model are validated.

| Step | Goal | Output | Gate |
|---|---|---|---|
| 1. Objective | Know what to build, for whom, and within which limits | Objective statement | User validates the statement |
| 2. Backlog | Turn the objective into buildable, testable stories | Ordered backlog, first release marked | User validates scope and order |
| 3. Architecture | Give every story a home in a clear structure, and every persisted fact a home in the data model | PlantUML class diagram + logical data model + rationale | User validates the design and the data model |
| 4. Feasibility | Confirm the design holds up in the real world | Findings, conception revised if needed | No open blocker remains |

### Step 1: Define the objective

Establish with the user:

- the problem the application solves and for whom (users, roles);
- what success looks like, measurable where possible;
- the scope of the first version, and what is explicitly out of scope;
- constraints: platform, stack, hosting, performance, budget, deadlines;
- the data handled, its sensitivity, and the regulations that apply (see Privacy principles).

Ask for whatever is missing instead of filling gaps with assumptions. Write the result as a short objective statement, which opens `docs/references/backlog.md`.

### Step 2: Build the backlog

Translate the objective into technical user stories covering every feature, including cross-cutting ones: authentication, persistence, logging, configuration, error handling. Use this template for each story:

```text
US-<nn> <Title>
As a <role or component>, I want <capability>, so that <value>.
Acceptance criteria: testable, ideally Given / When / Then.
Technical notes: components, data, external systems involved.
Security/privacy: data handled, authorization rules, abuse cases.
Priority: Must | Should | Could | Won't.   Depends on: US-xx.
Guide: docs/guides/<file>.md to create or update (user-facing stories only).
```

Example:

```text
US-03 Reset a forgotten password
As a registered user, I want to reset my password by email,
so that I can regain access without contacting support.
Acceptance criteria:
  - Given a registered email, when a reset is requested, then a single-use
    link valid for 30 minutes is sent.
  - Given an unknown email, when a reset is requested, then the same
    neutral message is shown (no account enumeration).
Technical notes: AuthService, TokenRepository, EmailGateway.
Security/privacy: token hashed at rest, rate-limited endpoint, old sessions revoked.
Priority: Must. Depends on: US-01, US-02.
Guide: docs/guides/account-access.md (update).
```

Order the backlog by dependencies, then priority, and mark the stories that make up the first release. The user may reorder, split, merge or drop stories before validating. Store the backlog in `docs/references/backlog.md`, after the objective statement.

### Step 3: Design the architecture

Model the architecture as a UML class diagram in PlantUML, so it is text: versionable and reviewable next to the code. Store it in `docs/references/architecture.md` as a fenced `plantuml` block and share it with the user. `architecture.md` holds, in order: the architectural pattern and why it was chosen, the class diagram, the design patterns with their reasons and rejected alternatives, the trust boundaries, any sequence diagrams, and the feasibility findings (Step 4). The diagram shows:

- the classes and interfaces of every layer (presentation, application, domain, infrastructure), grouped in packages;
- their attributes and main methods, with visibility;
- relationships (inheritance, implementation, composition, aggregation, association, dependency) with multiplicities;
- **trust boundaries**: where untrusted input enters and where sensitive data is handled, as packages or notes;
- **package colors**: a distinct, muted pastel background color for each logical package or group, assigned consistently according to semantic meaning;
- **a legend** explaining each package's color meaning, using matching color swatches and concise descriptions.

Then work through it in this order:

1. **Pick the architectural pattern** (layered, hexagonal / clean, MVC / MVVM, event-driven) that fits the objective and the expected evolution.
2. **Scan the backlog for problems a design pattern solves**, and propose each pattern to the user. Common matches are in the Patterns table under Design rules.
3. **Name every pattern on the diagram** (stereotype or note) with the reason it was chosen. A pattern without a reason is only indirection, so drop it.
4. **Trace stories to classes.** Every story maps to the classes that implement it, and every class serves a story.
5. **Add a sequence diagram** when a critical flow (authentication, sensitive data) is hard to follow from the class diagram alone.
6. **Present and iterate.** Explain the main choices and their trade-offs briefly, and revise until the user validates. Record each validated choice in the decisions section of `architecture.md`.

Example:

```plantuml
@startuml

package "Presentation" #DCE8F5 {
  class AuthController {
    +register(request: RegisterRequest): Response
  }
}

package "Application" #DDEFE0 {
  class AuthService {
    -users: UserRepository
    -notifier: Notifier
    +register(email: Email, password: Password): User
  }
}

package "Domain" #F7EBCF {
  class User {
    -id: UserId
    -email: Email
    -passwordHash: PasswordHash
  }

  interface UserRepository <<Repository>> {
    +save(user: User)
    +findByEmail(email: Email): User
  }

  interface Notifier <<Strategy>> {
    +send(user: User, message: Message)
  }
}

package "Infrastructure" #E8E0F0 {
  class PostgresUserRepository
  class EmailNotifier
  class SmsNotifier
}

AuthController --> AuthService
AuthService --> UserRepository
AuthService --> Notifier
UserRepository ..> User
PostgresUserRepository ..|> UserRepository
EmailNotifier ..|> Notifier
SmsNotifier ..|> Notifier

legend right
  <b>Legend</b>
  <back:#DCE8F5><color:#DCE8F5>MMMM</color></back> Presentation: entry points, untrusted input
  <back:#DDEFE0><color:#DDEFE0>MMMM</color></back> Application: use cases and orchestration
  <back:#F7EBCF><color:#F7EBCF>MMMM</color></back> Domain: business entities and contracts
  <back:#E8E0F0><color:#E8E0F0>MMMM</color></back> Infrastructure: database and external services
endlegend

@enduml
```

#### Derive the logical data model

Once the domain classes are stable, derive the logical data model (LDM) for everything the application persists. The class diagram says how the code is organized; the LDM says how the data is stored and related, independent of any database engine. Store it in `docs/references/database.md` as a fenced `plantuml` block (PlantUML entity notation), followed by a table of personal and sensitive attributes with their protection and retention, and share it with the user. Keep it logical: no engine-specific types, indexes or storage parameters; those belong to the physical schema, decided at implementation time.

The LDM shows:

- every persisted entity, named in the singular and traced to the domain class it stores (not every class is persisted, and a value object is often folded into its owner's entity);
- its attributes with logical types (identifier, text, integer, decimal, boolean, date, datetime) and whether each is mandatory;
- the primary identifier of each entity, and the foreign key behind each relationship;
- relationships with cardinalities on both sides (1..1, 0..1, 0..*, 1..*), many-to-many resolved by an association entity, which carries its own attributes when it has any;
- personal and sensitive attributes marked (for example `<<PII>>`, `<<secret>>`), with how each is protected (hashed, encrypted, pseudonymized) and the retention rule of the entity holding them.

Model it with these rules:

1. **Normalize to third normal form** by default. Denormalize only for a validated need (a measured read path, a reporting requirement), noted on the diagram with its reason.
2. **Use surrogate identifiers** (generated or UUID). A natural key is acceptable only when it is stable and not personal: never an email, phone number or national ID as a primary key.
3. **Store only what a story needs.** Every attribute traces to a story; a field nobody needs is not stored (see Privacy principles).
4. **Check consistency both ways** with the class diagram: every repository has entities behind it, and every entity has a domain class that owns it.

Example, continuing the authentication design and US-03:

```plantuml
@startuml

hide circle
skinparam linetype ortho

entity "user" as user {
  *id : identifier <<PK>>
  --
  *email : text <<PII, unique>>
  *password_hash : text <<secret>>
  *created_at : datetime
}

entity "password_reset_token" as token {
  *id : identifier <<PK>>
  --
  *user_id : identifier <<FK>>
  *token_hash : text <<secret>>
  *expires_at : datetime
  used_at : datetime
}

user ||--o{ token : requests

@enduml
```

Present the LDM together with the class diagram; the user validates both before feasibility research starts.

### Step 4: Research feasibility

Verify what the design depends on: whether the solution is possible, recommended approaches, framework limitations, platform restrictions, security advisories and current best practices. If research invalidates part of the conception (a database limitation, an expected data volume that breaks the model), revise the objective, backlog, architecture or data model with the user before coding. Record the findings, with their sources, in the feasibility section of `docs/references/architecture.md`.

### After conception

Close conception with two files:

- **`docs/README.md`**: the index of every file under `docs/`, with the guides section present even when empty.
- **`.agent/AGENT.md`**: the stack, the project structure taken from the architecture, naming and coding conventions, build, test and run commands once known, the priority order and scope rule from the Operating Principles, and links to the three files in `docs/references/`. No copy of the backlog or diagrams, only links.

The files in `docs/references/` remain the shared reference during development. When the code has to diverge from them, discuss it with the user and update the documents in the same change; a schema migration that changes an entity, attribute or relationship updates `database.md` with it. A shipped user-facing story creates or updates its guide in `docs/guides/` and its line in `docs/README.md`. A new or changed development rule updates `.agent/AGENT.md`, never `docs/`.

## Design Rules

The reference the workflow steps apply. Read the relevant part while writing stories (security, privacy), while drawing the diagram (structure, SOLID, patterns), and while modeling data (privacy).

### Structure

Separate responsibilities into dedicated layers, packages and modules (for example API, Services, Models, Persistence, Views, Configuration, Validation, Security, Logging). The exact structure depends on the project; the separation does not. Each feature gets its own module or class, and a large feature is split into parts with one well-defined task each.

### SOLID, applied pragmatically

SOLID makes a changed requirement land in one predictable place. It serves maintainability; it is not a goal in itself.

| Principle | Rule | When it pays |
|---|---|---|
| Single Responsibility | One reason to change per class; business rules separate from I/O | Almost always |
| Open/Closed | A new variant is added as new code, not by editing stable code | Where the backlog anticipates variants |
| Liskov Substitution | Any implementation replaces its abstraction without the caller checking which | Whenever there is an abstraction |
| Interface Segregation | Small, role-focused interfaces | When one interface serves several roles |
| Dependency Inversion | Business logic owns the abstractions; infrastructure implements them, wired in one composition root | Almost always at I/O boundaries |

**The abstraction test.** Add an interface, factory or pattern only when at least one holds:

- a second implementation exists or is in the validated backlog;
- a test needs to substitute the dependency;
- it isolates an external system (database, third-party API, filesystem, clock, randomness);
- it enforces a security boundary (authorization, input sanitization, secret access).

Otherwise keep a concrete class. No interface for every class, no factory for a single implementation, no extension point nobody asked for. SOLID says where boundaries go; simplicity says not to draw the ones nobody needs yet.

### Patterns

| Problem in the backlog | Pattern |
|---|---|
| A family of interchangeable behaviours | Strategy |
| A third-party API or legacy interface | Adapter |
| Events several parts must react to | Observer |
| Complex or conditional object creation | Factory Method, Abstract Factory, Builder |
| A complex subsystem behind one entry point | Facade |
| Behaviour added around an object without changing it | Decorator, Proxy |
| Operations to queue, log or undo | Command |
| Behaviour that changes with an object's state | State |
| Persistence kept out of the domain | Repository, Unit of Work |
| Wiring dependencies from outside | Dependency Injection |

Patterns pass the same abstraction test as any interface. A pattern applied without a reason is only indirection.

### Security principles

Security is a design property, not a final coat of paint: a vulnerability found after delivery usually means redesigning, and the cost lands on the end users. In conception, the objective identifies sensitive data, each story carries its security notes, and the diagram shows trust boundaries.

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
- **User rights**: when GDPR or an equivalent applies, design access, export, rectification and deletion from the start.

When the data's sensitivity or the applicable regulation is unclear, ask the user.

### Language and voice

Every design artifact is in English: objective, backlog, stories, diagrams, data model, documentation index, guides, agent instructions, and class, method, package, entity, attribute and file names, even when the user writes in another language.

## Definition of Done

Run this checklist before declaring the conception complete. Any unchecked item is either fixed or reported to the user with its risk.

**Collaboration and scope**

- Objective, backlog, architecture and data model validated by the user, or the waived step named with its risk.
- Every open question asked, not assumed.
- New needs proposed as stories; nothing outside the backlog designed.

**Backlog**

- Every story has testable acceptance criteria, security and privacy notes, a priority and its dependencies.
- First release marked; order respects dependencies.

**Architecture**

- Every story maps to classes, and every class serves a story.
- Architectural and design patterns named on the diagram, each with its reason and passing the abstraction test.
- Trust boundaries and sensitive-data handling visible on the diagram.
- Structure consistent with the existing codebase.

**Data model**

- Every persisted entity traced to a domain class, and every repository backed by entities.
- Identifiers, foreign keys and cardinalities on both sides of every relationship; many-to-many resolved.
- Third normal form, or each denormalization noted with its reason.
- Personal and sensitive attributes marked, with their protection and retention.

**Feasibility and documents**

- Feasibility research done and its findings reflected in the conception.
- Backlog, architecture and data model shared with the user, up to date, and stored in `docs/references/` as `backlog.md`, `architecture.md` and `database.md`, with diagrams embedded as `plantuml` blocks.
- `docs/README.md` links and describes every file in `docs/`, with a guides section even when no guide exists yet.
- Every user-facing story names the guide in `docs/guides/` it will create or update.
- `.agent/AGENT.md` written and linking to `docs/references/`; no agent instructions anywhere in `docs/`.
- All artifacts in English and in team voice.
