# Security Policy

## What counts as a vulnerability

A skill whose instructions or bundled files could lead an agent to cause harm, for example:

- running destructive or unsafe commands, or running code without the user seeing it,
- leaking secrets, credentials or personal data, or sending data to an external service,
- following instructions injected from untrusted content (web pages, files, tool output),
- bypassing the user's confirmation or the agent's permission model,
- a bundled script or reference with malicious or unsafe behaviour.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Report them privately through [GitHub Security Advisories](https://github.com/axeldegouyon/skillchemy/security/advisories/new).

Please include:

- the affected skill and file, and the commit,
- the agent and model you used (Claude Code, Codex, OpenCode, Antigravity...),
- the prompt or input that triggers the behaviour, and what the agent did,
- the impact.

We aim to acknowledge reports promptly and to keep you informed until the skill is fixed. Once resolved, we'll credit you in the commit or advisory unless you prefer to stay anonymous.
