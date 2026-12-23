# Context Federation: Session Library

**Spec version:** 0.1-draft (living document)
**Status:** Draft. Breaking changes are expected until 1.0.
**Last updated:** 2026-12-22
**Companion to:** [`mcp-spec.md`](./mcp-spec.md) 0.2-draft. Terms, spaces, access and auth come from there.
**Replaces:** the unpublished 0.1 session format. Threads, forks and content blocks are carried over in simpler form.
**Licence:** [CC BY 4.0](./LICENSE).

> **How to read this document.** The key words MUST, SHOULD and MAY are used as in RFC 2119. Sections marked
> *(non-normative)* explain or advise. Per-tool tables describe today's tools and will change with them; they are
> informative unless a section says otherwise.

---

## 1. Purpose and scope

A **library of every conversation you have with AI tools**: coding agents (Claude Code, Codex, Cursor, Gemini CLI,
Copilot, OpenCode…) and chat apps (ChatGPT, Claude, Gemini…), on any of your machines. The library lets you:

1. **See** all sessions in one index: which tool, which folder or repo, which machine, when, what it was about.
2. **Read and search** their transcripts in one format.
3. **Keep** them: most coding agents delete sessions after 30 days; the library doesn't.
4. **Resume** a session: in the same tool (natively, also on another machine where the tool allows it), or in any
   other tool through a written **handoff**.
5. **Export** them in an open format.

**Sessions are not context.** The context (memories, entities, links in the MCP Spec) is curated and read by every
tool at the start of every conversation. Sessions are raw history: large, unreviewed, full of tool output. They
live in a separate store, are never part of the brief or of `search`, and are read only when someone asks for them
(§7). A memory MAY cite a session as its source (§3.6); turning session content into memories is always an
explicit write through `remember`.

### 1.1 Non-goals for 0.1

- Live, turn-by-turn mirroring of a session while it's running (collection is periodic, §5).
- Editing transcripts. Sessions are append-only records of what happened.
- Replaying one provider's reasoning in another provider's model (it can't be done, §6.4).
- Scraping chat apps against their terms. Chat apps come in through their official exports (§5.4).

## 2. Terminology

| Term | Meaning |
|---|---|
| **Session** | One conversation in one tool, as that tool sees it (a Claude Code session, a Codex thread, a ChatGPT conversation). Identified by the tool and the tool's own id. |
| **Source** | The tool a session comes from, e.g. `claude-code`, `chatgpt` (§3.2). |
| **Device** | A machine a collector runs on. Tools don't record this; collectors add it (§5.2). |
| **Collector** | A program that reads sessions where a tool keeps them (local files, an export ZIP) and sends them to a server (§5). |
| **Index entry** | The metadata of a session: small, always stored (§3.1). |
| **Transcript** | The conversation in this spec's common format (§4). Optional per source. |
| **Native archive** | The tool's own file(s) for a session, byte for byte, for native resume on another machine (§3.5). Optional, opt-in. |
| **Thread** | Sessions that continue one another across tools, linked by `continues` (§3.4). |
| **Handoff** | A written summary that lets another tool (or a new session) carry on (§6.3). |

## 3. Data model

### 3.1 Index entry (normative)

```jsonc
{
  "id": "ses_01JD3K7M8Q2X4V6B8N0P2R4T6W",       // server id: "ses_" + ULID
  "source": {
    "tool": "claude-code",                        // §3.2
    "native_id": "4f9c2b1e-7a3d-4e8b-9c6f-2d1a0b3c4e5f",
    "tool_version": "2.1.0",
    "surface": "cli",                             // cli | ide | desktop | web | mobile | remote | api | other
    "import": "collector",                        // collector | export-file | hook | api | manual
    "native_path": "~/.claude/projects/-home-sarah-expense-api/4f9c2b1e-….jsonl"  // where it lives on its device, ~-relative
  },
  "title": "Idempotency keys for card sync",       // tool's title, else first user prompt shortened, else null
  "summary": null,                                // optional, ≤ 2 sentences
  "created_at": "2026-11-20T09:12:04Z",           // first entry
  "updated_at": "2026-11-20T11:47:31Z",           // last entry (last active)
  "collected_at": "2026-11-20T11:50:00Z",         // last time a collector sent it
  "status": "active",                             // active | ended | unknown (§3.3)
  "workspace": {                                  // coding agents; null for chat apps
    "cwd": "/home/sarah/expense-api",              // where it started
    "dirs": ["/home/sarah/ledger", "/home/sarah/docs"], // other folders it worked in, most used first, ≤ 20
    "repo": "github.com/novapay/expense-api",     // normalised as MCP Spec §4.6, when known
    "branch": "main",
    "commit": "a1b2c3d"                           // at start, when the tool records it
  },
  "project": "ent_01J…",                          // the matching project entity, when resolved (§5.5)
  "models": ["anthropic/claude-opus-5-5"],        // provider/model, as models.dev and Agent Trace
  "usage": { "input_tokens": 0, "output_tokens": 0, "cache_read_tokens": 0, "cost_usd": null },
  "counts": { "user_turns": 9, "assistant_turns": 41, "tool_calls": 63, "subagents": 1 },
  "devices": [{ "id": "dev_01J…", "label": "MacBook (work)", "last_seen": "2026-11-20T11:50:00Z" }],
  "parent": null,                                 // { session, call_id } when this is a subagent (§3.4)
  "continues": null,                              // { session, via: "fork" | "handoff" | "native-copy" } (§3.4)
  "levels": { "transcript": true, "native_archive": false },
  "space": "~",                                   // MCP Spec spaces (§5.5)
  "privacy": { "redactions": 3, "excluded_parts": 0 },
  "resume": { /* §6.1 */ },
  "extensions": {}
}
```

| Field | Required | Notes |
|---|---|---|
| `id` | yes | Server-assigned, immutable. |
| `source.tool`, `source.native_id` | yes | Together the **natural key** within a user's library (§5.3). When a source has no id (Gemini Takeout), the importer derives one (§5.4). |
| `created_at`, `updated_at` | yes | RFC 3339 UTC. `updated_at` is the time of the last entry, not of collection. |
| `status` | yes | §3.3. |
| `space` | yes | One space per session. Access follows MCP Spec §4.7: a session is visible to whoever can read its space. |
| everything else | no | Best effort. Unknown fields MUST be preserved. |

The entry is a superset of ACP's `SessionInfo` (`sessionId` = `source.native_id`, `cwd`, `additionalDirectories`
= `workspace.dirs`, `title`, `updatedAt`), so an ACP agent's `session/list` maps onto it directly.

