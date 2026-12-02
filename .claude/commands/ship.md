---
description: Full ship - wrap docs, commit, push, and deploy in one authorized pass
argument-hint: [skip-deploy]
disable-model-invocation: true
---
Ship this session's work end-to-end. By invoking this command I have explicitly
authorized every step below - do not re-ask for confirmation between steps, but
STOP immediately on any failure and report what happened. (Steps 5 and 6 each
name the one question they may still ask; nothing else asks.)

1. WRAP: update `docs/STATE.md` (date, session number, goal, status, active
   context, next-session list); append decisions to `docs/DECISIONS.md`
   (ADR-style); update `docs/CHANGELOG.md` / bump SemVer if a deliverable changed;
   update `docs/ARCHITECTURE.md` if this session changed the system's shape
   (components, data flow, external dependencies, deploy shape) -- no other
   step writes it, so drift there is silent.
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
2. COMMIT: stage everything; imperative subject, body explains why.
3. PUSH: push the current branch to its remote, setting upstream if needed.
4. DEPLOY: run the deploy procedure documented in CLAUDE.md "Project-specific
   notes" (e.g. `scripts\deploy.ps1` or an `az containerapp` command). Skip this
   step and say so if "$ARGUMENTS" contains "skip-deploy" OR no deploy procedure
   is documented - never improvise a deploy method.
   (Deliberately different from /wrap deploy, which STOPS after the push and
   asks in the no-procedure case: there "deploy" named that step explicitly, so
   the unfulfillable request stops; /ship authorizes everything applicable, and
   on a project with no deploy procedure nothing is -- skipping loudly beats
   asking a question with only one answer every session.)
5. RECORD THE DEPLOY: update the `## Deployment` section of `docs/STATE.md` with
   the version, target, timestamp, and how the deploy was verified - then commit
   that change on its own with the subject `docs: record deploy of vX`.
   - This is a SECOND commit, deliberately. Steps 1-3 necessarily run BEFORE the
     deploy, so the wrap commit cannot contain the deploy outcome. Committing
     after deploying is the only ordering that is both accurate and honest:
     deploying before committing would leave deployed bits with no commit behind
     them, and amending plus force-pushing would rewrite published history to
     record something that happened after it.
   - If `docs/STATE.md` has no `## Deployment` section, CREATE it. Projects
     scaffolded before this was added to the template will not have one, and
     Sync-ProjectCommands only syncs `.claude/commands/`, never `docs/`. Use the
     same four fields: version deployed, target, timestamp, verified by.
   - "Verified by" means the VERIFICATION PROCEDURE recorded in CLAUDE.md
     "Project-specific notes" beside the deploy procedure: the command(s) that
     read the deployed version FROM THE TARGET, plus the value observed.
     Record the actual command and the value it returned -- never "looked
     fine". A 200 is not a version; a stale container answers plausibly.
   - If the project HAS a deploy procedure but NO verification procedure is
     recorded there: ask me ONCE, proposing one from the kit README's
     "Verifying a deploy" recipes for this project's shape, and on approval
     record it in "Project-specific notes" beside the deploy procedure. This
     one question is deliberate even under /ship's blanket authorization --
     WHICH check proves this project's deploys is mine to rule, once; after
     that it is recorded and never asked again. Until then "verified by"
     stays empty and the deploy state is UNVERIFIED -- say so.
   - If step 4 was SKIPPED, skip this step too and leave the section untouched.
   - If step 4 FAILED, record the failure and its timestamp here anyway. A stale
     "deployed" entry is worse than a recorded failure.
   - Never write a timestamp for a deploy you did not observe succeed.
6. ACHIEVEMENTS (only if `.claude/commands/achievement.md` exists here and its
   clone path is not `NOT-CONFIGURED`): propose 0-3 candidate entries from what
   this session actually SHIPPED, in ONE form, each approve / edit / reject, and
   file each approved one by following steps 2-6 of `achievement.md`. Zero
   candidates: say so in one line, do not ask.
   - Like step 5's verification question, this step asks despite /ship's
     blanket authorization: /ship authorizes this project's commit, push and
     deploy, never a write to another repository.
7. SUMMARY: report docs updated, commit hash, push result, deploy result, the
   hash of the deploy-record commit from step 5, and any achievements filed.
