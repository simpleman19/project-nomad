# Qdrant settings for a Wikipedia-scale index

Research done 2026-12-01 from Qdrant's documentation and blog. Nothing here
has been tried on Tars. The question: what configuration lets NOMAD index
full English Wikipedia and still run on a machine with 16 or 32 GB of RAM?

Background and the measurements this builds on are in
[ai-findings.md](ai-findings.md).

## Short answer

Qdrant's documented approach for a collection that outgrows RAM is: keep the
original vectors on disk, keep a compressed (quantized) copy pinned in
memory, search the compressed copy, and re-score the best candidates against
the originals read from disk. NOMAD does none of this today.

For Wikipedia's projected 45 million chunks, that approach fits 32 GB with
room to spare and is marginal on 16 GB. It needs a newer Qdrant than NOMAD
ships, and its accuracy with NOMAD's embedding model has to be measured, as
no published figures cover that model.

## Sizing for 45 million chunks at 768 dimensions

Arithmetic by us, using the formulas on Qdrant's capacity planning page.
45 million is our projection from Tars (2.35 chunks per Wikipedia entry).

| Component | Formula (from Qdrant) | Size |
|---|---|---|
| Original vectors, float32 | points × dims × 4 bytes | 138 GB |
| Original vectors, float16 | points × dims × 2 bytes | 69 GB |
| Quantized copy, 8-bit (scalar int8) | points × dims × 1 byte | 34.6 GB |
| Quantized copy, 4-bit | × 0.5 byte | 17.3 GB |
| Quantized copy, 2-bit | × 0.25 byte | 8.6 GB |
| Quantized copy, 1.5-bit | about 21× compression | 6.6 GB |
| Quantized copy, 1-bit | × 0.125 byte | 4.3 GB |
| HNSW graph, m = 16 | points × m × 2 × 4 bytes × 1.2 | 6.9 GB |
| HNSW graph, m = 8 | same | 3.5 GB |
| ID tracker | points × 52 bytes | 2.3 GB |
| Payload (text and metadata), on disk | about 4 KB per chunk observed on Tars | about 180 GB |

Qdrant adds: plan about 20% headroom on top of the totals, and budget
roughly twice the size of any indexed payload field for its index. NOMAD
indexes `source` and `content_type`; that cost is not estimated here.

What must stay in memory, by target:

| Target | Configuration | Resident estimate | Verdict |
|---|---|---|---|
| 32 GB | 2-bit quantized pinned, HNSW m=16 in RAM, originals on disk | 8.6 + 6.9 + 2.3 = 17.8 GB, about 21 GB with headroom | Fits, leaving about 10 GB for NOMAD, Ollama and the OS |
| 32 GB | 4-bit quantized pinned, same otherwise | 26.5 GB, about 32 GB with headroom | Does not fit alongside anything else |
| 16 GB | 1-bit quantized pinned, HNSW m=16 in RAM | 13.5 GB before headroom | Does not fit: NOMAD's admin, Ollama and the OS need several GB |
| 16 GB | 1-bit or 1.5-bit pinned, HNSW on disk (or inline storage), originals on disk | about 7 to 9 GB pinned, the rest served from disk | Possible on fast NVMe only; speed and accuracy unknown |

On Tars today the admin process uses about 2.9 GB and a loaded chat model
1 GB or more, so a 16 GB machine can give Qdrant perhaps 8 GB.

## What the documentation says

**The recommended path** ("When Your Collection Outgrows RAM"): estimate the
resident size, choose a quantization method and bit depth "starting from
`bits4`", "pin the quantized copy and leave the original vectors `cold`",
then set `rescore` and `oversampling` from measurements on the real
deployment.

**Accuracy from that page's own test** (4.6 million vectors, 384 dimensions,
Recall@10 against exact search): float32 0.957; 4-bit without rescoring
0.918, with rescoring and 4× oversampling 0.993; 1-bit without rescoring
0.605, with rescoring at 1×/2×/4× oversampling 0.951/0.977/0.988. Qdrant
labels these "our measurements, not production benchmarks".

**The cost of rescoring** is disk reads. Same page: with a 4 GiB memory limit
the median query went from 4.3 ms with rescoring off to 43 ms with it on;
with 12 GiB it was about 4 ms either way.

**Low dimensions and 1-bit.** The quantization guide says one-bit
compression "resulted in significant data loss and precision drops for
vectors smaller than a thousand dimensions, often requiring expensive
rescoring", which is why 1.5-bit and 2-bit encodings were added. NOMAD's
vectors are 768-dimensional, so 1-bit is the risky choice and 2-bit the
safer one.

**Scalar int8** is the gentlest option (error "usually less than 1%") but
only 4× smaller, which is 34.6 GB here. It does not reach either target.

