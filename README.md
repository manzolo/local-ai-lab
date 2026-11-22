# 🧠 Local AI Lab

**The hub of [manzolo](https://github.com/manzolo)'s self-hosted AI projects** — LLM, voice, vision and documents. Everything runs locally, everything speaks the same conventions, and the pieces can be wired together like LEGO bricks.

> Browse the whole family on GitHub: [`topic:local-ai`](https://github.com/search?q=user%3Amanzolo+topic%3Alocal-ai&type=repositories)

## The big picture

```mermaid
flowchart LR
    subgraph core["🫀 Core LLM runtime"]
        OLLAMA["ollama-docker<br/>(Ollama + Open WebUI)"]
    end

    subgraph apps["🤖 Apps & agents"]
        AGENTS[ollama-agents]
        ACTIONS[ollama-actions]
        CORE["local-ai-core<br/>(one API + web UI: search,<br/>ask with citations, documents)"]
        OLLAPDF[ollapdf]
        TEXTCONV[text-converter]
        MEMVID[memvid-docker]
    end

    subgraph voice["🗣️ Voice"]
        STT["ai-voice-stt / openai-whisper-docker<br/>whisper-audio-transcriber"]
        TTS["ai-voice-tts / bark-tts-server<br/>bark-docker / myshell-openvoice-docker"]
        VOICEMISC["ai-voice-offline / poetry-voice<br/>uvr-docker"]
    end

    subgraph vision["👁️ Vision & documents"]
        FOOOCUS[fooocus-docker]
        OCR[dots.ocr-docker]
        PDF2TEXT[pdf2text-converter]
    end

    AGENTS -->|OLLAMA_HOST| OLLAMA
    ACTIONS -->|OLLAMA_HOST| OLLAMA
    OLLAPDF -->|OLLAMA_HOST| OLLAMA
    CORE -->|OLLAMA_HOST| OLLAMA
    TEXTCONV -->|OLLAMA_HOST| OLLAMA
    MEMVID -->|OLLAMA_HOST| OLLAMA
    STT -->|"text"| AGENTS
    AGENTS -->|"text"| TTS
    OCR -->|"markdown"| OLLAPDF
```

## The family

### 🫀 Core LLM runtime

| Repo | What it does |
|---|---|
| [ollama-docker](https://github.com/manzolo/ollama-docker) | Ollama + Open WebUI with NVIDIA support. **Owns the shared `local-ai-net` network** — start this first. |

### 🤖 Apps & agents

| Repo | What it does |
|---|---|
| [ollama-agents](https://github.com/manzolo/ollama-agents) | Modular AI agent architecture on top of Ollama |
| [ollama-actions](https://github.com/manzolo/ollama-actions) | LLM agent that calls real services (tool use / function calling) |
| [local-ai-core](https://github.com/manzolo/local-ai-core) | Local AI services behind **one API and one web page**: semantic search over your notes, answers with checked citations, PDFs and scans → Markdown (Docling); more services as compose profiles |
| [ollapdf](https://github.com/manzolo/ollapdf) | A **chat** over a folder of PDFs (Streamlit + LangChain + FAISS), OCR through dots.ocr: a compact example of that stack |
| [text-converter](https://github.com/manzolo/text-converter) | Text transformation service backed by a local LLM |
| [memvid-docker](https://github.com/manzolo/memvid-docker) | Memvid semantic memory, dockerized |
| [mcp-lab](https://github.com/manzolo/mcp-lab) | Learn the Model Context Protocol with local models |
| [ollama-model-train-guide](https://github.com/manzolo/ollama-model-train-guide) | Guide to fine-tuning models for Ollama |

Archived: [PDF-Chatbot-Ollama-Langchain-Docker](https://github.com/manzolo/PDF-Chatbot-Ollama-Langchain-Docker), replaced by local-ai-core.

### 🗣️ Voice

| Repo | What it does |
|---|---|
| [ai-voice-stt](https://github.com/manzolo/ai-voice-stt) | Speech-to-text service with web UI |
| [ai-voice-tts](https://github.com/manzolo/ai-voice-tts) | GPU-accelerated multilingual TTS (Coqui XTTS v2) |
| [ai-voice-offline](https://github.com/manzolo/ai-voice-offline) | Fully offline voice toolkit |
| [openai-whisper-docker](https://github.com/manzolo/openai-whisper-docker) | Whisper transcription, dockerized |
| [whisper-audio-transcriber](https://github.com/manzolo/whisper-audio-transcriber) | CLI audio transcription with Whisper |
| [bark-tts-server](https://github.com/manzolo/bark-tts-server) | Bark TTS as a FastAPI service |
| [bark-docker](https://github.com/manzolo/bark-docker) | Bark TTS, dockerized |
| [myshell-openvoice-docker](https://github.com/manzolo/myshell-openvoice-docker) | OpenVoice voice cloning, dockerized |
| [poetry-voice](https://github.com/manzolo/poetry-voice) | Poetry generation + speech synthesis |
| [uvr-docker](https://github.com/manzolo/uvr-docker) | Ultimate Vocal Remover (audio source separation) |

### 👁️ Vision & documents

| Repo | What it does |
|---|---|
| [fooocus-docker](https://github.com/manzolo/fooocus-docker) | Fooocus image generation (Stable Diffusion) |
| [dots.ocr-docker](https://github.com/manzolo/dots.ocr-docker) | dots.ocr document OCR with a local VLM |
| [pdf2text-converter](https://github.com/manzolo/pdf2text-converter) | PDF → text extraction service |

### 🌉 Bridges to the homelab family

AI meets the [qlab / homelab](https://github.com/manzolo/qlab) side of the house:

| Repo | What it does |
|---|---|
| [qemu-lab-generator](https://github.com/manzolo/qemu-lab-generator) | LLM-generated QEMU lab environments |
| [qemu-storage-lab](https://github.com/manzolo/qemu-storage-lab) | AI-assisted QEMU storage experiments |

## Conventions

Every project in the family follows the same rules, so they compose without glue code.

### 1. One shared network: `local-ai-net`

[ollama-docker](https://github.com/manzolo/ollama-docker) creates the shared Docker network `local-ai-net`. Every other stack can join it via its `docker-compose.local-ai.yml` override:

```bash
# 1. Start the core (creates local-ai-net and the `ollama` container)
cd ollama-docker && docker compose up -d

# 2. Start any consumer attached to the shared network
cd ../ollapdf && docker compose -f docker-compose.yml -f docker-compose.local-ai.yml up -d
```

If you want the network without running the core stack:

```bash
docker network create local-ai-net
```

### 2. One way to find the LLM: `OLLAMA_HOST`

| From | Endpoint |
|---|---|
| Inside `local-ai-net` | `http://ollama:11434` |
| From the host | `http://localhost:11434` |

Consumers read `OLLAMA_HOST` from the environment and default to `http://ollama:11434`. No hardcoded gateway IPs.

### 3. Standalone first

Every repo keeps working on its own: the base `docker-compose.yml` never depends on the shared network. The `docker-compose.local-ai.yml` override is **opt-in** — add it only when you want the repo to join the family network.

### 4. Common environment variables

| Variable | Meaning | Default |
|---|---|---|
| `OLLAMA_HOST` | Base URL of the Ollama API | `http://ollama:11434` |
| `OLLAMA_MODEL` | Model to use | repo-specific |

## Example pipelines

Some combinations that work out of the box once everything is on `local-ai-net`:

- 🎙️ **Voice assistant**: `ai-voice-stt` → `ollama-agents` → `ai-voice-tts`
- 📄 **Document Q&A**: `dots.ocr-docker` → `ollapdf` (RAG) → answers in Open WebUI
- 📚 **Ask your PDFs**: `local-ai-core` alone: documents → library → answers that cite the document they come from
- ✍️ **Poetry reading**: `ollama-docker` (generation) → `poetry-voice` (synthesis)

---

*Part of manzolo's repo families, alongside [qlab](https://github.com/manzolo/qlab) (homelab plugins) and the [edu-simulators](https://github.com/search?q=user%3Amanzolo+topic%3Aedu-simulator&type=repositories).*
