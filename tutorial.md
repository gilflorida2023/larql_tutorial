# LarQL: Query a Local LLM Like a Database

Query neural network weights like a graph database — no GPU required.

---

## Prerequisites

```bash
ollama --version
larql --version
```

---

## 1. Pull the model

```bash
ollama pull gemma3:4b
```

Verify:

```bash
ollama list
```

---

## 2. Find the GGUF file path

Ollama stores models as blobs. Read the manifest to find which blob is
the actual model weights:

```bash
cat /usr/share/ollama/.ollama/models/manifests/registry.ollama.ai/library/gemma3/4b
```

Look for the layer with `"mediaType": "application/vnd.ollama.image.model"`.
Its digest is `sha256:<hash>`. The file is at:

```bash
ls -lh /usr/share/ollama/.ollama/models/blobs/sha256-*
```

Set a variable for later:

```bash
GGUF=/usr/share/ollama/.ollama/models/blobs/sha256-aeda25e63ebd698fab8638ffb778e68bed908b960d39d0becc650fa981609d25
```

---

## 3. Get a vindex

A vindex enables knowledge-graph queries (DESCRIBE, WALK, SELECT),
inference (INFER), and knowledge editing (INSERT). Two options:

### Option A — Download pre-computed vindex (recommended)

Downloads a complete vindex from HuggingFace — metadata, gate vectors,
embeddings, AND quantized attention/FFN weights. No conversion needed.

```bash
if [ -d "/home/first/gemma3-4b.vindex" ]; then
  echo "Vindex already exists — skipping download"
else
  mkdir -p /home/first/gemma3-4b.vindex && cd /home/first/gemma3-4b.vindex
  for f in \
    index.json tokenizer.json feature_labels.json down_meta.bin \
    embeddings.bin gate_vectors.bin \
    attn_weights_q4k.bin attn_weights_q4k_manifest.json \
    interleaved_q4k.bin interleaved_q4k_manifest.json \
    lm_head_q4.bin norms.bin weight_manifest.json; do
    echo "Downloading $f..."
    curl -L -o "$f" "https://huggingface.co/chrishayuk/gemma-3-4b-it-vindex/resolve/main/$f"
  done
fi
```

All 13 files (~6.9 GB) — browse plus inference in one pass.

### Option B — Create from GGUF (for powerful machines)

Only needed if you want a custom extraction. Requires 32+ GB RAM.

```bash
cp /home/first/gemma3-4b.vindex/tokenizer.json ~/
larql convert gguf-to-vindex ~/gemma3-4b.gguf \
  -o ~/gemma3-4b.vindex \
  --level browse \
  --f16
```

