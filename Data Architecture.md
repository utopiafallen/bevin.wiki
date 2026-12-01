# bevin — Data Architecture

**Reference for the data layer.** This is the authoritative statement of what
entities exist, their fields, their relationships, and the data-level
invariants. It is the consistent reference for implementing the runtime (server,
request builder, agent loop, scheduler, retrieval) — those mechanics live in the
code, not here. The unstructured design log holds the decision history and
rationale; this page is the distilled, structured result.

---

## 1. Goals & principles

bevin is a general-purpose personal assistant agent: a single Go binary
providing a web UI and an agent harness over **external** OpenAI-compatible
models. Each user's accumulated/learned state is local to that user. The data
architecture is built around:

- **Single binary, no runtime dependency.** The agent binary embeds no inference
  engine and no database server. It needs only its config + data dir, plus local
  sidecars pulled at setup (§13).
- **SQLite for learned state.** All accumulated / learned per-user state lives in
  SQLite (pure-Go driver, no cgo).
- **Config files for deliberate settings.** Things the admin / user deliberately
  own live in TOML config files — never environment variables (one discoverable
  file per tier).
- **Physical folders for workspace content.** Workspace files are real files on
  disk; only their metadata lives in the DB, and their embeddings in Qdrant.
- **Per-user isolation.** One SQLite file per user, so user A's learned data
  physically cannot appear in user B's prompts.
- **Supersession over deletion.** Derived state (memories, profile) is
  superseded, not deleted — history / audit survive and rollback is possible.

---

## 2. Storage model — what goes where

| Store | Holds | Format | Scope |
|---|---|---|---|
| `server.toml` | Tier-1 server settings (admin) | TOML | server |
| `users/<handle>/agent.toml` | Tier-2 agent preferences | TOML | per-user |
| Model profiles (C3) | Tier-3 harness tuning | Go code | per-model |
| Server store (`server.db`) | User registry (S1), tool quota counters (S2), node registry (S3 — design, not yet implemented) | SQLite | server |
| `users/<handle>/bevin.db` | All learned per-user state (P1–P13) | SQLite (+ FTS5) | per-user |
| `users/<handle>/workspaces/<ws>/` | Workspace files (physical) | on-disk | per-user |
| Qdrant (sidecar) | Workspace-content embeddings (P13) | vector DB | per-user (collection) |

The split, in one line each:

- **SQLite** = accumulated / learned state — conversations, messages, memories,
  skills, tasks, workspace metadata. Single file, transactional, inspectable.
- **TOML** = deliberate settings the admin / user owns. No env-var
  configuration.
- **On-disk folders** = workspace content (the actual files). The DB holds
  metadata (P12); Qdrant holds embeddings (P13).
- **Qdrant** = the large chunked / multimodal workspace-content corpus.
  (Memories / profile / the workspace-index are small → brute-force in Go, no
  vector DB.)
- **Config files are versioned.** `server.toml` carries a top-level `version`
  key (the schema version). On load, a config older than the running build is
  migrated in place (one numbered step per schema change); a config newer than
  the build is refused (the operator must upgrade). The setup wizard writes the
  current version.

---

## 3. Per-user data layout

```
<data dir>/
  server.toml                    # tier 1 (admin)
  server.db                      # server-level store: user registry (S1)
                                 # + tool quota counters (S2)
                                 # + node registry (S3 — design, not yet implemented)
  users/
    <handle>/
      bevin.db                   # per-user learned state (P1–P13) + FTS5
      attachments/  # conversation images (P20: user uploads + device screenshots when the node half ships)
      agent.toml                 # tier 2 (per-user preferences)
      workspaces/
        <workspace>/
          <files & subfolders>   # physical workspace content (P12)
          .skills/               # workspace-scoped skills (auto-created)
          .dni/                  # do-not-ingest (auto-created)
```

Local sidecars pulled at setup (§13): Qdrant, llama.cpp (`llama-server`, runs
the embedder), and `ffmpeg` (media decode).

---

## 4. Settings (three tiers)

**Tier 1 — Server settings** (`server.toml`, admin-only):
- Data dir, auth, logging.
- **Model catalog** (see §13): the enabled main models + aux models + embedder.
  Per main model: user-facing name, choice metadata (1–10 scales), max context,
  execution-slot count (min 1), enabled/disabled. The server can aggregate
  multiple endpoint providers, each serving multiple models.
- Aux perception models (vision / audio / video) + the embedder (the local
  `llama-server`). Each aux model also carries an execution-slot count (min
  1); an aux model that exactly matches a main model (same provider + base
  URL + model id) reuses that main model's slot pool instead of owning one
  (§10).
- Sidecar endpoints: Qdrant host:port, `llama-server` host:port, `ffmpeg` path.
- **Email notifications** (optional): a `[email]` section — the SMTP sender
  (host / port / username / password / from; STARTTLS) for the server to notify
  users + the admin (design log: "Email notifications").
- **Tool settings** (optional): a `[tools]` section (v1: `[tools.web_search]`)
  — `enabled` (off by default; off = the tool is not offered to the model at
  all — the agent searches via web_browser search-engine tabs instead),
  `provider` (v1: "exa"; the build's provider registry is the single source of
  truth for validation, the admin UI's select, and runtime resolution — adding
  a search provider = one new `websearch.Provider` implementation + registry
  entry, the tool itself stays provider-agnostic), `api_key` (secret; the
  admin API never returns it — only `has_api_key` — and a blank key on save
  keeps the stored one).
- `max_workspace_size` (global cap on how large a workspace may be).

**Tier 2 — Agent settings** (`users/<handle>/agent.toml`, per-user):
- User-facing *preferences* only: tone / verbosity, enabled tools,
  memory / privacy policy, conversation defaults, user-profile basics (name,
  timezone, language), and the user's default main model.
- Kept deliberately minimal — bevin abstracts away LLM / agent complexity.

**Tier 3 — Model / harness tuning** (Go code, internal):
- Prompt framing, tool-calling protocol, context-window management, output
  parsing / repair, sampling defaults.
- Encapsulated in a `ModelProfile` selected by the active main-model name.
- The user never touches these.

