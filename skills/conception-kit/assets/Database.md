# [Project name] – Database

[Database engine and extensions, in one sentence.]

## Entities

![Data model](../images/logical-data-model.png)

### [Module]

| Entity | What it is | What it has |
|---|---|---|
| `[table]` | [What one row represents] | `[column]`, `[column]` ([allowed values, if a closed list]), `[other_table_id]` |

## Personal Data

| Data | Where | Why we keep it | Deleted when |
|---|---|---|---|
| [Name, email, message, file…] | `[table]` or [file storage] | [Feature that needs it] | [Event or delay, and what happens on erasure] |

**Never stored:** [Data the software sees but does not keep.]

## Security

### Access

| Who | Can do | Cannot do |
|---|---|---|
| [Database role] | [Allowed operations] | [Refused operations] |

### Secrets

| Data | Protection | Where |
|---|---|---|
| [Keys, credentials] | [Encrypted, with which algorithm] | `*_encrypted` |
| [Tokens, codes] | [Hashed] | `*_hash` |
| [Passwords] | [Password hashing algorithm] | `password_hash` |

### Conventions

| Rule | Reason |
|---|---|
| [Naming, keys, types, constraints, migrations] | [Problem it prevents] |

<!--
Rules (delete once the database is written)
1. Describe the database as it is: no dates, no history, no migration story.
2. Every table of the data model is listed once, with the same names as in the diagram and the migrations.
3. Leave out the columns every table has (id, created_at, updated_at): say so once.
4. Every column that can hold personal data appears in Personal Data, including free text, JSON, logs and files.
5. Every personal data line says when it is deleted. "Never" needs a reason.
6. A secret is never stored in plain text, and never copied into another column, a log or a job.
7. Encrypt what must be read back, hash what only needs to be compared.
8. Every foreign key states what happens when its target is deleted.
9. A rule the database can enforce (unique, check, foreign key) is enforced there, not only in the code.
-->
