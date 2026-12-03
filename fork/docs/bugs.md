# NOMAD bugs found on Tars

Backend, AI and Knowledge Base bugs seen on NOMAD 1.35.2, one entry each, so
they can be filed or checked against upstream later. Interface bugs are in
[ui-bugs.md](ui-bugs.md). Design-level problems with the AI chat
are in [ai-findings.md](ai-findings.md).

Source references are to `admin/` at tag `v1.35.2`. Upstream status is from
keyword searches on 2026-12-01 and is not exhaustive: search again before
filing.

Status words: **Confirmed** = seen on Tars and explained by the source.
**Observed** = seen on Tars, cause not established. **From source** = read in
the code, not seen to cause harm here.

| # | Bug | Status | Upstream |
|---|---|---|---|
| 1 | Default vector store settings need over 100 GB of RAM for full Wikipedia | Confirmed (projection) | Nothing found |
| 2 | Nothing warns before indexing a huge file | Confirmed | Nothing found for memory or time |
| 3 | Files downloaded before the AI Assistant is installed are never indexed | Observed | Probably #1465, PR #1469 |
| 4 | Embedding jobs in flight are lost on restart, with no error | Observed | #1595 asks for resuming interrupted jobs |
| 5 | A partly indexed file is recorded as fully indexed by the next sync | Confirmed | Related: #1470, PR #1471 |
| 6 | The "browse only" per-file exclusion can never be set | From source | Nothing found |
| 7 | Sync queues work under the Manual policy | Confirmed | Related: #1493, #1455 |
| 8 | Cancel-all removed 7 jobs when the lists showed 1 | Observed | Nothing found |
| 9 | Files being indexed show no state and 0 chunks | Confirmed | Related: #1470, closed #933 |
| 10 | The index banner counts the wrong files | Confirmed | Nothing found |
| 11 | LibreTexts books index to almost nothing, yet show as indexed | Observed | Probably #1445, PR #1463 |
| 12 | Translated pages are indexed and searched inside English books | Observed | Not searched |
| 13 | "CPU-only" pacing logged once while the GPU was in use | Observed | Related: PR #1630 |
| 14 | Model list falls back to three models | Confirmed | #1678, PRs #1476 and #1651 |
| 15 | Bundled Ollama pinned to an old version | Confirmed | #1641 exists, not read |
| 16 | GPU auto-fix skips at boot and never retries | Confirmed | Probably #1637 |
| 17 | Benchmark allows overlapping runs | Confirmed | PR #1369 |
| 18 | Empty response from the model under CPU load | Observed once | Not searched |
| 19 | Qdrant holds more chunks than the state rows record, doubled for NOMAD's docs | Observed | Not searched |

## 1. Default vector store settings need over 100 GB of RAM for full Wikipedia

The collection is created with only a size (768) and distance (Cosine).
Vectors and the HNSW index stay in memory and there is no quantization. At
3,072 bytes a vector, the 45 million chunks projected for full English
Wikipedia need about 138 GB for vectors alone. On Tars, 1.7 million chunks
already used 7.8 GB. Full detail and the measurements are in
[ai-findings.md](ai-findings.md). Not tested: what happens when
memory runs out.

## 2. Nothing warns before indexing a huge file

With the default policy every download is embedded. Full Wikipedia
(18,982,214 entries) was queued with no estimate of time, disk or memory. It
would have taken about 17 days on an RTX 4060 Ti and over a year on the CPU.
A guardrail exists (`inertia/lib/kb_guardrail.ts`) but only the tier
selection dialog uses it, and it checks disk space only.

## 3. Files downloaded before the AI Assistant is installed are never indexed

37 of 62 ZIMs on Tars (38 GB) had no state row, no chunks and no job a day
after download, including MedlinePlus, Wikipedia Medicine and CDC. The
content downloads started before the AI Assistant was added.
`run_download_job.ts` only dispatches an embed job when Ollama is installed
at the moment the download finishes. The cause is inferred from that; the
timing of each file was not checked.

## 4. Embedding jobs in flight are lost on restart, with no error

Six files stopped partway and never resumed. Four last logged between 11:25
and 11:39 on 2026-12-01, around a reboot and the Ollama container reinstall.
Two (DIY and Mechanics Stack Exchange) last logged at 13:49; system uptime
shows a boot at about 13:57. None appeared in the failed-jobs list. Each had
chunks in Qdrant and no state row. Why the queue did not pick them back up
was not investigated.

## 5. A partly indexed file is recorded as fully indexed by the next sync

`decideScanAction` (`app/utils/kb_ingest_decision.ts`) returns
`backfill_indexed` for any file with chunks in Qdrant and no state row. The
sync then creates the row as `indexed` without checking that ingestion
finished. On Tars the sync did this to the six stalled files from bug 4. A
state row is only written when a file completes, so every interrupted first
ingestion ends up here.