(If you don't have a GGUF copy yet: `cp "$GGUF" ~/gemma3-4b.gguf`)

---

## 4. Query knowledge with larql (REPL)

```bash
larql repl
```

Connect:

```lql
USE "/home/first/gemma3-4b.vindex";
STATS;
```

DESCRIBE — what the model knows about an entity:

```lql
DESCRIBE "France";
```

Shows edges grouped by layer band (syntax, knowledge, output).

Variants:

```lql
DESCRIBE "France" BRIEF;
DESCRIBE "France" RAW;
DESCRIBE "Mozart" AT LAYER 26;
```

WALK — feature scan for a prompt (no attention):

```lql
WALK "The capital of France is" TOP 10;
```

SELECT — SQL-style edge queries:

```lql
SELECT entity, target FROM EDGES WHERE relation = "capital" LIMIT 10;
```

INFER — full inference with attention:

```lql
INFER "What is the capital of France?" TOP 5;
```

---

## 5. One-shot LQL (no REPL)

```bash
larql lql 'USE "/home/first/gemma3-4b.vindex"; DESCRIBE "France";'
```

---

## 6. Chat with the model (Ollama)

```bash
ollama run gemma3:4b
```

Or one-shot:

```bash
ollama run gemma3:4b "What is the capital of France?"
```

---

## 7. Edit knowledge

```lql
INSERT INTO EDGES (entity, relation, target)
    VALUES ("John Coyle", "lives-in", "Colchester");
DESCRIBE "John Coyle";
```

Edits go into a patch overlay — base files are never modified.

---

## 8. Full inference (INFER)

If you used **Option A** in step 3, inference already works — the
download includes Q4_K attention and FFN weights.

```bash
larql repl
  > USE "/home/first/gemma3-4b.vindex";
  > INFER "What is the capital of France?" TOP 5;
```

Or one-shot:

```bash
larql lql 'USE "/home/first/gemma3-4b.vindex"; INFER "What is the capital of France?" TOP 5;'
```

The GGUF conversion route (`--level inference`) is only needed for
custom extraction (requires 32+ GB RAM, 30-60 minutes).

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `vindex not found: <name>` | USE needs a filesystem path | Use an absolute path: `USE "/home/first/gemma3-4b.vindex"` |
| `no backend loaded` | No vindex connected | Run `USE "<path>"` first |
| `tokenizer.json not found` | Missing tokenizer next to GGUF | Copy `tokenizer.json` to the same directory as the GGUF file |
| `k-quant weights not found` | Missing weight files | Run the download script in Step 3 Option A again |
| GGUF conversion is very slow | Dequantizing to f32 exceeds RAM | Use Option A (download) instead |

---

## Key files

| Path | Contents |
|------|----------|
| `~/gemma3-4b.vindex/` | Full vindex (DESCRIBE, WALK, INFER, INSERT) |
| `~/gemma3-4b.gguf` | GGUF file (copy from Ollama) |
| `/usr/share/ollama/.ollama/models/blobs/sha256-*` | Ollama's GGUF blobs |
| `/usr/share/ollama/.ollama/models/manifests/` | Ollama manifests |
| `/home/first/.cache/larql/local/` | LarQL local cache |

---

## Quick reference

```bash
# Knowledge browse (instant)
larql repl
  > USE "/home/first/gemma3-4b.vindex";
  > DESCRIBE "France";

# Inference (runs locally, no Ollama needed)
larql lql 'USE "/home/first/gemma3-4b.vindex"; INFER "What is 2+2?" TOP 5;'

# Chat (always works, uses Ollama)
ollama run gemma3:4b "What is the capital of France?"

# Knowledge editing
larql lql 'USE "/home/first/gemma3-4b.vindex"; INSERT INTO EDGES (entity, relation, target) VALUES ("France", "capital", "Paris");'
```

---

## Addendum: Larger models

Three paths to a larger vindex. The Gemma 4 26B expert-server is INFER-only
(no DESCRIBE/WALK). Granite 4.1 8B is a complete vindex with both
DESCRIBE and INFER. And the Gemma 3 4B full vindex is the original
tutorial model — already downloaded if you followed steps 1-3.

| Model | Type | DESCRIBE | INFER | Size |
|-------|------|----------|-------|------|
| Gemma 3 4B (tutorial) | Dense | Yes | Yes | ~6.9 GB |
| Granite 4.1 8B | Dense | Yes | Yes | ~? GB |
| Gemma 4 26B A4B MoE | MoE | No | Yes | ~15.2 GB |

Note: `larql pull hf://<repo>` skips Xet-stored files on HuggingFace
(files report 0 bytes via the API). The curl commands below download
every file directly and work around this.

---

### Option 1: Granite 4.1 8B (complete vindex, DESCRIBE + INFER)

```bash
if [ -d "/home/first/granite-4.1-8b.vindex" ]; then
  echo "Vindex already exists — skipping download"
else
  mkdir -p /home/first/granite-4.1-8b.vindex && cd /home/first/granite-4.1-8b.vindex
  for f in \
    index.json tokenizer.json tokenizer_config.json generation_config.json \
    chat_template.jinja special_tokens_map.json \
    weight_manifest.json \
    gate_vectors.bin embeddings.bin down_meta.bin norms.bin \
    attn_weights_kquant.bin attn_weights_kquant_manifest.json \
    interleaved_kquant.bin interleaved_kquant_manifest.json \
    lm_head_kquant.bin; do
    echo "Downloading $f..."
    curl -L -o "$f" "https://huggingface.co/chrishayuk/granite-4.1-8b-q4k-vindex/resolve/main/$f"
  done
fi
```

Use it:

```bash
larql lql 'USE "/home/first/granite-4.1-8b.vindex"; STATS;'
larql lql 'USE "/home/first/granite-4.1-8b.vindex"; DESCRIBE "Einstein" BRIEF;'
larql lql 'USE "/home/first/granite-4.1-8b.vindex"; INFER "What is the capital of France?" TOP 5;'
```

---

### Option 2: Gemma 4 26B A4B MoE (INFER only — no DESCRIBE/WALK)

This vindex contains the full inference stack (attention weights, norms,
all 30 MoE layer weights) but **not** the gate vectors needed for
knowledge-graph queries. DESCRIBE and WALK return no edges.

```bash
if [ -d "/home/first/gemma4-26b.vindex" ]; then
  echo "Vindex already exists — skipping download"
else
  mkdir -p /home/first/gemma4-26b.vindex && cd /home/first/gemma4-26b.vindex

  # Get the cached files if pull already ran
  HF_CACHE="$HOME/.cache/huggingface/hub/models--chrishayuk--gemma-4-26b-a4b-it-vindex-expert-server/snapshots/de60940317a2ec288a6fe0fb5a977ae4e8e923fe"
  if [ -f "$HF_CACHE/index.json" ]; then
    cp -a "$HF_CACHE"/* . 2>/dev/null
  fi

  # Top-level files
  for f in \
    index.json tokenizer.json \
    interleaved_q4k.bin interleaved_q4k_manifest.json \
    norms.bin weight_manifest.json; do
    if [ ! -f "$f" ]; then
      echo "Downloading $f..."
      curl -L -o "$f" "https://huggingface.co/chrishayuk/gemma-4-26b-a4b-it-vindex-expert-server/resolve/main/$f"
    fi
  done

  # Layer weight files (30 layers, ~441 MB each)
  mkdir -p layers
  for i in $(seq -w 0 29); do
    f="layers/layer_${i}.weights"
    if [ ! -f "$f" ]; then
      echo "Downloading $f..."
      curl -L -o "$f" "https://huggingface.co/chrishayuk/gemma-4-26b-a4b-it-vindex-expert-server/resolve/main/$f"
    fi
  done
fi
```

Use it (INFER only):

```bash
larql lql 'USE "/home/first/gemma4-26b.vindex"; STATS;'
larql lql 'USE "/home/first/gemma4-26b.vindex"; INFER "What is 1+2*3?" TOP 5;'

# These will return no edges (INFER-only vindex):
larql lql 'USE "/home/first/gemma4-26b.vindex"; DESCRIBE "France" BRIEF;'
```

Validate:

```bash
# Should show 30 layers, 63.4K features, no relation clusters
larql lql 'USE "/home/first/gemma4-26b.vindex"; STATS;'
# Should complete a forward pass
larql lql 'USE "/home/first/gemma4-26b.vindex"; INFER "What is 2+2?" TOP 3;'
```
