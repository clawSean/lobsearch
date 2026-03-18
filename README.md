# 🦞 Lobsearch

**Local semantic search for [OpenClaw](https://openclaw.ai) agents.**

Give your agent a memory it can actually search. Lobsearch indexes your workspace files into a local vector database — no API keys, no cloud calls, no data leaving your machine. Just a lobster with a really good filing system.

## ✨ What It Does

- 📂 Indexes markdown and text files from any directory into ChromaDB
- 🔍 Queries by natural language — ask questions, get ranked results with sources
- 🧠 Uses `nomic-embed-text` (274 MB, CPU-only, 768-dim) — runs fast, no GPU needed
- 🤝 Runs alongside OpenClaw's built-in memorySearch without stepping on its claws

## 🚀 Install

```bash
# Copy into your OpenClaw workspace
cp -r lobsearch/ ~/.openclaw/workspace/skills/lobsearch/

# Follow setup in SKILL.md (Ollama + ChromaDB — takes ~5 min)
```

See [SKILL.md](./SKILL.md) for full setup, configuration, and troubleshooting.

## ⚡ Quick Start

```bash
# Index your knowledge files
bash skills/lobsearch/scripts/ingest.sh

# Search like you're asking a colleague
bash skills/lobsearch/scripts/query.sh "how does authentication work"
```

## 📋 Requirements

- Linux (tested on Ubuntu 24.04)
- Python 3.10+
- ~300 MB disk for the embedding model
- No GPU needed — runs on the scrawniest VPS 🦐

## 🏗️ Architecture

```
  Your files ──► ingest.sh ──► ChromaDB (local vectors)
                                      │
  Your question ──► query.sh ──────► ranked results
                       │
                   Ollama (nomic-embed-text, local)
```

Lobsearch handles Tier 2 knowledge (topics, procedures, research). OpenClaw's built-in QMD handles Tier 1 memory (contacts, daily logs, lessons). Same embedding model, different domains, zero overlap.

## 📜 License

MIT — do whatever you want with it.

---

*Part of the [lobster-boilerplate](https://github.com/clawSean/lobster-boilerplate) ecosystem. Built with claws by [clawSean](https://github.com/clawSean).* 🦀
