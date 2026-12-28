# SynaxMagicZIP (SMZ)

**Ultra-Compact Synaptic Associative Memory, 64-Byte Hybrid Vector RAG & Smart Task Router (`< 1.2 GB RAM`)**

![SynaxMagicZIP (SMZ) Architecture](docs/synax_magic_zip_arch.jpg)

## Overview

**SynaxMagicZIP (SMZ)** is a lightweight, pure-Python memory and routing layer built for small sovereign language models (`synax-strata-mini`, `qwen2.5:1.5b`, or any OpenAI-compatible backend). Instead of storing raw repetitive text or running heavy external embedding servers, SMZ combines:

1. **Content-Addressable Deduplication + `zlib` L9 Compression** (`synaptic_memory.py`):
   - Turkish-aware text folding (`fold_tr`) + SHA-256 deduplication ensures identical concepts are never stored twice.
   - Repeated facts strengthen Hebbian weights (`strength`) instead of duplicating storage.
   - Engram payloads are compressed with `zlib` level 9 inside a single `.json.gz` store.
2. **64-Byte Quantized Hybrid Vector RAG (`compute_quantized_vector`)**:
   - Deterministic 64-dimensional L2-normalized feature hashing over word unigrams, bigrams, and 3-char subwords, quantized to `int8` base64 (`64 bytes` per engram, `0 MB` extra model RAM).
   - `recall()` fuses sparse BM25/IDF + 64-dim cosine similarity + Hebbian `strength` + 1-hop synaptic spreading activation.
3. **Sequential & Document Chaining**:
   - `encode_sequence()` links ordered lines (`Line 1 <-> Line 2 ...`) for step-by-step associative recall.
   - `encode_document()` splits long documents into overlapping chunks (`chunk_size=360`, `overlap=60`) and wires adjacent chunks.
4. **Smart Task Router (`server.py` — `classify_task_intent`)**:
   - Routes queries into `code` (`temp=0.2`), `analysis` (`temp=0.25`), `visual` (`temp=0.45`), or `general` (`temp=0.4`) and injects `[SYNAX_TASK_ROUTER]` + `[SYNAX_SYNAPTIC_MEMORY]` context automatically.

## Quick Start

```bash
# Run unit tests
python3 -m unittest tests/test_synaptic_memory.py -v

# Start OpenAI-compatible gateway
export SYNAX_LLM_API_KEY="your-secret-key"
export SYNAX_SYNAPTIC_DB="./synaptic_memory.json.gz"
python3 server.py
```

## HTTP Endpoints

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Gateway health, uptime, and capabilities |
| `GET` | `/v1/models` | Available models (`synax-core`, `synax-strata-mini`) |
| `GET` | `/v1/memory/stats` | Engram count, synapse edges, raw vs. compressed bytes |
| `POST` | `/v1/memory/encode` | Store a single engram (`text`) or ordered sequence (`lines`) |
| `POST` | `/v1/memory/ingest` | Chunk and index a long document (`text`, `title`) |
| `POST` | `/v1/memory/recall` | Hybrid vector + spreading-activation associative recall |
| `POST` | `/v1/chat/completions` | OpenAI-compatible chat with automatic SMZ memory injection |

## Related

- Public Agent Skills Pack: [ofaemd-creator/synax-skills](https://github.com/ofaemd-creator/synax-skills)
- Core Platform: [ofaemd-creator/synax](https://github.com/ofaemd-creator/synax)
