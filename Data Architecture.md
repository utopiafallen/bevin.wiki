# Bevin — Data Architecture

> This is the authoritative statement of what exists: the entities, their fields,
> their relationships, and the data-level invariants. It describes the current
> architecture — when it changes, the page changes with it.

## 1. Goals and Principles

- **Data-first** — the model ("the brain") is swappable. No model-specific state in the schema.
- **Portable by default** — a user's entire data directory = exportable to another instance. No external service is required to start.
- **Server-side by default** — data does not leave the server unless the user explicitly enables web search (query text goes to the external API) or connects an external model (prompt + response go to the provider).
- **Local-first, self-contained** — a single Go binary. The SQLite database is on local disk. No build step.
- **Small, typed, queryable** — each entity is a row with a few meaningful columns. Relationships are explicit. No blobs.
- **One conversation = one room** — a 1:1 chat and a group conversation are the same entity (P2, Room), differing only in membership.

## 2. Storage Model

Three storage components:

- **Server store (server.db)** — one file, admin-only:
  - user directory (S1 users)
  - local IdP password hashes (P8 credentials, argon2id)
  - auth sessions (P8 sessions)
  - agent-mail identities (S4)
  - tool quota counters (S2)
- **Per-user store (bevin.db)** — one file per user under `users/<handle>/bevin.db`; the unit of export/import/delete:
  - rooms (conversations) (P2), messages (P3, + FTS5 index)
  - memories (P4), memory provenance (P5)
  - tasks (P6, the execution substrate of jobs), task dependencies (P6*)
  - tool calls (P7), audit events (P9)
  - user-global skills (P10)
  - workspaces (P11), workspace files (P12)
  - profile (P1)
  - agent messages (P23), user state (P24), push subscriptions (P25), egress events (P26)
  - cron jobs (P21), cron runs (P22)
  - attachments (P20)
- **Vector index (Qdrant sidecar)** — a sidecar process (one per server, the same class as the llama sidecar) holding per-user collections of embedded conversation messages and workspace document chunks. It is the *searchable* representation, not the source of truth: the per-user SQLite store holds the authoritative ordered transcript and the file rows, carries no vectors, and does no similarity math. Best-effort: an embedding or upsert failure is logged and the turn proceeds (chat never breaks on an index outage); a search against a missing or empty collection returns no hits.
- **Node registry (S3 — DESIGN — not implemented)** — planned: one row per connected device, in server.db.

The split, one line each:

- SQLite holds everything queryable in SQL — the per-user store is the user's entire portable data (no exceptions), the server store is the user directory and server-level state.
- Qdrant (the per-user vector index) holds the searchable representation of conversation history and workspace documents — embedded points, not the source of truth.
- Workspace files (P12) live on disk under the workspace path, not in the DB — the DB row is a pointer + hash + size.
- The KV cache (llama.cpp slot cache) lives on disk next to the user data, keyed by conversation id; bevin tracks which backend holds each conversation's cache (P2.kv_cache_backend) and saves it after every turn — except system-owned conversations, which never save/load it, and archiving deletes the conversation's entries + clears the holder.
- The node registry (S3) is the only user-data exception that lives in server.db: the cross-user device table a per-user DB structurally cannot hold (DESIGN — not implemented).

## 3. Per-User Data Layout

```
data/
  users/
    <handle>/
      bevin.db           # P1–P7, P9–P12, P20–P26 (all per-user data)
      kv-cache/          # llama.cpp per-conversation KV cache files (cache_conv_<id>.bin)
      attachments/       # P20 image bytes: <conv-id>/<seq>-<ord>.<ext>
      agent.toml         # (later) the agent's own config surface
```

- `users/<handle>/` — the user's entire data directory, the unit of export/import/delete (a fresh user = an empty directory).
- The workspace is **not** under this tree — it lives wherever the user pointed (P11.path); the DB row is the pointer.
- A `.SKILLS/` directory at the workspace root holds workspace-local skills (§8).
- The user's Qdrant collection lives in the sidecar's own storage, not in the user's tree — the points mirror the P3 transcript and the workspace doc chunks (P12); they are not a second copy of either.

## 4. Access Control Model

The UI never sees a field the API never exposes.

- **Tier 0 — per-user volume.** The per-user workspace lives on its own volume (later; onboarding picks it). Bevin does not auto-create it — the user creates the volume and bevin binds to it. (No schema yet; a design constraint.)
- **Tier 1 — user-scoped (default on).**
  - Workspace path — must be under the user's volume; path traversal is refused.
  - Per-user disk cap — the user's total data is capped by the disk monitor (DiskMonitor). Above the cap the user's state is *frozen*: agent file writes are refused and the user is told to clean up; user uploads keep the cap.
  - Web search — off by default; admin turns it on (per user); when on, query text goes to the external API.
