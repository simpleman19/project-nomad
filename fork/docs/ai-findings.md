# NOMAD AI chat and embeddings: findings on Tars

Observed on NOMAD 1.35.2 with `lfm3:1.7b`, 2026-11-30 to 2026-12-01. Source
references are to `admin/` in the upstream repo at `main` as of 2026-12-01.

**Evidence status matters here.** Most chat findings come from two short
chats. Each finding is tagged:

- **Confirmed**: seen in the running system and explained by the source.
- **Observed**: seen once or twice; not yet reproduced or root-caused.
- **Hypothesis**: a guess that has not been tested.

Check upstream issues before filing any of these; the repo is busy (about 104
open issues and 127 open PRs on 2026-12-01).

## How the classic chat works (confirmed from source)

- There is **no tool calling** in the chat path. A search of the backend for
  `tools:` / `tool_calls` finds nothing.
- Every message goes through a fixed pipeline in
  `app/services/rag_pipeline_service.ts`: optional query rewrite → vector
  search in Qdrant → drop results below a score floor
  (`RAG_MIN_FINAL_SCORE = 0.62`) → inject what is left as system context.
- Retrieval is skipped only when RAG is disabled or the message is empty.
- The first message of a chat skips the query rewrite, so its raw text is
  embedded as the query.