**Disk matters.** Capacity planning: "Use local SSDs with at least 50k IOPS
for on-disk vector storage"; a network disk at about 6,400 IOPS was "too
slow". Also: "if you store half as many vectors in RAM, search latency will
roughly double". Memory tiers page: use NVMe or SSD attached directly, avoid
network storage. Hard drives are not mentioned.

**Inline storage** (`hnsw_config.inline_storage`, available from v1.16.0)
stores quantized vectors inside the on-disk HNSW graph so a disk-based search
needs fewer reads. It requires quantization, is meant only for an HNSW index
kept on disk, and with a quantizer of at most 4 bits keeps the index at
"roughly 3–6 times the original float32 vectors" in size on disk.

**Changing an existing collection** is supported: `PATCH
/collections/{name}` can update vector placement, HNSW, quantization and
optimizer settings, and "segments (with index and quantized data) will
automatically be rebuilt in the background". The docs warn this "may
introduce huge overhead due to the rebuilding of the index". Vector size,
distance and datatype cannot be changed after creation; shard count cannot
be changed without recreating the collection.

**Bulk loading:** create the collection and all payload indexes first, then
upload; set vectors to disk from the start; two to four shards per machine;
batches of 64 to 256 points.

## Version gap

NOMAD pins `qdrant/qdrant:v1.16`; Tars runs 1.16.3. The current docs
describe 1.19 and later.

| Feature | Available from | In NOMAD's 1.16? |
|---|---|---|
| Vectors on disk (`on_disk: true`) | long-standing | Yes |
| HNSW on disk (`hnsw_config.on_disk`) | long-standing | Yes |
| Scalar int8, product quantization | 1.1, 1.2 | Yes |
| Binary quantization, 1-bit | 1.5 | Yes |
| Binary 1.5-bit and 2-bit, asymmetric queries | 1.15 | Yes |
| Quantized copy kept in RAM (`always_ram: true`) | legacy name | Yes |
| Inline storage | 1.16 | Yes |
| TurboQuant quantization (better recall than binary at the same size) | 1.18 | No |
| `memory: cold / cached / pinned` settings, `turbo4` datatype | 1.19 | No |
| `bits8` TurboQuant | 1.20 | No |

The legacy names still work: the docs say they "have only been deprecated,
not removed". So a first version is possible on 1.16 with
`on_disk: true`, binary 2-bit quantization and `always_ram: true`. The
better-recall option needs a Qdrant upgrade. How NOMAD would migrate
existing installs across Qdrant versions was not researched.

## Closest published comparison

Qdrant's blog (2026-07-08) ran `wiki_dpr_e5`, 21 million Wikipedia passages
at 768 dimensions: TurboQuant 4-bit, originals on disk, HNSW m=16,
ef_construct=256, Qdrant 1.18.2, on three nodes of 2 vCPU and 8 GiB each. It
reports recall@100 of 0.96 at 67 queries a second, 59 ms average. This is a
vendor post answering an Elastic benchmark, and Elastic disputes what it
shows, so treat the numbers as indicative. It is 24 GiB of cluster memory
for 21 million vectors at 4-bit, which matches the arithmetic above.

Qdrant's large-scale tutorial indexes 400 million 512-dimension vectors on
one machine with 8 cores, 64 GB RAM and 1 TB of disk using float16 originals
on disk, 1-bit binary quantization pinned and HNSW m=6. It reports 39 GB of
non-evictable memory and precision@50 of 75% to 85% depending on settings.

## Options outside Qdrant's settings

- **Shorter vectors.** `nomic-embed-text-v1.5` is trained so its vectors can
  be truncated. Nomic's model card lists an MTEB score of 62.28 at 768
  dimensions and 61.04 at 256; other sources put retrieval retention at 256
  dimensions at about 94% to 96%. At 256 dimensions every figure in the
  sizing table falls to a third. The cost: collection dimension is fixed at
  creation, so every install would have to re-embed everything. No published
  figure was found for this model with binary quantization.
- **Fewer chunks.** The 45 million figure follows from NOMAD's chunking.
  Larger chunks or skipping stub entries would cut it. Not investigated.
- **Smaller payload.** About 4 KB of each 7 KB chunk on disk is text and
  metadata that already exists in the ZIM.

## What would have to be measured

1. Retrieval quality with `nomic-embed-text-v1.5` at 768 dimensions under
   2-bit, 1.5-bit and 1-bit quantization with rescoring, using NOMAD's eval
   harness. The published accuracy figures are for other models.
2. Actual resident memory at several index sizes, to check the formulas.
3. Query latency with originals on disk, on NVMe and on a slower SSD.
4. Rebuild time and disk use when the settings are applied to an existing
   collection.

## Sources