The boundary that matters: the user picks *preferences* and a *model*; they never
touch raw model knobs (those are tier 1 = deployment or tier 3 = internal).

---

## 5. Entity reference

**Config (not relational state):**
- **C1 — `server.toml`** (admin): see Tier 1, §4.
- **C2 — `agent.toml`** (per-user): see Tier 2, §4.
- **C3 — Model profile** (Go code): per-main-model harness behavior (tier 3).

**Server-level store:**
- **S1 — User account:** handle, display_name, created, status, **email**
  (the notification address; self-service + admin-set — see §4),
  **idp + idp_subject** (sign-in origin: empty = an internal password
  account, "oauth" = auto-provisioned from an external IdP, keyed by that
  provider's stable subject — store v3; the server is always its own IdP,
  the OAuth entry path is additive — design log). *1:1 → a per-user
  store; 1:N → that user's data.*
- **S2 — Tool quota counter** (GEO GROUNDING, design log 2026-11-29):
  per-(provider, SKU, period-key) call count for the geo tools'
  fail-closed quota enforcement — read before each provider call
  (the first call that would cross into a paid tier is refused, no
  API call, no bill) and incremented after each successful one (e.g.
  google / "geocoding" / "2026-12" → 412). Usage METADATA, never
  provider content — the geo no-caching constraint applies to Maps
  content, not counters. Periods vary per provider (google: calendar
  month; ORS-style: day). Rate-based limits (nominatim's 1 req/s) are
  in-memory token buckets, not rows here.
- **S3 — Node registry** (BEVIN NODE, design log 2026-11-30; DESIGN —
  not yet implemented): a paired bevin node — a machine of the user's
  running `bevin-node` (the user's local devices: workstation, laptop,
  rig). node id (globally unique), owner handle (1:N — a user pairs many
  nodes; ONLY that user's agent drives them), display name (unique per
  user), node public key (Ed25519 — mutual auth; the private key never
  leaves the machine), capability mask (status / shortcuts / app /
  screen / files), OS, last_seen, status. Pairing codes are in-memory
  one-time (the OAuth-state pattern) — never persisted. Node-local state
  (keypair, pinned server public key, shortcuts, connector list, file
  allowlists, audit log, event-port token + descriptor) lives ON THE
  MACHINE, not in the store.

**Per-user store** (`bevin.db`, one file per user):

- **P1 — User profile.** C2 basics + P5 learned facts + profile KVs (key /
  value / source / updated_at — distilled, durable notes; the curation task
  is the sole model-side writer, via the `set_profile` tool — the profile
  page shows the facts (active memories) and the profile KVs side by side).
  A *view*, not a single entity.
- **P2 — Room** — the single representation of a conversation. title, created,
  last_activity, active/idle state, `frozen_system_prompt` (text),
  prompt_input_versions (staleness check), **active_model_id** (1 — the room's
  current model; changeable mid-conversation, which changes the ModelProfile and
  which per-model slot pool its scheduling uses; holds the **resolved** concrete
  model id — the user picks by display name, the room resolves it
  many-to-one/availability-based; §13). A 1:1 chat is a **2-member room wearing
  the default/full persona** (the core, P14, `is_full`) — there is no separate
  "conversation" entity; a task (P6) can start 1:1 and add collaborators later.
  **Multi-party:** N:M → P16 (room_member) → user (S1) / agent-wearing-a-persona;
  the room's active persona (0..1 → P14) gates content + tools for its turns
  (§15). owner_task_id (0..1; null = a general room) links it to an owning task.
  *1:N → P3 (ordered by seq); 0..1 ← P6 (the task that owns it).*
- **P3 — Message.** role (`user` / `assistant` / `tool` / `summary`), content,
  seq, time. **The atomic unit of truth; full history is retained** (raw turns +
  compaction summaries as `role="summary"`). **Embedded + FTS5-indexed —
  conversation history is searchable** (retrieval covers prior turns, not just
  memories; see §11).
  *N:1 → P2; 1:N → P7; N:M → P5 (provenance).*
- **P5 — Memory.** facet, statement (canonical free text; indexed + embedded),
  subject (optional normalized entity), confidence, **tags** (≤3, → P15),
  provenance (which room(s) it was learned in — multi-party), timestamps,
  status (active / superseded), embedding.
  *N:1 → user; N:M → P3 (provenance link table); N:M → P15 (tags — the persona
  content-gate handle, §11/§15); 1:0..1 superseded / superseded-by.*
- **P6 — Task.** title, description, state (`todo` / `in-progress` / `done` /
  `blocked` / `canceled` — canceled = abandoned before it completed; terminal,
  code-only in v1, the column is unconstrained TEXT), created, updated,
  conversation_id (0..1 — created at dispatch, with the resolved model; a
  `todo` task may not have one yet), **origin_conversation_id** (0..1 → P2,
  the conversation the task was created from — its completion summary posts
  there, the audit trail; never implies a model), **model** (0..1 explicit
  model target, nullable — schema v5), **memory_start / memory_end** (the
  curation task's closed range of memory ids, fixed at spawn, nullable on
  non-curation tasks — schema v5), **depends_on** (0..N parent task ids — a
  strictly directed acyclic graph). Task model rule: the explicit target when
  set (at creation, or via the column while the task is `todo`), else ANY
  AVAILABLE main model — the least-loaded pool, resolved at dispatch.
  *1:1 → P2 (its owned conversation); 0..1 → P2 (origin conversation, the
  completion-summary destination); N:1 → user; 0..N → parent P6 (depends_on).*
- **P7 — Tool call.** tool, args, result, time, success.
  *N:1 → P3 (the assistant message that issued it).*
- **P8 — Auth session.** (Later, with auth.)
- **P9 — Audit event.** Per-user; plus a thin server-level admin log.
  *N:1 → user.*
- **P10 — Skill.** name, description (one line), content (durable grouped
  knowledge + repeatable workflow), referenced memory IDs.
  *N:1 → user (global scope) or a workspace; 1:N → P5 (references by ID).*
  See §8.
- **P11 — Workspace.** title, description, agent_notes (hidden, agent-written,
  ≤1000 chars — "when to use this workspace"), created, size, status,
  folder_path.
  *N:1 → user; 1:N → P12; 1:N → P13.* See §9.
- **P12 — Workspace file.** name, relative_path (subfolder within the
  workspace), mime, size, hash, added_time, source (user / agent), kind (text
  doc / binary asset).
  *N:1 → P11; 1:N → P13.*
- **P13 — Workspace chunk / asset.** kind (text span / image / audio segment /
  video chunk), offset/range (text) or the segment (media), embedding (512-dim
  MRL). *N:1 → P12; stored in Qdrant.*

**Multi-party & personas (added 2026-11-11):**

- **P14 — Persona.** A *version of the user* the agent can present in a context:
  voice + a **content ceiling** (the set of allowed P15 tags) + a **tool
  allowlist** (P18) + posture + assumed_trust + `is_full`. The **core** is just
  the default persona with `is_full=1` (all tools + all tags, fields locked in
  the UI) — there is **no separate core/agent entity**; bevin is the medium, and
  the persona is the user's, expressed through it. *N:1 → user.*
- **P15 — Tag.** A content facet of a memory (the sensitivity). A shared
  vocabulary; each persona allows a subset (content gate, §11). New tags land
  `pending` (in no persona) until the user promotes them. *N:M → P5 (memory
  tags); N:M → P14 (persona allowed-tags, via `persona_tag`).*
- **P16 — Room member.** Who is in a room: a user (S1) or an agent wearing a
  persona (P14). *N:1 → P2 (room); N:1 → persona (P14) for agents.*
- **P17 — Room trust.** Per-(user, room) live trust level (0..1) — a soft,
  behavioral dial (posture + notify-to-switch); it never auto-moves hard
  boundaries (content ceiling, tool allowlist). *N:1 → P2 (room).*
- **P18 — Tool.** A named capability; a persona's allowlist references tools by
  id. Deterministic gate at call time. *N:M → P14 (persona allowlist, via
  `persona_tool`).*
- **P19 — Review item.** A glanceable, batched surfacing: a low-confidence tag
  or a new facet pending the user's promotion into a persona. *N:1 → user.*
- **P20 — Attachment** (BEVIN NODE + image persistence, design log 2026-11-30;
  IMPLEMENTED 2026-11-30, migration v15): one attachment that rides a
  conversation message — an image (user upload OR a device screenshot (node))
  or a shared location. message_id, kind (image|location), ord (position within
  the message — images 1..4, location 1), name, mime, size, sha256, rel_path,
  payload (the kind-specific record JSON — for a location {lat, lon,
  accuracy_m}, whose record IS the row: no disk file), source (upload / device),
  node (0..1 — the device that captured a screenshot). For an image the BYTES
  live on disk under `users/<handle>/attachments/<conv-id>/<seq>-<ord>.<ext>`
  (seq = the user row's seq, ord = 1-based position, extension from the mime)
  — the DB holds metadata (the P12 pattern). Served by an authenticated
  per-user GET (`/api/conversations/{id}/attachments/{att}` — ServeContent; the
  row is scoped to the requesting conversation); conversation delete removes the
  files (best-effort — the Qdrant posture). The model-facing wire is unchanged
  (the "(N image(s) attached)" / location marker + image_analyze — the
  prompt-size rule holds). Every image in a conversation is persisted: a
  conversation is replayable, not just inspectable (user decision 2026-11-30).
  *N:1 → P3 (the message it rides on).*

**Numbering notes:** P4 (a separate summary entity) is folded into P3 as
`role="summary"`. P8 lands later with auth. P10 has two scopes (user-global +
workspace) — see §8. P14–P19 are the multi-party / persona entities (§15); P2
subsumes the old "conversation" (a 1:1 is a 2-member room). P20 is the
conversation attachment entity (image + shared location; shipped 2026-11-30).

---

## 6. Relationships & cardinality (summary)

- user (S1) **1:1** → per-user store (`bevin.db`).
- user **1:N** → conversations (P2), memories (P5), global skills (P10),
  workspaces (P11), tasks (P6).
- room (P2) **1:N** → messages (P3, ordered by `seq`) — the room **is** the
  conversation (a 1:1 is a 2-member room).
- message (P3) **1:N** → tool calls (P7); **N:M** → memories (P5) via a
  provenance link table.
- memory (P5) **1:0..1** → a superseded memory / a superseded-by memory.
- task (P6) **1:1** → its owned conversation (P2). Other conversations may
  *reference* a task by id (no required FK).
- task (P6) **N:M** ↔ parent task (P6) via `depends_on` — a strictly **directed
  acyclic** graph (no cycles); a task runs only when all its parents are `done`.
- workspace (P11) **1:N** → files (P12) **1:N** → chunks (P13).
- skill (P10) **1:N** → memories (P5), by ID reference.
- profile (P1) = view over C2 (basics) + P5 (learned facts).
- **No task ↔ workspace link** — tasks span multiple workspaces; workspace
  context is a room-level concern.
- room (P2) **N:M** → user (S1) via P16 (room_member); a 1:1 is a 2-member room.
- room (P2) **0..1** → active persona (P14); the active persona gates content +
  tools for the room's turns (§15).
- user **1:N** → persona (P14); persona **N:M** → tag (P15) via `persona_tag`;
  persona **N:M** → tool (P18) via `persona_tool`.
- room (P2) **1:N** → room trust (P17); a persona's `is_full=1` = the core (all
  tools + all tags; fields locked in the UI).

---

## 7. Data invariants & key rules

- **Messages are the atomic source of truth.** Everything derived (memories,
  profile) points back via provenance. Full history (raw turns + compaction
  summaries) is retained. **Messages are embedded + FTS5-indexed — conversation
  history is searchable, not just memories.**
- **The system prompt is frozen at conversation start** and stored on the
  conversation (`frozen_system_prompt`). Staleness (inputs changed since the
  freeze) is a derived state, surfaced in the UI; the frozen prompt is always
  inspectable.
- **Request builder** assembles each model call as: frozen system prompt +
  latest context summary + raw turns since that summary. Compaction summaries
  are chained (each new one folds in the previous); the builder uses the latest.
- **Memory stays bounded.** Retrieval injects only a top-K set (K is a tier-3
  param); the store is kept bounded by consolidation-on-write (merge / supersede)
  plus a periodic curation pass. Facets are the handle for both retrieval and
  caps.
- **Supersession, not deletion.** Memories and profile updates are superseded,
  not deleted — history / audit survive.
- **In-flight work is not crash-recovered.** Slot assignments and running state
  are in-memory; on restart, in-progress tasks resume from their durable
  conversation history.
- **Task dependency gate.** The task dependency graph is strictly directed and
  acyclic (a cycle-forming edge is rejected at write time). A task is eligible
  to run only when **all** its `depends_on` parents are `done`. If a parent
  leaves `done` while a child is executing, the child is **forced back to
  `todo`** with a system-injected message naming the parent that is no longer
  done.
- **Execution is per-model.** Each enabled main model owns a pool of execution
  slots (min 1); a conversation / task runs in its **model's** pool. An aux
  perception model's requests run in the pool of the main model it exactly
  matches (shared — §10), else in its own derived pool (min 1 slot). A
  conversation always has exactly **one** active model. There is **no global
  cap** on total concurrent execution (the per-model sum is the only bound).
- **Concurrency.** N parallel task loops + the user's foreground session write to
  the same per-user SQLite → **WAL mode + short transactions + per-connection
  pragmas + IMMEDIATE write transactions.** The per-connection settings
  (journal_mode WAL, foreign_keys, synchronous NORMAL, **busy_timeout 10 s**)
  live in the DSN so every pooled connection gets them (a one-shot Exec after
  Open only reaches the first connection the pool hands out). All write
  transactions BEGIN IMMEDIATE: a deferred tx that reads first and then
  upgrades to a writer fails with SQLITE_LOCKED while another connection is
  writing — an error busy_timeout does not retry. Plain reads are autocommit
  and pay nothing for the write lock.
- **No global knowledge base.** There is no server-wide shared memory store; each
  user's memory is private to their store.
- **Agent-as-medium tenet.** No table where the agent's own self / goals / mood /
  relationship-with-you can live — everything is user-owned; the only "learned
  preferences" are learned *about* the user.
- **Content gate (strict inclusion, fail-closed).** A memory is recallable under
  the active persona only if its tag set is a **subset** of the persona's allowed
  tags, has **≥1 tag**, and **untagged = private**.
- **Tool gate.** Deterministic at call time against the active persona's allowlist
  (P18).
- **Persona-as-state.** A mid-thread persona switch replaces the system prompt
  (identity is state); the transcript is immutable; the tool allowlist updates for
  future turns.
- **Trust is soft-only.** Per-room trust (P17) feeds posture + notify-to-switch;
  it **never** auto-moves hard boundaries (content ceiling, tool allowlist).
- **Default-safe curation.** New tags land `pending` (in no persona) until the
  user promotes them.

---

## 8. Skills

A **skill** is a durable artifact grouping related knowledge + a repeatable
workflow — a "how to do X for this user" playbook. It is a different kind of
thing from a memory (a single fact).

- **Format:** name, description (one line), content, referenced memory IDs. A
  skill references memories **by ID** (not inlined) — keeping it compact and
  letting the model recall a referenced memory only if it judges it relevant. A
  skill is thus a higher organization layer / index over several memories.
- **Two scopes:**
  - **User-global** (P10, in `bevin.db`): always injected into the main system
    prompt; kept **minimal** (truly cross-workspace playbooks).
  - **Workspace** (files in a workspace's `.skills/`): injected when that
    workspace is loaded; workspace-specific playbooks. Same format both places.
- **Progressive disclosure:** (1) a cheap index (name + one-line description) is
  available to the model; (2) the model loads the full skill by ID when a task
  matches; (3) the skill lists its referenced memory IDs, loaded on demand via
  search.
- **Reflection preference:** when the agent discovers a new skill during idle
  reflection, it **prefers** saving it to a relevant *workspace* over
  user-global, keeping the global set minimal.
- Possible later: built-in / server-level skills (general workflows, no
  user-memory refs), shipped with the binary.

---

## 9. Workspaces

A **workspace** is a per-user knowledge base / body of work: a **physical folder
on disk** (`users/<handle>/workspaces/<ws>/`) holding the user's + agent's files,
with metadata in the DB and embeddings in Qdrant. The agent natively supports
them.

**Structure (P11):**
- `title`, `description` (user-facing), and `agent_notes` — a hidden,
  agent-written field (≤1000 chars) telling the agent *when to use* this
  workspace (a routing signal). The agent writes it at creation and refreshes it
  during ingestion as it learns what's inside.
- Subfolders organize the assets (they mirror the on-disk tree; P12 holds the
  relative path).
- **`.skills/`** — workspace-scoped skills (auto-created at workspace creation).
- **`.dni/`** — do-not-ingest zone (auto-created at workspace creation).
- **Global max workspace size** — admin (tier 1).

**Supported file types (initial set):**
- **Text docs:** `txt`, `md`, `pdf` → extract text → chunk → embed (text path) +
  FTS5. (PDF in v1 = extract text and treat as a text doc.)
- **Binary assets:** `jpg`, `png` (image); `mp3`, `flac` (audio); `mp4`, `mov`,
  `mkv` (video) → embedded directly (multimodal) for retrieval, and fed to the
  aux perception models for comprehension.

**Media segmentation** (the *same* segments serve retrieval + aux perception):
- **Image:** whole = one vector.
- **Audio:** segmented by duration (TBD); the same segments are used for
  embedding and perception.
- **Video:** chunk along keyframe boundaries into ~75 MB pieces (margin under
  llama.cpp's 100 MB input-request limit); each chunk is fed *whole* (frames +
  audio track, not pre-sampled); the model encoders downscale / downsample as
  needed.
- Decoding / splitting media uses **ffmpeg** (sidecar).

**Placement & ingestion:**
- **Both the user and the agent choose where files go** — the agent edits the
  filesystem directly; the user places files through the web UI. `.skills/` and
  `.dni/` are created automatically when a workspace is created.
- **Ingest** = supported-type files NOT under `.dni` (async: chunk + embed →
  Qdrant; media ingest is an async batch job). User files are implicitly
  important (placed in the main tree → ingested); `.dni` is the opt-out for
  content you don't want indexed (e.g. a cloned repo).
- **Retraction:** moving a file/dir into `.dni` cancels any active ingestion and
  removes its DB entries (P12 metadata, P13 chunks, Qdrant vectors) — de-
  indexing.
- The P12 `source` field records provenance (user vs. agent); the workspace layer
  tracks + ingests what changed.

**Workspace search (routing):** each workspace's title + description +
agent_notes are embedded (one vector per workspace — a small brute-force set in
Go, like memories). The agent **searches** for relevant workspaces on demand (a
tool, like search's memory leg), which keeps the default system prompt **trim** so
conversation startup is fast. Workspaces are NOT always injected into the prompt.

**Loading a workspace** into a conversation = (1) inject its `.skills/` index,
(2) set the CWD for terminal / file ops to the workspace folder, (3) inject
description + agent_notes as system message(s), (4) make its content searchable
(search over P13). The always-present context is just the minimal profile + the
user-global skill index. Within a conversation the user can query **any**
workspace (search is conversation-wide, not limited to a loaded one).

**OCR (later, not v1):** an OCR model via a llama.cpp CPU server to extract
figures + bounding boxes for image areas (scanned / image PDFs, figures in text
docs) → feed those into multimodal perception + embedding.

---

## 10. Tasks

A **task** is a user-level work item, above workspaces, tracked on a kanban board
(5 states: `todo` / `in-progress` / `done` / `blocked` / `canceled` — canceled =
abandoned before it completed; terminal). Each task **owns exactly one
conversation** (its execution surface — a normal agent conversation: the regular
system prompt and the full tool surface; a task is a unit of work the agent
works done, not a prompt override); other conversations may
reference a task by id.

**Data model (P6):** id, title, description, state, created, updated,
conversation_id (0..1 → P2, the owned conversation — created at dispatch with
the resolved model; a `todo` task is a row, not yet a conversation),
**origin_conversation_id** (0..1 → P2, the conversation the task was created
from — its completion summary posts there; schema v4 step; never implies a
model), **model** (0..1 explicit model target; schema v5),
**memory_start / memory_end** (the curation task's closed range of memory
ids, fixed at spawn; schema v5), **depends_on** (0..N parent task ids).
There is **no user-editable note field** — the card shows a read-only status
area = the last user / assistant message in the task's conversation (derived,
not stored). No task ↔ workspace link. **Task model rule** (2026-11-21,
user): a task runs on its explicit model target when it carries one (set at
creation, or via the column while the task is `todo` — an override made
during a turn applies at the next dispatch), else on ANY AVAILABLE main
model — the least-loaded pool, ties by config order, resolved at DISPATCH
(availability is only meaningful then); the origin conversation NEVER implies
a model (it is the completion summary's destination only). Runtime state
(which tasks are running, their live run contexts) is **in-memory, not in the
DB** — a task in-progress at shutdown resets to `todo` on boot and is worked
again (re-runs supersede-merge safely).

**Minimal runner (v1, 2026-11-20):** tasks are spawned by a harness method
(SPAWN stays harness-only — no task API yet; the first caller is the memory
curation task, below). Spawn creates the task row and dispatches it (the
owned conversation is created at dispatch, with the dispatch-time resolved
model): the task's turn runs through the SAME per-model slot pools as
interactive turns (shared FIFO; preemption is a later increment). The working
model reports the outcome with the `advance_task` tool (state `done` /
`blocked` + optional note) — the task system's one model-facing surface; the
tool is offered ONLY in the task's owned conversation (keyed on the
conversation's owner_task_id — the reverse of the 1:1 link, stamped at link
time), so it can never touch another task's state. When the model doesn't
report, the harness settles it: clean turn → `done`, model/infra failure →
`blocked` (an infra failure beats any report — it is objective). A done OR
blocked task's final reply is its **completion summary**, posted to the
origin conversation (the audit trail — what the agent did, learned, or is
stuck on; the report's note posts ahead of it); with no origin it stays in
the task conversation. A model/infra failure is also recorded as the task
the task conversation's last message (the card's status area).

**Curation task (2026-11-21):** the maintenance path of the learning-loop
re-design — mid-turn `remember` is the CAPTURE path (opportunistic,
in-context); curation is the OUT-OF-CONTEXT enforcement of the memory policy
in the system prompt (the single source of the policy — the task description
references it, it does not restate it). GROWTH-ONLY trigger (no clock): after
a memory persists (the remember handler — the only live growth path; the
old timer-based idle learning pass was removed 2026-11-21), the store is
counted past the watermark and a `memory curation` task spawns at >= 10 new
rows. The task's
description carries a **CLOSED** range [watermark+1, max memory id], FIXED AT
SPAWN and stored on the task row (memory_start / memory_end) — parallel
sessions may add memories mid-run; the curator must not chase them (no
surprise, no infinite work), arrivals outside the range wait for the next
pass. Spawn guard: no spawn while a curation task is `todo` / `in-progress`;
`blocked` is terminal, so the next threshold crossing spawns a fresh attempt
(the blocked run stays as audit). The curator judges from the STATEMENT ALONE
(no transcript access — the store must stay maintainable from its own text),
prunes / consolidates via supersede (never delete — the store invariant), and
adds NO new memories (capture stays the mid-turn path). **FINAL STEP: update
the profile KVs** (the distilled "bevin's understanding of the user" — a
handful of small key: value notes) via `set_profile` — the profile's sole
model-side writer (offered AND accepted only in the curation task's
conversation: the wire filter withholds the tool everywhere else and the
executor refuses direct calls from anywhere else, the advance_task
defense-in-depth pattern). Watermark = the MAX memory_end of DONE curation
tasks (a blocked run's range is retried at the next crossing, not skipped;
the watermark lives on the task rows, not the profile KVs — those are
user-facing curated content). Settlement: clean end → `done` + a summary in
the task conversation (no origin — the task conversation,
"task: memory curation", IS the audit trail); infra/model failure →
`blocked`. The range width bounds the run (a burst of 100 new memories
splits across runs via the watermark — the turn stays bounded, the store
converges).

**Dependencies:** a task may depend on one or more parent tasks (`depends_on`).
The dependency graph is **strictly directed and acyclic** — no cycles (a cycle-
forming edge is rejected at write time). A task is eligible to run **only when
all its parents are `done`**; a `todo` / `in-progress` / `blocked` parent keeps
the child gated.
- **Dependency invalidation:** if a parent leaves `done` (e.g. the user overrides
  done → todo) while a child is executing, the child **ceases execution**: it is
  forced back to `todo` with a **system-injected message** in its conversation
  noting it was forced to todo because parent task `<id>` is no longer done.
- **Setting dependencies:** the user sets them at task creation and can edit
  them from the kanban board at any time; the model can also create tasks with
  dependencies pre-defined.

**Execution model** (per-model slot pools, two priority tiers):
- **Slot pools are PER MAIN MODEL, not server-wide.** Each enabled main model
  owns a pool of execution slots (**min 1**); the admin sets the count per model.
  Which pool a unit of work uses is determined by **its model**. There is **no
  global cap** on total concurrent execution.
- **Aux perception models are pool citizens too (2026-11-27).** Every aux model
  carries an execution-slot count (**min 1**, same self-heal as the main models)
  and its perception requests submit to a pool. An aux model that **exactly
  matches** an existing main model — same provider + base URL + model id (the
  API key is an auth detail, not identity) — reuses **that main model's pool**,
  so its perception requests share that model's execution slots with its
  conversations (the main model's slot count is the bound). An unmatched aux
  model gets its **own** pool under a derived id (`aux-` + the model-id slug,
  collision-suffixed). The pool id is a DERIVED relationship — recomputed at
  every config validation, never persisted — so it tracks the live model set
  (adding/removing an exact-matching main model pulls the aux in/out of the
  shared pool, live, no restart).
- **A conversation uses its active model's pool.** A task's model is the
  task model rule (2026-11-21): the explicit target when the task carries
  one, else ANY AVAILABLE main model — the **least-loaded** pool (busy +
  queued; a model with no pool yet is load 0; tie-break by config order),
  resolved at dispatch — the origin conversation never implies a model;
  overridable via the task's model column while it is `todo`.
- **Tier 1 — interactive user conversations** (higher priority): a FIFO queue
  (per pool); each holds a slot for exactly one assistant message, then rotates
  out (it never holds a slot while waiting for the user's next message).
- **Tier 2 — task conversations** (lower priority): autonomous; a running task
  holds its slot (in its model's pool) continuously until it marks done or
  blocked.
- **Preemption (within a pool):** a Tier-1 conversation that needs a slot in a
  full model pool preempts (pauses) the oldest-running task **in that pool** to
  get one immediately. (A conversation on model A cannot preempt a task on model
  B.)
- **Task unblock:** user messages a blocked task → its conversation enters the
  Tier-1 queue (for its model's pool) → one assistant response → if work remains
  it continues autonomously (Tier 2); else it releases the slot.
- **Scheduler (deterministic, per pool):** for each pool, after Tier 1 is
  satisfied, fill remaining slots — resume paused in-progress first, then promote
  **eligible** todo → in-progress (a todo is eligible only when all its parents
  are `done`); FIFO (in-progress by pause time, todos by creation time).
- **Restart:** slot assignments + running-since are in-memory (rebuilt);
  in-progress tasks resume from their durable conversation history.

**State machine:**
- `todo` → `in-progress`: automatic — the scheduler promotes a todo task when
  **(a)** all its `depends_on` parents are `done` **and (b)** a free slot is
  available in its model's pool (not a manual board action).
- `in-progress` → `done`: the agent (when it finishes — posts the final summary)
  or the user.
- `in-progress` → `blocked`: the agent (when stuck, needs user help) or the user.
- `in-progress` → `todo`: **FORCED** (not a normal transition) on dependency
  invalidation — a parent left `done` while this task was executing — with a
  system-injected message naming the parent that is no longer done.
- `blocked` → `in-progress`: the user provides input in the task's conversation
  (resolves the blocker; may trigger preemption to secure a slot).
- `done` → `todo`: the user overrides (sends it back).
- **Self-advance:** the agent sets `done` and `blocked` on its own; the user can
  override any transition. (`in-progress` is set by the scheduler / unblock, not
  directly by the agent.)
- **Done summary:** the agent posts a final summary message in the conversation;
  the card's status area surfaces it as the "what got done" blurb.

---

## 11. Memory model

Profile and memory are distinct:

- **Profile (P1)** = durable, high-signal, small; injected into every system
  prompt.
- **Memory (P5)** = the long tail; queried on demand.

The system prompt is a message (role `system`). The request builder always
uses the system prompt + latest summary + turns since. The profile is **baked
into the system prompt at conversation creation** and **re-baked at each
compaction event** from the current P1 KVs (design log 2026-11-25) — the KVs
remain supersede-only (never edited in place) and the prompt's core text is
never rewritten; only the trailing profile section is refreshed, riding the
compaction's cache invalidation (the KV proxy matches content prefixes, so
the refresh is cache-neutral).

Memory access is **tool-based**:
- Retrieval = the `user_data_search` tool's memory leg (renamed from
  `search` 2026-11-27 — no more ambiguity with `web_search`) — the model
  queries memory (with the hybrid blend below, optionally scoped to a
  conversation). The former dedicated `recall(query)` tool was REMOVED the
  same day: it was search restricted to memories, and the memory leg adopted
  its scoring (design log: "RECALL FOLDED INTO SEARCH").
- `remember(facet, statement, ...)` — store a fact; the harness does
  consolidation-on-write + provenance.
- `forget(id)` — supersede without a replacement; the id comes from search's
  memory results (they print `#id` for exactly this hand-off).
- Trigger guidance + few-shots live in the model profile (tier 3).

`remember` can be model-, user-, or harness-initiated. Harness-initiated:
- **Curation** (§10, 2026-11-21): the growth-triggered `memory curation`
  task — reviews the closed range of memories accumulated since the last
  completed curation (STATEMENTS ONLY, no transcript), prunes / consolidates
  via supersede, adds no new captures, and as its FINAL step updates the
  profile KVs (the profile's sole model-side writer, `set_profile`).
  Replaces the earlier idle-reflection idea (the timer-based pass was
  REMOVED 2026-11-21).

**Memory format** (standardized so similarity is checkable deterministically in
code, then the model judges supersede / merge / keep):

```
{ facet (agent-invented), statement (canonical free text; indexed + embedded),
  subject (optional normalized entity), confidence, provenance, timestamps,
  status, embedding }
```

Facets are invented by the agent (no fixed taxonomy); curation merges synonym
facets over time.

**Retrieval** (how the memory search — search's memory leg — is "fuzzy"):
- The natural-language query is **not** translated to a SQL predicate. SQL only
  loads candidates with a fixed query (`WHERE user=? AND status='active'`, +
  coarse facet). The fuzzy match runs **in Go, in memory**, over the loaded rows.
- Relevance, tiered:
  - **Lexical** (in-SQL, deterministic, zero-dep): SQLite FTS5 over
    statement+facet (BM25, stemming, phrases). Handles word-paraphrase, not
    synonyms.
  - **Semantic** (the real "fuzzy"): embed query + statements, cosine in memory.
    Handles synonyms.
  - **Deterministic blend** (confidence + recency + access frequency) on top.
- Lean: FTS5 prefilter + embedding ranker, or embeddings-only; FTS5-only as the
  zero-dependency fallback (open — tracked in the design log).
- The same embedding pipeline serves consolidation (candidate-finding).
- **Scope:** conversation scope restricts the memory leg's candidate set to
  memories whose provenance touches that conversation (before scoring); the
  CONVERSATION HISTORY itself (P3) is search's separate semantic leg
  (Qdrant) — the two legs together cover what the old "recall also searches
  conversation history" plan meant.
- **Persona content gate:** memory search results are post-filtered through the
  active persona's allowed tags (strict inclusion, ≥1 tag, untagged = private) —
  the gate is enforced at retrieval, not on the LLM (§15).

---

## 12. Embeddings & retrieval

- **Embedder:** a local `llama-server` (llama.cpp) running
  `google/embeddinggemma-2` (Apache 2.0, AGPL-compatible). bevin treats it as
  just another OpenAI-compatible `/v1/embeddings` endpoint (localhost) — the
  same client used for the main models. No cgo, no ONNX; the binary stays pure
  Go.
- **Model:** **full multimodal (740M) + mmproj** — text 270M + vision 170M +
  audio 300M — so image / audio / video embed into the same space as text. GGUF
  **Q8_0 (~865 MB** = text 310 MB + mmproj ~555 MB, near-lossless).
  **CPU-only by default** (`-ngl 0`) until a GPU is proven necessary.
- **Dimensions:** 768-dim native + MRL (truncate to 512 / 256 / 128). Store
  **512-dim** (MRL) — ~no quality loss, ~3x smaller. Truncation is client-side
  (llama.cpp returns 768-d; bevin takes the leading dims + renormalizes).
- **Cross-modal:** a text query can match an image / audio / video chunk. One
  embedder serves memories (text path) + all workspace media.
- **Task prefixes** apply to **text only** (queries: `task: search result |
  query: ...`; text chunks: `title: {t} | text: {c}`); media get **no** prefix
  (per the model card).
- **Two-stage multimodal pipeline:** **find** the asset with embeddings
  (retrieval), then **understand** it with the aux perception model
  (comprehension).
- **Retrieval split:**
  - Memories + profile + workspace-index → **brute-force in-memory cosine**
    (small, per-user). No vector DB.
  - Workspace content (P13) → **Qdrant** (the large chunked / multimodal
    corpus).
- **Search scoping (2026-11-27):** the user's Search page AND the agent's
  `user_data_search` tool (renamed from `search` the same day, after the
  recall fold — a bare `search` was too close to `web_search` and to an
  imagined umbrella over web + data) fan one query across every source
  (conversations — semantic; memories — the hybrid blend below; profile —
  lexical; workspace file names/paths) with two optional independent scopes:
  **conversation**
  (conversation hits are Qdrant payload-filtered on `conversation_id`; memory
  hits are restricted to memories whose provenance touches that conversation —
  P5's N:M → P3 link is the filter's source, no new data) and **workspace**
  (file hits restricted to that workspace). The profile is always searched
  whole (global context — no conversation/workspace dimension). An unknown
  scope id → 404 (API) / recoverable tool note (agent) BEFORE any source is
  queried. Design log: "SEARCH SCOPING + AGENT SEARCH TOOL" (2026-11-27).
- **Memory leg = recall's blend (2026-11-27):** the `recall` tool was removed
  — search's memory leg adopted its scoring verbatim: semantic mode scores
  EVERY active memory 0.55·cosine + 0.20·confidence + 0.15·recency (30-day
  half-life) + 0.10·FTS-hit bonus (the query embedded raw — memories are
  stored raw, so the conversation leg's "task: search result" query vector
  must not be reused); no embedder → lexical mode (FTS hits only,
  0.5·confidence + 0.5·recency). The FTS cap (20) is the candidate budget,
  never the final list size. Conversation scope restricts the candidate set
  to the provenance set BEFORE scoring (UserStore.
  ListActiveMemoriesInConversation). The tool prints `#id` per memory — the
  id source for `forget` / `remember(supersede_id)`. Web search page rides
  the same change (its memories section is now relevance-ordered, and with an
  embedder configured surfaces semantic — not only keyword — matches).
  Design log: "RECALL FOLDED INTO SEARCH" (2026-11-27).
- **Verify (llama.cpp):** confirm the embedding endpoint produces the correct
  768-dim vector (mean-pooled + 512→768 projected) for both the text and the
  multimodal (mmproj) paths. Vision is well-supported; the **audio** path is the
  one to double-check (llama.cpp audio support is thinner).

---

## 13. Models & sidecars

**Model roles:**
1. **Main text models** — the conversation / reasoning brain. The admin defines
   a *set* (server.toml); the user switches among them (per-user default +
   per-conversation / per-task override). Each main model maps to its own
   `ModelProfile` (tier 3), so switching model switches profile.
2. **Aux perception models** (vision / audio / video) — admin-set, **hidden from
   the user**. Used during a conversation when the agent perceives a non-text
   asset: the harness sends the asset to the matching aux model and gets back
   TEXT (a description / transcription / summary) that the agent reasons over.
   Mapped by asset type; a lighter invocation protocol (not a full tier-3
   profile). The user experiences "the agent can see / hear / watch." Each aux
   model also has an execution-slot count (min 1) for its perception requests —
   an exact match of a main model shares that model's slot pool with its
   conversations, otherwise the aux owns a derived pool (§10).
3. **Embedder** (embeddinggemma-2, local, always present) — retrieval vectors.

**Model catalog (main models):** the admin configures the main models and the
server can **aggregate multiple endpoint providers**, each serving multiple
models (a model = a provider endpoint + model name). For each main model the
admin sets:
- a **user-facing name** — independent of the model name used in API calls
  (what the user sees/picks; the API name stays internal);
- **choice metadata** shown to the user to help them pick, each a **1–10 scale**
  (drives a progress-bar UI): reasoning capability, knowledge breadth, execution
  speed;
- **max context** — auto-derived from the provider's API data or manually set by
  the admin, and also surfaced to the user during model selection;
- **execution-slot count** — ≥1 (slots are per model; see §10);
- **enabled / disabled** — a disabled model is not user-selectable.

**Model switching / enable-disable rules:**
- A conversation always has exactly **one** active model; it can be changed mid-
  conversation. The **in-flight** assistant turn completes on the original
  model / pool; the new model takes effect from the next turn.
- A **task** keeps its model for its whole life — no automatic re-assignment to a
  freer pool; it changes only via its owned conversation's active model (or the
  admin disabling that model).
- **Context guard on migration:** if the new model's max context < the old
  model's, trigger a **context compaction** as part of the migration; if the new
  model's max context is **< 50%** of the old model's, **disallow** the
  assignment.
- **Disabling a model** with active conversations / tasks reassigns each to the
  **most-free remaining enabled model that passes the context guard** (models
  that fail the guard are excluded). If **no** remaining enabled model passes
  the guard — including when the last model is disabled — those conversations
  **cancel in-flight** (not wait-for-completion).

**Many-to-one display-name resolution:** the admin's *user-facing name* for a
main model need not be unique — several configured models may share one display
name (the same model on two endpoints for redundancy, or two endpoints of the
same model). The user picks by **display name**; the conversation resolves that
name to a **concrete model id** at conversation start and re-resolves whenever
the user changes the model. Resolution is **availability-based**: among the
*enabled* models sharing the display name, pick the one with the most idle
execution slots (most idle capacity), tie-break by catalog order. The
conversation stores the **resolved model id** (not the display name) and keeps
it fixed for the rest of the conversation — a later model change re-runs the
resolution against the newly chosen display name. (Resolution is
`config.ResolveDisplayName`; the per-model idle-slot count comes from the §10
scheduler. Until that scheduler exists, the fallback is each model's total slot
capacity.)

**Display-name consistency:** all models sharing a display name are configured
with the **same** choice metadata (reasoning / knowledge / speed) + enabled
state — the setup wizard enforces this (picking an existing display name in the
model form inherits + locks those values, so they cannot drift). This keeps the
user's model choice coherent: the display name is the unit the user picks, and
its metadata is stable across every underlying model id that serves it.

**Provisioning (pulled at initial setup, on the same server):**
- **Qdrant** (vector DB) — always.
- **llama.cpp** (`llama-server`) — runs the embedder.
- **embeddinggemma-2 GGUF** (full multimodal + mmproj, Q8_0, ~865 MB).
- **ffmpeg** — media decoding for workspace ingest.

**Deployment shape:** bevin (single binary) + Qdrant + `llama-server` +
`ffmpeg` (local sidecars) + external models (main text + aux, configured in
`server.toml`). All local except the main / aux models. Sidecar host:port(s) are
tier-1 settings. The embedder is always present (memories need it too); Qdrant is
always present.

---

## 14. Data lifecycle (flow)

- **Conversation → memory → profile.** User / assistant turns are stored as
  messages (P3). `remember` (model / user / harness) stores a fact as a memory
  (P5) with provenance back to the messages. Idle reflection + profile assembly
  distill memories into the profile (P1), appending a new system message.
- **Workspace upload → searchable.** A file lands in a workspace (P12, `source`
  recorded). If it is not under `.dni`, an async ingest job chunks + embeds it
  (P13 → Qdrant) and, for text, FTS5-indexes it; the workspace's agent_notes are
  refreshed. Moving it into `.dni` retracts it (cancel + de-index).
- **Task → conversation → execution.** A task owns a conversation (P2). The
  scheduler promotes `todo` → `in-progress` in the task's **model's** pool when
  all its dependencies are `done` and a slot is free; the agent runs the
  conversation, self-advancing to `done` / `blocked`; a parent leaving `done`
  forces a running dependent back to `todo`; the done summary is the agent's
  last message.

---

## 15. Multi-party rooms & personas (concept — details in the design log)

The entities above (P14–P19, the P2/P5 extensions, the §6/§7 invariants, the §11
gate) are the data-layer half. How it runs:

- **Room = the conversation.** A room is the single representation of a
  conversation (P2); a 1:1 is a 2-member room wearing the default/full persona
  (the core). There is no separate "conversation" entity.
- **Speaker-prefix transcript.** Every participant line is `Name: ...`; the agent
  maps roles by "is this me?" (its own lines = `assistant`, everyone else =
  `user`). The system prompt is frozen (no changing roster in it) so prefix
  caching survives.
- **Decide-to-respond once.** A single authoritative step (deterministic routing +
  a small decision model) decides whether the agent replies; the main model must
  not veto. `NO_REPLY` = silence (the decision is stored, not just the
  completion).
- **Concurrency + context.** N per-agent prompt assemblies → N parallel
  completions → outputs appended back. Context = truncate / summarize / retrieve a
  window; trimming the middle resets that call's prefix cache (accepted).
- **Mid-thread persona switch.** Transcript immutable; replace the system prompt;
  the tool allowlist updates for future turns; cache resets for that agent; no
  signaling.
- **Curation loop + review queue.** The agent tags at creation (≤3, marked
  uncertain); the user's surface is the tag vocabulary + per-persona allowed sets
  + a glanceable low-confidence review (P19) — never per-memory editing. New
  facets land `pending` until promoted.
