# Fork documentation

Development notes for this fork of Project NOMAD: bugs, findings, research
and design notes. Everything under `fork/` exists only in the fork and is
never sent upstream. Start with the root [AGENTS.md](../../AGENTS.md).

| File | What it covers |
|---|---|
| [workflow.md](workflow.md) | Remotes, branches, syncing with upstream, composing upstream pull requests, commands |
| [dev-environment.md](dev-environment.md) | Standing up, wiping and reloading the dev stack (`fork/dev/dev-stack.yaml`) |
| [bugs.md](bugs.md) | Backend, AI and Knowledge Base bugs, one entry each, with upstream status |
| [ui-bugs.md](ui-bugs.md) | Interface bugs and structural interface problems, with what the source shows |
| [ai-findings.md](ai-findings.md) | Observed behaviour of the AI chat and embeddings, with evidence status |
| [ai-design-notes.md](ai-design-notes.md) | The agent-mode PR (#1506), the tool-driven research flow, sampling, embedding management |
| [qdrant-large-index-research.md](qdrant-large-index-research.md) | Qdrant settings for a Wikipedia-scale index on 16 or 32 GB of RAM |

## Conventions

- **Evidence status.** A finding says how well it is supported:
  **Confirmed** = seen in the running system and explained by the source.
  **Observed** = seen, cause not established. **From source** = read in the
  code, not seen to cause harm. **Hypothesis** = untested.
- **Dates and versions.** Each observation carries the date it was made and
  the NOMAD version or commit it was made against. Upstream status comes
  from keyword searches and goes stale: search again before filing.
- **Measured against inferred.** Numbers say whether they were read from a
  machine or projected from other numbers.

## "Tars"

The docs refer to Tars. It is the development machine and also a running
NOMAD install, where most observations were made:

| Item | Value |
|---|---|
| Machine | ThinkPad T14s Gen 2, Intel Core i5-1145G7 (8 threads), 14 GiB RAM, NVMe |
| GPU | RTX 4060 Ti 16 GB in a Thunderbolt enclosure |
| OS | Ubuntu 26.04.1 LTS |
| NOMAD | 1.35.2 release install: 62 ZIM files (about 199 GB), 16 GB of maps |
| Models | `lfm3:1.7b` for chat, `nomic-embed-text:v1.5` for embeddings, on Ollama 0.40.19 |