- [When Your Collection Outgrows RAM](https://qdrant.tech/documentation/search-tuning/when-your-collection-outgrows-ram/)
- [Capacity planning](https://qdrant.tech/documentation/capacity-planning/)
- [Optimize performance](https://qdrant.tech/documentation/ops-optimization/optimize/)
- [Quantization guide](https://qdrant.tech/documentation/guides/quantization/)
- [Memory tiers and legacy settings](https://qdrant.tech/documentation/ops-configuration/memory-tiers/)
- [Storage](https://qdrant.tech/documentation/concepts/storage/)
- [Collections: updating parameters](https://qdrant.tech/documentation/concepts/collections/)
- [Bulk upload](https://qdrant.tech/documentation/manage-data/bulk-upload/)
- [Large-scale search tutorial (LAION-400M)](https://qdrant.tech/documentation/tutorials-operations/large-scale-search/)
- [Qdrant blog: benchmark response to Elastic DiskBBQ](https://qdrant.tech/blog/benchmark-elastic-diskbbq/)
- [Elastic: Qdrant benchmark rematch](https://www.elastic.co/search-labs/blog/vector-search-benchmark-elasticsearch-qdrant)
- [Nomic: fast retrieval with resizable embeddings](https://docs.nomic.ai/atlas/embeddings-and-retrieval/guides/fast-retrieval-with-resizable-embeddings)
- [Snowflake Arctic Embed M v1.5 (comparison table including nomic at 256 dimensions)](https://www.snowflake.com/en/engineering-blog/arctic-embed-m-v1-5-enterprise-retrieval)

The pages were read through a fetching agent. Parts of the quantization guide
and the optimize page came back as summaries, not verbatim text; the
`turbo4` version (1.19) is one such item.

## Direction discussed 2026-12-02 (not tested)

The starting point: NOMAD is a single-user chat in front of a slow model, and
the planned research mode searches embeddings only when the model asks. So
search speed matters far less than Qdrant's guidance assumes; even a search
taking hundreds of milliseconds from disk would not be noticed. That makes a
disk-first layout the natural default: original vectors on disk, with an
optional small quantized copy in memory (4 to 9 GB) to cut a search from
thousands of disk reads to a few dozen. The originals still do the final
ranking, so heavy compression costs little accuracy after rescoring.

Open risks, none measured: index build time with vectors on disk and little
memory to cache them; behaviour on SATA SSDs and hard drives; the roughly
9 GB the HNSW graph and ID tracker want unless they also go to disk.

Shorter vectors (256 dimensions) remain a separate lever. They do not change
what text a hit returns, only how finely chunks are ranked.

Follow-up the same day: disk-first looks viable as the default for every
install, because on-disk storage is memory-mapped and the operating system
caches as much as free memory allows, so a small index behaves like an
in-memory one once warm. The part that would need a decision from hardware
(a setup step or an automatic check) is whether to pin a quantized copy and
at what bit depth. That depends on index size as well as memory, and index
size changes as content is downloaded, so a one-time wizard choice is not
enough by itself. Not verified on Tars.

Position (2026-12-02): query slowdown from disk is not a design
concern. The assistant is a single-user fallback for when nothing else is
available, chat on modest hardware is already slow, and NOMAD recommends
SSDs for AI use (README, getting-started and FAQ). Do not treat SATA versus
NVMe query speed as a blocker. The one item still worth measuring is index
build time at Wikipedia scale.

Search time budget (2026-12-02): aim to keep a search under about 3
to 4 seconds on low-end hardware where possible. It is a target, not a hard
requirement, since speed is not expected on that hardware.

How to frame the change (2026-12-02): on capable hardware a
disk-first index costs nothing noticeable; on low-end hardware it takes a
large index from impossible to functional. Low-end machines already pay the
same kind of penalty in model speed (`lfm3` ran at about 13 tokens a second
on Tars's CPU against 84 on the GPU), so a slower search there is in
proportion, not a new problem.

## Reference low-end machine: i5-4570, 16 GB DDR3, no GPU

Set on 2026-12-02 as the machine a workable answer should reach.
Nothing has been run on one. What the Tars measurements imply (inference,
Tars's CPU is a newer 4-core/8-thread i5-1145G7, so a 4570 is likely
somewhat slower):

- Searching is not the obstacle: disk-first storage and Kiwix both fit.
- Chat with a small model is slow but usable: `lfm3:1.7b` did about 13
  tokens a second on Tars's CPU.
- Building the index is the obstacle. Tars's CPU embedded 18 to 23 articles
  a minute, which put full Wikipedia at over a year. On this class of
  machine a large index cannot be built locally at all.

So this target depends on pre-built embeddings being downloadable (upstream
request #1474, closed as not planned on 2026-11-04) as much as on Qdrant
settings. Disk-first storage is what would make a downloaded index usable
in 16 GB.
