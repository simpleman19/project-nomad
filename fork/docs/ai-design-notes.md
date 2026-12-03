# AI design notes

Design notes for the AI side: the upstream agent-mode PR, the tool-driven
research flow, sampling parameters, and embedding management and
distribution. Ideas stage unless a section says otherwise; nothing here is
built. The findings these build on are in [ai-findings.md](ai-findings.md).

## PR #1506: agent mode with library tools

<https://github.com/Crosstalk-Solutions/project-nomad/pull/1506> (closes
issue #1505). Author `marcopatzelt`, opened 2026-10-27, draft, one commit,
about 1,100 lines over 19 files.

**Status:** the maintainer approved the direction on 2026-11-13, labelled it
a roadmap item for the next major release "towards the end of Dec", and asked
for community testing. No code review has been posted.

**What it adds:** an `Agent:` toggle in the chat header, `POST
/api/agent/chat` (SSE), a tool loop in `app/services/agent_service.ts`, tools
in `app/agent/tools.ts`, a Kiwix client in `app/agent/kiwix.ts`, a live step
list and a Stop button in the UI, and a `steps` column on `chat_messages`.

| Tool | What it does |
|---|---|
| `search_library` | Kiwix full-text search across all books or one. Returns title, book, path and a 280-character snippet |
| `read_article` | The first 6,000 characters of an article as text (maximum 12,000) |
| `list_books` | The ZIM catalog: name, title, summary, language |
| `search_knowledge_base` | The existing vector search, top 5, score threshold 0.3 |

**Related work:** `FuryNocturn` has two additions in a fork: tool calling for
OpenAI-compatible backends, and per-language search for libraries with books
in several languages (kiwix-serve refuses one search across languages).

### Notes from reading the diff (2026-12-01)

These are from reading the code, not from running it.

- **One system message.** NOMAD.md and the agent prompt are merged, because
  Qwen's template rejects a second system message.
- **No sampler options are sent**, only `num_ctx`, so the model's packaged
  parameters apply. That suits `lfm3`, but it also means there is no
  per-model control.
- **Thinking is hard-coded off** for every round. On Tars, thinking was where
  `lfm3` checked itself against the source text, and Liquid says disabling it
  can be inconsistent.
- **Context is hard-coded at 16,384 tokens**, sized for the author's 27B
  model on an integrated GPU.
- **Hard budget:** 4 rounds, and the prompt asks for at most 2 searches and 2
  articles per question.
- **`read_article` only reads from the top.** There is no offset, section
  list or search within an article, so an answer deep in a long article is
  out of reach.
- **Tool descriptions and the prompt hard-code the library's contents**
  ("Wikipedia, medical references, …") whatever is actually installed.
- **`search_knowledge_base` is described as the user's uploaded documents.**
  On a default install the vector store also holds every embedded ZIM, so the
  description does not match what the tool returns. Its 0.3 threshold is far
  below the classic path's 0.62 floor.
- **Grounding relies on the prompt alone.** The prompt asks for linked
  sources and for numbers only from text that was read. Nothing checks the
  answer against what was read.
- **Earlier tool results are not kept.** History is passed as user and
  assistant text only, so a follow-up question has to search again.
- **Only tested on `qwen3.8-27b`.** Nobody in the thread has reported a small
  model.
- **Likely issue on Tars (inferred):** the library here includes
  multi-language books (`ted_mul_*`), so an all-books `search_library` may hit
  the cross-language error `FuryNocturn` describes.

## Work candidates

### Around agent mode

- Test #1506 with `lfm3:1.7b` on CPU and on the 4060 Ti, and report in the PR
  thread. This is the gap in the testing so far.
- More and better tools aimed at grounding and answer quality. Directions
  named on 2026-12-01 (design not worked out yet):
  - Budgets loose enough for real multi-step research, as in a coding harness.
  - Library descriptions generated from what is actually installed.
  - Article reading that can jump to the relevant part (read around a search
    hit) instead of always reading from the top.
  - References captured by NOMAD as tools run, or linkable by the model, so
    answers show where to find the information, not only a synthesis.
- Per-model settings for the agent: thinking, context size, sampling.

### Working model for the research flow (2026-12-01)

Embeddings play the role grep plays in a codebase. They are a tool the model
reaches for, never context injected by default.

1. **Locate:** semantic search returns where to look.
2. **Survey:** a tool shows the article at a high level and the area the hit
   came from.
3. **Dig:** tools to read deeper into the articles the model judges useful.
4. **Answer**, with references to where the information is.

The locate step is **one search tool at the model level** that runs both
Kiwix full-text search and embedding search and returns one consolidated,
ranked result list. This follows how current models are trained (coding
harnesses and online research tools): find roughly where to look, then read
the full material before answering. Getting a `pr-1506` baseline is on hold
(decided 2026-12-01).

Design points agreed so far (2026-12-01, ideas stage, nothing built):

