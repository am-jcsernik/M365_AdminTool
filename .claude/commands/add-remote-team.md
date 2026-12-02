---
description: Add my work team (shared dev-ops org) GitHub remote to this repo
argument-hint: [repo-name]
---
Add my **work team** (the shared dev-ops org) GitHub remote to this repo.

GitHub owner/org: `Alliances-Management-Dev-Ops`

Ask me for the repository name if I haven't already given it, and ask whether I
want **SSH** or **HTTPS** (default to whatever this repo's other remotes already
use; if none, ask). Then:
1. Build the URL:
   - SSH:   `git@github.com:Alliances-Management-Dev-Ops/<repo>.git`
   - HTTPS: `https://github.com/Alliances-Management-Dev-Ops/<repo>.git`

   Use the SSH host exactly as written: `github.com` is the `~/.ssh/config`
   alias whose key is this account's, so the URL itself decides which account
   pushes. Never swap it for plain `github.com` to "tidy" it -- that silently
   pushes as whichever account the default key belongs to. Over HTTPS the
   account is whatever git's credential helper answers with, which the URL
   does not control. Before the first push over SSH, run
   `ssh -T git@github.com` and confirm the account it greets is the one
   this remote belongs to.
2. Run `git remote get-url origin` to check whether `origin` already exists.
   - If `origin` is free, add it as `origin`.
   - If `origin` is taken, add it as `team` instead and tell me which name you used.
3. Run `git remote -v` and show me the result.
4. Ask whether I want to push the current branch with upstream tracking
   (`git push -u <remote> <branch>`). Do NOT push until I confirm.
