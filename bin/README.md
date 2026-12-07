# bin

Command-line tools the skills in this repo call by name. Dependencies: `bash`, `python3`, `gh`,
`jq`, `git`, `linear`; Pillow is optional and detected at runtime by `rp-gallery`.

```bash
for s in pr-ci-wait pr-append-section rp-gallery linear-start gwt-prune-merged; do
  ln -sfn ~/code/agent-skills/bin/$s ~/.local/bin/$s
done
```

## `pr-ci-wait`

```
pr-ci-wait <pr-number|pr-url> [--repo owner/name] [--timeout 1800] [--interval 30] [--no-state]
```

Waits for a check to register (GitHub takes 30 to 90 s after a push), then for nothing to be pending,
then prints a `RESULT / CHECK / STATE / URL` table. Repo: the URL, `--repo`, then the cwd origin. One
stderr progress line per poll, so `Monitor` can watch it. Never `--watch`: it re-reads the head SHA each
poll and restarts on a push, so it cannot pass on a stale run. A **required** check reporting `skipped`
is red and named. Reads `gh pr checks --json name,state,bucket,link,workflow`, falling back to
`gh pr view --json statusCheckRollup`; on a failure it prints names, URLs and 40 lines of `--log-failed`.

No CI: 120 s after the head commit appeared with zero checks (the grace restarts when the head moves), it
asks the Actions runs API for a run on that commit. No run and `MERGEABLE` → exit 0 (path-filtered or no
CI; required checks from other apps are not verified); no run and `CONFLICTING` → exit 1; otherwise it keeps
waiting.

Exit: **0** green or no CI triggered, **1** failing/cancelled, skipped-required, or conflicting with no
run, **2** timeout, **3** PR not found or not open, **64** usage.

## State files (`pr-ci-wait`, `pr-merge-wait`)

After every poll and once on exit, each watch writes
`${PR_WATCH_STATE_DIR:-~/.cache/pr-watch}/<owner>__<repo>__<number>.<watcher>.json` (owner and repo
lowercased; one file per PR per watcher; tmp file + `mv`), so `/hq` reads the watch instead of polling
GitHub a second time. Nothing is written for a PR that was never read successfully.

```ts
interface PrWatchState {
  version: 1; repo: string; number: number; watcher: 'ci-wait' | 'merge-wait'; pid: number;
  updatedAt: string;  // ISO UTC, time of this write
  stale: boolean;     // true when the newest poll failed; the fields below are from lastOkAt
  lastOkAt?: string;  // ISO UTC of the last successful read
  headSha: string; title?: string; url?: string; state: 'OPEN' | 'MERGED' | 'CLOSED';
  mergeable?: string; mergeStateStatus?: string;  // merge-wait only
  checks: { name: string; status: string; conclusion: string | null; required?: boolean }[];  // [] in merge-wait
  body?: string;
  exited?: { code: number; at: string; reason: string };  // 143/130/129 with "killed by SIGTERM/INT/HUP"
}
```

`pr-ci-wait` reads `title`/`body` once at start and `state` every poll. `pr-merge-wait` adds
`headRefOid,title,body` to its existing per-poll query and needs `jq` (else writes nothing). No extra `gh`
calls and no output; a write failure never fails the watch. With state on, `gh` and `sleep` run as waited
background children so a signal stops the watch at once. `--no-state` turns all of it off. Tests:
`bin/test-pr-wait.sh` (stubbed `gh`, compares every exit path with `origin/main`, plus the no-CI cases).

## `pr-append-section`

```
pr-append-section <pr|url> --title "## Screenshots" (--file f.md | --text "...")
                  [--replace] [--repo owner/name] [--top] [--dry-run]
```

Adds or replaces one section and leaves every other byte alone, re-fetching the live body immediately
before writing. Heading match is exact on the heading line; a section runs to the next heading of the
same or higher level. Existing section: `--replace` swaps its content, else the text is appended, and
appending the same text twice is a no-op. New section: after Summary, at the top with `--top`, else at
the end. Writes `gh api -X PATCH -F body=@tmpfile`, never `gh pr edit`, never through a shell, so
backticks and `$(...)` stay literal; CRLF survives. Then compares the whole live body byte-for-byte.

Exit: **0** written or already present, **1** write or verify failed (prints a diff), **3** PR not found, **64** usage.

## `rp-gallery`

```
rp-gallery <manifest.json> --out <gallery.html> [--max-mb 15]
```

One self-contained page: PR and ticket links as real anchors at the top (`PR: pending` when `pr_url` is
empty), intro, then each pair side by side with the label above each image, route/state/viewport, a note,
and a "byte-identical, no change" badge on `identical: true` pairs; `solos` render single. `<title>` from
the manifest, images inlined as data URIs, zero external resources, Artifact theme tokens, safe at 400px,
paths relative to the manifest. With Pillow it converts to JPEG q85 and walks a scale/quality ladder until
the page fits `--max-mb`, printing per-image sizes. It cannot publish; the coordinator does that.

Exit: **0** built, **1** cannot fit `--max-mb`, **2** manifest invalid or an image is missing (every
missing path listed), **64** usage.

## `linear-start`

```
linear-start <TICKET-ID>
```

Runs `linear issue start`, which lands the ticket in "In Review" because it picks the first workflow state
of type `started`, then forces `--state "In Progress"`, then re-reads with `linear issue show` and fails if
the state did not stick. Prints the branch name on stdout (everything else on stderr) plus the worktree
command. It does **not** run `linear branch <id>`: that does a real `git checkout -b` in the current repo,
so the name is derived from the title with the CLI's own slug rule instead (verified to match).

Exit: **0** In Progress, **1** state did not stick or a CLI call failed, **3** ticket not found, **4** CLI
unauthenticated (prints `linear login`), **64** usage.

## `gwt-prune-merged`

```
gwt-prune-merged            # dry run
gwt-prune-merged --force    # remove the worktrees and delete their local branches
```

Run from any checkout of the repo. Deletes a worktree only when its branch has a merged PR on GitHub
(`gh pr list --state merged --limit 1000`). Being an ancestor of `origin/main` is not enough: a fresh
worktree with no commits is one, and so is a coordinator worktree that drives agents elsewhere and never
commits. Kept and listed with `⚠`: uncommitted changes, an open PR, or commits the merged PR's head does
not contain. Unlocks locked worktrees before removing them. When the repo ships an executable
`bin/worktree-db`, it calls `worktree-db drop <path>` (with `--dry-run` on a dry run) for each removal,
then `worktree-db sweep` (`sweep --force` under `--force`) after the summary, for databases whose
worktree went by another route. A failed sweep warns and does not fail the prune.