- A relevance-judge step exists (upstream #1341) but is opt-in.
- Prompts are hard-coded in `constants/ollama.ts` (`SYSTEM_PROMPTS`). The
  default prompt is a markdown formatting list (bold, code blocks, headers,
  lists, tables). The RAG prompt adds "HOW TO ANSWER" rules, including never
  narrating retrieval.
- The system prompt is sent as several separate system messages: formatting
  prompt, NOMAD.md, RAG context.
- The only user-editable prompt is NOMAD.md
  (`/opt/project-nomad/storage/NOMAD.md`, up to 100,000 characters). It is
  empty on Tars.
- Sampling is one global "Response Style" (`ai.responseStyle`: auto, focused,
  creative, off). `auto` sends temperature 0.6, top_p 1.0, top_k 40,
  min_p 0.05, repeat penalty 1.1 to every model. `off` sends nothing.
- Helper calls (query rewrite, relevance judge, title, suggestions) run with
  `think: false`.
- Thinking is streamed to the UI but not stored: `chat_messages` has no column
  for it.

## Chat behaviour

| Finding | Status | Detail |
|---|---|---|
| Retrieval runs on greetings | Confirmed | "Hi" retrieved ham radio "hihi" slang and an iFixit "Hi-Fi" speaker page. Both cleared the 0.62 floor, were injected, bled into later turns, and produced the chat title "Amateur Radio Slang & Hi-Fi Speaker Specs" |
| Formatting prompt treated as a checklist | Observed | `lfm3` answered "Hi" with a table and a code block, and its thinking recited the formatting list. Same behaviour at temperature 0.1, so the prompt drives it, not sampling |
| Model attributes NOMAD's prompts to the user | Observed | Thinking refers to system instructions and retrieved passages as things the user said |
| Several system messages may be mishandled | Hypothesis | Untested for `lfm3`. PR #1506's author reports that Qwen's template rejects a second system message, which points the same way |
| No catalog awareness | Observed | Asked what the knowledge base contains, the model could not answer. The "never mention the knowledge base" rule also conflicts with questions about it |
| Invented facts | Observed | 146 MHz given a wavelength of "≈ 3400 km"; a 150 m tower |
| Source rewording | Observed | Ready.gov's "Never use a gas range or oven to heat your home" became "Unplug or remove gas appliances" |
| Unverified statistic | Observed | "63% of temperature-related deaths stem from cold exposure" appeared in an answer and was not among the lines the model quoted. Not checked against the source |
| Best case still drifts | Observed | When the question matched the retrieved content (winter prep), the model checked itself against quoted source lines, then still reworded and padded |
| Global sampler overrides model defaults | Confirmed | The `auto` preset replaces the parameters packaged with the model. Liquid's math/STEM profile cannot be expressed at all |
| Thinking disabled for helper calls | Confirmed (risk is inferred) | Liquid says disabling thinking on `lfm3` "can be inconsistent"; not observed to cause a failure here |

**Reading of the above (2026-12-01):** the bad behaviour in these two
chats comes mainly from an outdated framework that a model this small cannot
cope with, not from sampling. Sampling still matters: a proper test of `lfm3`
at temperature 0.6 against 0.1 would probably show a clear difference. Two
chats are far too few to show it either way; this has not been measured.

## Embeddings

| Finding | Status | Detail |
|---|---|---|
| Embed-everything default with no estimate | Confirmed | Policy unset means Always. Full English Wikipedia (18,982,214 articles) was queued with no size or time warning |
| CPU embedding is impractical at this scale | Confirmed | About 20 articles/min on CPU: weeks for the non-Wikipedia library, over a year for Wikipedia. About 2,100/min on the GPU |
| Embedding errors logged without detail | Observed | Two "Error embedding text" entries during a reboot, with no cause given |
| "Maybe later" changes the policy | Confirmed | The chat banner's "Maybe later" sets the ingest policy to Manual; "Index existing content" sets Always and starts a sync |

### Index state on Tars, 2026-12-01 19:35 (observed)

- Qdrant holds 1,707,554 chunks in 12 GB on disk, about 7 KB per chunk. The
  Qdrant process uses 7.8 GB of resident memory.
- Only one job is running: full English Wikipedia. It is at entry 246,750 of
  18,982,214 (1.3%) and has produced 578,882 chunks, 2.35 per entry.
- Wikipedia's rate over the last two hours is about 750 entries a minute.
  Throughput is bound by chunks (roughly 2,100–3,000 a minute), and Wikipedia
  articles are longer than the earlier content, which ran at about 2,100
  articles a minute.
- **37 of the 62 ZIMs on disk have never been seen by the Knowledge Base**
  (38 GB in total): no state row, no chunks, no job. They include
  MedlinePlus, Wikipedia Medicine, CDC, NHS Medicines, Military Medicine,
  five LibreTexts books, the DevDocs set and several Stack Exchange sites.
  The likely cause is that they finished downloading before the AI Assistant
  was installed, so no embedding job was dispatched (compare upstream #1465);
  this is inferred, not confirmed.
- **Six files stopped partway and never resumed.** They have chunks in Qdrant
  but no state row: DIY and Mechanics Stack Exchange (last log line 13:49, a
  continuation dispatched and then nothing), Gutenberg LCC-U (10:40), CD3WD
  (11:25), Ready.gov (11:39) and TED Conference (11:38). The 11:25–11:39
  group coincides with the reboot and the Ollama container reinstall. Nothing
  reported them as failed.
- The chat banner's file count is the number of state rows (30), not the
  number of files waiting. An earlier reading of it here as "30 unqueued
  files" was wrong.
- Some files are marked `indexed` with almost nothing in them: the LibreTexts
  books (Humanities, 4.4 GB, 214 chunks; Geosciences 35; Engineering 33) and
  the video channels (0 chunks, expected for video). The LibreTexts result
  looks like an extraction failure and is not investigated. Upstream #1445
  (only HTML entries are indexed) may be related.
- The file list reports `chunksEmbedded: 0` and no state for files that do
  have chunks in Qdrant (Ready.gov 5,081, DIY Stack Exchange 92,692).

**Wikipedia sizing (projected from the observed figures above):** about 17 to
18 more days at the current rate, about 45 million chunks, and about 310 GB
of vector data. Qdrant already uses 7.8 GB of memory at 1.7 million chunks on
a machine with 14 GiB, so an index 26 times larger is unlikely to perform
well here. An earlier estimate in this project of "about 6 days" was wrong:
it used the article rate of the shorter, earlier content.

## Platform

| Finding | Status | Detail |
|---|---|---|
| Model list is short | Confirmed (trigger unconfirmed) | The admin throws `Cannot read properties of null (reading 'endsWith')` and falls back to a small list. The cached catalog has 253 models with `estimated_pulls` and `model_last_updated` null on every entry; which field causes the throw is not confirmed. Workaround: pull by name through the Ollama API |
| Bundled Ollama is old | Confirmed | Pinned at 0.33.3, with no prompt to update. New models fail to pull with HTTP 412 |
| GPU auto-fix races the boot | Confirmed | Logged `No "inference compute" line found in nomad_ollama logs yet — skipping`; it runs once per boot |
| Benchmark allows overlapping runs | Confirmed | Three runs overlapped and all completed (scores 50.9, 49.03, 46.96), skewing each other. The UI showed "failed" because the AI portion could not find the AI service, which was not installed yet |
| Empty response under CPU load | Observed | One `lfm3` generate call returned an empty body while the CPU was saturated by embedding. A retry worked. Cause unknown |

### Wikipedia embedding stopped, 2026-12-01 19:37

Embedding of full Wikipedia was stopped on purpose. Done with
`DELETE /api/rag/jobs` (cancel all embedding jobs). It reported 7 jobs
cancelled and 0 files deleted. Only the Wikipedia job was visible as active
beforehand, and the failed-jobs list was empty, so the other six entries were
in a queue state neither list shows; they are presumably the six stalled
files above. The in-flight batch finished, logged "was cancelled; skipping
continuation dispatch", and the queue stayed empty. Wikipedia stopped at
entry 249,550. Its ZIM is untouched and its partial chunks (about 580,000)
are still in Qdrant.

How exclusion works in the source (v1.35.2, `app/utils/kb_ingest_decision.ts`
and `RagService.scanAndSyncStorage`):

- A per-file `browse_only` state exists and the sync honours it, but nothing
  in the app ever sets it: `KbIngestState.markBrowseOnly` has no callers.
  There is no supported way to exclude one file while the policy is Always.
- Removing a file from the Knowledge Base deletes its chunks and its state
  row, so under the Always policy the next sync queues it again.
- A file with chunks in Qdrant and no state row is recorded as `indexed` by
  the next sync without checking that it finished. That would mark Wikipedia
  and the six stalled files as complete.
- Under the Manual policy, files with no row and no chunks get a
  `pending_decision` row and wait for a per-file Index action.

### Why full Wikipedia cannot be indexed on ordinary hardware (2026-12-01)

The concern: many users will download everything and leave the defaults
on, so if the default setup cannot index Wikipedia, that is a product
problem, not a user error.

The limit is NOMAD's collection configuration, not Qdrant itself.

- **Observed:** the collection `nomad_knowledge_base` is created with only a
  vector size (768) and distance (Cosine). Everything else is Qdrant's
  default: vectors held in memory, HNSW index in memory (`on_disk: false`),
  no quantization (`quantization_config: null`), no memmap threshold. Only
  the payload is on disk.
- **Arithmetic from that:** a 768-dimension float vector is 3,072 bytes. The
  1.7 million chunks stored now come to about 5.3 GB of raw vectors, which
  fits the 7.8 GB Qdrant is using. The projected 45 million chunks for full
  Wikipedia come to about 138 GB of RAM for vectors alone, before the index
  graph.
- **Not tested:** what actually happens when memory runs out (swap, slowdown
  or the container being killed).
- **From general Qdrant knowledge, not verified against the installed
  version:** Qdrant supports on-disk vectors and quantization. Int8
  quantization would cut the in-memory copy to roughly a quarter, binary
  quantization to roughly 1/32, with the full vectors kept on disk.
- **Guardrail gap:** a disk-usage guardrail exists
  (`inertia/lib/kb_guardrail.ts`, `KbGuardrailModal`), but it is only used by
  the tier selection dialog and it checks disk, not memory or time. Nothing
  warned on Tars when full Wikipedia was queued.

Combined with the default Always policy and the 17-day embedding time on a
16 GB GPU, the default path for "download everything" leads to an index that
cannot be held in memory on almost any machine NOMAD targets. Upstream issues
were not searched for this specifically; #1185 (ZIM ingestion re-scans from
entry 0) is related to large-ZIM cost.

### Index rebuilt without Wikipedia, 2026-12-01 19:40–19:47

Steps taken, all through NOMAD's HTTP API:

1. `PATCH /api/system/settings` set `rag.defaultIngestPolicy` to `Manual`.
2. `DELETE /api/rag/files` with Wikipedia's source path removed its partial
   chunks. The count fell from about 580,000 to 0 in under a minute and the
   index went from 1.72 million to 1.13 million chunks. The ZIM file was not
   touched.
3. `POST /api/rag/sync`. Under Manual it registered the unseen files as
   `pending_decision` (38, including Wikipedia) and marked the six stalled
   files `indexed`. It also queued 5 video ZIMs that were `indexed` with no
   chunks and re-embedded NOMAD's own docs, despite the message saying
   Manual queues nothing.
4. `POST /api/rag/files/embed` with `force: true` for the six stalled files
   (clears their old chunks and starts again) and without force for 36
   pending files. All 42 returned 202.

Left out on purpose: full Wikipedia, and `wikibooks_en_all_nopic`, which is
the same content as the already indexed `wikibooks_en_all_maxi`.

Observed just after: 42 jobs queued, the embedding model on the GPU, batches
completing with no errors, but slowly (13 batches in 4 minutes). Qdrant was
using over 500% CPU and 10.6 GB of memory with the collection status
`yellow`, consistent with it reorganising after the large delete. NOMAD's
CPU-only delay between batches was not active. Completion time was not
measured.

Other observations from this check:

- System uptime shows Tars booted at about 13:57 on 2026-12-01. The DIY and
  Mechanics Stack Exchange jobs last logged at 13:49 and never resumed, so
  embedding jobs in flight do not reliably survive a restart, and nothing
  reports them as failed.
- NOMAD logged "Embedding is CPU-only — pacing 1000ms" for every batch until
  the GPU came online at about 11:00, and once more at 17:25 while the GPU
  was in use.

## Final index state without Wikipedia, 2026-12-02 09:02

All observed on Tars from `/api/rag/files`, `/api/rag/active-jobs`,
`/api/rag/failed-jobs` and a Qdrant facet count on `source`.

- The 42 jobs queued on 2026-12-01 at about 19:47 all finished by 09:02 the
  next day, about 13 hours. No failed jobs, nothing stalled, nothing needed
  re-queuing. The only error logged overnight was an unrelated Ollama update
  check (HTTP 504).
- 72 of 74 tracked files are `indexed`. The two that are not are deliberate:
  `wikipedia_en_all_maxi_2026-02.zim` and `wikibooks_en_all_nopic_2026-10.zim`
  (both `pending_decision`, 0 chunks). The policy is still Manual.
- The collection holds 4,174,711 chunks from 65 sources, status green.
- Hourly rate ranged from about 3,200 to 6,200 chunks a minute; it was
  highest when only one or two files were left.
- Qdrant's resident memory swung between 3.1 and 10.1 GB during the run with
  no relation to index size, and was 3.5 GB once idle at 4.17 million chunks.
  A single reading is not a measure of what the index needs. The 1 GB of
  swap was full the whole night.

Largest sources: Electronics Stack Exchange 1,026,376; DIY Stack Exchange
440,413; iFixit 387,863; Wikibooks (maxi) 361,579; Wikipedia Medicine
333,945; Raspberry Pi Stack Exchange 191,823; Wikiversity 182,072.

Files marked `indexed` with few or no chunks (not investigated beyond the
counts):

| File | Size | Chunks |
|---|---|---|
| Six video ZIMs (Canadian Prepper ×4, Urban Prepper, LRN Self Reliance) | 0.9 to 4.0 GB | 0, expected |
| `freecodecamp_en_all_2026-11.zim` | 0.01 GB | 0 |
| `irp.fas.org_en_military-medicine_2026-10.zim` | 0.06 GB | 1 |
| Five `zimgit-*` ZIMs (water, knots, medicine, food preparation, post-disaster) | 0.02 to 0.64 GB | 2 each |
| LibreTexts: math 1, bio 11, med 16, eng 33, geo 35, phys 65, biz 153, human 214, chem 826 | 0.6 to 4.4 GB | see left |

The LibreTexts result is bug 11 in [bugs.md](bugs.md). The
`zimgit` and military-medicine files are probably the same cause (PDF
content); that is a guess.

Count mismatches between Qdrant and NOMAD's state rows: every NOMAD
documentation file has exactly twice the chunks in Qdrant that its state row
records (for example `release-notes.md` 60 against 30), and two ZIMs have a
few hundred more in Qdrant than recorded (`wikibooks_en_all_maxi` 361,579
against 361,255; `ifixit` 387,863 against 387,551). See bug 19.

## Kiwix search timings, 2026-12-02 (observed)

Timed with `curl` against `localhost:8090/search`, machine otherwise idle
and warm. Not tested after a reboot or during embedding.

| Search | Time |
|---|---|
| Full Wikipedia (124 GB ZIM), seven queries | 0.05 to 0.44 s, first query 0.66 s |
| Wikipedia Medicine, two queries | 0.002 and 0.19 s |
| Electronics Stack Exchange, two queries | 0.04 s |
| One query sent to every book in turn | about 1.1 s in total |

There is no working search across all books: the all-books call and a call
with `books.filter.lang=eng` both return HTTP 400 (the second was not
investigated). A combined search tool has to query each book and merge the
results itself, and Kiwix gives no score comparable across books.

## First look at content management code, 2026-12-02

A partial read of `admin/app/services/zim_service.ts` (`list`, `delete`,
part of the download callback) and the model list at v1.35.2. Not a review.

- **No single record of what content is installed.** A ZIM's existence is
  held in up to six places: the files in `storage/zim/` (what `list()`
  reads), the `installed_resources` table, the Kiwix library XML, the
  single-row `wikipedia_selection` table, `kb_ingest_state`, and Qdrant.
- **`delete()` updates each of those by hand, one after another**, and most
  steps catch their own error, log it and carry on. A failure partway leaves
  the stores disagreeing, with only a log line.
- **Fixes are layered on as cases.** Comments cite the issue each branch was
  added for (#731, #1170, #1171).
- **Large service files:** `rag_service.ts` 2,791 lines, `docker_service.ts`
  2,473, `benchmark_service.ts` 1,797, `ollama_service.ts` 1,558,
  `zim_service.ts` 1,199.
- **Line by line the code is readable** and well commented. The weakness is
  structure, not style.
- The repo has 70 test files under `admin/tests` (unit, functional, eval,
  standalone), so there is an established test workflow.
- Not checked: `list()` returns `title`, `summary` and `author` as null, and
  a `zim_file_metadata` migration exists with no matching model. Whether
  that table is still used was not followed up.
