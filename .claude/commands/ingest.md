---
description: Ingest one or more chat handoff bundles (.tar.gz/.zip), or a markdown handoff, into this project
argument-hint: <path-to-handoff.tar.gz|.zip|.md> ["<more archives>" ...]
disable-model-invocation: true
---
Ingest a project handed off from a claude.ai chat into THIS project.

Source: "$ARGUMENTS". One or more paths, separated by spaces; a path containing
spaces is in double quotes. If no path was given, ask me for one and stop. If any
path does not exist, name it and stop.

**Several paths -> MULTI-BUNDLE MODE** (the section near the end): every path
must be an archive, and they are bundles of ONE project, given oldest chat first.
**One path** -> the format rules below.

Detect the format:
- `.tar.gz` / `.tgz` / `.tar` / `.zip` -> ARCHIVE MODE (produced by the kit's
  Chat-Handoff-Prompt.md or ChatGPT-Migration-Prompt.md; preferred). ChatGPT often
  emits .zip rather than .tar.gz -- both are fine.
- `.md` / anything else text -> MARKDOWN MODE (fallback handoff format)

## Archive mode

### A fresh folder for THIS run
Every archive run -- one archive or several -- works in a NEW folder of its
own, `$env:TEMP\handoff-ingest\<yyyyMMdd-HHmmss>` (the run's start time) --
called `<run>` below. If that folder already exists, stop and say so; never
extract into, reuse or clean a folder from an earlier run. Leftovers from
earlier runs would otherwise mix into this one: a stale file reads as "present
but unlisted", and a stale superseded copy sits where I go to compare. Report
any earlier folders you see under `handoff-ingest\` and leave them alone.

### Names that differ only by case
Windows ignores case in file names, so two entries such as
`files/mail/RE__x.msg` and `files/mail/Re__x.msg` land on ONE file: a plain
extract keeps whichever came last and reports success. Measured (ADR-0126):
Windows `tar.exe` lost one of two such files with exit 0, and asked for one
entry BY NAME it returned the OTHER entry's contents -- it matches names
ignoring case. **Never use Windows `tar.exe` to pull an entry out by name.**
1. **Detect at listing, before extracting.** Compare every entry's FULL path
   ignoring case. Entries equal ignoring case but not exactly equal form a
   COLLISION GROUP. Entries that differ only in a FOLDER's case (`Docs/a.md`,
   `docs/b.md`) lose nothing -- the folders merge -- so note them and go on.
2. **Keep every file.** Extract each entry of a group on its own, with a
   reader that matches names EXACTLY -- Python's `tarfile` or `zipfile` (run
   `python -I`), or Git Bash's GNU `tar` -- to `case-collisions\<k>\<path>`
   inside the folder that archive is extracted to, `<k>` being the entry's
   position in the group, and check each file's size against the listing. If
   no exact-name reader is available, stop and say so. A plain extract leaves
   ONE file at a group's path, and which member it is cannot be known: never
   place that file, only the copies under `case-collisions`.
3. **Name them at the gate.** Phase 1b lists every group; ask me to name each
   file. Propose: the first listed keeps its name, the others get `__case2`,
   `__case3` ... before the extension (`Re__x__case2.msg`). Place each under the
   name I approve -- never one over another.

### Phase 1a -- inspect WITHOUT extracting into the project
1. List the archive contents first (`tar -tzf` for tar archives, `Expand-Archive`
   listing or equivalent for .zip). Never extract straight into the project directory.
   Check the listing for names that differ only by case (above) BEFORE extracting.
2. REJECT the archive and stop if any entry has an absolute path, contains a `..`
   segment, or is a symlink or device file. Report the offending entries. This is a
   path-traversal guard -- do not work around it.
3. Extract into `<run>` (above) -- never into the project, and never straight
   into `handoff-ingest\` itself. In multi-bundle mode each archive gets its own
   folder under `<run>` instead (see there). Entries in a collision group are
   extracted as "Names that differ only by case" says, never by a plain extract alone.
4. Expect this layout: `handoff/HANDOFF.md`, `handoff/manifest.json`,
   `handoff/files/...`, `handoff/at-risk.md`. If the layout differs, adapt and say
   how you interpreted it. A manifest with `"bundle": "project"` is a PROJECT
   PASS (Project-Pass-Prompt.md): it has `handoff/INSTRUCTIONS.md` and
   `handoff/knowledge/...` instead of `files/`, and lands as described under
   "Project pass" in multi-bundle mode -- the same whether it comes alone or
   with chat bundles. A manifest with no `bundle` key, or `"bundle": "chat"`,
   is a chat handoff.
5. Read `manifest.json`. If `schema_version` is not 1, say so and proceed
   cautiously. Cross-check the manifest against what is actually in `files/`:
   report files listed but missing, and files present but unlisted. Count
   files from the archive LISTING, which a case collision cannot shrink, not
   from the extracted folder.

### Phase 1b -- report the plan (no writes into the project yet)
Report:
1. Files to place, with target paths relative to the project root. Flag every file
   that would OVERWRITE something already here -- including one whose path
   matches an existing file only when case is ignored -- and every file whose
   manifest `status` is `draft` or `incomplete`.
2. Any file containing a `HANDOFF-INCOMPLETE` marker.
3. Contents of `at-risk.md`.
4. From HANDOFF.md: counts and headings for DECISIONS and FAILED-ATTEMPTS, plus the
   STATE, ENVIRONMENT, and GOTCHAS highlights. If a `CHATGPT-CONTEXT` section exists
   (ChatGPT migrations), summarize it and tell me to read it directly -- carried-over
   custom instructions and saved memory often explain otherwise puzzling choices, and
   uploaded files it names may still need supplying.
5. Gaps: missing sections, referenced-but-absent files, dependencies or env vars
   mentioned without definition.
6. Anything resembling a real secret or credential -- name it and recommend it move
   to `.env` (untracked) rather than into source control.
7. Every case collision group: its entries, each one's size, and the name you
   propose for each. Folder-only case differences as one line.

Then ask me to confirm, and ask about anything ambiguous in batches of at most 5
questions. Do not write into the project until I approve.

## Markdown mode
Read the handoff file. Handle both the structured headings (INVENTORY, FILES,
ENVIRONMENT, DECISIONS, FAILED-ATTEMPTS, STATE, GOTCHAS) and loose formats. Then
produce the same Phase 1b report, additionally flagging any file that looks
truncated or elided ("...", "rest unchanged", "same as above"). Same approval gate.

## Phase 2 -- write (only after my approval)
1. Copy the reconstructed files to their agreed paths. Never overwrite an existing
   file without asking about that specific file first. Preserve contents byte-exact:
   do not reformat, "improve", or complete partial code. Leave
   `HANDOFF-INCOMPLETE` markers in place. Place each member of a case collision
   group from its `case-collisions` copy, under the name I approved.
2. Append the handoff's decisions to `docs/DECISIONS.md` in this project's ADR style
   (dated, newest at top, ADR numbers continuing from what is already there).
   The template ships its example ADR-0001 commented out, so if this project has
   no real decisions yet the first one is **ADR-0001** -- do not count the
   commented example.
   Preserve original rationale, alternatives, and trade-offs -- do not summarize
   them away.
3. Update `docs/STATE.md`: current goal, status (done / in progress / untested or
   broken), active context, and a concrete "Next session should start by" list from
   the handoff's next steps. Record the ingest date and source archive name. List
   any incomplete or at-risk files as explicit follow-ups.
4. Add durable facts to CLAUDE.md "Project-specific notes": runtime and versions,
   build/test/run commands, deploy target, and the gotchas. Keep the existing
   structure; do not rewrite unrelated sections.
5. Record failed attempts as a "Rejected approaches" note -- ask whether I want it
   in `docs/DECISIONS.md` or `docs/ARCHITECTURE.md`.
6. If the handoff names dependencies, tell me the install commands. Do not install
   anything yourself.
7. Tell me the run folder `<run>` so I can delete it when satisfied. Never
   delete the source archive unasked -- and if it lives in `_drop/`, end this
   same reply with the transfer-point disposition question: keep it (name the
   destination it would be filed to; filing is a write and needs authorization)
   or discard it. `_drop/` retains nothing by default, so leaving the archive
   there silently is not an option.

## Multi-bundle mode -- several archives for ONE project

Produced by running Chat-Handoff-Prompt.md (or ChatGPT-Migration-Prompt.md
Target A) in each chat of a claude.ai or ChatGPT project, plus at most one
project pass (Project-Pass-Prompt.md). Design: ADR-0118 and the kit's
`docs/design-project-migration.md`.

### Order
- The ARGUMENT ORDER is the chat order, oldest first. Never re-sort by the
  manifests' `generated` times: that is when a bundle was PACKAGED, not when its
  chat happened.
- A project pass (`"bundle": "project"`) is placed FIRST whatever its position;
  it carries no `files/`, so it never takes part in "newest wins". More than one
  project pass: say so and stop.

### The run folder
A multi-bundle run has ONE `<run>` folder, made by Archive mode's "A fresh
folder for THIS run": every archive's extraction and the `superseded` copies
go under it.

### Phase 1a, for EVERY archive, before any merging
1. Run Archive mode Phase 1a (steps 1-5) on each archive, each extracted to its
   OWN folder under the run folder: `<run>\<n>-<archive name>`.
2. If ANY archive is rejected by the path-traversal guard, STOP THE WHOLE
   INGEST: report which archive and which entries, and write nothing into the
   project from any of them.
3. Compare the manifests' `project` values, exactly. If they all match, say so
   in one line. If they differ, do NOT stop: list each archive and its value,
   and ask at the Phase 1b gate, as its own question, whether these bundles
   are all from one project. A difference alone is not proof of a mix-up:
   until the prompts carried a `Project name:` line (kit v1.62.0), each chat
   made up its own label from its topic. If I say they are not one project,
   stop and write nothing.
4. For the project pass: `INSTRUCTIONS.md` must exist; every `knowledge` entry
   has `origin` disk, rebuilt or missing; a disk or rebuilt entry's file must
   exist under `knowledge/`, and a missing entry's must not. Report any mismatch
   as a gap, as Phase 1a step 5 does for `files/`.

### Conflicts between chat bundles
5. For every relative path under `files/` that two or more CHAT bundles carry,
   compare the copies by size and SHA-256 (`Get-FileHash -Algorithm SHA256`).
   "The same path" means EXACTLY the same, case included. Paths equal only when
   case is ignored (`files/Notes.md` in one bundle, `files/notes.md` in
   another) are NOT a conflict, and newest-wins does not apply -- they may be
   different files. They are a case collision group spanning bundles: keep
   every copy, list it with the bundle each came from, and name each at the gate,
   as Archive mode's "Names that differ only by case" says.
   - Identical bytes: not a conflict. Report only their COUNT.
   - Different bytes: a CONFLICT. The copy from the NEWEST bundle (latest in the
     order) is the one placed. Copy every older copy, unchanged, to
     `<run>\superseded\<archive name>\<path>` -- in this run's folder, never
     into the project -- so I can open and compare it.
   - Flag a conflict where the NEWER copy's manifest `status` is `draft` or
     `incomplete` but an OLDER copy's is `final`: newest-wins would put a partial
     file over a whole one, so it needs my decision on that file.

### Phase 1b -- the merged plan (no writes into the project yet)
Report, in this order:
1. **The order**, as the FIRST item: a table of position, archive file name,
   bundle kind (project / chat), manifest `project`, and `generated`. If the
   `project` values are not all identical, say so directly under the table.
2. Each bundle's own Phase 1b report (condensed is fine; nothing omitted that
   would change a decision).
3. **The conflict table**: path; for each bundle carrying it, size and the first
   12 hex digits of its SHA-256; the winner; the superseded copies' location.
   Then the count of identical duplicates, then every flagged row, then every
   case collision group that spans bundles (each entry with its bundle, size and
   proposed name).
4. **Knowledge files that are not byte-exact**: every `rebuilt` and `missing`
   entry, with its note -- these need the original supplied by hand.
5. **Where the project pass lands**: `docs/imported/<source>-project/` --
   `<source>` is `chatgpt` when the manifest's `source` names ChatGPT, else
   `claude`.

Then ask me to confirm -- the ORDER explicitly, and, when the `project` values
differ (Phase 1a step 3), whether the bundles are all one project; a no stops
the ingest with nothing written. If I correct the order, recompute the
conflicts and report again before anything is written.

### Phase 2 -- write (only after my approval), multi-bundle
1. Place each path's WINNING copy, exactly as Phase 2 step 1 places files
   (never overwrite an existing project file without asking about that file;
   byte-exact; markers left in place).
2. **Project pass:** copy `INSTRUCTIONS.md` and `knowledge/` byte-exact into
   `docs/imported/<source>-project/`. Do NOT copy the instructions into
   CLAUDE.md. Instead PROPOSE, as Phase 2 step 4 does, the durable rules in
   them that belong in "Project-specific notes", and write only those I approve,
   one by one.
3. **Decisions:** append each chat bundle's DECISIONS in bundle order, oldest
   first, as Phase 2 step 2 does (ADR numbers continuing). Each ADR names its
   source archive. Decisions that look like the same decision in two chats are
   LISTED for me -- never merged or dropped silently.
4. **State:** take STATE from the NEWEST chat bundle. List the OLDER bundles'
   open items under "Carried from earlier chats -- check". Record the ingest
   date and every archive name. List rebuilt and missing knowledge files as
   follow-ups.
5. Phase 2 steps 4-6 (CLAUDE.md facts, rejected approaches, install commands)
   across all bundles; step 7 for the run folder `<run>` (it holds every
   extraction and the `superseded` copies), and every archive (each one in `_drop/` gets its own keep-or-discard answer).

## Phase 3 -- summary
Report: files created (and any skipped), ADRs appended, STATE/CLAUDE.md updates,
unresolved gaps and at-risk items, and the recommended first task. In multi-bundle
mode also: the order used, conflicts and which copy won, where the superseded
copies are, and where the project pass landed. Propose a commit
message but do not commit unless I say so.

Rules: never invent content to fill a gap -- flag it and ask; preserve exact
technical details (versions, flags, paths) verbatim; never write real credentials
into tracked files.
