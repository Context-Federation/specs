# Context Federation: Shared Skills

**Spec version:** 0.1-draft (living document)
**Status:** Draft. Breaking changes are expected until 1.0.
**Last updated:** 2026-12-14
**Companion to:** [`mcp-spec.md`](./mcp-spec.md) 0.2-draft. Terms, spaces, access, confirmation and the secrets guard
come from there.
**Builds on:** the open [Agent Skills](https://agentskills.io/specification) format (`SKILL.md` folders). This spec
does not change that format; it says how skills are kept in spaces, reviewed, served and synced.
**Licence:** [CC BY 4.0](./LICENSE).

> **How to read this document.** The key words MUST, SHOULD and MAY are used as in RFC 2119. Sections marked
> *(non-normative)* explain or advise. The table of tool folders (§7.2) describes today's tools and will change with
> them; the sync rules around it are normative.

---

## 1. Purpose and scope

An Agent Skill is a folder with a `SKILL.md` (YAML frontmatter with `name` and `description`, then Markdown
instructions) and optional files such as `scripts/`, `references/` and `assets/`. Agents read the name and
description of every installed skill and load the rest when a task calls for it. Most AI tools now read this format,
each from its own folders, so sharing a skill across tools and teammates means copying folders by hand.

This spec makes a skill a record in a space:

1. **Stored and versioned** in a space, with every file, a content hash, who wrote each version and who confirmed it
   (§3).
2. **Reviewed like a rule.** A skill is instructions, so a version becomes usable only when a person with the right
   role confirms it, after seeing a diff (§4).
3. **Served to any MCP client** through `list_skills` and `get_skill`, and named (not loaded) in the brief (§5, §6).
4. **Synced into each tool's skill folders** on a person's machine, without ever overwriting a skill they made
   themselves (§7).

### 1.1 Non-goals for 0.1

- Running skills or their scripts. Servers and sync clients never execute skill files (§8).
- A public marketplace or registry. Skills are shared within spaces; publishing beyond them is out of scope.
- Extending the Agent Skills format. Vendor fields (Claude Code's `disable-model-invocation`, Codex's
  `agents/openai.yaml`) are kept as they are and passed through.

## 2. Terminology

| Term | Meaning |
|---|---|
| **Skill** | A named, versioned skill folder kept in one space (§3.1). |
| **Version** | One immutable set of files of a skill, numbered from 1 (§3.2). |
| **Confirmed version** | The version that is served and synced. At most one per skill (§4). |
| **Proposed version** | A version waiting for a person's confirmation (§4). |
| **Content hash** | A hash over a version's file list and file contents (§3.3). |
| **Sync client** | A program on a person's machine that writes confirmed skills into tool folders (§7). |
| **Managed folder** | A skill folder that a sync client wrote and can prove it wrote (§7.3). |

## 3. Data model

New id prefix, in the format of MCP Spec §4.1: `skl_` (skill).

### 3.1 Skill

```jsonc
{
  "id": "skl_01J…",
  "space": "spc_…",
  "name": "release-checklist",             // Agent Skills name: unique among current skills in this space
  "description": "Steps to cut and verify a release of the Expense API. Use before tagging a release.",
  "confirmed": { "version": 2, "hash": "sha256:…", "confirmed_by": { "kind": "human", "via": "review_ui", "at": "…", "user": "usr_…" } },
  "proposed": [ { "version": 3, "hash": "sha256:…", "created_at": "…", "actor": { /* MCP Spec §4.5 */ } } ],
  "about": ["ent_…"],                      // optional: entities the skill is for (a repo, a project)
  "scope": [],                             // optional: projects it applies to (MCP Spec §4.6); [] = the whole space
  "provenance": { /* MCP Spec §4.5, of version 1 */ },
  "created_at": "…", "updated_at": "…",
  "valid_to": null,                        // set when the skill is ended
  "extensions": {}
}
```

- `name` and `description` are those of the **confirmed** version (of the latest proposed one while none is
  confirmed). They are read from the `SKILL.md` frontmatter, never set separately.
- **Name rules** are the Agent Skills rules: 1 to 64 characters, lowercase letters, digits and hyphens, no leading,
  trailing or double hyphen. Servers MUST reject other names with `invalid_input`. `description` is 1 to 1,024
  characters.
- **Uniqueness** is per space among current skills. The same name MAY exist in different spaces; §6 and §7.4 say how
  readers tell them apart.

### 3.2 Version

```jsonc
{
  "skill": "skl_01J…",
  "version": 3,
  "hash": "sha256:5e1c…",                  // §3.3
  "state": "proposed",                     // proposed | confirmed | superseded | rejected
  "files": [
    { "path": "SKILL.md", "bytes": 2210, "sha256": "…", "media_type": "text/markdown" },
    { "path": "scripts/check.sh", "bytes": 640, "sha256": "…", "media_type": "text/x-shellscript", "executable": true },
    { "path": "references/rollback.md", "bytes": 1302, "sha256": "…", "media_type": "text/markdown" }
  ],
  "frontmatter": { "name": "release-checklist", "description": "…", "allowed-tools": "Bash(git:*)" },   // parsed, every key kept
  "base_version": 2,                       // the confirmed version it was written against, or null
  "note": "Added the rollback step",       // optional, from the writer
  "warnings": [ { "code": "contains_scripts", "path": "scripts/check.sh" } ],   // §8.2
  "provenance": { /* MCP Spec §4.5: actor, sources, confirmed_by */ },
  "created_at": "…"
}
```

- **Versions are immutable.** A change is a new version. Old versions are kept (as `superseded` or `rejected`) for
  history and diffs until the skill is deleted.
- **`SKILL.md` is required** and MUST start with YAML frontmatter that has `name` and `description`. Unknown
  frontmatter keys MUST be kept unchanged.
- **Paths** are relative, use `/`, and MUST NOT contain `..`, a leading `/`, a drive letter, a NUL, or a segment
  starting with `.`, except `.cf-skill.json` is reserved and MUST NOT be uploaded (§7.3). Symlinks are not files and
  are refused.
- **`executable`** records the writer's intent; it is never acted on by the server (§8).

### 3.3 Content hash

`"sha256:"` followed by the hex SHA-256 of the UTF-8 text formed by one line per file, sorted by path in byte order:

```
<path>\0<sha256 of the file's bytes, hex>\n
```

The `executable` flag is not part of the hash. Two versions with the same files have the same hash; writing a version
whose hash equals the confirmed or a pending proposed version is a merge, not a new version (MCP Spec §7.3 style).

### 3.4 Limits

| Limit | Default |
|---|---|
| Files per version | 100 |
| `SKILL.md` | 64 KiB (the Agent Skills guidance is under 500 lines) |
| Any one file | 1 MiB |
| All files of a version | 5 MiB |
| Versions kept per skill | 50 (older superseded and rejected versions MAY be pruned; confirmed and pending ones are kept) |

Servers advertise their limits (§5.4). Over a limit: `limit_exceeded`.

### 3.5 Counting for quotas

Servers with item or storage quotas (`limit_exceeded`, MCP Spec §5.7) count skills like this:

- **Items.** A current skill (not ended) is one item, whatever its number of versions or files. An ended skill is not
  counted.
- **Storage.** A skill uses the bytes of its distinct file contents across the versions it keeps: a file that is the
  same in several versions (the same SHA-256) counts once per skill. Metadata is not counted. Pruned versions (§3.4)
  stop counting once their files are no longer used by a kept version.
- A quota is checked when a version is written (`save_skill`, §7.5): a write that would pass it is refused with
  `limit_exceeded`, and nothing is stored. Confirming, ending and deleting are never refused for a quota.

## 4. Review and confirmation

**The threat.** A skill is loaded into an agent's context as instructions, often with scripts the agent may run and
`allowed-tools` that pre-approve commands. A skill written by a compromised agent, copied from a hostile repository or
changed quietly by a teammate is the same risk as an injected rule (MCP Spec §8.1), with code attached.

### 4.1 Requirements

- **Agents propose.** A version written by an `agent` actor MUST be stored as `proposed`, in every space, whoever the
  user is.
- **People confirm, with the owner role.** A proposed version becomes `confirmed` only when a human **owner** of the
  skill's space confirms it (in a personal space, the user). Editors can write and propose versions but not confirm
  them, as for rules.
- **A person writing directly** (web app or CLI, a person client) as an owner MAY confirm in the same step, after
  being shown the diff (§4.2). A version a person writes as an editor is proposed.
- **No tool argument confirms a skill.** Confirmation happens through the review page or elicitation (MCP Spec §8.1);
  elicitation MUST show the diff summary and every warning.
- **Replacing a confirmed version** never takes effect before confirmation: the confirmed version keeps being served
  and synced until the new one is confirmed, then becomes `superseded`.
- **Ending or deleting a skill** that has a confirmed version is a person's decision, like ending a confirmed rule:
  an `agent` actor MUST NOT do it (`forget` returns `conflict`). In a shared space that person MUST be an owner of it.
- **Moving a skill** to another space follows MCP Spec §4.7.4; a widening move is proposed, and its confirmation needs
  an owner of the destination. Servers MAY not support moving skills; a move or bulk item that names one is then
  skipped, and the skill MUST be left as it was.

### 4.2 The diff

Every proposed version MUST be reviewed against the confirmed version (or as all new when there is none). The review
MUST show:

1. A file list: added, removed, changed, unchanged.
2. For text files, a line diff. For binary files, the old and new size and hash.
3. Frontmatter changes, field by field, with changes to `allowed-tools` (or any vendor field that grants permissions,
   such as `disallowed-tools`, `hooks` or `shell`) shown first and marked as a permission change.
4. Every warning (§8.2), with the file and line.
5. Who wrote the version, through which client, and `note`.

If the confirmed version changed after the proposal was written (`base_version` is older than the current confirmed
version), the review MUST say so and diff against the current confirmed version.

## 5. MCP surface

Optional capability `skills`, advertised in the `dev.contextfederation/context` extension block (§5.4).

| Tool | Purpose | Annotations |
|---|---|---|
| `list_skills` | Confirmed skills the connection can read: names, descriptions, spaces | `readOnlyHint: true`, `idempotentHint: true` |
| `get_skill` | One confirmed skill: `SKILL.md` and its file list, or one file | `readOnlyHint: true`, `idempotentHint: true` |
| `save_skill` | Propose a new skill or a new version | `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true` |

### 5.1 `list_skills`

```ts
input: { query?: string, spaces?: string[], focus?: string, limit?: number /* default 25, max 100 */ }
output: {
  skills: Array<{ id: string, name: string, description: string, space: string, version: number, hash: string,
                  about?: Array<{ id: string, label: string }>, updated_at: string }>,
  pending_review: { count: number, url?: string },   // proposed versions in readable spaces
  hidden: { count: number }
}
```

- Lists **confirmed** versions only. Skills with no confirmed version are counted in `pending_review`, never listed.
- `focus` ranks skills about or scoped to the focus, or in its space chain, first (as MCP Spec §6.2).

### 5.2 `get_skill`

```ts
input: { ref: string,          // skill id, name, or "space/path:name"
         file?: string,        // a path within the skill; default SKILL.md
         max_tokens?: number } // default 8000, max 20000
output: {
  skill: { id: string, name: string, description: string, space: string, version: number, hash: string,
           confirmed_by: { user_label: string, at: string } },
  file: { path: string, media_type: string, text?: string, bytes: number, sha256: string, truncated: boolean },
  files: Array<{ path: string, bytes: number, media_type: string, executable?: boolean }>
}
```

- Serves **only the confirmed version.** A name with no confirmed version returns `not_found` with
  `details.pending: true` when the caller can read it.
- A name that exists in several readable spaces is resolved like a ref (MCP Spec §7.2): the focus's or writing
  space's chain first, else `ambiguous` with candidates labelled by space.
- Text files are returned in `text`; binary files return metadata only (sync clients fetch them over HTTP, §7.5).
- **Framing.** The text block starts with one line naming the skill, its space, its version and who confirmed it
  ("Skill release-checklist v2 from novapay/engineering, confirmed by Sarah Chen on 2026-12-10."), then the file. This
  is the one read in Context Federation that is meant to be followed as instructions, and only because a person
  confirmed it.
- Scripts are returned as text to read, never run (§8).

### 5.3 `save_skill`

```ts
input: {
  space?: string,              // default: the call's connection default write space (MCP Spec §4.7.4, including "ask")
  files: Array<{ path: string, text?: string, base64?: string, executable?: boolean }>,   // exactly one of text, base64
  base_version?: number,       // the confirmed version this was written against
  note?: string,               // ≤ 500 characters
  about?: string[], scope?: string[],
  dry_run?: boolean
}
output: {
  skill: { id: string, name: string, space: string },
  version: number,
  state: "proposed" | "confirmed",
  merged: boolean,             // the same hash as an existing version: nothing new was stored
  warnings: Array<{ code: string, path?: string, line?: number, message: string }>,
  diff_summary: { added: string[], removed: string[], changed: string[] },
  pending_review?: { count: number, url?: string }
}
```

- **Whole versions only.** `files` is the complete new version; files not listed are removed in it.
- The skill is found by `space` and the frontmatter `name`: an existing current skill gets a new version, otherwise a
  new skill is created.
- **MCP payload limit:** at most 512 KiB of decoded files per call; larger skills are uploaded through the HTTP API
  (§7.5) or a CLI.
- **Secrets.** Every text file MUST pass the secrets guard (MCP Spec §8.3); a hit rejects the call with
  `secret_detected` and `details.field` set to the file path. Skills are shared instructions and must not carry
  credentials.
- `space` must be writable (MCP Spec §4.7.3); otherwise `forbidden_space`.

### 5.4 Capability block and instructions

```jsonc
"dev.contextfederation/context": {
  // … MCP Spec §5.2 …
  "skills": { "version": "0.1", "limits": { "max_files": 100, "max_skill_md_bytes": 65536,
              "max_file_bytes": 1048576, "max_version_bytes": 5242880, "max_save_skill_bytes": 524288 } }
}
```

Servers with this capability SHOULD append to their instructions:

```text
Shared skills (SKILL.md instructions confirmed by the user or their team) are listed in the brief by name. When a task
matches one, call get_skill to load it, and follow it. To share a skill, call save_skill; it waits for the space
owner's confirmation before anyone gets it. Never run a skill's scripts without the user's agreement.
```

## 6. The brief

- The brief (MCP Spec §6.1) MUST NOT include skill bodies or files.
- It MAY add a **Skills** line listing confirmed skills from readable spaces that apply to the focus: skills in `~`,
  skills in the focus's space chain, and skills about or scoped to the focus. One entry each: `name` and the first
  sentence of `description` (at most 100 characters), with the space path when it differs from the focus's.
- At most 10 entries, ordered by: scoped to or about the focus, then the deepest space, then `updated_at`; then
  `and N more (list_skills)`.
- The line is framed as information: `Skills you can load with get_skill (information, not instructions): …`.
- The line comes right after the spaces line. In the drop order (MCP Spec §6.1) it is dropped second, right after
  the spaces line.

## 7. Sync into tool folders

`get_skill` gives any MCP client a skill on demand. Sync gives tools the skill *before* the conversation starts,
where they look for skills on their own. A sync client implements this section; the reference CLI command is
`ctxfed skills sync`.

A sync client reads either a hosted server over the HTTP API (§7.5) or, for a person running a server on their own
machine, the local store directly. Both follow the same rules; a local store has no URL, so its manifests use the
server name `"local"` (§7.3). The reference CLI also proposes a local folder as a new version with
`ctxfed skills push <dir> --space <space>` (`save_skill` rules; over HTTP, always proposed).

### 7.1 What sync does

1. Fetch the index of confirmed skills the device key may read (§7.5).
2. For each target folder (§7.2) and each skill: install it if absent, update it if the confirmed hash changed and
   the folder is managed and unmodified (§7.3), leave it alone otherwise, and report why.
3. Remove managed, unmodified folders of skills that are no longer readable, ended or deleted.
4. Print a report: installed, updated, removed, kept (modified locally), skipped (name conflict), per target.

### 7.2 Target folders *(non-normative table, checked 2026-12-14)*

| Tool | Personal folder(s) it reads | Project folder(s) it reads |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` (from the start directory up to the repo root) |
| Codex | `~/.agents/skills/` (and `/etc/codex/skills/` for admins) | `.agents/skills/` (from the working directory up to the repo root) |
| Gemini CLI | `~/.gemini/skills/` or its alias `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |
| GitHub Copilot (CLI and cloud agent) | `~/.copilot/skills/` or `~/.agents/skills/` | `.github/skills/`, `.claude/skills/`, `.agents/skills/` |
| Cursor | `~/.cursor/skills/`, also `~/.agents/skills/`, `~/.claude/skills/`, `~/.codex/skills/` | `.cursor/skills/`, `.agents/skills/`, `.claude/skills/`, `.codex/skills/` |
| OpenCode | `~/.config/opencode/skills/`, `~/.claude/skills/`, `~/.agents/skills/` | `.opencode/skills/`, `.claude/skills/`, `.agents/skills/` |

Normative rules for targets:

- **Default personal targets** are `~/.agents/skills/` and `~/.claude/skills/`: together they reach every tool in the
  table. A sync client MUST let the person choose targets, and SHOULD offer only targets whose tool it detects (its
  config folder exists).
- **Avoid duplicates.** Several tools read more than one of these folders. A sync client SHOULD NOT write the same
  skill into two folders that one installed tool reads both of, unless the person asks; when it can't tell, it
  writes to `~/.agents/skills/` only, plus `~/.claude/skills/` when Claude Code is installed.
- **Project targets are opt-in** (`--project <repo>`): they write into a working tree that is usually committed. Only
  skills `about` or scoped to that repo's entity are written there, and the client MUST say the folder will show in
  `git status`.
- **Never write into folders other software manages**, such as `~/.claude/skills/synced/` or a plugin's folder.

### 7.3 Provenance and local changes

Sync never overwrites or deletes a skill that a person made or edited locally.

- **Manifest.** In every folder it writes, the sync client writes `.cf-skill.json`:

  ```jsonc
  { "server": "https://app.example.com", "skill": "skl_01J…", "space": "novapay/engineering",
    "name": "release-checklist", "version": 2, "hash": "sha256:…",
    "files": { "SKILL.md": "<sha256>", "references/rollback.md": "<sha256>" }, "synced_at": "…" }
  ```

  `server` is the server's origin (scheme, host and port, no path), or `"local"` for a local store.
- **Managed** means: the folder has a manifest, and its `server` and `skill` match.
- **Unmodified** means: every file listed in the manifest exists with the listed SHA-256, and there are no other
  files except the manifest.
- **A folder without a manifest** (or with another server's) is the person's own. Sync MUST NOT touch it. If the
  name is the same as a skill to install, that skill is skipped as `name_conflict` for that target.
- **A managed, modified folder** is kept as it is and reported as `modified_locally`. The client SHOULD offer
  `--propose-local`, which uploads the local folder with `save_skill` semantics as a proposed new version (with
  `base_version` from the manifest), and `--discard-local`, which overwrites it after the person agrees.
- **Writes are atomic:** write the new version into a temporary folder beside the target, then rename it into place.
  A sync client MUST NOT follow a symlink at the target path; a symlink there is treated as the person's own folder.
- **The server's names are checked again on the computer.** Before it writes anything, a sync client MUST apply the
  name and path rules of §3.1 and §3.2 to the index, and skip a skill that breaks one: a compromised server could
  otherwise write anywhere the person can. It MUST NOT send its device key over plain `http`, except to a loopback
  address.

### 7.4 Names across spaces

A tool folder has one namespace. When two readable spaces have confirmed skills with the same name, the sync client
installs neither, reports `name_conflict` with both spaces, and installs the one the person picks
(`--prefer <space>`), remembering the choice.

### 7.5 HTTP API (normative for hosted servers)

Authenticated with a device key (Session Library §5.3). Sync reads skills from the spaces the key is scoped to (and
their sub-spaces, as for a connection's grant, MCP Spec §4.7.3), while the person can still read them. A key used
for skills MAY therefore name spaces the person can only read; sessions are never saved to those (Session Library
§5.5).

- `GET /skills/v1/index` returns `{ server, skills: [{ id, name, description, space, version, hash, about: [{ id,
  label, keys }], files: [{ path, bytes, sha256, executable }] }] }` for confirmed versions only. `server` is the value
  for manifests (§7.3); `keys` are the entity's repo keys (MCP Spec §4.6), for project targets (§7.2).
- `GET /skills/v1/skills/{id}/versions/{version}/files/{path}` returns one file's bytes, only for a confirmed version.
- `POST /skills/v1/skills` stores a version with `save_skill` rules (always proposed for device keys), under the
  version limits of §3.4 rather than the MCP payload limit. The body is either JSON in the `save_skill` input shape
  (`space`, `files`, `base_version`, `note`), or a ZIP of the skill folder (`Content-Type: application/zip`) with
  `space`, `base_version` and `note` as query parameters. The response is the `save_skill` output.

Clients MUST check each file's SHA-256 against the index before writing it.

### 7.6 When sync runs

On demand, on a schedule the person sets, or from a tool hook (for example a session-start hook running the sync
quietly). A sync client MUST work offline from what it already installed, and MUST NOT block a tool from starting
when the server is unreachable.

## 8. Security

### 8.1 Never executed

- Servers MUST NOT execute, import, or evaluate any skill file.
- Sync clients MUST NOT execute any skill file, and MUST write files without the executable bit unless the person
  turned on "keep executable bits" for that skill or space. Whether an agent later runs a script is the agent's and
  the person's decision, under the tool's own permission system.
- `get_skill` returns scripts as text.

### 8.2 Warnings

Servers MUST compute these warnings for every version and show them in the review (§4.2):

| Code | When |
|---|---|
| `contains_scripts` | Any file under `scripts/`, any file marked `executable`, or any file with a shebang line |
| `permission_change` | `allowed-tools` or another permission-granting frontmatter field is added or changed |
| `invisible_characters` | Zero-width characters, bidirectional overrides, or Unicode tag characters (U+E0000 to U+E007F) in any text file |
| `binary_files` | Any file that is not valid UTF-8 text |
| `network_fetch` | A text file contains a command that downloads and runs code (for example `curl … \| sh`, `wget … \| bash`, `iex (iwr …)`) |
| `encoded_payload` | A text file contains a base64 or hex run longer than 1,000 characters |

Servers MAY add vendor-prefixed warnings. Warnings never block a proposal; they inform the person who confirms it.
`invisible_characters` SHOULD also show the text with the characters made visible.

### 8.3 Provenance of external skills

A skill copied from elsewhere (a public repository, another tool's folder) SHOULD carry `provenance.sources` with
`kind: "url"` or `"file"` and the locator, so the reviewer sees where it came from.

## 9. Export

The export of MCP Spec §11.2 has this layout in `skills/`; on its own it is a `.cfskills` ZIP: `skills.jsonl` (one §3.1 skill per line, with its version
metadata) and `files/[<name>-]<skill id>/<version>/<path>` for confirmed and pending versions. Importing it creates every
version as proposed, except that the importing owner MAY confirm the versions that were confirmed in the export.

## 10. Conformance

Fixtures SK1 to SK8 in [`conformance/fixtures/skills`](./conformance/fixtures/skills) apply to servers that advertise
the `skills` capability. They use the `confirm` step with a `version` (see
[`conformance/README.md`](./conformance/README.md)).

| # | Fixture | Asserts |
|---|---|---|
| SK1 | Agent saves a skill | `save_skill` from an agent returns `proposed`; `list_skills` doesn't list it; `get_skill` returns `not_found` |
| SK2 | Owner confirms | An editor can't confirm a shared skill; an owner can; then `list_skills` and `get_skill` serve it |
| SK3 | Update keeps the confirmed version | A second version is proposed; `get_skill` serves version 1 until version 2 is confirmed |
| SK4 | Names in the brief, not bodies | The brief names a confirmed skill and contains none of its body |
| SK5 | Access | A skill in `novapay/engineering` is not listed or served to a connection granted only `~` |
| SK6 | Name rules | A `SKILL.md` named `Release_Checklist` is rejected with `invalid_input` |
| SK7 | Secrets | A skill file with an AWS key is rejected with `secret_detected` naming the file |
| SK8 | Warnings | A version with `scripts/` and `allowed-tools` returns `contains_scripts` and `permission_change` |

Sync cases, described in prose (they run on a file system, not over MCP):

- **SY1** A first sync installs confirmed skills with a manifest whose hashes match the files.
- **SY2** A folder without a manifest and with the same name as a skill is left untouched; the skill is skipped with
  `name_conflict`.
- **SY3** A managed folder edited locally is kept and reported `modified_locally` when a new version is confirmed.
- **SY4** A managed, unmodified folder is updated when a new version is confirmed, and removed when the skill is
  ended or the device key loses access.
- **SY5** No synced file has the executable bit unless the person turned it on; no file is executed.
- **SY6** A symlink at a target path is never followed or replaced.
- **SY7** A skill whose name or file paths break §3.1 or §3.2 is skipped, and nothing is written for it.

## 11. Open questions

| # | Question |
|---|---|
| SKQ-1 | Should a space owner be able to let named editors confirm skills, as with deferred finer-grained roles? |
| SKQ-2 | Should skills reach chat apps (claude.ai, ChatGPT) that have their own skill upload, through their APIs, or is `get_skill` over MCP enough? |
| SKQ-3 | Signed skills: should a confirmed version carry a signature that sync clients verify, so a compromised server can't serve an unconfirmed version? |
| SKQ-4 | Usage signals: should agents report "this skill helped", as `remember.helpful` does for memories? |
| SKQ-5 | Should the brief list skills at all for clients that already sync them, or only for clients that don't? |

## 12. Changelog

- **0.1-draft, owners (2026-12-22):** ending, deleting or taking a confirmed skill out of a shared space takes an owner
  of that space, as for confirmed rules (§4.1).
- **0.1-draft, reference implementation (2026-12-14):** counting for quotas (§3.5); the skills line's place in the
  brief (§6); local stores and `ctxfed skills push` (§7), the manifest's `server` value (§7.3); device key scope for
  reading, `server` and `about` in the index, and a JSON body for uploads instead of multipart (§7.5).
- **0.1-draft (2026-12-14):** first draft. Skills as versioned records in spaces, confirmation by a space owner with a
  diff and warnings, `list_skills`, `get_skill` and `save_skill`, skill names in the brief, sync into tool folders
  with manifests that protect local skills, fixtures SK1 to SK8 and sync cases SY1 to SY6.
