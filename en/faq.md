# FAQ

## Git commands fail?

Make sure [Git](https://git-scm.com) is installed and on your PATH; private repositories need credentials configured in advance (an HTTPS credential helper or SSH keys).

Syncs disable git's interactive credential prompts (`GIT_TERMINAL_PROMPT=0`) so unattended runs never hang — credentials must be ready before syncing.

## LFS files are not backed up?

Install [git-lfs](https://git-lfs.com) and sync again. LFS objects are pre-uploaded to every target (`git lfs push --all`); if a target row shows an "LFS pre-upload failed" warning, it is usually a target-side LFS authentication problem (SSH targets go through the HTTPS LFS endpoint) — configure a credential helper or switch to an HTTPS URL.

See [how syncing works](/en/sync).

## A repository shows "unconfigured"?

The repository is missing its `origin` source URL, or has no backup-target remote at all. Add one and it will join syncs:

- Unconfigured repositories do not participate in syncing (skipped by "Start Sync" and rejected by the MCP `sync_repo` tool), avoiding guaranteed "failed" records
- Add a remote inside the repository (`git remote add <name> <url>`) and the app picks it up as a backup target automatically

## How do I stop syncing a repository?

Move the repository directory out of the base directory — the repository list follows the directories inside it, so the repository leaves the list, stops participating in syncs and is never cloned back by a later sync; the repository itself is untouched and comes back as soon as you put it back. The app has no delete entry: repository configuration is read-only (since v1.0.0-beta.6), the source and backup targets are derived from `.git/config`, and remotes are managed with git commands.

## Where can I see the full sync failure reason?

Failure reasons on the Logs page are truncated to 300 characters. For the complete text, open the repository's **Details** dialog and check the **Sync history** section at the bottom (stored per run, keeping up to 500 runs per repository), or have an agent call the MCP `list_sync_runs` tool. The error toast right after a failed sync also carries the full reason.

## How does "Keep me signed in for 30 days" work?

The session token is stored in the database and restored automatically when the app restarts; without it, signing out happens when the app closes.