- **Combined ranking:** our own simple scoring merges the two result lists.
- **Handles:** every result gets a short identifier that NOMAD maps to the
  stored book and article location. The model uses it to keep digging, and
  the same identifier serves as the citation and the user-facing link.
- **Validation works like any modern harness:** an invalid tool call or an
  invalid response (for example a citation to something never read) is sent
  back to the model as an error for it to fix. It is not silently accepted
  or only flagged to the user.
- **One correction pass for a bad citation.** A bad handle is kicked back
  with the reason. If the second attempt is also bad, the answer goes to the
  user with a clear message that it contains an uncited source or
  potentially inaccurate information.
- **Validation messages name what failed**, both to the model and to the
  user.
- **Store everything about a turn:** thinking, tool calls, tool results and
  validation failures. Today NOMAD stores no thinking at all, and PR #1506's
  `steps` column keeps a summary and links per tool call but not the result
  text or the thinking.
  A stored turn should be exportable so a user can attach a failing chat to
  an issue or PR and a maintainer can see exactly what happened.
- **Citations are the point, not something to hide.** Every claim documents
  where it came from so the reader can go to the source, most of all for
  safety and medical content. This is the opposite of the classic prompt's
  "do this silently" rule.
- **"The library doesn't cover this" is a valid answer.** The model is told
  not to make things up, so "I don't know" is acceptable. The default is to
  stop there and ask the user to rephrase or give more context. Showing the
  model's own guess is a setting the user can turn on.
- **Per-model-family presets, possibly different engines.** The current
  system is built around old small models that are poor at tool calling. A
  recent Qwen on one runtime and Llama 3.1 on Ollama need different
  handling, so prompts, parameters and the chat approach should be tuned per
  model family, not global.
  - Example at the top of the range (not verified here):
    Strata, an engine with OpenAI- and Anthropic-compatible APIs, optimised
    to run the large MoE model Qwen 3.8 Flash Next quantized on about 12 GB
    of VRAM plus 64 GB of system RAM. Tars has 14 GiB of RAM, so it cannot
    run that; `lfm3:1.7b` is the low end of the range we can test here.
  - Consequence: the tool-driven mode must work over an OpenAI-compatible
    backend, not only Ollama's native API as in PR #1506.

