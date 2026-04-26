---
name: save-context
description: Use when the user invokes /save-context (typically right before /clear). Scans the current session for non-trivial context that hasn't been written to any .md file in the project, attributes each piece to an existing doc when possible (proposing edits) or appends it to TempContext.md at the project root, and shows a review panel before writing. Goal: prevent context loss across /clear.
---

# /save-context

Triage everything the user discussed in this session that hasn't already been written down, then either fold it into existing project `.md` docs or append it as a structured entry in `TempContext.md` at the project root. Show a review panel before any write. Never run `/clear` yourself — only tell the user it is now safe.

## Scope

- **Working directory**: the current CWD only. Do not scan parent dirs or other projects.
- **Files this skill may modify**: any `.md` under CWD, plus `TempContext.md` at the project root. Nothing else — never touch source code, configs, or non-`.md` files.
- **Excluded paths when scanning**: `node_modules/`, `.git/`, `dist/`, `build/`. Otherwise scan everything.

## Procedure

### Step 1 — Inventory existing `.md` docs

Run `find . -name '*.md' -not -path './node_modules/*' -not -path './.git/*' -not -path './dist/*' -not -path './build/*'` to list all candidate docs. Read enough of each (titles + section headings, plus content of small files) to know what topics each doc owns. Cache this mental map for Step 3.

### Step 2 — Summarize the session

Pull from your conversation memory the **non-trivial** context produced this session. Include:

| Category | What counts |
|---|---|
| **Decisions** | Choices made + the reason ("picked X over Y because Z") |
| **In-Progress** | Uncommitted work, half-finished approaches, partial migrations |
| **Open Questions / TODOs** | Things the user said "later" / "next time" / "still need to" |
| **Investigations** | Bug root causes found, hypotheses ruled out, surprising behavior discovered |
| **Architecture / System Understanding** | Module relationships, data flow, invariants pieced together |
| **References** | URLs, doc paths, ticket IDs, PR numbers mentioned |
| **User Preferences** | Workflow preferences expressed mid-session (also flag whether these belong in long-term user memory, but do not save them there yourself) |

**Exclude:**
- Code changes already committed (git history captures them)
- Routine command output (`ls`, `git status`, etc.)
- Anything already documented in a `.md` file you read in Step 1
- Conversational filler ("ok", acknowledgments, restated questions)

If after this filtering there is **nothing to save**, skip to "Empty Case" below.

### Step 3 — Attribute each item

For every surviving item, decide one of:

1. **Belongs in an existing `.md`** — name the file and the section. Prepare an `Edit` (insert at end of the relevant section, or append a new bullet). Examples:
   - Architecture insight → `CLAUDE.md` under "Architecture" or similar
   - User-facing usage detail → `README.md`
   - API change → `docs/api.md` (or whichever doc owns it)
2. **No good home** → add to the `TempContext.md` entry pool.
3. **Already covered** by something you read in Step 1 → drop it.

Bias: if uncertain whether an item fits an existing doc, route to `TempContext.md` rather than guess. The user can promote it later.

### Step 4 — Show review panel and get approval

Print a single block to the user formatted like:

```
📋 /save-context preview

➤ Proposed edits to existing docs (N):
  • CLAUDE.md       → "Testing" section, +2 lines
      <show the exact lines to be inserted>
  • docs/api.md     → "Endpoints" section, +1 line
      <show the exact line>

➤ New entry to append to TempContext.md:
  <full rendered entry, see format below>

➤ Dropped (already documented): K items
```

Then call `AskUserQuestion` with:

- **Question**: "Approve and write?"
- **Options**:
  1. `Approve and write` — proceed with all edits + append.
  2. `Cancel` — write nothing.
  - (User can pick "Other" to request changes via free text. If they do, revise the proposal and re-show this panel.)

### Step 5 — Write

On approval:

1. Apply each `Edit` to existing `.md` files. Use exact-match replace; if the target section heading isn't unique, include enough surrounding context.
2. Append to `TempContext.md`:
   - If file does not exist: `Write` it with the header (see "File header" below) followed by the new entry.
   - If it exists: `Read` it, then `Edit` to append the new entry at the end (after a blank line). Do not rewrite the file.
3. Print: `✅ Saved <N> doc edits + 1 TempContext.md entry. Safe to /clear now.`

On cancel: print `❌ Cancelled. Nothing written.` and stop.

## Empty case

If Step 2 yields no items worth saving:

```
✅ No unsaved context detected this session. Safe to /clear now.
```

Do not create or touch `TempContext.md`.

## TempContext.md format

### File header (only written on first creation)

```markdown
# TempContext

Holding pen for session context that didn't fit any existing `.md` doc.
Each `##` block below is one `/save-context` snapshot. Periodically review
and promote mature content into the proper docs, then delete the entry.
```

### Per-entry format (one block appended per `/save-context` run)

```markdown
## <ISO timestamp>  ·  session: <session-tag>

**Topic**: <one-line summary of what this session was about>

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

**Rules for the entry:**
- Omit any subsection that has zero items (do not render empty `### Foo` blocks).
- Timestamp format: `YYYY-MM-DD HH:MM` in local time.
- `session-tag` format: since Claude Code does not expose a stable session id to skills, use `ts-<YYYYMMDD-HHMMSS>-<4 random hex chars>` (e.g., `ts-20260427-143015-a3f7`). Generate via `date +%Y%m%d-%H%M%S` plus `openssl rand -hex 2`.
- Each subsection bullet should be self-contained — readable in a fresh session with no prior context. Spell out names, paths, and reasons.

## Editing existing `.md` docs — guidance

- Prefer appending a bullet to an existing section over creating a new section.
- If a doc is short and topic-focused (e.g., `docs/api.md`), inline the new info under the most relevant heading.
- For `CLAUDE.md`-style files, follow the existing tone and bullet style of that file. Read enough of the surrounding section to match it.
- Never reorganize or refactor an existing doc as a side effect — only add the specific lines you proposed in the review panel.
- If after re-reading a file you realize the content actually duplicates something already there, drop that edit and tell the user in the final summary.

## What this skill does NOT do

- Does **not** run `/clear`. Claude cannot. The user runs it manually after seeing the success message.
- Does **not** modify source code, configs, or any non-`.md` file.
- Does **not** write to user-level memory (`~/.claude/.../MEMORY.md`). If something feels like a long-term user preference, surface it in the review panel under "User Preferences (consider promoting to memory)" but leave the actual save to the user.
- Does **not** scan outside CWD or follow symlinks out of the project.
- Does **not** delete or rewrite existing `TempContext.md` entries — only appends.

## Failure modes to avoid

- **Over-saving**: If you find yourself writing trivial command outputs or restating commit messages, stop and re-filter. Ask: "would a fresh Claude session in this repo benefit from knowing this?" If no, drop it.
- **Wrong attribution**: If unsure which existing doc owns a topic, route to `TempContext.md` instead of guessing. False routing is worse than the temp file growing.
- **Silent edits**: Never write before the review panel is approved. The whole point of this skill is to give the user a checkpoint.
- **Partial writes on error**: If a mid-flight `Edit` fails (e.g., target text not found), stop, report which writes succeeded and which failed, and do not proceed to the `TempContext.md` append.
