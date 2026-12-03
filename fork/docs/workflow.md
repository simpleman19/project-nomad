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
On Tars they run inside the dev container; how, and what each check reports
on unchanged `dev`, is in [dev-environment.md](dev-environment.md).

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

## Dev environment: what the source requires

Read from `dev` at `11dc9dd` on 2026-12-03, and checked against Tars the
same day. These are the constraints the dev stack was designed around.

- **Service containers are reached at `localhost` outside production.**
  `DockerService.getServiceURL` uses the container name as the hostname
  when `NODE_ENV` is `production` and `localhost` otherwise. On Tars the
  release install publishes Ollama (11434), Qdrant (6333, 6334) and Kiwix
  (8090) on the host, so a dev admin on bare metal can reach all three.
- **It only returns a URL for a service its own database marks as
  installed.** A dev admin with a fresh database would see Ollama, Qdrant
  and Kiwix as not installed. What its install action does when the
  container already exists has not been read.
- **MySQL and Redis are not published.** `install/management_compose.yaml`
  gives neither a `ports` entry, and nothing listens on 3306 or 6379 on
  Tars. A dev admin needs its own MySQL and Redis, or the release compose
  has to change.
- **Sharing them would be wrong anyway.** A shared Redis means dev queue
  workers take the release install's jobs and the reverse. A shared MySQL
  means dev migrations change the release install's schema.
- **Storage is resolved from the working directory**, as
  `process.cwd() + '/storage/...'`, so on bare metal it is `admin/storage/`
  (ignored by upstream's `.gitignore`). The release storage under
  `/opt/project-nomad/storage` is owned by root and read-only to a normal
  user.
- **Stored file paths depend on the working directory.** Both the index and
  the state table record each file by absolute path, built from
  `process.cwd()`. On the release install that is `/app/storage/zim/<file>`
  (observed on Tars in a Qdrant point's `source` payload and in
  `GET /api/rag/files`). An admin run from a checkout would build
  `<checkout>/admin/storage/zim/<file>` instead, so a copied index and
  database would not match any file it sees. A dev admin that uses copied
  data has to run with `/app` as its working directory.
- **What the admin writes into storage:** `zim/` (downloads, deletions, and
  `kiwix-library.xml`, rewritten by temp file and rename), `maps/`,
  `kb_uploads/`, `NOMAD.md`, `drug-data/`, and cache files in the root.
- **Child container binds follow the release admin.** The host path for
  binds is taken from the `/app/storage` mount of a container named
  `nomad_admin`, falling back to `NOMAD_STORAGE_PATH`.
- **Port 8080 is taken** by the release admin.
- **Copying the index** between two Qdrant instances works over HTTP
  (current Qdrant docs, read 2026-12-03, written for 1.20; not yet tried on
  1.16.3): `POST /collections/{name}/snapshots` to create, `GET
  /collections/{name}/snapshots/{file}` to download, `POST
  /collections/{name}/snapshots/upload?priority=snapshot` (multipart field
  `snapshot`) to restore. The target collection is created if missing and
  the snapshot carries the collection configuration. Restores need the same
  or the next minor version.
- **The Qdrant collection name is fixed** (`nomad_knowledge_base`), so a dev
  admin pointed at the release Qdrant reads and writes the real index.
- **The Docker socket** is at `/var/run/docker.sock`. Container names are
  fixed (`nomad_ollama` and so on), so a dev admin with socket access
  manages the same containers as the release admin.
- **Environment variables** are listed in `admin/start/env.ts`, with a
  starting point in `admin/.env.example`. Outside production the log goes
  to the console, not to `storage/logs/admin.log`.

## Dev environment

Stood up on Tars on 2026-12-03 as a container stack. How to run, wipe and
reload it is in [dev-environment.md](dev-environment.md). Node is not
installed on the host; the commands in the table above run inside the dev
container, and the results on unchanged `dev` are recorded there.

## Not set up yet

- Running a build of the fork in place of the release install.
- PR #1506 adds a migration (`chat_messages.steps`). Whether the release
  admin still runs against a database with that column is unchecked.
