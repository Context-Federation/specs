# Finer-grained roles (RBAC)

> **Deferred** (2026-11-22): not part of v0.2. Shared spaces have three roles (`reader`, `editor`, `owner`, [`mcp-spec.md`](../mcp-spec.md) §4.7.2), and only owners confirm rules (§8.1).

Teams will want more than three roles. Ideas to evaluate once there is real team usage:

- A **rule approver** role: can confirm rules without managing members.
- **Per-kind permissions:** for example, members may write facts and statuses but not decisions.
- **Two-person confirmation** for rules in large spaces.
- **Organisation-wide policy** that sub-spaces inherit (who may confirm, which kinds are allowed).
- Showing **who wrote and who confirmed** each shared rule in the brief and in the review page.

Questions: does this belong in the open spec, or only in managed offerings (see ctxfed's [OPEN-CORE.md](https://github.com/Context-Federation/ctxfed/blob/main/OPEN-CORE.md))? How does it map to SSO and SCIM groups?
