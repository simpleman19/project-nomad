# Dev environment

How to stand up, wipe and reload the dev stack on Tars. The stack is
defined in [`fork/dev/dev-stack.yaml`](../dev/dev-stack.yaml).

**Status: stood up on Tars on 2026-12-03** from `dev` at `11dc9dd`. Every
section below was run as written that day and worked, including a full
wipe and reload.

Exercised in dev the same day:

- Page loads, and one chat question with retrieval (answered in under 10
  seconds with sources from the copied index).
- An uploaded file embedded by the worker (1 chunk) and then deleted; the
  index went from 4,174,711 points to 4,174,712 and back.
- A forced re-embed of `wikipedia_en_100_mini_2026-01.zim` (4.5 MB): its
  1,364 chunks were removed and rebuilt in 17 seconds, across two chained
  batch jobs, and the index returned to exactly its previous total.
- A switch to the release install and back, with both sides intact.
- The eval harness: see "Eval harness" below.

Why it has this shape is in [workflow.md](workflow.md), under "Dev
environment: what the source requires".

## What runs where

| Piece | In dev |
|---|---|
| Admin web server | `nomad_dev_admin`: the checkout's `admin/` mounted at `/app`, `npm run dev`, port 8080, open to the network like the release admin (no authentication) |
| Queue workers | `nomad_dev_worker`: same image and mounts, `node ace queue:work --all` |
| MySQL | `nomad_dev_mysql`, loaded from a dump of the release database |
| Redis | `nomad_dev_redis`, empty |
| Qdrant | `nomad_dev_qdrant` on 6333, loaded from a copy of the release index |
| Ollama, Kiwix | The release containers (`nomad_ollama`, `nomad_kiwix_server`), shared |
| ZIM library, maps | The release folders under `/opt/project-nomad/storage`, shared and writable |
| Uploads, `NOMAD.md`, caches | A dev-only volume |

The release admin and the release Qdrant are stopped while the dev stack
runs. The release MySQL and Redis can stay up; they publish no ports.

**Shared means real.** Deleting or downloading a ZIM in the dev admin
changes the release library. Restarting Kiwix or Ollama from the dev admin
restarts the real container. The release index, database and queues are
never touched by dev.

All commands run from the repository root. To keep them short:

```bash
alias dev='docker compose -f fork/dev/dev-stack.yaml'
```

## First-time setup

Build the image and install dependencies into the `node_modules` volume.
Needs internet access. The image is a full build of the root `Dockerfile`
(about 2 minutes on Tars), so it fails if the checkout does not build.
Rebuild it when the `Dockerfile` changes; the application code in it is not
used.

```bash
dev build admin
dev run --rm --no-deps admin npm ci
```

Docker creates four empty mount points in the checkout the first time a
container starts: `admin/node_modules/`, `admin/storage/`,
`admin/README.md` and `admin/.gitignore`, all owned by root. The real
contents live in volumes, in the repository root and in `fork/dev/`.
Upstream's `.gitignore` covers the two folders; hide the two files from git
locally, once per clone:

```bash
printf 'admin/README.md\nadmin/.gitignore\n' >> .git/info/exclude
```

## Load the dev stack from the release install

This is also the reload procedure: run "Wipe" first, then this.

1. Stop the release admin, so nothing changes while copying, and the
   release Qdrant, so its files are consistent and its ports are free.

   ```bash
   docker stop nomad_admin nomad_qdrant
   ```

2. Dump the release database. The password is read from the container's
   own environment and is not printed.

   ```bash
   mkdir -p fork/dev/.data
   docker exec nomad_mysql sh -c \
     'exec mysqldump --single-transaction --no-tablespaces -unomad_user -p"$MYSQL_PASSWORD" nomad' \
     > fork/dev/.data/nomad.sql
   ```

3. Start the dev MySQL and Redis and load the dump. Loading inside one
   transaction matters: on 2026-12-03 the 1.3 GB dump took over ten minutes
   to load statement by statement and 131 seconds this way. Almost all of
   it is the `drug_labels` table (265,119 rows).

   ```bash
   dev up -d --wait mysql redis
   (echo "SET autocommit=0;"; cat fork/dev/.data/nomad.sql; echo "COMMIT;") \
     | docker exec -i nomad_dev_mysql sh -c \
       'exec mysql -unomad_user -p"$MYSQL_PASSWORD" nomad'
   ```