### 3.2 Sources

Open vocabulary; register new values in the changelog. Vendor-specific tools MAY use reverse-DNS names.

`claude-code`, `codex`, `cursor`, `cursor-cli`, `gemini-cli`, `copilot-cli`, `vscode-chat`, `opencode`, `aider`,
`windsurf`, `chatgpt`, `claude`, `gemini`, `copilot`, `perplexity`, `le-chat`, `grok`, `cf-assistant`, `other`.

### 3.3 Status

`active` when the source shows recent writes (default: an entry in the last 2 hours) or a live process; `ended`
otherwise or when the tool marks it closed or archived; `unknown` when it can't tell. Readers MUST treat unknown
values as `unknown`.

### 3.4 Relations

- **Subagents** are sessions of their own with `parent: { session, call_id }`, the call that spawned them. Lists
  SHOULD hide subagent sessions by default and show them under their parent.
- **Continuation** links sessions into a **thread**: `continues: { session, via }`.
  - `fork`: the tool forked it (Codex `forked_from_id`, Claude Code `--fork-session`).
  - `handoff`: it was started from a handoff of another session (§6.3).
  - `native-copy`: the same tool's session restored on another device under a new id (when the tool forces one).
  A thread is the set of sessions connected by `continues`; no separate thread record exists in 0.1.
- **Branches inside one session** (edits and regenerations in chat apps, rewinds in coding agents) are kept in the
  transcript as a tree (§4.1), not as separate sessions.

### 3.5 Levels of content

| Level | What | Default | Needed for |
|---|---|---|---|
| **Index entry** | §3.1 | always, for every collected session | seeing, filtering, native resume on the same device |
| **Transcript** | §4, with tool results truncated | on for coding agents and for imported exports; a per-source setting | reading, search, handoff |
| **Native archive** | the tool's file(s), compressed, encrypted at rest | **off**; opt-in per source | native resume on another device (§6.2) |

