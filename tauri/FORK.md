# The fork's `tauri` branch

This branch is your own line of work (`VMD-local-dev`) plus upstream `main`, built as GoodPush Desktop. Upstream
`main` has `tauri/` too (GoodPush/GoodPush#17): every file there is upstream's, so keep them as upstream has them.
What only this branch has:

| File | What it is |
|---|---|
| `tauri/sync.sh` | merges your own branch, then upstream `main`, into this branch |
| `.github/workflows/desktop.yml` | the desktop apps, unsigned, on each push to `tauri`, onto the `desktop-build` pre-release |
| `tauri/FORK.md` | this page |

## Keep it up to date

On this branch, with nothing uncommitted:

```bash
tauri/sync.sh                 # origin's VMD-local-dev, then upstream main
tauri/sync.sh other-branch    # origin's other-branch, then upstream main
```

Your branch goes first: it has upstream merged in with its conflicts settled, so merging upstream's main after it
only brings what's newer. It merges (never rebases or pushes), then checks that `packaging/goodpush.spec` still has
what `spec_rewrite.py` edits, and runs `tests/test_tauri_shell.py`. Build, try it, and push the branch.

A merge conflict in `tauri/` means this branch changed a file upstream has: take upstream's
(`git checkout --theirs tauri/FILE`) and put a change you want to keep in a pull request upstream instead.

## Builds

- `.github/workflows/desktop.yml` builds them all unsigned on each push to `tauri` (Apple Silicon and Intel Mac
  disk images, the Windows .zip, the Linux .tar.gz) onto the `desktop-build` pre-release, replaced by each run.
- The signed, notarized Mac release is a local build: `tauri/build_mac.sh "Developer ID Application: NAME (TEAMID)"
  PROFILE`, published as a `desktop-vX.Y.Z` release.
- Upstream's `build.yml` is switched off on the fork: on a `v*` tag its `publish` job deletes every other release.
