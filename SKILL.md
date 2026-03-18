---
name: lobsearch
description: >
  Semantic search over workspace files using ChromaDB + Ollama local embeddings.
  Use when you need to look up topics, procedures, research, or any indexed content.
  Runs entirely local — no API keys, no external calls.
---

# 🦞 Lobsearch

Local semantic search for your OpenClaw workspace. Drop files in, ingest them, query by natural language. Everything runs on your machine — Ollama for embeddings, ChromaDB for vector storage.

## Quick Start

If you already have Ollama + ChromaDB set up:

```bash
# Index your knowledge files
bash skills/lobsearch/scripts/ingest.sh

# Search
bash skills/lobsearch/scripts/query.sh "how does authentication work"
```

If not, follow the setup below.

---

## Setup

### 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Or manual install:

```bash
curl -fsSL -o /tmp/ollama.tar.zst "https://ollama.com/download/ollama-linux-amd64.tar.zst"
mkdir -p ~/.local
tar --zstd -xf /tmp/ollama.tar.zst -C ~/.local
rm /tmp/ollama.tar.zst
```

Ensure `~/.local/bin` is in your PATH if using manual install.

### 2. Start Ollama and pull the embedding model

```bash
ollama serve &
ollama pull nomic-embed-text
```

Verify it works:

```bash
curl -s http://localhost:11434/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{"model":"nomic-embed-text","input":"hello world"}' \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print(f'dims: {len(d[\"data\"][0][\"embedding\"])}')"
# Should print: dims: 768
```

### 3. Install Python dependencies

```bash
pip3 install chromadb ollama
```

On systems with PEP 668 restrictions:

```bash
pip3 install --break-system-packages chromadb ollama
```

### 4. (Recommended) Make Ollama persistent with systemd

Create `~/.config/systemd/user/ollama.service`:

```ini
[Unit]
Description=Ollama Embedding Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=%h/.local/bin/ollama serve
Restart=on-failure
RestartSec=5
Environment=OLLAMA_HOST=127.0.0.1:11434

[Install]
WantedBy=default.target
```

Enable and start:

```bash
systemctl --user daemon-reload
systemctl --user enable ollama.service
systemctl --user start ollama.service
```

If your OpenClaw gateway runs as a systemd service, add a dependency:

```bash
mkdir -p ~/.config/systemd/user/openclaw-gateway.service.d
cat > ~/.config/systemd/user/openclaw-gateway.service.d/override.conf << 'EOF'
[Unit]
After=ollama.service
Wants=ollama.service
EOF
systemctl --user daemon-reload
```

### 5. Install the skill

Copy this folder into your OpenClaw workspace:

```bash
cp -r lobsearch/ ~/.openclaw/workspace/skills/lobsearch/
```

---

## Usage

### Ingest files

```bash
bash skills/lobsearch/scripts/ingest.sh
```

By default, indexes `workspace/knowledge/`. Override with:

```bash
DATA_DIR=/path/to/your/docs bash skills/lobsearch/scripts/ingest.sh
```

Re-run after adding or updating files. Upserts by content hash — safe to run repeatedly.

### Query

```bash
bash skills/lobsearch/scripts/query.sh "your question here"

# Return more results (default: 3)
bash skills/lobsearch/scripts/query.sh "privacy tools comparison" 5
```

Returns JSON with rank, title, source file, distance score, and excerpt.

---

## Configuration

All configurable via environment variables:

| Variable | Default | Description |
|---|---|---|
| `DATA_DIR` | `workspace/knowledge/` | Directory to index |
| `CHROMA_PERSIST_DIR` | `~/.openclaw/chroma/knowledge-search` | ChromaDB storage path |
| `CHROMA_COLLECTION` | `knowledge` | Collection name |
| `OLLAMA_URL` | `http://localhost:11434` | Ollama server URL |
| `EMBEDDING_MODEL` | `nomic-embed-text` | Model for embeddings |
| `CHUNK_SIZE` | `1500` | Max characters per chunk |
| `CHUNK_OVERLAP` | `200` | Overlap between chunks |

---

## How It Works

```
                  +--------------------------+
                  |   Ollama (:11434)        |
                  |   nomic-embed-text       |
                  |   274 MB, 768-dim, CPU   |
                  +-----+----------+---------+
                        |          |
           /v1/embeddings          /api/embed
           (OpenAI-compat)         (native)
                        |          |
          +-------------+    +-----+---------+
          |                  |               |
  +-------v--------+   +----v----+   +------v------+
  | OpenClaw       |   | ingest  |   | query       |
  | memorySearch   |   | script  |   | script      |
  | (built-in,QMD) |   +---------+   +-------------+
  +----------------+        |               |
                            +-------+-------+
                                    |
                              ChromaDB (local)
```

- **OpenClaw's memorySearch** (QMD) covers `memory/` files — episodic recall
- **Lobsearch** (ChromaDB) covers `knowledge/` files — semantic knowledge lookup
- Both use the same Ollama model, same vectors, no external API calls

---

## Why nomic-embed-text?

- 274 MB — fits on any VPS, no GPU needed
- 768-dimensional embeddings, 8192-token context
- Outperforms OpenAI's `text-embedding-3-small` on standard benchmarks
- Free, open-source, runs fast on CPU

---

## Troubleshooting

**Ollama not responding:**
```bash
curl http://localhost:11434/
systemctl --user status ollama   # if using systemd
```

**"No module named 'chromadb'":**
```bash
pip3 install --break-system-packages chromadb ollama
```

**Ingest fails with "input length exceeds context":**
A chunk is too large for the model's context window. The `ingest_runner.py` has a `MAX_CHUNK_CHARS` safety (default: 2000) that force-splits oversized chunks. Lower it if you still hit issues.

**Collection not found on query:**
Make sure you ran `ingest.sh` first. Check that `CHROMA_COLLECTION` matches between ingest and query scripts.

---

## File Structure

```
lobsearch/
├── SKILL.md              # This file (setup + usage)
├── scripts/
│   ├── ingest.sh          # Shell wrapper for ingestion
│   ├── ingest_runner.py   # Python chunking + embedding logic
│   └── query.sh           # Semantic search
└── data/                  # Optional extra docs to index alongside knowledge/
```

---

*Built with claws by [clawSean](https://github.com/clawSean)*