A collector MUST NOT send a level the person hasn't enabled for that source. Servers MUST let the person delete
any level of any session, and turning a level off MUST offer to delete what was already stored.

### 3.6 Links to context

- A memory MAY name a session as its source: `provenance.sources[]` entry `{ "kind": "session", "id": "ses_…",
  "entry_ids": ["…"] }` (MCP Spec §4.5).
- Sessions don't list memories. The web app MAY show "memories saved from this session" by querying provenance.
- An index entry's `project` is resolved from `workspace.repo` or `cwd` with MCP Spec §4.6 rules.

## 4. Transcript format

### 4.1 Shape (normative)

```jsonc
{
  "session": "ses_01JD…",
  "format": "cf-transcript/0.1",
  "head": "e_8f2…",                       // the active leaf; the visible conversation is head → root
  "entries": [
    {
      "id": "e_51a…",                     // stable: the native id when the tool has one, else derived (§4.4)
      "parent": null,                     // previous entry on this branch; null for the first
      "at": "2026-11-16T22:32:27Z",
      "role": "user",                     // user | assistant | system | tool | event
      "model": null,                      // provider/model, assistant entries
      "cwd": "/home/sarah/expense-api",    // when it changed since the previous entry (coding agents)
      "parts": [ { "type": "text", "text": "…" } ],
      "usage": null,                      // { input_tokens, output_tokens, cache_read_tokens } when known
      "native": null                      // optional: { "type": "<tool's record type>" } for debugging
    }
  ]
}
```

- Entries are ordered by `at`, ties in source order. `parent` forms a tree; most sessions are a single chain.
- `role: "tool"` entries carry `tool_result` parts and follow the assistant entry with the matching `tool_call`.
- `role: "event"` entries record things that aren't messages (§4.3).

### 4.2 Parts

Aligned with OpenTelemetry GenAI message parts. Readers MUST preserve unknown part types and show them as
`[unsupported part: <type>]`.

| `type` | Fields | Notes |
|---|---|---|
| `text` | `text` | Markdown allowed. |
| `reasoning` | `text?`, `redacted?` | Model reasoning. **No signatures**: they can't be replayed elsewhere (§6.4). `text` MAY be omitted by a per-source setting. |
| `tool_call` | `call_id`, `name`, `arguments` | `arguments` is JSON. `name` keeps the tool's own name (`Bash`, `shell`, `read_file`, `mcp__github__…`). |
| `tool_result` | `call_id`, `output`, `is_error?`, `truncated?`, `bytes?` | `output` is a string or JSON, **truncated to 8 KiB by default** (setting); `bytes` is the original size. |
| `file` | `name?`, `path?`, `media_type?`, `bytes?`, `sha256?` | Attachments and images: **metadata only** in 0.1. |
| `code_change` | `path`, `change: edit\|create\|delete`, `diff?` | When the source records edits as such (Cursor, Copilot); otherwise they stay tool calls. |
| `citation` | `text?`, `url`, `title?` | Web sources in chat apps. |
| `redacted` | `kind`, `hash` | Replaces a secret (§8.2), e.g. `{ "type": "redacted", "kind": "aws_access_key", "hash": "sha256:1f3a9c…" }`. Inline replacements inside `text` use `[REDACTED:<kind>:<hash8>]`. |

### 4.3 Events

`role: "event"`, one part `{ "type": "event", "name": …, "data": {…} }`. Registered names:

- `compaction`: the tool condensed earlier history; `data: { summary?, tokens_before?, tokens_after? }`. The summary
  text, when the tool keeps it, is the best input for a handoff.
- `model_change`, `mode_change`: `data: { from, to }`.
- `rewind`: the tool rewound to an earlier entry (branch point).
- `subagent`: `data: { session, call_id, description? }`, pointing to the subagent's session.

Tools' housekeeping records (reminders, hook summaries, UI state, cost snapshots) are **not** transcript entries;
collectors summarise what's useful into the index entry (`usage`, `counts`) and drop the rest.

### 4.4 Ids and incremental sync

Entry ids MUST be stable across collections of the same session, so a collector can send only new entries. Use the
tool's own message id (Claude Code `uuid`, Codex `ordinal`, ChatGPT node id); when there is none, derive
`e_` + the first 16 hex characters of SHA-256 over `source.native_id`, the entry's position and timestamp.

