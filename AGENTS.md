# AGENTS.md

This repository is a personal fork of
[Project NOMAD](https://github.com/Crosstalk-Solutions/project-nomad). This
file and everything under `fork/` exist only in the fork and never go
upstream.

## Read first

1. This file.
2. [fork/docs/README.md](fork/docs/README.md): index of the fork's bugs,
   findings, research and design notes.
3. [fork/docs/workflow.md](fork/docs/workflow.md): branches, syncing with
   upstream, composing upstream pull requests, commands.
4. [CONTRIBUTING.md](CONTRIBUTING.md): upstream's rules. They apply to
   anything meant for upstream.

## What NOMAD is

An offline knowledge server. One web app, the Command Center, manages a set
of Docker containers on the host (Kiwix for ZIM libraries, Ollama, Qdrant,
maps, and optional apps), downloads content for them, and provides an AI
chat over that content.

The structure below was read from upstream `dev` at `11dc9dd` on
2026-12-03. Upstream moves fast: check the source before relying on a
detail.

## Repository layout

| Path | What it is |
|---|---|
| `admin/` | The Command Center. Almost all development happens here. |
| `collections/` | Curated content manifests as JSON (Kiwix categories, Wikipedia options, maps, creator packs). Copied into the image. |
| `install/` | Install, start, stop and update scripts, `management_compose.yaml`, the container `entrypoint.sh`, and the sidecar images (updater, disk collector, translate). |
| `Dockerfile` | Builds the admin image. Copies named paths only. |
| `fork/` | Ours. Documentation lives in `fork/docs/`, the dev stack in `fork/dev/`. |

## How it runs

- **The release install** lives in `/opt/project-nomad` and is driven by
  `install/management_compose.yaml`. It starts `nomad_admin` (this app, port
  8080), `nomad_mysql` (MySQL 8.0), `nomad_redis` (Redis 7), `nomad_dozzle`
  (container logs, port 9999) and two sidecars, `nomad_updater` and
  `nomad_disk_collector`.
- **Everything else is a container the admin creates itself** through the
  host's Docker socket, which is mounted into it: Kiwix, Qdrant, Ollama and
  the optional apps. Their definitions and pinned image versions are in
  `admin/database/seeders/service_seeder.ts`; the logic is in
  `app/services/docker_service.ts`.
- **Storage** is one host folder, `/opt/project-nomad/storage`, mounted at
  `/app/storage` (ZIM files, maps, uploads, logs).
- **Container start** (`install/entrypoint.sh`): wait for Redis, run
  migrations, run the seeder, start `node ace queue:work --all` in the
  background, then start the web server. The web server and the queue
  workers are two processes running the same code.

## The admin app

AdonisJS 6 in TypeScript, with Lucid on MySQL, BullMQ on Redis for
background jobs, Transmit for server-to-browser events, and VineJS for
request validation. The frontend is React 19 through Inertia, built with
Vite, styled with Tailwind 4, using TanStack Query for data fetching.

| Path under `admin/` | Contents |
|---|---|
| `start/routes.ts` | Every route, in one file. Pages are Inertia renders; the API is grouped under `/api/<area>` and each route is wrapped in `documented(...)` for the OpenAPI spec (`start/openapi/`). |
| `start/env.ts` | The environment variables the app requires. |
| `app/controllers/` | HTTP handlers, one per area. Most are small, but `ollama_controller.ts` holds the whole chat request flow in its `chat` method. |
| `app/services/` | Where the logic lives. Several files are very large (`rag_service.ts` 2,791 lines, `docker_service.ts` 2,473). |
| `app/jobs/` | BullMQ jobs. Queues: `downloads`, `model-downloads`, `file-embeddings`, `benchmarks`, `pmtiles-extract`, `drug-download`, `drug-ingest`, `service-updates`, `system`. |
| `app/utils/` | Small pure functions, many named `*_decision.ts`, each with a spec in `tests/unit/`. Decision logic is pulled out of services into these so it can be tested without a database or containers. |
| `app/models/` | Lucid models. `database/migrations/` holds the schema. |
| `app/validators/` | VineJS request schemas. |
| `constants/` | Shared constants, including the system prompts (`ollama.ts`) and service names. |
| `providers/` | Boot-time fixes that run when the app starts (GPU passthrough, Qdrant restart policy, Kiwix migration, version check). |
| `commands/` | `node ace` commands: `eval:*`, `benchmark:*`, `queue:work`, update dry runs. |
| `inertia/pages/` | One file per page. |
| `inertia/components/` | Shared React components. Chat UI is in `components/chat/`. |
| `inertia/hooks/`, `inertia/lib/` | Data hooks and frontend helpers. `lib/api.ts` is the API client. |
| `docs/` | User documentation, shipped in the image and shown in the app. Not ours. |
| `tests/` | `unit/`, `functional/`, `standalone/`, and the eval harness in `eval/`. |

Import aliases (`#services/*`, `#models/*`, `#jobs/*`, `#config/*` and
others) are defined in `admin/package.json`.

## The AI side

- **Chat.** `POST /api/ollama/chat` → `OllamaController.chat` →
  `RagPipelineService.buildPrompt` (retrieval and prompt assembly) → the
  model. The frontend is `inertia/pages/chat.tsx`, `components/chat/` and
  `lib/chat_stream.ts`. Chats are stored through `ChatService` in
  `chat_sessions` and `chat_messages`.
- **Model clients.** `app/services/ollama_service.ts` is the only file that
  imports the `ollama` and `openai` client libraries.
- **Knowledge Base.** `RagService` does extraction, chunking, embedding and
  all Qdrant access. Everything goes into one Qdrant collection,
  `nomad_knowledge_base`. Routes are under `/api/rag`.
- **Embedding jobs.** `EmbedFileJob` on the `file-embeddings` queue. A large
  file is processed as a chain of batch jobs, each queuing the next.
  Per-file state is the `kb_ingest_state` table (`KbIngestState`); what a
  sync does with each file is decided in `app/utils/kb_ingest_decision.ts`.
- **ZIM content.** `zim_service.ts` manages the files and
  `zim_extraction_service.ts` reads them for embedding. `kiwix_*` services
  manage the Kiwix library and catalog.
- **Eval harness.** `node ace eval:*` commands, `eval_*` services and
  `tests/eval/` (corpus, golden questions, baselines, reports). The eval
  corpus is stored in the same Qdrant collection as real content, under a
  reserved collection tag. Read `admin/tests/eval/README.md` before using
  it.

What we have found about how these behave is in
[fork/docs/ai-findings.md](fork/docs/ai-findings.md) and
[fork/docs/bugs.md](fork/docs/bugs.md).

## Rules for this fork

- **Fork-only files stay under `fork/`.** The root `AGENTS.md` is the one
  exception. Nothing of ours goes in `admin/docs/`: that folder is copied
  into the image and shown to users.
- **One `AGENTS.md`, this one.** No module-level `AGENTS.md` files inside
  upstream folders such as `admin/`. If an area needs its own, more detailed
  file, it goes under `fork/` and is linked from "Read first" above.
- **Touch shared files as little as possible.** Every edit to a file
  upstream also owns is a future merge conflict.
- **Leave `.github/workflows` alone.** The fork does not use GitHub
  workflows.
- **One topic per commit on `fork-dev`.** A commit that mixes two changes
  cannot be carried to an upstream branch without rewriting it.
- **Upstream branches are cut from `upstream/dev`** and never contain
  `fork/` or this file.
- **`dev` and `main` mirror upstream.** No fork commits on either.

## Where things go

| What | Where |
|---|---|
| A backend, AI or Knowledge Base bug | `fork/docs/bugs.md` |
| An interface bug or layout problem | `fork/docs/ui-bugs.md` |
| Observed AI or embedding behaviour, measurements | `fork/docs/ai-findings.md` |
| Design ideas and decisions for the AI side | `fork/docs/ai-design-notes.md` |
| Research from outside sources | Its own file in `fork/docs/`, listed in the index |
| Git or process changes | `fork/docs/workflow.md` |
| Changes to the dev stack or how to run it | `fork/docs/dev-environment.md` and `fork/dev/` |

Write down what was seen, when, against which version, and how well it is
supported. The evidence-status words are defined in `fork/docs/README.md`.
Notes on the development machine itself do not belong in this repository.

## Verifying changes

The repo has an established test workflow under `admin/tests` (unit,
functional, eval). Commands are in `fork/docs/workflow.md`. AI and RAG
changes need eval numbers; interface changes need a real browser check.
