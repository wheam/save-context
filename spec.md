# `/save-context` — Design Spec

A Claude Code skill that captures session context before `/clear`, so nothing important is lost when the user starts a new task.

---

## 1. Background

The user runs many long Claude Code sessions ("harness coding"). At the end of a task they typically `/clear` and start fresh. The problem: across a session, the conversation accumulates **context that never landed in any file** — decisions made, root causes found, half-finished approaches, TODOs the user mentioned offhand, references, mental models. Once `/clear` runs, all of it is gone.

Existing safeguards don't cover this case:
- **Git** captures committed code changes, not the reasoning around them.
- **CLAUDE.md / project docs** capture intentional, curated knowledge — not in-flight session state.
- **User memory** (`~/.claude/.../MEMORY.md`) is for cross-project, durable preferences — not per-project, per-session work.

This skill fills the gap with a deliberate, auditable checkpoint.

---

## 2. Goals & non-goals

### Goals

- **G1** — Prevent loss of session-only context across `/clear`.
- **G2** — Make saving deliberate: user always sees what will be written before it is written.
- **G3** — Keep the project tree clean: only `.md` docs are touched; uncategorized info lands in one known file at the project root.
- **G4** — Cumulative: multiple invocations append, never overwrite.
- **G5** — Cheap when there's nothing to save — no empty file pollution.

### Non-goals

- **NG1** — Auto-running `/clear`. Claude cannot, and shouldn't pretend to.
- **NG2** — Automating the cleanup of `TempContext.md`. Humans curate.
- **NG3** — Cross-project memory. Already covered by user-level memory.
- **NG4** — Reading the raw transcript. Works on what Claude still remembers — anything compacted out is gone regardless.
- **NG5** — Modifying source code, configs, or any non-`.md` file.

---

## 3. User flow

```
User: /save-context

Claude:
  [scans .md docs, summarizes session, attributes each item]

  📋 /save-context preview

  ➤ Proposed edits to existing docs (2):
    • CLAUDE.md       → "Testing" section, +2 lines
        - Mock DB is forbidden in integration tests (see <session>'s
          decision; mocks masked a broken migration last quarter).
    • docs/api.md     → "Endpoints" section, +1 line
        - /v2/foo accepts an optional `since` cursor param.

  ➤ New entry to append to TempContext.md:
    ## 2026-04-27 14:30 · session: ts-20260427-143015-a3f7

    **Topic**: Investigating the v2 cursor pagination bug

    ### Decisions
    - Picked offset-then-cursor migration over cursor-only because of
      backwards-compat with mobile client v3.2.x users on 30-day TTL.

    ### Open Questions / TODOs
    - Verify cursor encoding survives base64 round-trip in Android client.

    ### Investigations
    - Root cause of pagination off-by-one was that `since` was applied
      after limit, not before. See src/api/pagination.go:142.

  ➤ Dropped (already documented): 3 items

  Approve and write?
  [Approve and write] [Cancel] [Other...]

User: Approve and write

Claude:
  ✅ Saved 2 doc edits + 1 TempContext.md entry. Safe to /clear now.
```

---

## 4. Design decisions (with rationale)

| ID | Decision | Rejected alternatives & why |
|---|---|---|
| **D1** | Trigger via slash command `/save-context` | Auto-trigger on `/clear` — no pre-clear hook surface, and explicit user intent is desirable. |
| **D2** | Comparison scope = `.md` files only | Also code/configs — too easy to accidentally edit code. Also memory files — per-user, not per-project, wrong scope. |
| **D3** | `TempContext.md` at project root | `.claude/TempContext.md` — user wants visibility; this file is meant to be reviewed, not hidden. Tracking via git is user's call. |
| **D4** | Show review panel before any write | Auto-write — skill can mis-attribute; the cost of a bad insertion into `CLAUDE.md` is much higher than one extra confirmation step. |
| **D5** | Session tag = timestamp + 4 random hex | Real session ID — Claude Code does not expose a stable session id to skills as of 2026-04. Timestamp is good enough to locate an entry later. |
| **D6** | `TempContext.md` is append-only | Rewriting / merging — multiple sessions must coexist; user curates manually. |
| **D7** | No empty-file creation | Always-create — projects that never need it shouldn't get a stub file. |
| **D8** | When uncertain, route to `TempContext.md`, not to an existing doc | Always best-effort attribute — wrong attribution to `CLAUDE.md` is harder to undo than an over-stuffed temp file. |
| **D9** | Skill never writes to user memory | Auto-promoting "user preferences" — user memory is durable; user must approve each entry. Skill surfaces candidates only. |
| **D10** | Exclude only `node_modules/`, `.git/`, `dist/`, `build/` when scanning | Larger excludelist — kept minimal per user direction; user can adjust later if a specific repo needs more. |

---

## 5. Technical design

### 5.1 Skill mechanism

Skills in Claude Code are markdown files at `~/.claude/skills/<name>/SKILL.md`, with YAML frontmatter (`name`, `description`) and instructions in the body. The harness loads them as available skills; the user invokes one by typing `/<name>`, which causes Claude to call the `Skill` tool.

This skill is developed at:
```
/Users/wheam/Downloads/ClaudeProjects/skills/SaveContextBeforeClear/SKILL.md
```

To deploy globally, symlink:
```bash
ln -s /Users/wheam/Downloads/ClaudeProjects/skills/SaveContextBeforeClear ~/.claude/skills/save-context
```

The trigger name (`save-context`) is determined by the directory name under `~/.claude/skills/`, not by the development folder name.

### 5.2 File scanning