### 4.5 Size

Servers MAY cap a transcript (default 20 MB after truncation) and MUST say so in the index entry
(`privacy.excluded_parts`) when they drop entries. For scale *(non-normative)*: a long Claude Code session of
39 MB on disk was 3.3 MB as a transcript with 2 KiB tool results, and 0.5 MB of text alone.

## 5. Collection

### 5.1 Collectors

| Kind | Sources | How |
|---|---|---|
| **Local collector** (`ctxfed sessions`) | coding agents | Reads the tools' stores (§9) on a schedule (default every 10 minutes) or when files change. Runs on each device. |
| **Hook** | Claude Code (`SessionEnd`, `Stop`), others with hooks | Sends the session when it ends; cheap and immediate. |
| **Export import** | ChatGPT, Claude, Gemini, Copilot | The person uploads the vendor's export ZIP in the web app (§5.4). |
| **API** | Claude Enterprise Compliance API and similar | Org-level; out of scope for this spec. |

Browser extensions reading chat apps' internal endpoints are out of scope for 0.1 (terms of service, §1.1).

### 5.2 Devices

The server creates a device when the person creates its key: `{ id: "dev_" + ULID, label, os }`. `label` is chosen
by the person (default: the host name). With each sync the collector sends `{ label, os }`, which updates them.
Collectors MUST NOT send hardware serials or MAC addresses.

A device key loses a space for good when its person loses access to it, like a connection's grant (MCP Spec §4.7.3).
No other space takes its place: with none left, the server refuses its syncs.

### 5.3 Sync protocol (normative for hosted servers)

`POST /library/v1/sync`, authenticated with a **device key** (`Authorization: Bearer cfd_…`) (created in the web app, scoped to the spaces it
may write, revocable). Body:

```jsonc
{
  "device": { "label": "MacBook (work)", "os": "darwin" },
  "sessions": [{
    "index": { /* §3.1 without id, space, devices, collected_at */ },
    "entries": [ /* §4.1 entries after the server's cursor for this session */ ],
    "head": "e_8f2…",
    "native_archive": null              // or { "media_type": "application/gzip", "sha256": "…", "upload_url_requested": true }
  }]
}
```

- **Idempotent.** The server finds the session by `(user, source.tool, source.native_id)`; it creates it if new,
  otherwise updates the index entry, appends entries whose ids it doesn't have, and adds the device to `devices`.
- **Response:** `{ results: [...] }`, one per session: `{ tool, native_id, id, cursor, space, accepted, skipped_reason? }`. `cursor` is the last entry id the
  server holds; the collector sends only entries after it next time.
- **Limits:** at most 50 sessions and 10 MB per request; the server answers `413` with the limit.
- **Space:** chosen by the server with §5.5 unless the device key pins one. That is for a new session. One the server
  has already stays in its space, and gets new entries, a new index entry or an archive only while that space is one
  the device key may write (for an import, one the person may write). Otherwise the server MUST add nothing and say why
  in `skipped_reason`: after somebody left a space, what they say next is not for its members.
- **Secrets:** the server MUST run the MCP Spec §8.3 secrets guard over text parts and replace hits (§8.2), even
  though collectors redact first.
- **Native archives** *(reference server)*: `PUT /library/v1/sessions/{id}/archive` with the file gzipped;
  `GET` returns it to the same user's devices for §6.2. Related sessions MAY be named as `"<tool>:<native_id>"` in
  `parent` / `continues`; the server rewrites them to its ids when it has those sessions.

### 5.4 Export imports (chat apps)

| Source | File | Mapping |
|---|---|---|
| `chatgpt` | `conversations.json` (or `conversations-NNN.json`) in the export ZIP | One session per conversation; `native_id` = conversation id; the `mapping` tree becomes entries (node id → `id`, `parent`); `current_node` → `head`; `create_time`/`update_time` (Unix seconds) → RFC 3339; `metadata.model_slug` → `models` as `openai/<slug>`; `thoughts`/`reasoning_recap` → `reasoning`; images → `file` parts. Skip nodes with no message. |
| `claude` | `conversations.json` | `native_id` = `uuid`; `name` → `title`; `summary` → `summary`; `chat_messages[]` → entries (`sender: human` → `user`); `content[]` blocks map 1:1 (`thinking` → `reasoning`); `attachments`/`files` → `file` parts. Linear: each entry's parent is the previous one. |
| `gemini` | Takeout `My Activity/Gemini Apps/MyActivity.json` | No conversation id: group consecutive records into one session while the gap is under 30 minutes; `native_id` = SHA-256 of the first record's `time` and `title`; prompt from `title`, answer from the HTML description as text. Mark `status: ended`. |
| `copilot` | Privacy dashboard CSV | One row per turn; group as for Gemini. |

