# Fork workflow

How this fork relates to upstream and how work moves between them. Set up
2026-12-03.

## Remotes and branches

| Remote | Repository |
|---|---|
| `origin` | `git@github.com:simpleman19/project-nomad.git` (this fork) |
| `upstream` | `https://github.com/Crosstalk-Solutions/project-nomad.git` |

| Branch | Purpose |
|---|---|
| `dev` | Mirror of `upstream/dev`. No fork commits. |
| `main` | Mirror of `upstream/main` (the latest release). No fork commits. |
| `fork-dev` | The fork's working branch: `dev` plus everything of ours. |
| `pr-1506` | Local copy of upstream PR #1506 (agent mode). Refresh with `git fetch upstream pull/1506/head:pr-1506`. |

The fork follows upstream `dev`, not releases.

## Why the fork exists

Work is written here first, without upstream's constraints, and tracked
over time alongside upstream's changes. The goal is to upstream as much of
it as possible, in small pull requests composed separately.

## Keeping up with upstream

Update the mirror:

```bash
git checkout dev
git fetch upstream
git rebase upstream/dev
git push origin dev
```

Then bring `fork-dev` up to date by merging `dev` into it. `fork-dev` is
long-lived, so it takes upstream by merge, not rebase. Upstream's
no-merge-commits rule applies to pull request branches only. This has not
been exercised yet.

## Composing an upstream pull request

1. Check upstream for an existing issue or PR. Open an issue first for
   anything beyond a typo or an obvious one-line fix; upstream may close PRs
   that have none.
2. Cut a branch from `upstream/dev`, never from `fork-dev`.
3. Bring the change over (cherry-pick the commits, or re-compose it) so the
   branch holds that one change and nothing else. It must not contain
   `fork/` or the root `AGENTS.md`.
4. Rebase on `upstream/dev`; no merge commits. Commit messages follow
   Conventional Commits: `<type>(<scope>): <description>`.
5. For anything touching chunking, embedding, retrieval, thresholds, system
   prompts or context assembly, run the eval harness and put before/after
   numbers in the PR. See `admin/tests/eval/README.md`.
6. For interface changes, reuse the shared components and check the result
   in a real browser.
7. Push the branch to `origin` and open the PR against upstream `dev`.

The full rules are in the root [CONTRIBUTING.md](../../CONTRIBUTING.md).

## Commands

All from `admin/`. The image builds on Node 22 (see the root `Dockerfile`).

| Command | What it does |
|---|---|
| `npm run dev` | Admin dev server (`node ace serve --hmr`) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | eslint |
| `npm run test:unit` | Unit tests under `tests/unit` |
| `npm run test:eval` | The eval and RAG pipeline unit tests |
| `node ace eval:corpus --ingest` | Load the eval corpus (once) |
| `node ace eval:retrieval --ablate` | Retrieval eval, no chat model needed |
| `node ace eval:generation --model=<model> --all-modes` | Generation eval |

## Not set up yet

- A development environment. Node is not installed on Tars, and how a
  bare-metal admin server reaches the MySQL, Redis, Ollama, Qdrant and Kiwix
  containers of the release install has not been worked out. None of the
  commands above have been run from this checkout.
- Running a build of the fork in place of the release install.
- PR #1506 adds a migration (`chat_messages.steps`). Whether the release
  admin still runs against a database with that column is unchecked.
