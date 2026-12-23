# How Syncing Works

Every sync calls the system git and runs a three-step pipeline for each repository:

```text
Source (origin) ──fetch──▶ Relay directory ──push──▶ Backup targets 1..N
                           (~/repo/<name>)
                           ├─ update LFS
                           └─ update submodules
```

## 1. Fetch

- The relay directory (`{base directory}/{repo name}`) is cloned by you beforehand (the app only backs up repositories that are already in place; it manages neither clones nor remotes)
- Then `git fetch origin --prune --tags` updates only the origin tracking refs
- **Fetch-only mode**: the working tree is never merged, so uncommitted local changes and merge conflicts cannot interfere — safe to run unattended
- If the source URL changes, it is updated via `remote set-url` automatically

## 2. Update the Relay

- **LFS**: `git lfs fetch --all origin` downloads the LFS objects referenced by any ref; skipped with a note when git-lfs is not installed (see the [FAQ](/en/faq) for a fix)
- **Submodules**: `git submodule update --init --recursive`
- Failures in both steps **degrade to warnings**: refs are already backed up, content may be incomplete, pushing is not blocked

## 3. Push (1-to-Many)

For each backup target:

1. First `git lfs push --all` **pre-uploads every LFS object** (failure degrades to a warning for that target and does not block the push)
2. Then local branches + origin tracking branches (covering branches not checked out locally) + tags are pushed, with `--prune` to force alignment with the source (removing branches / tags that no longer exist there)

- Targets are pushed one after another; **a failing target does not affect the others**, and status is recorded per target
- When a push is rejected with "LFS objects are missing" (a GitLab indexing race), the app waits 5 seconds, re-uploads LFS and retries once
- Mirror repositories get `lfs.locksverify=false`: unattended backups do not fail because someone else locked a file

## Sync History

Every sync run (whether it succeeds, fails or is stopped) is recorded in the SQLite `sync_runs` table: repository name, overall status, full untruncated message and failure reason, operator, and start/finish timestamps. Up to 500 runs are kept per repository. View the latest 20 in the **Sync history** section of the detail dialog, or query them via the MCP `list_sync_runs` tool.

## Reliability Guarantees

- Every network git command has a timeout (default 1800s, LFS 3600s) and an HTTP low-speed abort (120s stall kills it); timeouts and "Stop Sync" kill the child process — stop requests travel through SQLite across processes, so they work from any window (GUI or agent)
- Single sync executor (daemon role): both the GUI and MCP can start syncs; tasks are delivered through a SQLite queue and consumed **serially** by the one executor (elected via a `sync-daemon.lock` file) — parallel fetches never fight over the network and two pipelines never touch the same relay directory; queued tasks persist across processes and still run after the initiating process exits
- `GIT_TERMINAL_PROMPT=0` during syncs prevents private repositories from blocking on interactive prompts
- GUI-launched processes often inherit a minimal PATH (especially macOS launched from Finder); the app appends common install locations (Homebrew / MacPorts / Linuxbrew) so git-lfs is not falsely reported as missing
- LFS objects always travel over the HTTPS LFS protocol: even SSH targets negotiate to their HTTPS LFS endpoint; a pre-upload auth failure is recorded as a warning for that target (the push is still attempted) — configure a credential helper or switch to an HTTPS URL