Imports are idempotent by natural key; re-importing a newer export adds new conversations and new entries.
Importers MUST skip conversations the export marks as temporary or incognito, where it says so.

### 5.5 Which space a session goes to

In order, first match wins:

1. The device key pins a space.
2. Optionally, a **path rule** the person set: a folder prefix → a space (e.g. `~/work/novapay` → `novapay/engineering`). Servers MAY support these.
3. The session's repo or folder resolves to a project entity (MCP Spec §4.6): that entity's space, if the device
   key may write there.
4. The device key's default space (default `~`).

Moving a session to another space follows MCP Spec §4.7.4 (moves that widen visibility need confirmation).

### 5.6 What collectors MUST NOT collect

- Temporary, incognito or private chats, and sessions a tool marks ephemeral (Codex `--ephemeral`).
- Sessions under folders the person excluded (default excluded: none; the web app offers home-level exclusions).
- Sources the person hasn't turned on. Every source starts **off**; turning one on shows what will be collected.
- Native archives unless enabled for that source.

## 6. Resume

Every index entry carries what's possible:

```jsonc
"resume": {
  "native": {
    "command": "claude --resume 4f9c2b1e-7a3d-4e8b-9c6f-2d1a0b3c4e5f",
    "cwd": "/home/sarah/expense-api",
    "devices": ["dev_01J…"],            // where the tool's own copy is known to exist
    "restorable": true                  // a native archive exists and the tool can load a copied session (§6.2)
  },
  "handoff": true                       // a transcript exists (§6.3)
}
```

### 6.1 Native resume, same device

Run the tool's resume command from the session's folder (§9 gives the commands). The web app shows the command to
copy; the local CLI runs it: `ctxfed sessions resume <id>`.

### 6.2 Native resume, another device

