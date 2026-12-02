---
description: Mid-session checkpoint - refresh docs/STATE.md without closing the session
disable-model-invocation: true
---
Checkpoint this session: bring `docs/STATE.md` up to date NOW so an interruption
loses nothing, then keep working. This is `/wrap`'s step 1 alone - no CHANGELOG,
no version bump, no commit, no deploy, and the session stays open.

Steps:
1. Update `docs/STATE.md`: bump the "Last updated" date; mark the current
   session IN PROGRESS (checkpointed), never closed; refresh Current goal,
   Status (done / in progress / next), and Active context (files in flight, key
   facts a resuming session would need); write a concrete "if interrupted,
   resume by" list. In the front matter below, `next` is the first step of
   that list.
   <!-- kit:front-matter begin -->
   Front matter: `docs/STATE.md` opens at byte 0 with this block -- create it
   above `# Project State` if missing, otherwise refresh EVERY field:
   ```
   ---
   status: "active"
   goal: "one line, what we're trying to land"
   next: "one line, the very next action"
   blocked_on: ""
   updated: "2026-11-22T10:15:00.0000000-05:00"
   ---
   ```
   All five keys, in this order. `status` is active, paused, blocked or done,
   and is `blocked` exactly when `blocked_on` is non-empty. Every value goes in
   double quotes on one line; write `"` as `\"` and `\` as `\\`. Get `updated`
   by running `Get-Date -Format o` in PowerShell (from bash:
   `powershell -NoProfile -Command "Get-Date -Format o"`) and paste its output
   exactly -- never write or copy a timestamp yourself. Nothing else goes in
   the block: no comments, no other keys. No BOM: `---` is the first 3 bytes.
   <!-- kit:front-matter end -->
2. Do NOT touch `docs/DECISIONS.md` here - decisions are recorded with
   `/decide`. If an unrecorded decision surfaced this session, say so in your
   reply rather than silently folding it into the narrative.
3. Do NOT commit, push, deploy, or touch `docs/CHANGELOG.md`.
4. Confirm in one line what was checkpointed, then continue the session. `/wrap`
   still runs at session end and supersedes this checkpoint's narrative.
