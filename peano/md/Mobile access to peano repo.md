---
type: "[[Task]]"
description: Command and modify the peano repository from an iPhone, without the MacBook running.
---

# Goal

Be able to generate and modify objects in the peano vault from the phone, even when the MacBook is shut down.

# How

- [[Mistral Vibe]] iOS app, Code mode (code session / remote agent): start a session on the public repo `github.com/victorgrappe/peano` via the GitHub connector. Works on a remote checkout, commits to a branch and opens a PR. `AGENTS.md` and `peano/` are tracked in git, so the session gets the same conventions as a local CLI session.
- Fallback for plain note edits: Obsidian mobile (vault is in iCloud Drive) + obsidian-git plugin to push, or the GitHub mobile app.

# Sync back

- `git pull` on the MacBook, then iCloud syncs the vault.
- Pull before pushing on either side (desktop obsidian-git pushes automatic "vault backup" commits).

# Caveats

- Code mode only sees what is pushed to GitHub, not unpushed local changes.
- Agent/code sessions may require a paid plan.
- No Mac = no local Vibe CLI session; SSH/CLI paths need the Mac on (or Wake-on-LAN from sleep).