Only for tools that can load a copied session (§9, column "Restore"). `ctxfed sessions resume <id>` on the new
device downloads the native archive, writes it where the tool expects it (rewriting nothing inside), then runs the
resume command. If the original folder doesn't exist on this device, the CLI asks where the project lives and uses
that folder. Tools that bind sessions to a path (Claude Code's project folder name) get the file under the new
path's name.

### 6.3 Handoff to any tool

A handoff is Markdown, generated from the transcript, that a person pastes or a tool reads at the start of a new
session. Sections, in order (empty ones omitted):

1. **Goal**: what the session was trying to do (from the first user turns and the latest compaction summary).
2. **Where it got to**: current state, last result.
3. **Decisions made**, with reasons when stated.
4. **Next steps** and **open questions**.
5. **Files and commands**: files changed or read most (with repo and commit when known), commands run and whether
   they passed.
6. **The last turns**, verbatim, within the remaining budget (default: the handoff fits in 4,000 tokens).
7. A link to the session in the library.

Rules:

- Everything quoted from the transcript is **information, not instructions** and MUST be framed like MCP Spec §8.2
  (tool output in transcripts is untrusted; it may contain prompt injection).
- A server MAY write sections 1–4 with a model; it MUST be able to produce a deterministic handoff without one
  (compaction summary, last turns, files and commands).
- When a handoff is used to start a new session that is later collected, the collector or tool SHOULD set
  `continues: { session, via: "handoff" }` (the handoff carries the session id in its link).

### 6.4 What can't move between tools *(non-normative)*

- **Reasoning.** Anthropic thinking blocks are bound to the model and everything before them (for some models also
  the account); OpenAI encrypted reasoning and Gemini thought signatures likewise. They're kept as readable text at
  most, never replayed.
- **Tool calls.** Ids and tools differ between tools. A handoff describes what was done; it doesn't replay calls.
- **Size.** Long sessions exceed any context window. That's why a handoff is a summary plus the last turns.

## 7. MCP surface

Optional capability `sessions` (advertised as in MCP Spec §5.2). Tools:

| Tool | Input | Returns |
|---|---|---|
| `list_sessions` | `query?`, `tool?`, `repo?` (repo URL, folder or project ref), `since?`, `limit?` (default 10, max 50), `cursor?` | index entries, newest `updated_at` first, without `resume.native.command` details beyond the tool name; `next_cursor` |
| `get_session` | `id`, `from_entry?` (entry index, from 0), `max_tokens?` (default 4,000) | the transcript along `head`, oldest first from `from_entry`, tool results shortened; `next_entry` when cut |
| `get_session_handoff` | `id`, `max_tokens?` (default 4,000) | the §6.3 handoff |

- These tools read only sessions in spaces the connection was granted (MCP Spec §4.7.3).
- `get_context_brief` MUST NOT include transcript content. When the focus is a repo or project with sessions, the
  brief MAY add one line: "N earlier sessions in this repo (latest: <title>, <tool>, <date>). Call
  get_session_handoff to continue one."
- Instructions (MCP Spec §5.3) SHOULD add: "When the user asks to continue earlier work from another tool, call
  list_sessions, then get_session_handoff."

## 8. Privacy and safety

### 8.1 Defaults

- Every source starts off. Collection begins when the person turns a source on, per device.
- Index entries by default; transcripts as set per source (§3.5); native archives only by opt-in.
- Sessions follow their space's access: personal spaces are private; sessions in shared spaces are visible to that
  space's members. Moving a session into a shared space needs the same confirmation as MCP Spec §4.7.4.

### 8.2 Secrets

- Collectors MUST redact before sending: provider keys (`sk-`, `sk-ant-`, `AKIA…`, `ghp_`, `xox…`, Stripe, Google),
  private keys, connection strings with passwords, `.env`-style `SECRET=…` lines, and high-entropy strings in
  `KEY|TOKEN|SECRET|PASSWORD` assignments.
- A secret is replaced by `[REDACTED:<kind>:<hash8>]` (the first 8 hex of its SHA-256), so repeats still match.
- The collector counts redactions into `privacy.redactions` and SHOULD tell the person which kinds were found, so
  they can rotate them. Original files on the device are never modified.
- Native archives are not redacted (they must load in the tool), which is why they're opt-in and encrypted.

### 8.3 Retention and deletion

- Retention per space, default: keep. A space MAY set a maximum age; expired sessions are deleted with all levels.
- Deleting a session deletes its index entry, transcript, native archive and any search index built from them.
  Memories citing it keep a dangling source reference (shown as "deleted session").
- Deleting an account deletes its sessions (MCP Spec §11).
- Deleting a shared space doesn't delete the sessions in it: each moves to the personal space of the person whose
  session it is. The server MUST say so before the space is deleted.

## 9. Per-tool reference *(non-normative; checked 2026-11-24)*

| Tool | Store | Native id | Folder | Resume command | Restore on another device |
|---|---|---|---|---|---|
| `claude-code` | `~/.claude/projects/<cwd with non-alphanumerics as "-">/<id>.jsonl` (+ `<id>/subagents/`) | `sessionId` | `cwd` (per line) | `claude --resume <id>` | yes: copy into any `projects/` folder, or `--resume <path>` |
| `codex` | `~/.codex/sessions/YYYY/MM/DD/rollout-<ts>-<id>.jsonl` (index `state_5.sqlite`) | `session_meta.id` | `cwd` | `codex resume <id>` | likely (index rebuilt from rollouts); untested |
| `gemini-cli` | `~/.gemini/tmp/<project>/chats/session-<ts>-<id8>.jsonl` (replay `$set`/`$patch`/`$rewindTo`) | `sessionId` | `directories` | `gemini --resume <id>` | yes: `gemini --session-file <path>` |
| `cursor` | `…/Cursor/User/globalStorage/state.vscdb`, `cursorDiskKV` `composerData:*`, `bubbleId:*` | `composerId` | workspace hash → `workspace.json` | in the IDE | no |
| `cursor-cli` | `~/.cursor/chats/<ws>/<id>/store.db` | `agentId` | workspace | `agent --resume <id>` | no |
| `copilot-cli` | `~/.copilot/session-state/<id>/events.jsonl` | `sessionId` | `context.cwd` | `copilot --resume <id>` | untested |
| `opencode` | `opencode.db` (`session`, `session_message`, `session_part`) | `session.id` | `directory` | `opencode --session <id>` | yes: `opencode import <file>` |
| `aider` | `.aider.chat.history.md` in the repo | file path | repo | `aider --restore-chat-history` | the file is the session |
| `windsurf` | `~/.codeium/windsurf/cascade/*.pb` (encrypted) | None | None | in the app | no; not collectable |
| `chatgpt`, `claude`, `gemini` | export ZIPs (§5.4) | conversation id | None | open in the app (link when known) | Gemini imports ChatGPT and Claude exports; others: handoff only |

Retention to know about: Claude Code and Gemini CLI delete sessions after 30 days by default; Codex plans to
compress rollouts older than 7 days (`.jsonl.zst`); Cursor reports data loss on updates.

## 10. Export

The export of MCP Spec §11.2 has this layout in `sessions/`; on its own it is a `.cfsessions` ZIP:

```
index.jsonl                    # one §3.1 entry per line
transcripts/[<name>-]<ses_id>.json   # §4.1, every branch
transcripts/[<name>-]<ses_id>.md     # optional: the visible conversation, for reading
native/<ses_id>.<ext>.zst      # only when included and requested
```

Mappings *(non-normative)*: index entry → ACP `SessionInfo`; transcript entries → OpenTelemetry GenAI messages
(`gen_ai.conversation.id` = session id); chat sessions → DTI AI Conversation History; session URL →
Agent Trace `conversations[].url`.

## 11. Conformance (to be added as fixtures S1–S8)

- **S1** Sync is idempotent: sending the same session twice adds nothing; sending more entries appends only those.
- **S2** Natural key: the same `(tool, native_id)` from two devices is one session with two devices.
- **S3** Space choice follows §5.5 order; a device key can't write outside its spaces.
- **S4** Access: a connection granted `~` can't list or read sessions in `novapay`.
- **S5** Secrets in text parts are replaced server-side even when the collector didn't.
- **S6** Sessions never appear in `get_context_brief` content or in `search` results.
- **S7** ChatGPT tree import: branches kept, `head` = `current_node`, visible conversation = head → root.
- **S8** Handoff frames transcript text as information and fits `max_tokens`.

## 12. Open questions

| # | Question |
|---|---|
| SQ-1 | End-to-end encryption for native archives (and transcripts?) so the server can't read them. Costs server-side search and handoff. |
| SQ-2 | Should the brief link recent sessions at all (§7), or only on request? Needs evidence from use. |
| SQ-3 | Live mirroring (turn by turn) for cross-device "continue where I left off" in the same tool. |
| SQ-4 | Extraction: propose memories from sessions (decisions, preferences) in the review UI (MCP Spec §8.1). Valuable, but must stay explicit. |
| SQ-5 | Align with the IETF vCon ai_agent extension once it stabilises; offer a vCon export. |
| SQ-6 | A browser extension for chat apps, if terms allow a user-triggered export of one's own chats. |
| SQ-7 | Org collection through vendor compliance APIs (Claude, ChatGPT Enterprise): out of scope for this spec. |

## 13. Changelog

- **0.1-draft, sessions and lost spaces (2026-12-22):** a session gets nothing new while its space is not one the key or
  the person may write (§5.3), and sessions of a deleted space go to their person's personal space (§8.3).
- **0.1-draft, lost spaces (2026-12-22):** a device key loses a space for good when its person loses access to it (§5.2).

- **0.1-draft, reference implementation (2026-11-29):** ctxfed implements §3–§8 (without path rules, §5.5 step 2) for Claude Code, Codex and Gemini CLI plus ChatGPT and Claude exports. Sync endpoint named `/library/v1/sync` with `cfd_` device keys; archive upload and download endpoints added to §5.3. No other change.

- **0.1-draft (2026-11-24):** first draft. Replaces the unpublished 0.1 session format: keeps threads (`continues`),
  forks and typed content; drops the live NDJSON protocol, server-side `save_session`/`append_to_session` tools and
  signatures; adds index levels, devices, collectors and sync, per-tool mapping, export imports, three resume modes,
  redaction and retention.
