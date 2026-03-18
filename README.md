# 🦞 Lobsearch

**Local semantic search for OpenClaw agents.**

Drop-in skill that gives your agent vector search over any directory — powered by [Ollama](https://ollama.com) (local embeddings) and [ChromaDB](https://www.trychroma.com/) (vector storage). No API keys, no external calls, everything runs on your machine.

## What It Does

- Indexes markdown and text files from your workspace into ChromaDB
- Queries by natural language, returns ranked results with source attribution
- Uses `nomic-embed-text` (274 MB, CPU-only, 768-dim) for embeddings
- Runs alongside OpenClaw's built-in memorySearch without interference

## Install

```bash
# Copy into your OpenClaw workspace
cp -r lobsearch/ ~/.openclaw/workspace/skills/lobsearch/

# Follow setup in SKILL.md (Ollama + ChromaDB)
```

See [SKILL.md](./SKILL.md) for full setup instructions, configuration, and troubleshooting.

## Quick Start

```bash
# Index your knowledge files
bash skills/lobsearch/scripts/ingest.sh

# Search
bash skills/lobsearch/scripts/query.sh "how does authentication work"
```

## Requirements

- Linux (tested on Ubuntu 24.04)
- Python 3.10+
- ~300 MB disk for the embedding model
- No GPU needed

## License

MIT

---

*Part of the [lobster-boilerplate](https://github.com/clawSean/lobster-boilerplate) ecosystem.*