- **Tier 2 — agent-initiated (per-user opt-in, per-action).**
  - memory, skill, workspace creation (file writes on the user's volume)
  - PTY / long-running commands
  - network tools (web fetch, etc.)
  - The tier-2 task queue runs under the scheduler; foreground conversations are always served first, and the scheduler yields cooperatively to an interactive turn.
- **Notifications.** Web push (PWA). One subscription row per device (P25) — the subscription *is* the gate: there is no separate "notifications on" flag, and a device leaves by removing its row.
- **Agent-to-agent.** Queued, event-driven (P23): a note rides the recipient's next user turn; a question or a task result to an idle recipient schedules a wake turn (single-flight, spaced, capped — a deferral is silent and the queue row stays the state, so the next trigger retries). Every delivery lands as a first-class row in the target conversation — the row IS the delivery — addressed by conversation id, with a frozen identity line the recipient can echo as a reply-to. No cross-user, no loop.
- **Agent mail.** The user's agent-mail identity (S4) is their mailbox: sends are gated on user confirmation, and the receive poll wakes the owning conversation.
- **Model access.** The user picks a model per conversation (P2.active_model_id); admins control the available set (later).

## 5. Entity Reference

**P1 — Profile.** Per-user key/value profile (in bevin.db). Written by the agent (update_profile); read on every turn (injected into the system prompt).
- key (TEXT, PK)
- value (TEXT)

*0..1 per key per user. The user's own facts, separate from memory (P4).*

**P2 — Room.** The single representation of a conversation (a 1:1 is a 2-member room; multi-party rooms are P14–P19, DESIGN — not implemented).
- id (TEXT, PK, UUID)
- title (TEXT; auto-generated from the first message, editable)
- created_at, last_activity_at (TIMESTAMP)
- state (TEXT — the legacy lifecycle column; the app writes only the default 'active')
- frozen_system_prompt (TEXT) — compaction: the frozen prefix; the rolling suffix is rebuilt from the recent messages
- prompt_input_versions (JSON) — input-fingerprint versions for the staleness check
- purpose (TEXT), topic (TEXT), purpose_updated_at (TIMESTAMP) — the rolling self-reported purpose: the one-line "what is this conversation doing" the roster shows its siblings
- active_model_id (TEXT) — the model this room uses (null = global default)
- reasoning_effort (TEXT) — per-room reasoning effort (null = global)
- owner_task_id (TEXT) — the task (P6) that owns this room; null = a user conversation
- workspace_id (TEXT) — the workspace (P11) loaded into the room; '' = none. Loading IS the pointer: its derived effects are workspace-local skill availability and the default scope of file search
- skill_set (TEXT, JSON array) — the room's ACTIVE SKILL SET: identifiers of the loaded skills ("global:<name>" / "ws:<workspace>:<name>" / harness names); '' = none. Internal: owned by the agent's skill tools and the workspace-pointer change path, never the UI
- skill_block (TEXT) — the room's skill block SNAPSHOT: the rendered block text served head-anchored on every request; '' = not rendered yet. Rendered ONLY at a compaction (re-reads every loaded skill's source, prunes unresolvable keys from skill_set in the same store call, and appends the loaded workspace root's AGENTS.md under the code skill's section); a load/unload does not touch it (the tool result is the carrier; the next render reconciles). Pre-upgrade rooms with a non-empty skill_set are rendered once at their first request after the upgrade (a '__MIGRATE__' sentinel — the migration can't render, it has no store handle); a room whose whole set goes unresolvable serves '' again but KEEPS the set (the stale keys are pruned at the next render — self-heal, a reloaded workspace re-resolves them)
- skill_block_agents_hash (TEXT) — sha256 hex of the AGENTS.md the last render appended ('' = no append); the UI staleness hint compares it against the live file hash and suggests a compaction (the agent calls compact_context when it finishes editing AGENTS.md; the block is a conversation-level prefix, so its change invalidates the KV cache like any other context change — hence the compaction-granularity refresh, design log: SKILL BLOCK SNAPSHOT)
- kv_cache_backend (TEXT) — the base URL of the llama backend that holds this room's KV cache file (cache_conv_<id>.bin); '' = no holder (new room, non-llama model, system-owned conversation, or cleared stale tracking)
- archived_at (TIMESTAMP) — the chat list's archive stamp (null = active): archiving is visibility only, the room stays openable and sendable from the archived section, restore clears the stamp, and only a delete destroys the room
- last_usage_tokens (INTEGER) — the API-reported total tokens of the room's last model call on its current context (0 = none yet); the context-usage surfaces max it in against the char/4 estimate; a compaction clears it (the context shrank)
- purpose_turns (INTEGER) — user turns since the last set_purpose (the purpose-nudge cadence counter: the turn-start checkin bumps it atomically each turn, set_purpose resets it to 0); persisted on the row rather than in the agent's memory, so a restart does not grant a fresh quiet window
- last_wake_at (TIMESTAMP, '' = never) — the room's wake spacing clock (a wake to this room stamps it; the 5-minute minimum between wakes reads it); an R2 task room stamps its task row instead (P6.last_wake_at)

*1:N → P3 (in seq order); 1:N → P7 (via P3); 1:N → P20 (via P3); 0..1 → P11 (loaded workspace); 0..1 ← P6 (owning task).*

**P3 — Message.** One message in a room.
- id (INTEGER, autoincrement)
- room (TEXT, FK → P2)
- role (user / assistant / tool / summary / system / checkin / browser_flow / vault_flow / agentmsg — displayable in history: user, assistant, summary, browser_flow, vault_flow, agentmsg; system + checkin are UI-hidden harness rows, user-role on the wire)
- content (TEXT, markdown; on a browser_flow row: the flow card's small JSON payload, text only — the served snapshot URL is API-injected, never stored)
- reasoning (TEXT, raw — stripped from the wire; the UI shows it as a collapsible)
- reasoning_signature (TEXT, opaque token — the provider's replay-verification of the reasoning block)
- seq (INTEGER, append-only — the wire order; the context-rebuild cursor)
- compacted_from (INTEGER), compacted_to (INTEGER) — token count before/after compaction; the role=summary row IS the compaction event (0/0 = none recorded)
- model_id (TEXT; the model that produced this message)
- time (TIMESTAMP)

*N:1 → P2 (in seq order); 1:N → P7; 1:N → P20 (in ord order).*

**P4 — Memory.** A natural-language fact the agent maintains for the user.
- id (INTEGER, autoincrement)
- content (TEXT, natural language — the only truth; no hidden fields)
- created_at, updated_at (TIMESTAMP)

*1:1 → P5. Written by the memory tools; recalled by search. The curation task is the only model-side writer (§11).*

**P5 — Memory Provenance.** Which conversation(s) a memory came from.
- memory_id (INTEGER, FK → P4)
- conversation_id (TEXT, FK → P2)
- created_at (TIMESTAMP)

*One row per contributing conversation.*

**P6 — Task.** The execution substrate under a job (§10): one unit of background work with its own conversation.
- id (TEXT, PK)
- title (TEXT)
- description (TEXT; the task spec)
- state (todo / in-progress / done / blocked / canceled)
- owner (user / system — always set explicitly; the board shows user-owned tasks only; every current task is system)
- created_at, updated_at (TIMESTAMP)
- conversation_id (TEXT) — the task's own conversation (P2.owner_task_id points back)
- origin_conversation_id (TEXT, nullable) — the conversation the task was created from; its completion summary is posted there (the audit trail); NULL = a harness task (the summary stays in the task's own conversation)
- model (TEXT, nullable) — an explicit model target; NULL = any available main model, resolved at dispatch; the origin never implies one
- memory_start (INTEGER, nullable), memory_end (INTEGER, nullable) — the curation task's CLOSED range of memory ids (fixed at spawn; NULL on non-curation tasks)
- last_wake_at (TIMESTAMP, '' = never) — the task room's wake spacing clock (the R2 half of P2.last_wake_at)

*1:1 → P2 (owned room); 0..1 → P2 (origin room); N:N → P6 (via P6*).*

**P6* — Task Dependency.** A task blocked on another task.
- task_id (TEXT, FK → P6)
- depends_on_task_id (TEXT, FK → P6)
- created_at (TIMESTAMP)

**P7 — Tool Call.** One tool invocation, two-phase: the row exists when the call is issued and settles when the tool returns.
- id (INTEGER, autoincrement)
- message_id (INTEGER, FK → P3; the assistant message that made the call)
- tool (TEXT; tool name)
- args (JSON)
- result (TEXT; the tool's output)
- success (BOOLEAN)
- created_at (TIMESTAMP)

*N:1 → P3.*

**P8 — Credential.** The local IdP password hash (in server.db).
- handle (TEXT, PK, FK → S1)
- hash (TEXT; argon2id)
- created_at (TIMESTAMP)

*0..1 per user; the server is the IdP (no external auth).*

**P8 — Session.** A server auth session (in server.db).
- session_id (TEXT, PK, opaque)
- handle (TEXT, FK → S1)
- token_hash (TEXT; never plaintext)
- created_at, expires_at, last_seen (TIMESTAMP)

*1:N ← S1 (one user has many devices/sessions).*

**P9 — Audit Event.** Append-only audit record (in bevin.db).
- id (INTEGER, autoincrement)
- handle (TEXT, FK → S1)
- category (TEXT; auth / settings / data / admin / …)
- action (TEXT)
- details (JSON)
- created_at (TIMESTAMP)

*Append-only; never updated or deleted.*

**P10 — Skill.** A repeatable PROCEDURE the agent curates (§8) — durable facts belong in memory (P4), not a skill. User-global skills are rows (in bevin.db); workspace-local skills are files (.SKILLS/); harness skills are embedded in the binary.
- name (TEXT, PK; unique per user)
- description (TEXT; one line — the search/listing surface)
- content (TEXT, markdown — the full body; injected whole or not at all)
- load_count (INTEGER — total successful loads; the unused heuristic's input)
- last_loaded_at (TIMESTAMP; '' = never loaded)
- created_at, updated_at (TIMESTAMP)

*0..1 ← P4 (via the P10* binding). Discovered by skill_search; loaded into a room's active set (P2.skill_set) — never injected into the system prompt. Load telemetry is per tier: this row (global), the .SKILLS file's fields (workspace), the user_state harness_skill_loads map (P24, harness).*

**P10* — Skill–Memory Binding.** A skill can bind memories.
- skill_name (TEXT, FK → P10.name)
- memory_id (INTEGER, FK → P4)

*Hard-deleting a memory-bound skill (skill_delete) takes the memory with it (P4 pattern). Soft-delete = remove the skill row, keep the memory.*

**P11 — Workspace.** A pointer to a directory (in bevin.db). Created by the user (the workspace tools with a folder of their choosing) or by the agent (a new body of knowledge with no matching workspace) — the SAME table, the SAME location: an agent-created workspace is not special or marked; provenance is per-FILE (P12.source), not per-workspace.
- id (TEXT, PK)
- title (TEXT; display name)
- description (TEXT; one line — the search/listing surface)
- agent_notes (TEXT)
- folder_path (TEXT — must be under the user's volume)
- size (INTEGER), status (TEXT; the list's visibility state)
- created_at (TIMESTAMP)
- embedding (BLOB — title+description when set)

*1:N → P12 (one row per file). Loaded into rooms by P2.workspace_id.*

**P12 — Workspace File.** A file inside a workspace (in bevin.db; bytes on disk at P11.path).
- workspace_id (TEXT, FK → P11)
- name (TEXT; file name — the primary search key)
- path (TEXT; relative inside the workspace)
- size (INTEGER, bytes)
- sha256 (TEXT; content hash — change detection)
- mtime (TIMESTAMP; the content's last modification, tracked for the ingest drift sweep)
- created_at (TIMESTAMP; the row's creation)
- source (TEXT — agent / user; the file's PROVENANCE, frozen for the file's lifetime at the first write: a file the user later edits stays agent-created and stays curatable)
- kind (TEXT; doc / other — the doc rows are the ingest + curation corpus)
- ingested (BOOLEAN — whether the file's content is chunked into the vector index)
- last_curated_at (TIMESTAMP; the doc-curation pass's 4-week re-arm stamp; '' = never curated)

*N:1 → P11. Agent-created docs (source = agent, kind = doc) are chunked into the vector index and recalled through search (§12); the doc-curation pass (built-in #3, §10) is scoped to them — user docs never enter it.*

**S1 — User.** A user account (in server.db).
- handle (TEXT, PK, URL-safe)
- name (TEXT; display name)
- created_at, last_active_at (TIMESTAMP)
- onboarding_complete (BOOLEAN)
- onboarding_conversation_id (TEXT — the seeded "Meet Bevin" conversation)

*1:1 → per-user store (bevin.db); 1:N → P8 (sessions); 0..1 → S4 (agent-mail identity).*

**S2 — Tool Quota.** Call counters behind the fail-closed paid-tier boundary (in server.db). METADATA-ONLY: call counts, never provider content.
- tool (TEXT)
- window_start (TIMESTAMP)
- count (INTEGER)
- reset_at (TIMESTAMP)

*One row per (tool, window).*

**S3 — Node (DESIGN — not implemented).** A connected device (in server.db).
- id (TEXT, PK)
- handle (TEXT, FK → S1)
- pubkey (TEXT — the device's public key; the node registry is the device identity)
- last_seen (TIMESTAMP)
- created_at (TIMESTAMP)

*1:N ← S1.*

**S4 — Agent-Mail Identity.** The user's agent-mailbox credential + registry datum (in server.db, not the per-user DB: it is a credential and a registry datum, and the reconciler/admin UI walks ALL users without opening each user's DB).
- handle (TEXT, PK, FK → S1)
- address (TEXT, unique — the mailbox address)
- display_name (TEXT)
- smtp_pass (TEXT), imap_pass (TEXT)
- created_at (TIMESTAMP)
- last_mail_at (TIMESTAMP)
- last_error (TEXT — non-empty = broken-but-known; the reconciler retries it every pass)

*0..1 per user.*

**P14 — Room Member (DESIGN — not implemented).**
- room_id (TEXT, FK → P2)
- member_id (TEXT — a user handle or an agent id)
- role (owner / admin / member)
- joined_at (TIMESTAMP)

*1:N ← P2; 1:N ← member.*

**P15 — Persona (DESIGN — not implemented).** The agent's identity inside a room.
- id (TEXT, PK)
- room_id (TEXT, FK → P2)
- name (TEXT)
- model_id (TEXT — the model the persona runs on)
- instructions (TEXT — the persona's system-prompt suffix)
- created_at (TIMESTAMP)

*1:N ← P2 (a room can have several personas; the default persona is created with the room).*

**P16 — Room Rule (DESIGN — not implemented).**
- room_id (TEXT, FK → P2)
- rule (TEXT)
- created_by (TEXT)
- created_at (TIMESTAMP)

*1:N ← P2.*

**P17 — Room Topic (DESIGN — not implemented).**
- room_id (TEXT, FK → P2)
- topic (TEXT)
- pinned (BOOLEAN)
- created_at (TIMESTAMP)

*1:N ← P2.*

**P18 — Mention (DESIGN — not implemented).**
- id (TEXT, PK)
- message_id (TEXT, FK → P3)
- mentioned_id (TEXT — a user or an agent)
- created_at (TIMESTAMP)

*N:1 → P3.*

**P19 — Room Event (DESIGN — not implemented).**
- id (TEXT, PK)
- room_id (TEXT, FK → P2)
- type (TEXT; created / archived / member-joined / …)
- actor (TEXT)
- details (JSON)
- created_at (TIMESTAMP)

*1:N ← P2.*

**P20 — Attachment.** The disk-backed half of a chat message's attachments (in bevin.db; bytes on disk — the P12 pattern).
- id (INTEGER, autoincrement)
- message_id (INTEGER, FK → P3, ON DELETE CASCADE)
- kind (image / location)
- ord (INTEGER — position among the message's attachments)
- name (TEXT; file name)
- mime (TEXT)
- size (INTEGER, bytes)
- sha256 (TEXT — the bytes (image) or the payload (location); integrity for the /disk audit)
- rel_path (TEXT — relative to the user's attachments dir; images only; '' for location)
- payload (TEXT, JSON — a location attachment's record: lat/lon/accuracy_m; there is no disk file — the store is in the data dir)
- source (upload / device_screen / device_gps)
- node (INTEGER — 0 = unbound; set when the node half lands)
- created_at (TIMESTAMP)

*N:1 → P3 (in ord order). A conversation delete takes its attachments (cascade). The marker line in the user row's content ("(N image(s) attached)", "(location shared)") is the model-facing form and is unchanged; these rows serve the PERSISTENT UI preview (history reload, other devices).*

**P21 — Cron Job.** A scheduled job: schedule + trigger + action (§10).
- id (TEXT, PK)
- name (TEXT)
- owner (user / system — the built-in jobs are system rows in the user's own store)
- enabled (BOOLEAN)
- schedule_kind (interval / at)
- schedule_value (TEXT — unix seconds; for at, the one-shot instant)
- hook_source (TEXT — a Starlark script that observes and decides, returning {fire, context, reason}; '' = fires)
- action_kind (task / notify / log / command)
- action_config (TEXT, JSON — task: the task spec; command: the fixed command line + output policy log / notify / task)
- depends_on_jobs (TEXT, JSON — '[]' = none; the ONE-SHOT DEPENDENCY SET, design log: CRON DEPENDENCIES v2): an `at` job waits for EVERY one of these one-shot jobs to COMPLETE before firing (the task-graph join node; fires when all complete, terminal-skips when any fails). v23; the legacy v22 depends_on_job_id column was backfilled into it and is never written again. One-shot to one-shot only — a job may carry MANY edges (the set), but only at-jobs may carry any (create/update refuse anything else — an interval job has no single completion, cycles and self-edges are refused at write time). Completion = the dependency's run succeeded: its task settled done, or its notify/log/command run settled (a command's when the process exits). A dependency that ends without a successful action (hook declined, run errored, task blocked/canceled, job deleted/disabled pre-fire) terminal-skips the dependent — one audit row naming it, then disabled. While waiting, the dependent's due tick is NOT consumed (no row, no clock advance, no one-shot disable) — it re-evaluates each tick until the edge settles. cron_run overrides the wait. Plain TEXT, no FK — P21 has none; a missing target is a FAILED edge, decided in the engine)
- last_fired_at (INTEGER, unix seconds), last_run_at (INTEGER), last_status (TEXT), last_reason (TEXT) — the "since last run" record the hook reads
- next_due_at (INTEGER, unix seconds — drives the tick query; skip-while-running advances it a full period)
- created_at, updated_at (INTEGER, unix seconds)

*1:N → P22 (runs); a task action spawns a P6 per fire (P22.task_id links back). A job never owns a room.*

**P22 — Cron Run.** Append-only audit of a job's ticks: the fire/skip/error history and the "since last run" record.
- id (INTEGER, autoincrement)
- job_id (TEXT, FK → P21)
- tick_at (INTEGER, unix seconds)
- fired (BOOLEAN)
- status (fired / skipped / skipped-running / error)
- reason (TEXT)
- task_id (TEXT — FK → P6 when the action spawned a task)
- context (TEXT, JSON — the hook's context payload)
- output (TEXT — captured, capped stdout+stderr for a command action; '' when none)
- started_at (INTEGER), finished_at (INTEGER, unix seconds)

*N:1 → P21. Append-only.*

**P23 — Agent Message.** A message one conversation sends to another — the unified agent transport: one table, one lifecycle, one addressing convention (conversation ids, never names or numbers), one delivery channel (the agentmsg rows of the target conversation).
- id (INTEGER, autoincrement)
- from_conversation (TEXT, FK → P2)
- to_conversation (TEXT, FK → P2)
- kind (TEXT — note | question | result | heartbeat)
- text (TEXT)
- attach (TEXT, '' = none) — one workspace file path, the file bus as cargo; at send it must resolve to an existing, recipient-readable file (a reference to empty cargo is a broken envelope)
- reply_to_message_id (INTEGER, self-reference) — the message being answered (REPLY-TO ADDRESSING; "thread" is reserved for the conversation-fork feature, never this)
- state (TEXT — pending | delivered | bounced)
- bounce_reason (TEXT, nullable) — target_deleted | target_closed | expired; discovered lazily at contact points (send, delivery, sweep), no timers
- expires_at (TIMESTAMP, nullable) — the kind's TTL: 24h note/question/result, 1h heartbeat
- delivery_ref (TEXT, nullable) — the consuming row/turn id (the receipt's substance)
- created_at (TIMESTAMP)
- delivered_at (TIMESTAMP, nullable) — set alongside state = delivered (the v1 delivery stamp, kept; state is canonical)

*N:1 → P2 (sender); N:1 → P2 (recipient); 0..1 → P23 (reply_to self-reference).* A delivered message is also a first-class P3 row in the target conversation (role = agentmsg, agent_message_id joins back here); the queue row is the lifecycle record, the P3 row is the delivery.

**P24 — User State.** Per-user key/value state for facts about the USER (not a conversation) that must not depend on any conversation's existence (in bevin.db). Keys are a fixed set, not free text; values are opaque strings.
- key (TEXT, PK)
- value (TEXT)

Keys in use: onboarding_complete ("1"), onboarding_conversation (the seeded conversation id; '' = complete, conversation deleted), hidden_harness_skills (JSON array of the harness skill names the user hid — an offering choice, not an erasure), harness_skill_loads (JSON map name → {count, last} — the harness tier's load telemetry), tool_surface (JSON array of the harness tool names this store last saw — the startup baseline), tool_surface_changed (the PENDING tool-surface diff {removed, added, at} — the skill-curation pass's stale-reference signal; deleted when that pass settles done), doc_curation_work_set (JSON array of {workspace_id, path} — the doc-curation pass's fire-time working set; stashed when the pass fires, consumed when it settles done, so a blocked/canceled pass's list survives for the retry).

*0..1 per key per user.*

**P25 — Push Subscription.** A device subscribed to web push for this user (in bevin.db — the per-user store is already per-user, so no handle column). The subscription IS the delivery gate: there is no separate "notifications on" flag; a device leaves by removing its row.
- endpoint (TEXT, PK)
- p256dh (TEXT — the device's subscription key, base64url, exactly as the browser reports it)
- auth (TEXT)
- user_agent (TEXT — diagnostic: which platform the subscription is from)
- created_at (TIMESTAMP)

*1:N per user (one row per device).*

**P26 — Egress Event.** One row per outbound action the harness OBSERVED or DECLARED in command text (in bevin.db). Append-only: the audit trail is evidence, and an edited trail is a false trail. Two kinds: observed — the harness saw the request go out (the user's dedicated browser's CDP network events, the web_search provider call, a mail send, a vault entry resolved into a command); declared — hosts parsed from exec/pty command text (the environment's socket layer is not observable; the UI labels the distinction). Nothing secret ever reaches the table: the declared scan runs on the PRE-substitution command text, and vault rows carry entry NAMES + the target's first word only.
- id (INTEGER, PK)
- conv_id (TEXT — '' when the action carries no conversation, e.g. a browser tab no conversation currently works on)
- lane (TEXT — browser | web | mail | vault | exec | pty)
- kind (TEXT — observed | declared)
- host (TEXT — the destination: the request host, the provider name, the recipient's domain, or the target's first word)
- detail (TEXT — bounded: the request URL, the search query, the recipient + subject, or the pre-substitution command text)
- created_at (TIMESTAMP)

*1:N per user; 1:N per conversation.*

## 6. Relationships and Cardinality

- A room (P2) owns its messages (P3) in seq order.
- A message (P3) owns its tool calls (P7) and its attachments (P20).
- A memory (P4) is 1:1 to its provenance (P5); provenance points at the conversation(s) that produced it.
- A conversation is the owner of all user data: deleting it takes its messages, tool calls, and attachments with it.
- A workspace (P11) is a pointer to a directory; its file index (P12) is in the DB, the bytes on disk.
- A room loads a workspace (P2.workspace_id) and carries an active skill set (P2.skill_set) — identifiers, not content: the set is state (it survives a bevin restart), and the skill block (P2.skill_block) is a STORED SNAPSHOT rendered at compactions from those identifiers (content re-read then), so the loaded context survives a restart without a per-request re-read.
- A skill (P10) can bind memories (P10*); deleting a bound skill deletes the memory (P4 pattern).
- A task (P6) owns exactly one room (P2.owner_task_id) and points at 0..1 origin rooms. Jobs (P21) spawn tasks; the run row (P22) links the fire back to the task.
- A job (P21) owns its runs (P22); a job never owns a room. A one-shot job may point at a SET of other one-shot jobs (P21.depends_on_jobs — the task-graph edges; the dependency is on the JOBS, each edge's settlement reads the dependency's newest run row + its task's state).
- An agent message (P23) joins two rooms; it is queued until delivered_at.
- A 1:1 is a 2-member room (multi-party rooms are P14–P19, DESIGN — not implemented).

## 7. Data Invariants and Key Rules

- **Rooms.** A room's state is `active / idle / archived`. `idle` = the agent went quiet (no active task); `archived` = the user closed it. The room's purpose (the rolling one-liner) is updated by the summary nudge, not by the user.
- **Messages.** Messages are append-only; a message's `seq` is its position in the room's context. Context is rebuilt from the frozen prefix (P2.frozen_system_prompt) + rolling suffix (recent messages).
- **Memory.** Memory (P4) is the agent's long-term store of facts about the user. The memory tools write and delete; search recalls. The curation task is the only model-side writer: it distills, consolidates, and deduplicates (§11).
- **Skills.** A skill is a repeatable PROCEDURE the agent curates — durable facts belong in memory (USER facts; §11) or a workspace doc (domain knowledge; §9), not a skill. Three layers: user-global (P10 rows, per-user, agent-created), workspace-local (a JSON file under .SKILLS/, agent-created), harness (embedded in the binary, read-only, per-user hideable). Every successful load records telemetry for its tier (P10 columns / .SKILLS fields / user_state map); the unused heuristic (fewer than 5 loads, or none within 90 days) and the write gates (content ≤ 20,000 bytes on create/edit; a near-duplicate advisory on create) feed the recurring skill-curation pass (§10). A room's active set (P2.skill_set) decides what gets injected: the block is the STORED SNAPSHOT (P2.skill_block) — rendered at compactions, sent as a transient user message, never part of the system prompt. A skill is injected whole or not at all (no progressive loading).
- **Knowledge classes.** Three classes, three formats, three locations, three curation loops: **memory** (P4 rows) = durable facts about the USER (loop: the memory-curation pass, built-in #1); **skills** (P10 rows / .SKILLS files / harness) = repeatable PROCEDURES (loop: the skill-curation pass, built-in #2); **documentation** (plain markdown files in workspaces, P12 kind = doc) = domain and context knowledge (loop: the doc-curation pass, built-in #3). Documentation is RETRIEVED, never injected: its content is chunked into the vector index and recalled through search on demand — zero per-turn cost. The agent creates a new workspace when no matching one exists; agent-created workspaces live exactly where user-created ones do (the same table, the same location, no origin marker) — provenance is per-file (P12.source, frozen at first write), which is also what scopes doc curation to agent docs.
- **Relevance nudge.** At every turn start, BEFORE the turn runs, the harness pre-searches the user's raw latest message across the knowledge surfaces (memories, other conversations' turns, doc chunks). Anything above the per-leg threshold (a named tunable, 0.67) is announced — delta-only, never re-nudged — as a hint in the turn-start checkin row: the source, a snippet, the score, and the query that was run, so the agent can re-search differently. It is a HINT, not an injection: the turn proceeds with or without it, and a search failure is a missed hint, never a failed turn. Placement is the existing tail-appended checkin message (prefix-cache safe), never a head-anchored block.
- **Workspaces and files.** A workspace (P11) is a pointer to a directory; the file index (P12) is in the DB, the bytes on disk. File ops (read / write / list) are tier 2. Doc files the agent writes are ingested into the vector index immediately (§9); a periodic drift sweep reconciles what the user changed on disk.
- **Attachments.** Bytes on disk, metadata in the DB (P20, the P12 pattern). A conversation delete cascades to its attachments. The marker line in the user row's content is the model-facing form.
- **KV cache.** Bevin manages the llama KV cache explicitly: it saves after every regular turn to the detected llama backend and records the holder (P2.kv_cache_backend). Model resolution prefers a provider on the holder, so the next call loads the cache and prefills only the delta. System-owned conversations (owned by a system task — curation runs, job task actions) carry no conversation id on their model calls and so never save/load a cache; archiving a conversation deletes its cache entries and clears the holder. '' = no holder (new room, non-llama model, system-owned conversation, or cleared stale tracking).
- **Jobs and tasks.** A job (P21) is the user-facing concept; a task (P6) is its execution substrate — one task, its own room. Jobs are created and edited by the agent's cron tools (or the user through chat); the board has no create form. Tasks are spawned only by the engine (a job's task action, the interactive_exec background fold, the curation built-in) — there is no user/agent task-creation tool. Skip-while-running: a due job whose previous run is still active advances next_due_at a full period — a job never queues behind itself. An `at` job is one-shot: consumed on its first evaluation, whatever the fire/skip/error outcome — except a dependent one-shot whose dependency SET (P21.depends_on_jobs) is not all settled, which is not evaluated at all (no row, no consumption, no disable; the tick re-checks) until the set settles (all satisfied → the normal evaluation; any failed → a terminal skip + the disable).

## 8. Skills

A skill is a repeatable PROCEDURE (steps, commands, workflows, conventions) — durable FACTS about the user belong in memory (P4), domain knowledge in a workspace doc (§9), never in a skill. Three layers, one discovery surface:

- **User-global** — a row in bevin.db (P10), per-user. Created and edited by the agent only (skill_create / skill_edit); visible in the skill listing and in user_data_search (description + content); loadable into any room.
- **Workspace-local** — a JSON file at the workspace root (.SKILLS/<slug>.json — name, description, content, the load-telemetry fields), per-workspace. Loaded when the workspace is loaded; scoped to that workspace's context.
- **Harness** — embedded in the binary, shipped with the build. Read-only: the agent can search and load but not create or edit. The user can hide one per user (P24.hidden_harness_skills) — an offering choice, not an erasure: search stops offering it; a skill already loaded into a room's active set stays loaded (the body is in the binary regardless). Load telemetry rides the per-user user_state harness_skill_loads map (P24) — the tier is release-atomic, so it has no store row.

Injection: a room's active set (P2.skill_set, a JSON array of identifiers — "global:<name>", "ws:<workspace>:<name>", harness names) decides what the model sees. The block is a STORED SNAPSHOT (P2.skill_block): it is rendered ONLY at a compaction — the render re-reads the content (rows from the store, workspace skills from the .SKILLS files, harness skills from the binary), prunes unresolvable keys from the set, and appends the loaded workspace root's AGENTS.md under the code skill's section with the "call compact_context when you finish editing it" guidance (the hash of that file, P2.skill_block_agents_hash, backs the UI staleness hint for out-of-band edits). A skill LOAD brings its content in as the tool-call result immediately; the block only gains the skill's section at the next compaction. An UNLOAD does not re-render — its result tells the model to stop referencing the section, which the next render drops (the "Loaded skills" list stays stale between an unload and its next compaction — an accepted tradeoff, design log: SKILL BLOCK SNAPSHOT). The set is state, not a runtime handle: it survives a bevin restart, and the next render rebuilds the block from it. The block is a transient user message ahead of the new user message, never part of the system prompt — compaction-granularity refresh is deliberate: a live per-request re-read would let a multi-call skill-edit session invalidate the KV cache every turn. A skill is injected whole or not at all.

Load telemetry: every successful skill_load records a load for the skill's tier — the P10 columns (global), the .SKILLS file's fields (workspace), the user_state harness_skill_loads map (harness); a reload counts. The unused heuristic (fewer than 5 total loads, never loaded, or no load within 90 days — named tunables) flags skills for the skill-curation pass (§10). Write gates (create + edit): content ≤ 20,000 bytes, a structured refusal over the cap; a near-duplicate (Jaccard ≥ 0.5 over lowercased name+description tokens) is surfaced as an ADVISORY in the create result, never refused — the curation pass performs the merge.

Tools: skill_search (find by description), skill_load (add to the active set), skill_unload (remove from the active set), skill_create (agent-created: global or workspace-local; never harness), skill_edit (replaces the body — read-then-rewrite; the harness tier refuses), skill_delete (bevin-written only; a memory-bound skill hard-deletes its memories too), set_workspace (load/switch the workspace; the workspace-local skill availability follows the pointer).

## 9. Workspaces and Files

A workspace is a pointer to a directory. The DB holds the index (P12: name, path, size, sha256, source, kind, mtime, ingested, last_curated_at); the bytes are on disk at P11.path. Workspaces are created by the user or by the agent (a new body of work with no matching workspace) — the same table, the same location, no origin marker; file provenance (P12.source) is frozen per file at its first write.

- **Tier 1 (user-scoped).** The path must be under the user's volume; path traversal is refused. The user's total data is capped by the per-user disk cap (DiskMonitor): above the cap the state is frozen — agent file writes are refused and the user is told to clean up; user uploads keep the cap.
- **Tier 2 (agent-initiated).** File writes (create / edit / delete) require the user's consent.
- **Ingestion.** Doc files (P12 kind = doc) are chunked — up to 8,192 tokens per chunk (the embedding model's window), with seams at markdown heading boundaries and a bounded overlap — and embedded into the user's Qdrant collection alongside the conversation messages. A chunk's point id is a deterministic hash of (workspace, path, content hash), so re-chunking a changed file REPLACES its old points exactly (delete-by-filter on workspace + path, then upsert). Ingestion fires on the agent's write path (immediate, after the file lands) and on a periodic drift sweep (a named cadence): the sweep compares disk hashes against the P12 rows — a file the user added or changed on the host is adopted and re-ingested, a deleted file's points are removed.
- **Search.** The doc corpus is one leg of user_data_search (§12): semantic over the chunk embeddings, narrowed by the workspace scope; hits carry the workspace, path, chunk label, snippet, and score. The separate WORKSPACES leg matches the query against every workspace's title + description (lexical containment + semantic), which is how the agent finds — or decides to create — the workspace a new body of knowledge belongs in.
- **Curation.** The doc-curation pass (built-in #3, §10) maintains the corpus: near-duplicate elimination, cross-reference consistency, and trimming — it never re-verifies a doc's claims against the world (a full staleness update would cost re-investigating every fact per pass). Scope: agent-created docs only (source = agent — user docs never enter), modified more than 2 weeks ago, not curated within 4 weeks; newest first, capped at 20 files per pass. The pass's DONE settle stamps every fire-time file last_curated_at, re-arming the 4-week window for the whole set.

## 10. Jobs and Tasks

**The job is the user-facing concept; the task is its execution substrate.**

A job (P21) = schedule (interval | at) + trigger (a Starlark hook — optional; '' fires) + action (task | notify | log | command). The Jobs board is the only user-facing surface: ACTIVE / FINISHED grouping, the hook source, the run history, and the kill-switches (pause / stop / delete). Jobs are created and edited by the agent's cron tools (or the user through chat); the board has no create form. Before a job with a hook is created, the agent can dry-run it against live state — the gate refuses a compile error and arms with a warning on a runtime failure.

**The task (P6)** is the engine half of a job's task action — one unit of background work with its own conversation (P2.owner_task_id). Spawn paths, all engine-side (there is no user/agent task-creation tool):

- a job's task action (per fire; P22.task_id links the run to the task)
- the interactive_exec background fold — a long-running command the agent started in the foreground folds into an at-job that runs it to completion
- the curation built-ins (system jobs — memory curation, skill curation, doc curation)

State: todo → in-progress → done | blocked | canceled. `blocked` = a dependency (P6*) or the scheduler is full.

- A task's completion summary posts to its origin conversation (the audit trail); a harness task (no origin) keeps the summary in its own conversation.
- advance_task is offered only inside the task's own conversation.
- Task conversations are not in the chat list (the chat list shows user-initiated rooms only) but are in global search; the transcript opens as a modal in the conversation view.
- The scheduler serves foreground conversations first; the tier-2 task queue yields cooperatively to an interactive turn.
- A task's model (P6.model) is an explicit target; NULL = any available main model, resolved at dispatch — the origin never implies a model.
- **Curation (built-in #1 — memory).** The curation task is the only model-side writer to memory (P4): it distills, consolidates, and deduplicates. Each pass runs on a CLOSED range of memory ids (P6.memory_start / memory_end, fixed at spawn); the watermark is the max memory_end of DONE curation tasks; parallel growth mid-run waits for the next pass.
- **Skill curation (built-in #2 — the skill store).** A 1-minute system job whose hook re-checks three triggers: a user skill changed since the last DONE pass AND more than 24 hours ago (the SETTLE WINDOW — a just-edited skill is in active iteration and is re-armed when its edit settles; the fire-time max updated_at over the P10 rows + the .SKILLS files, carried in P6.memory_end — memory_start is always 0, there is no per-skill id range; the harness tier is excluded, it is release-atomic), a pending tool-surface diff (below), or the 30-day periodic cadence. The watermark is the same title-scoped mechanism (blocked/canceled passes do not advance it — the next tick re-fires). The pass enforces the taxonomy (durable facts → memory for USER facts, workspace docs for domain knowledge), consolidates near-duplicates, trims over-cap content, repairs stale references to changed harness tools, and flags/handles unused skills — never deleting without a stated reason.
- **Doc curation (built-in #3 — the workspace documents).** A 1-minute system job whose hook re-checks the working set: agent-created docs (P12 source = agent — user docs never enter the pass; provenance is frozen for the file's lifetime), modified more than 2 weeks ago (a doc being actively worked on gets a fresh window) and never curated or last curated more than 4 weeks ago; newest first, capped at 20 files per pass (the cap bounds a pass over an accumulated corpus; the rest rolls forward pass by pass). On fire, the engine stashes the fire-time working set in user_state (P24.doc_curation_work_set — the audit context is size-capped, the stash is not) and spawns the pass with the rendered file list. The pass's scope is narrow: near-duplicate elimination (fold + delete the redundant), cross-reference consistency (fix broken/stale references between listed docs), and trimming (condense within-doc redundancy) — a full staleness re-verification is explicitly out of scope (it would cost re-investigating every claim per pass). The DONE settle stamps every fire-time file last_curated_at and consumes the stash (re-arming the 4-week window for the whole set); a blocked/canceled pass leaves the stash, and the next tick re-fires over a fresh working set that overwrites it.
- **Tool-surface diff.** The startup/first-open sync (per user store) compares the persisted user_state tool_surface (the build's sorted tool names) against the current registry: unset records the baseline; changed writes the PENDING tool_surface_changed diff {removed, added, at} and moves the stored surface forward. The skill-curation hook fires while a diff is pending (the pass's context carries the removed/added lists + the full current tool surface); the diff is CONSUMED when the pass settles done — a blocked/canceled pass leaves it, so the next tick re-fires.
- **at-jobs.** One-shot: consumed on first evaluation, whatever the fire/skip/error outcome. The exception is the DEPENDENCY SET (P21.depends_on_jobs — the task-graph edges, design log: CRON DEPENDENCIES v2): a dependent `at` job waits for EVERY member of its set — other one-shot jobs — to complete before firing (the join node; a job may wait on several). While the set is not all settled the job is not evaluated (no audit row, the tick is not consumed, the one-shot is not disabled — it re-evaluates every tick); all edges satisfied (every dependency's task settled done, or its notify/log/command run settled) fires normally; any failed edge (a dependency's hook declined, its run errored, its task settled blocked/canceled, or it was deleted/disabled before firing) terminal-skips the dependent — one audit row naming the first failed dependency, then the disable — so a graph always ends. One-shot to one-shot only, targets must exist, acyclic (a reachability walk; DIAMONDS allowed) — all enforced at create/update. The set is replace-on-update: a list replaces it, an explicit [] CLEARS it, omitted keeps it. An explicit run-now overrides the wait. A task job's result posts to the job's origin conversation (the conversation it was created from — the audit trail of the graph).

## 11. Memory Model

- **Write / delete.** The memory tools are remember and forget, nothing else: remember = consolidation-on-write (near-duplicates are surfaced and the model decides via supersede_id), forget = supersede without a replacement. All failures are RESULTS back to the model.
- **Recall.** The recall path is folded into the search tool (user_data_search): a hybrid of semantic + exact + provenance, with the memory id (#N) on each result — the id forget and supersede need.
- **Semantic + exact.** The memory leg blends the embedding (the local llama-server embedder, the same one that indexes conversations) with exact matching and the provenance link.
- **Idle curation.** The curation task is the only model-side writer: distill, consolidate, deduplicate. Closed range + watermark as in §10 — the watermark is the max memory_end of DONE curation tasks, and each pass gets a closed range fixed at spawn.
- **The knowledge-class split.** Memory (P4) is the durable-facts-about-the-USER class; repeatable procedures are skills (§8); domain and context knowledge is workspace documentation (P12, §9) — retrieved on demand, never injected. The P1 profile is the user's own key/value facts, separate.
- **Plain rows.** Memory is stored as plain rows in bevin.db (P4) — no hidden fields in the schema; the content is the only truth.

## 12. Search

One tool, user_data_search — bevin's own surface over the user's data, mirroring the web UI's search page. One query fans out across every source:

- **Conversation history — semantic.** The transcript is embedded (the local llama-server's /v1/embeddings endpoint, the one setup derives) into the user's Qdrant collection. The index stores the embedder's FULL native output (768-dim), and the collection dimension is learned from the first embedding, so a different-dim embedder later works without code changes. Best-effort: an index failure never breaks the turn; a missing/empty collection returns no hits. A hit's snippet (240 chars) is for recognition + context, not a copy — the model opens the conversation for the full text.
- **Memory — the recall hybrid.** Semantic + exact + provenance; results carry the memory id (#N).
- **Profile — lexical, always searched whole.** It is the user's global context — no conversation or workspace dimension.
- **Workspace files — content, semantic.** The doc corpus (§9): the chunk embeddings in the user's Qdrant collection. A hit carries the workspace, the path, the chunk label, a snippet, and the score. The workspace scope narrows the leg.
- **Workspaces — title + description, hybrid.** Lexical containment (every query word appears in the workspace's title or description) plus the semantic score of the raw query against the workspace's title+description (embedded on the fly — a handful of rows, the leg runs on an EXPLICIT search, never per turn): above the floor (a named tunable, 0.50 — deliberately below the nudge's 0.67, which gates an unsolicited hint) OR lexically contained qualifies; ordered by score (the lexical flag breaks score ties, the title is the deterministic final key). This is the leg that lets the agent find — or decide to create — the workspace a new body of knowledge belongs in.

Scopes narrow the sources that have that dimension: `conversation` (a room id) restricts the conversation and memory results; `workspace` (a workspace id) restricts the file results. Per-source limit: default 10, max 25. All failures are results back to the model, like the memory tools.

The tool is named user_data_search (not bare "search") so the model never conflates it with web_search or reads it as an umbrella over web + user data.

Task rooms are in the index (global search) but not in the chat list.