4. Copy the release index into the dev Qdrant volume, then start it. On
   2026-12-03 the index was 20.1 GB and the copy took 34 seconds. Qdrant
   then needs a few seconds to load before it answers.

   ```bash
   dev up --no-start qdrant
   docker run --rm --entrypoint sh \
     -v /opt/project-nomad/storage/qdrant:/src:ro \
     -v nomad-dev_qdrant:/dst \
     redis:7-alpine -c 'cp -a /src/. /dst/'
   dev up -d qdrant
   curl -s --retry 40 --retry-delay 3 --retry-all-errors \
     localhost:6333/collections/nomad_knowledge_base | head -c 300
   ```

   The last command should show the collection with `"status":"green"` and
   the same `points_count` as the release index. On 2026-12-03 both showed
   4,174,711.

5. Apply the checkout's migrations and seed data to the copied database,
   then start the admin and the workers.

   ```bash
   dev run --rm admin node ace migration:run
   dev run --rm admin node ace db:seed
   dev up -d admin worker
   dev logs -f admin worker
   ```

   On 2026-12-03 both `migration:run` ("Already up to date") and the seeder
   completed, and the dev admin then reported the same 74 files (72 indexed,
   2 pending) as the release install, Kiwix and Ollama running, and both
   installed models.

   The admin is at <http://localhost:8080>, or port 8080 on this machine's
   address from elsewhere on the network.

## Day to day

```bash
dev up -d            # start everything
dev logs -f admin    # server log (goes to the console outside production)
dev stop             # stop everything, keep the data
```

Edits under `admin/` are picked up by the running dev server. The worker
does not reload: restart it after changing job or service code.

```bash
dev restart worker
```

Checks run in the same container:

```bash
dev run --rm --no-deps admin npm run typecheck
dev run --rm --no-deps admin npm run lint
dev run --rm --no-deps admin npm run test:unit
```

Baseline on unchanged `dev` at `11dc9dd` (2026-12-03). Compare against
these, not against zero:

| Check | Result | Time |
|---|---|---|
| `typecheck` | Clean | 5 s |
| `lint` | 3,154 problems (3,144 errors, 10 warnings), almost all Prettier formatting | 10 s |
| `test:unit` | 679 tests, 669 pass, 10 files fail | 9 s |

The 10 failing files fail in the runner, not in their assertions. Seven
need a booted application (`Cannot read properties of undefined (reading
'booted')`): `app_auto_update`, `content_auto_update`,
`content_auto_update_backoff`, `drug_ingest_status`, `drug_interactions`,
`drug_labels`, `zim_extraction_resume`. Three are Japa test files that
`node --test` cannot import directly: `ollama_controller_chat`,
`ollama_done_reason`, `rag_retrieval_toggle`. Whether they pass under
`node ace test` has not been tried.

## Back to the release install

```bash
dev stop
docker start nomad_qdrant nomad_admin
```

And back to dev:

```bash
docker stop nomad_admin nomad_qdrant
dev up -d
```

Each direction takes well under a minute.

## Wipe

Remove the dev data but keep the installed dependencies:

```bash
dev down
docker volume rm nomad-dev_mysql nomad-dev_redis nomad-dev_qdrant nomad-dev_storage
```

Remove everything, dependencies included:

```bash
dev down -v
```

Neither touches the release install. `fork/dev/.data/nomad.sql` is kept, so
a reload can skip steps 1 and 2 if the same starting point is wanted and
the release admin and Qdrant are already stopped.

A wipe followed by a reload from the kept dump took about 3 minutes on
2026-12-03: 131 seconds for the database, 39 for the index, 10 to migrate,
seed and start.

## Eval harness

Run inside the dev container. Read `admin/tests/eval/README.md` first. The
eval corpus goes into the dev index under the tag `__nomad_eval__`; a wipe
removes it, and so does `eval:corpus --reset`.

```bash
dev run --rm admin node ace eval:corpus --check
dev run --rm admin node ace eval:corpus --ingest
dev run --rm admin node ace eval:retrieval --ablate
dev run --rm admin node ace eval:generation --model=mock
dev run --rm admin node ace eval:generation --model=lfm3:1.7b --all-modes
```

Results on unchanged `dev` at `11dc9dd`, corpus fingerprint
`b4ebe5dce8699f5d`, 2026-12-03:

| Step | Result | Time |
|---|---|---|
| `eval:corpus --check` | 34 documents, 128 questions | seconds |
| `eval:corpus --ingest` | 306 chunks; the index grew by exactly 306 points | 9 s |
| `eval:retrieval --ablate` | recall@1 0.931, recall@5 0.991, nDCG@5 0.980, MRR 0.982, precision@5 0.488. 60% of out-of-corpus questions and all 3 adversarial ones retrieved something | 4 s |
| `eval:generation --model=mock` | correctness 0.960, refusal 0.960, numeric grounding 1.000 | 8 s |
| `eval:generation --model=lfm3:1.7b --all-modes --limit=15 --repeats=1` | oracle 0.933, e2e 1.000, no retrieval 0.467 | 11 min |