## 6. The "browse only" per-file exclusion can never be set

The state `browse_only` exists, the sync skips files in it, and the Knowledge
Base dialog has display cases for it. But `KbIngestState.markBrowseOnly` has
no callers anywhere in the app, and no route sets it. So under the Always
policy there is no way to exclude one file: removing it from the Knowledge
Base deletes its state row, and the next sync queues it again. On Tars the
only way to keep Wikipedia out was to switch the whole install to Manual.

## 7. Sync queues work under the Manual policy

`POST /api/rag/sync` with the policy set to Manual answered "Scanned 62
files, queued 5 for embedding". Two causes in `scanAndSyncStorage`:

- A file that is `indexed` with no chunks in Qdrant is dispatched whatever
  the policy. The five were video-only ZIMs, which never produce chunks, so
  every sync queues them again.
- `discoverNomadDocs(true)` forces NOMAD's own documentation to be embedded
  again on every sync.

## 8. Cancel-all removed 7 jobs when the lists showed 1

`DELETE /api/rag/jobs` reported 7 jobs cancelled. Immediately before,
`/api/rag/active-jobs` listed one job (Wikipedia) and `/api/rag/failed-jobs`
was empty. `cancelAllJobs` also covers the `paused` and `failed` queue
states; `listFailedJobs` only shows jobs whose data says `status: 'failed'`.
So six queue entries existed that no list showed. They were probably the six
stalled files from bug 4; that cannot be checked now.

## 9. Files being indexed show no state and 0 chunks

`GET /api/rag/files` returned `state: null, chunksEmbedded: 0` for files
that had chunks in Qdrant at the time (Ready.gov 5,081, DIY Stack Exchange
92,692, Wikipedia 578,882). The state row and its chunk count are only
written on completion, so a file looks empty for the whole of its first
ingestion.

## 10. The index banner counts the wrong files

The chat banner says "Index your N existing files for AI Assistant?".
`getPolicyPromptState` sets N to the number of rows in `kb_ingest_state`,
which are the files NOMAD already tracks, most of them already indexed. On
Tars it said 30 when 30 files were indexed and 37 others had never been seen.
The banner is shown whenever the policy is unset and any row exists.

## 11. LibreTexts books index to almost nothing, yet show as indexed

Humanities (4.4 GB) produced 214 chunks, Business 153, Geosciences 35,
Engineering 33. All are marked `indexed`. Not investigated. Upstream #1445
reports that only HTML entries are indexed, so ZIMs that are shelves of PDFs
yield little; PR #1463 adds a warning for that case.

## 12. Translated pages are indexed and searched inside English books

The Ready.gov ZIM is labelled `eng` but contains translated pages under
paths such as `/ar/`, `/hi/` and others. Two of two sampled chunks in Qdrant
were from translated pages, and Kiwix returned `/hi/winter` in the top three
for an English query. The share of translated content was not measured.

## 13. "CPU-only" pacing logged once while the GPU was in use

NOMAD adds a 1-second delay between batches when it believes embedding is on
the CPU. That was correct until about 11:00 on 2026-12-01. One further
"Embedding is CPU-only — pacing 1000ms" was logged at 17:25, hours after the
embedding model moved to the GPU. A single occurrence; the detection
(`isEmbeddingGpuAccelerated`) was not read.

## 14–18. Found earlier in the setup

- **14. Model list.** The admin throws `Cannot read properties of null
  (reading 'endsWith')` and shows a three-model fallback. Already reported
  with two open fixes.
- **15. Ollama version.** Pinned at 0.33.3; `lfm3` would not pull (HTTP 412)
  until the service was updated by hand to 0.40.19.
- **16. GPU auto-fix.** Logged `No "inference compute" line found in
  nomad_ollama logs yet — skipping` at boot and did not retry. The Ollama
  container had to be force-reinstalled.
- **17. Benchmark.** Three runs overlapped and all completed, skewing each
  other. An open PR addresses the double-run guard.
- **18. Empty response.** One `lfm3` generate call returned an empty body
  while the CPU was saturated by embedding. A retry worked.

## 19. Qdrant holds more chunks than the state rows record

Seen 2026-12-02 after indexing finished. Each of NOMAD's 12 documentation
files has exactly twice as many chunks in Qdrant as `chunksEmbedded` in its
state row. `wikibooks_en_all_maxi` has 324 more and `ifixit` 312 more. Every
other file matches exactly. A likely cause for the docs is the forced
re-embed on every sync (bug 7) adding chunks without removing the old ones,
which would mean duplicate search results; the source was not read to
confirm it, and the two ZIM differences are unexplained.
