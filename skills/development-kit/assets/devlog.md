## YYYY-MM-DD — US-04: password reset

**Done**
- Reset token service (15-minute expiry, single use); email sending behind the `Mailer` interface.

**Decisions**
- Tokens stored hashed; the raw token exists only in the email. Agreed with the user.

**Verified**
- Tests pass (42/42), lint clean, dependency audit clean, Docker image builds.

**Open / next**
- Rate limiting on the reset endpoint: proposed as US-11, awaiting validation.