The `lfm3` row is a smoke run on 15 questions with one repeat, not a
baseline. It ran on the GPU. Per question it took about 5 seconds with
oracle context, 7 end to end, and 32 with no retrieval, where answers
averaged 3,660 characters. A full run (99 questions, three modes, three
repeats) has not been done; at these rates it would take
about three and a half hours, most of it in the no-retrieval mode.

Comparing against upstream's committed baseline:

```bash
dev run --rm admin node ace eval:retrieval --report
dev run --rm --no-deps admin node ace eval:compare \
  tests/eval/baselines/b4ebe5dce8699f5d/retrieval.json \
  tests/eval/reports/<the new retrieval-*.json>
```

On 2026-12-03, unchanged `dev` on Tars against the committed baseline
(recorded at upstream commit `b2cb1f1`, 2026-09-23): "No metric moved
outside the tolerance band", exit code 0. So this environment reproduces
upstream's retrieval numbers, and a later difference comes from a code
change.

`--report` writes a `.json` and a `.md` into `admin/tests/eval/reports/`,
which upstream already ignores in git. The files are owned by root, and the
report's `commit` field says `unknown`, because the container has no `.git`
folder. Note the commit by hand when keeping a report.

## Why the stack has a memory cap and its own `.gitignore`

On the first start, loading any page made the admin's Node process grow to
11.8 GB in a few seconds, and the kernel's out-of-memory killer ended it
(`journalctl -k`, 2026-12-03).

- **Cause.** The stylesheet uses Tailwind's automatic source detection,
  which reads the files under the project folder and skips what
  `.gitignore` lists. Upstream ignores `admin/storage` in the `.gitignore`
  at the repository root, but only `admin/` is mounted in the container, so
  at `/app` there was no ignore file and the ZIM library under
  `/app/storage` was read. Evidence: with the library and maps not mounted,
  the same page used 772 MiB; with them mounted and
  `fork/dev/app.gitignore` mounted at `/app/.gitignore`, 678 MiB. That
  Tailwind is the reader is inferred from this, not traced.
- **Fix.** `fork/dev/app.gitignore`, mounted read-only at `/app/.gitignore`.
- **Guard.** The admin and worker are capped at 4 GB (`mem_limit`), so a
  runaway process kills its own container, visibly, and not the machine.
  The admin idles at about 600 MiB.

A release build is not affected: its stylesheet is compiled when the image
is built.

## Known gaps and things to check on the first run

- **Copied settings.** The dev database is a copy, so it carries the
  release install's settings. The worker registers the five scheduled
  update jobs at start (`commands/queue/work.ts`), and the dev admin can
  reach the shared containers through the Docker socket. On 2026-12-03 the
  release install had `autoUpdate.enabled`, `appAutoUpdate.enabled` and
  `contentAutoUpdate.enabled` all unset, which the services read as
  disabled, so the copied database starts with automatic updates off.
  Check again if they are ever turned on in the release install.
- **`APP_KEY` differs from the release install's.** This does not affect
  copied data: nothing under `app/`, `providers/`, `config/` or `start/`
  uses the encryption service (checked 2026-12-03). Browser sessions from
  the release admin will not carry over.
- **System updates cannot be triggered from dev.** They are requested
  through a file in `/app/update-shared`, a volume the dev stack does not
  mount.
- **Container status for Qdrant.** The dev admin's database names the
  Qdrant container `nomad_qdrant`, which is stopped. The index is reached
  by URL: on 2026-12-03 `GET /api/rag/health` returned `online: true` and
  the file list was correct. Anything that shows or acts on the container
  itself will see it as stopped. Embedding and search have not been
  exercised in dev yet.
- **The maps folder is shared, and dev writes to it.** Opening the maps
  page makes the admin set up its basemap in
  `/opt/project-nomad/storage/maps`, the release install's folder (seen
  2026-12-03, when it began extracting a world basemap there).
- **Files created by the containers are owned by root**, including
  anything written into `admin/` in the checkout.
- **After a reboot**, Docker restarts whatever was running. Whether the
  release install has anything else that starts `nomad_admin` at boot has
  not been checked.
- **The eval harness** stores its corpus in the same Qdrant collection as
  real content. In dev that is the copied index, not the release one.
