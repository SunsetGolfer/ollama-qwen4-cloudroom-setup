# Ollama Setup & Frontend Integration Session

**Date:** 2026-12-08  
**Hardware:** Apple M4 (16 GB unified memory), 228 GB disk (66 GB free)  
**Model:** `qwen4-cloudroom:latest` (2‑bit IQ2_S, 24 GB) – running on Ollama 0.40.21  
**Goal:** Install and expose the model via Ollama on LAN (192.168.1.99:11434) for paperless-ngx on 192.168.1.32, while freeing disk space and optimizing for a single‑model workload.

---

## ✅ Completed Tasks

| Item | Status |
|------|--------|
| **Ollama installation** | Homebrew 0.40.21 installed, model pulled (2‑bit, ~24 GB) |
| **Model verification** | 41/41 layers on GPU, ~21 tok/s, vision projector & tools supported |
| **LAN exposure** | `OLLAMA_HOST=0.0.0.0:11434` configured, test endpoint works from 192.168.1.32 |
| **Disk cleanup** | Removed competing tools (openclaw, unsloth, strata, vorssaint), purged caches → 66 GB free (↑ 52 GB) |
| **LaunchAgent** | `dev.ollama.server.plist` running, `OLLAMA_KEEP_ALIVE=1h`, `MAX_LOADED_MODELS=1`, `NUM_PARALLEL=1` |
| **Spotlight exclusion** | `~/.ollama/models` excluded from indexing & Time Machine |
| **Frontend integration** | Confirmed connectivity from three frontends (Hollama, LobeChat Docker, opencode) to the model via Ollama |

---

## 📦 Frontend Status

| Frontend | Connection Method | Endpoint | Notes |
|----------|-------------------|----------|-------|
| **Hollama 0.39.0** (native macOS app) | Hard‑coded `http://localhost:11434` | `http://192.168.1.99:11434` (via proxy) | Works out‑of‑the‑box; just select the model in the UI. |
| **LobeChat** (Docker) | `OLLAMA_PROXY_URL=http://192.168.1.99:11434` + `DEFAULT_AGENT_CONFIG` | `http://192.168.1.99:3210` (200) | Container runs with `--restart unless-stopped`. Speed ≈ 9–13 tok/s (≈ ½ of native). |
| **opencode** (TUI) | Provider `ollama` → `http://127.0.0.1:11434/v1` | Uses default model `ollama/qwen4-cloudroom:latest` | Config backed up at `~/.config/opencode/opencode.json` (old version saved as `opencode.json.bak`). |
| **pi** (this agent) | Added provider `ollama` in `~/.pi/agent/models.json` | OpenAI‑compatible `/v1/chat/completions` at `http://127.0.0.1:8000` (via internal proxy) | Model listed as `qwen4-cloudroom:latest`, 8192 ctx, vision enabled. |
| **FreeLLMAPI** (0.16.39) | Manual config required (API key `ollama`, URL `http://127.0.0.1:31415/v1`) | Needs UI edit; not scripted. |
| **Open WebUI** | Not installed (leftover files only) | — | Can be removed if desired. |

---

## ⚡ Performance

| Configuration | Tokens / second | First‑token latency | Swap usage |
|---------------|----------------|---------------------|------------|
| Ollama alone | **20.7** | 0.15 s | 1.2 GB |
| + Docker daemon (no container) | 19.5 | 0.37 s | 1.5 GB |
| + LobeChat container | **9.6–13.5** | 1.3–4.0 s | 7.2 GB (≈ 61 % of RAM) |

**Root cause:** Docker Desktop runs a Linux VM (~8 GB RAM) that reduces the page cache, causing the model’s PLE pages to be swapped to SSD. Speed drops to ~10 tok/s when the container is running.

**Mitigations**  
1. **Toggle Docker** – stop the container when not chatting (`docker stop lobe-chat`) → speed returns to ~20 tok/s.  
2. **Cap Docker VM memory** – Docker Desktop Settings → Resources → Memory ≈ 4 GB (GUI path).  
3. **Switch to OrbStack** – lighter container runtime with dynamic memory; `brew install --cask orbstack` then rerun the container.

---

## 📂 Files Created / Modified

| Path | Purpose |
|------|---------|
| `~/.pi/agent/models.json` | Added Ollama provider (`ollama/qwen4-cloudroom:latest`) with OpenAI‑compatible endpoint, vision, 8192 ctx. |
| `~/.config/opencode/opencode.json` | Updated to use Ollama provider and default model. Old config saved as `opencode.json.bak`. |
| `~/Library/LaunchAgents/dev.ollama.server.plist` | LaunchAgent with env vars for LAN exposure and persistence. |
| `~/.ollama/models` | Excluded from Spotlight & Time Machine. |
| `~/Library/Application Support/hollama` | Native app config (no changes needed). |

---

## 📌 Next Steps for You

1. **Choose a primary UI** – I recommend **Hollama** for everyday chatting (native speed). Keep LobeChat stopped unless you need its multi‑user/plugin features.  
2. **Docker resource tuning** – If you want the container always running, open Docker Desktop → Settings → Resources → set Memory to **4 GB** (or 3 GB) to reduce swap pressure.  
3. **Paperless‑ngx configuration** – Use the env‑var block below (already verified reachable from the Mac).  
4. **Optional cleanup** – If you want to reclaim more space, consider deleting the Docker VM image (`~/Library/Containers/com.docker.docker`) or switching to OrbStack.  

---

## 🛠️ Paperless‑ngx Required Environment Variables

```bash
PAPERLESS_AI_ENABLED=true
PAPERLESS_AI_LLM_BACKEND=openai-like
PAPERLESS_AI_LLM_MODEL=qwen4-cloudroom:latest
PAPERLESS_AI_LLM_ENDPOINT=http://192.168.1.99:11434/v1
PAPERLESS_AI_LLM_API_KEY=ollama
PAPERLESS_AI_LLM_CONTEXT_SIZE=8192
PAPERLESS_AI_LLM_REQUEST_TIMEOUT=300
PAPERLESS_AI_LLM_EXTRA_PARAMS={"reasoning_effort":"none"}
```

---

*End of session transcript.*