```bash
find . -name '*.md' \
  -not -path './node_modules/*' \
  -not -path './.git/*' \
  -not -path './dist/*' \
  -not -path './build/*'
```

For each `.md` found, read enough to build a topic map: title + section headings, plus full content for short files. Cache mentally for attribution.

### 5.3 Summarization

Pull from current conversation context only (not transcript files). Categories considered:

- Decisions + rationale
- In-progress / uncommitted work
- Open questions / TODOs voiced by user
- Investigations (RCAs, ruled-out hypotheses, surprises)
- Architecture / system understanding pieced together
- External references (URLs, doc paths, ticket IDs)
- User preferences expressed mid-session

Excluded:
- Already-committed code changes (git captures them)
- Routine command output
- Anything already present in a `.md` read in 5.2
- Conversational filler

### 5.4 Attribution algorithm

For each surviving item:

1. Match against the topic map from 5.2. If a clear fit (e.g., an architecture insight when `CLAUDE.md` has an "Architecture" section) → propose an `Edit` insertion at end of that section.
2. No clear fit → add to the `TempContext.md` entry pool.
3. Item duplicates content already in a doc → drop.

Tie-breaker: when uncertain, route to `TempContext.md` (per D8).

### 5.5 Review & approval

Build the preview block (see §3). Call `AskUserQuestion`:

- **Approve and write** → execute writes (5.6).
- **Cancel** → no-op.
- **Other** (free text) → user describes adjustments; skill revises proposal and re-shows.

### 5.6 Write strategy

- Existing `.md` files: `Edit` with exact-match replace, including enough surrounding context to be unambiguous.
- `TempContext.md`:
  - First time: `Write` with the file header (§6.1) + first entry.
  - Subsequent: `Read` then `Edit` to append a blank line + new entry. Never rewrite.
- On any mid-flight `Edit` failure: stop, report which writes succeeded, **do not** continue to the `TempContext.md` append. User decides next move.

### 5.7 Empty case

If §5.3 yields zero items:
```
✅ No unsaved context detected this session. Safe to /clear now.
```
No file is created or modified.

---

## 6. File format: `TempContext.md`

### 6.1 File header (written once, on first creation)

```markdown
# TempContext

Holding pen for session context that didn't fit any existing `.md` doc.
Each `##` block below is one `/save-context` snapshot. Periodically review
and promote mature content into the proper docs, then delete the entry.
```

### 6.2 Per-entry schema

```markdown
## <YYYY-MM-DD HH:MM>  ·  session: ts-<YYYYMMDD-HHMMSS>-<4 hex>

**Topic**: <one-line summary>

### Decisions
- ...

### In-Progress
- ...

### Open Questions / TODOs
- ...

### Investigations
- ...

### Architecture / Understanding
- ...

### References
- ...

### User Preferences (consider promoting to memory)
- ...
```

Rules:
- Empty subsections are omitted entirely (no empty `### Foo` blocks).
- Each bullet is **self-contained**: spell out names, paths, and reasons. A fresh Claude session reading this entry must understand it without conversation context.
- Session tag generation:
  ```bash
  echo "ts-$(date +%Y%m%d-%H%M%S)-$(openssl rand -hex 2)"
  ```

---

## 7. Edge cases

| ID | Case | Behavior |
|---|---|---|
| **E1** | First save in a project | Write `TempContext.md` with header + first entry. |
| **E2** | Subsequent save | Read + Edit append. Existing entries untouched. |
| **E3** | Empty session (nothing worth saving) | No-op. No file created. |
| **E4** | Mid-write `Edit` fails | Stop. Report what succeeded/failed. Do not append to `TempContext.md`. |
| **E5** | User picks "Other" with revisions | Revise proposal, re-show review panel. |
| **E6** | Item duplicates existing doc content | Drop silently; counted in "dropped" tally. |
| **E7** | Project has no `.md` files at all | Everything routes to `TempContext.md` (created at root). |
| **E8** | `CLAUDE.md` section heading is non-unique | Use larger surrounding context for `Edit` to disambiguate, or fall back to `TempContext.md` for that item. |

---

## 8. Known limitations

- **Context window bound**: only what Claude still remembers is recoverable. Items compacted out of context are unreachable.
- **Session ID is local-only**: timestamp tag has no link to Claude Code's internal session id, so cross-referencing to harness logs is not possible.
- **"Non-trivial" is heuristic**: judgment call by Claude. May over- or under-include. Mitigations: review panel + bias-to-temp routing.
- **No auto-promotion**: `TempContext.md` grows until the user manually moves entries into proper docs.
- **Single CWD only**: does not handle monorepo sub-project boundaries beyond the active CWD.

---

## 9. Future work (not in scope for v1)

- **`/promote-context`** companion skill: take a `TempContext.md` entry and migrate it into the appropriate `.md` doc, then delete the entry.
- **Size guardrail**: warn the user when `TempContext.md` exceeds e.g. 50 KB or 20 entries, prompting cleanup.
- **Transcript ingestion**: if Claude Code starts exposing the transcript path to skills, read it for higher-fidelity recall (esp. for long sessions where compaction has occurred).
- **Auto-detection of "save-worthy" moments**: passive nudge ("you've been at this for 2h, want to /save-context?") — out of scope, would need harness hook support.

---

## 10. Implementation status

- [x] `SKILL.md` — skill definition and runtime instructions
- [x] `spec.md` — this document
- [ ] Deployment (symlink to `~/.claude/skills/save-context`) — manual, user does it
- [ ] First real-world test in a project with existing docs
- [ ] Tuning pass on attribution bias after first 3–5 real uses
