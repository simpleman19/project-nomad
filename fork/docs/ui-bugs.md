# NOMAD interface bugs seen on Tars

Bugs noticed while using NOMAD 1.35.2, written down so they can be
filed upstream later. Each entry says what was seen, what the source shows,
and whether upstream already has it. Source references are to `admin/` at
`origin/dev` on the date given.

Before filing: search upstream again, and reproduce with a screenshot.
Upstream's contributing guide wants steps to reproduce for bugs and a real
browser check for UI fixes.

## 1. In-progress embedding jobs change order and their progress bars jump

**Reported 2026-12-01.** The list of in-progress embedding items
comes back in a different order on each API call, and the progress bars are
visibly wrong as the list refreshes.

Downloads are **not** part of this bug (confirmed 2026-12-01).
They reorder because `DownloadService.listDownloadJobs` sorts by progress,
highest first, which is the intended behaviour from upstream PR #165.

**What the source shows (read 2026-12-01):**

- *Embedding jobs have no sort at all.* `EmbedFileJob.listActiveJobs`
  (`app/jobs/embed_file_job.ts`) returns `queue.getJobs(['waiting',
  'active', 'delayed'])` in whatever order the queue gives.
- *An embedding job's identity changes while it runs.* Each batch of a large
  file is a new queue job with a new auto-generated id (see the comments in
  `dispatch`). The UI (`inertia/components/ActiveEmbedJobs.tsx`) keys rows by
  `jobId`, so the same file is a different row to React after every batch.
- *The list polls every 2 seconds* and is replaced wholesale
  (`inertia/hooks/useEmbedJobs.ts`).

**Observed on the API (2026-12-01, two embedding jobs running):** over six
polls one second apart the order did not change, but the Wikipedia job
flipped between `processing` at 1% and `waiting` at 0% and back. So status
and progress for one file do flicker between polls. The reordering itself was
not reproduced with only two jobs; it was seen in the UI with more
items in flight.

**Cause of the jumping progress bars (confirmed from source and the API,
2026-12-01):** a continuation batch is queued as a new job before its handler
runs. Until the handler starts and writes the real figure, that job has
`progress` 0 and `status` `waiting`, and `listActiveJobs` reports it that way
(`typeof job.progress === 'number' ? job.progress : 0`, `data.status ??
'waiting'`). A poll that lands in that gap shows the file at 0% "waiting",
and the next poll shows the real percentage again. This is the 1% → 0% → 1%
flip seen on the Wikipedia job. The bars have been seen to jump in the UI as it
refreshes.

On the GPU a batch takes about 1.4 seconds (about 2,100 articles a minute at
50 per batch) and the page polls every 2 seconds, so almost every poll sees a
different job id for the same file and often catches the gap. Comments in
`embed_file_job.ts` show upstream already fixed two earlier causes of the
gauge "jumping around"; this gap between batches remains.

**Uncertain observation:** the first impression was that bars were
swapping between items. On reflection (2026-12-01) that may simply have been
bars dropping to 0% at random moments; it was not studied closely. Treat
"wrong bar on the wrong item" as unverified until it is reproduced. The
unstable row key is still a real defect in the source either way.

**Likely fix direction:** a stable order (for example by start time or file
name), a stable key per file (the file path) for embedding rows, and a
continuation job that carries the file's current progress and `processing`
status from the moment it is queued.

**Upstream:** no existing report found by title search on 2026-12-01.

**Filing:** this is more than a one-line fix, so upstream's rules call for
an issue first.

## Structural interface problems

Pages and dialogs that have outgrown their layout: long single scroll areas
where tabs, nesting or real navigation would serve better. One entry per
problem, with what the source shows, since a restructuring proposal needs
specifics.

### Knowledge Base modal (from the chat page)

**Seen 2026-12-01:** it is one endlessly scrolling modal that should at
least be tabbed, and nothing tells you that this modal is where manual
updates, embedding progress and management of the built-in downloaded
knowledge sources live.

**What the source shows (read 2026-12-01):**
`inertia/components/chat/KnowledgeBaseModal.tsx` is a single 1,347-line
component. It is opened only by a "Knowledge Base" button in the chat sidebar
(`ChatSidebar.tsx`). Everything sits in one scroll container
(`overflow-y-auto`, modal capped at 90% of the window height), in this order:

1. A Qdrant-offline warning, when relevant.
2. File upload, with a collection picker and an Upload button.
3. An explainer, "Why upload documents to your Knowledge Base?", with
   numbered points. It is shown every time, above the working controls.
4. The auto-index policy control ("Auto-index new content for AI?").
5. "Processing Queue": the in-progress embedding jobs, with a cancel-all
   button.
6. "Stored Knowledge Base Files": the table of every indexed file, with the
   Reset & Rebuild, Re-embed All and Sync Storage buttons.

It also opens six further dialogs on top of itself: five confirmations and a
collections manager.

So the modal's first screen is about uploading your own documents, while the
things a user with a large library needs (what is indexed, what is running,
the index policy, the rebuild actions) are below the fold. With 62 library
files the table alone is long.

**Upstream:** no issue found about the modal's layout (title search,
2026-12-01). Several open issues and PRs add more to this same modal or its
table (#1693 global switch and grouping for ZIMs, #1534 external folder
source, #1367 configurable embedding model), so it is still growing, and a
restructure would conflict with them. #1694 reports the active toggle
freezing this UI on large ZIMs.

**History (from `git log` on `origin/dev`, 2026-12-01):** the modal started
on 2026-02-08 as a 166-line upload dialog. 22 commits later it is 1,347
lines, about eight times the size, with no restructuring along the way. This
is the "just add one more thing" pattern in one file. Other large single-file
pages that may show the same pattern (not reviewed): `settings/benchmark.tsx`
(1,010 lines) and `settings/models.tsx` (671 lines).