Background on the classic prompt (from `git log`, commit `b8961d2`,
2026-06-01): the "silently" and "never narrate"
rules were added because small models kept apologising ("Sorry, I couldn't
find specific context… here's a general answer") even when the right passage
had been retrieved, and an earlier prompt that mandated "According to the
information available…" pushed them into meta-commentary. The same commit
notes retrieval recall as a known follow-up ("smaller chunks + BM25/RRF
hybrid"). Any upstream proposal that reverses the rule should address that
original problem.
- **Open:** whether the final answer is held until it validates or streamed
  as a draft and replaced on correction.

Checked against Kiwix on Tars (2026-12-01):

- The two searches can be joined. A Kiwix hit's path is
  `/content/<book name>/<article path>`, and a chunk carries the ZIM file name
  in `source` plus `article_path`.
- An all-books Kiwix search fails here with HTTP 400, "Two or more books in
  different languages would participate in search". 60 of the 62 books are
  `eng`; the two TED books are multi-language. Searching one book works. So
  the combined tool has to search per language group, as `FuryNocturn`'s fork
  does.
- Kiwix returned a translated page (`/hi/winter`) in the top three for an
  English query against Ready.gov, the same translated-duplicate issue seen in
  the vector index.

The stored data already supports this (observed in Qdrant on Tars,
2026-12-01, collection `nomad_knowledge_base`, 1.4 million points so far).
Each ZIM chunk carries `article_path`, `article_title`, `section_title`,
`hierarchy`, `section_level`, `chunk_index`, `total_chunks`, and archive
metadata (`archive_title`, `archive_description`, `archive_date`,
`archive_language`). PR #1506's `search_knowledge_base` discards all of it and
returns only `source` (the ZIM file path) and 1,200 characters of text.

### Sampling parameters (2026-12-01)

Today: one global "Response Style" preset that overrides whatever the model
packages. It suits a handful of similar models; several new models are
released every week, and their recommended parameters differ widely (LFM3
alone has two profiles, temperature 0.1 and 1.0, by task).

Sources of parameters to support, most specific wins:

1. **Power-user settings** per model, for people who want to dial values in.
2. **NOMAD defaults per model family**, tested and shipped with the product.
3. **What the model maker and Ollama package with the model.** The default
   when nothing above applies. Needs no upkeep from NOMAD as models change.

The target audience does not understand models, which explains the current
single control. The simple control can stay as the surface; the layers above
are what sit beneath it.

### Pre-built embeddings (raised 2026-12-01)

Idea: embeddings for a given file are the same on every install, so NOMAD
could host them for download instead of every machine computing them.

**Upstream already declined this.** Issue #1474, "Downloadable pre-built
Knowledge Base index packs for curated ZIMs" (opened 2026-10-23), proposed
exactly this, with packs keyed by ZIM version, embedding model and ingest
version. Three users added that indexing takes weeks on their hardware and
one offered to export packs. It was closed as not planned on 2026-11-04:
"Hosting and maintaining pre-built indexes for every curated ZIM, and
rebuilding them as content changes, isn't something we can take on... The
Knowledge Base will keep embedding locally."

The objection was hosting and upkeep, not the technique. Ways around it that
were not part of the closed proposal (ideas, none checked for feasibility):

- An import/export format for index packs in NOMAD, with hosting left to the
  community or to whoever runs a GPU. Upstream would host nothing.
- Much smaller packs: ship vectors and pointers into the ZIM, not the chunk
  text, and use compressed vectors. At present each chunk costs about 7 KB,
  of which the vector is 3 KB.

Conditions for a pack to be valid: same ZIM version, same embedding model,
same chunking code and same text preprocessing. A change to the chunker
invalidates every pack.

### Small, separate fixes

| Candidate | Finding it addresses |
|---|---|
| Per-model sampling parameters, defaulting to what the model packages | Global preset overrides model defaults |
| Skip retrieval for greetings / trivial messages in classic chat | "Hi" retrieval |
| Relevance judge on by default, or a better floor | Same |
| Model list null crash | Short model list |
| Size and time estimate before embedding large files | Wikipedia queued silently |
| GPU auto-fix retry instead of one shot at boot | Boot race |
| Benchmark lock against concurrent runs | Overlapping runs |
| Ollama version check / update prompt | Pinned 0.33.3 |
| Persist thinking with the message | Thinking not stored |
| Detail in embedding error logs | Bare "Error embedding text" |

Checked against upstream on 2026-12-01 (search by keyword, not exhaustive):

| Candidate | Upstream state |
|---|---|
| Model list null crash | Already covered: issue #1678, open PRs #1476 and #1651 |
| Benchmark concurrent runs | Already covered: open PR #1369 |
| GPU auto-fix boot race | Likely the same as issue #1637 (missing Ollama startup logs cause a false GPU warning). Not checked for a PR |
| Ollama version | Issue #1641 "Ollama version mismatch" exists. Not read |
| Per-model sampling parameters | Nothing found |
| Persist thinking | Nothing found |
| The rest | Not searched |

## Torrent / peer-to-peer distribution (checked 2026-12-02)

Idea: share pre-built embeddings between NOMAD users over
BitTorrent, so no one has to host them centrally.

- The source at v1.35.2 has no torrent, magnet, aria2 or IPFS code. The only
  mention is in `collections/creator-pack-license.md`, which forbids
  redistributing Creator Packs by torrent.
- Upstream #262 "Download content from torrents" (2026-03-13) asked for ZIM
  downloads over BitTorrent. A collaborator answered that
  it would be considered for a future release and pointed to the public
  roadmap for votes, <https://roadmap.projectnomad.us>, then closed it the
  same day. The roadmap site itself was not checked.
- Nothing found for magnet, aria2 or sneakernet. #1656 (open, 2026-11-22) is
  about a third-party peer-to-peer AI swarm, not content distribution.
- Searches were by keyword through the GitHub API and are not exhaustive.

## Embedding management: staged plan (agreed direction, 2026-12-02)

Ideas stage, nothing built. Three stages, each building on the one before:

1. **Make NOMAD manage embeddings properly.** Reliable per-file tracking of
   what is in the index. Most of bugs 3 to 10 and 19 in
   [bugs.md](bugs.md) trace back to this, so the work can go
   upstream as bug fixes that stand by themselves.
2. **Import and export of a file's embeddings.** Needs each index to be
   identified by the ZIM file, the embedding model and the chunking used,
   plus chunk count and completion.
3. **Peer-to-peer sharing** of exported indexes, using the first two stages.
   See the torrent notes above and the reference low-end machine in
   [qdrant-large-index-research.md](qdrant-large-index-research.md).

Not checked: whether NOMAD already records the chunking version or embedding
model per file.


## Candidate models (noted 2026-12-03)

Models to consider for testing, as GGUF builds on Hugging Face. This is a
list of names only: nothing about them has been read or verified here
(sizes, licenses, tool-calling support, whether Ollama can pull them), and
none has been run on Tars.

| Model | Source |
|---|---|
| Granite 4.2 3B | <https://huggingface.co/ibm-granite/granite-4.2-3b-GGUF> |
| LFM3 1.7B | <https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF> |
| Gemma 4 E2B (instruction-tuned) | <https://huggingface.co/unsloth/gemma-4-E2B-it-GGUF> |
| Gemma 4 E4B (instruction-tuned) | <https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF> |
| Qwen3.6 35B A3B | <https://huggingface.co/unsloth/Qwen3.6-35B-A3B-GGUF> |
| Ternary Bonsai 2.5 27B | <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF> |

`lfm3:1.7b` is already installed on Tars through Ollama's own library.
