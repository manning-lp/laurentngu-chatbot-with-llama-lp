# CLAUDE.md - AI Assistant Guide

## Project Overview

Educational chatbot project (Manning liveProject) demonstrating how to build an interactive chatbot powered by **Meta's Llama-3.1-8B-Instruct** model. It covers local LLM deployment via llama.cpp and WasmEdge, multiple client interfaces (Python, curl, LobeChat UI), and uses an OpenAI-compatible API format.

## Repository Structure

```
.
├── server_llama.cpp           # llama.cpp server startup script
├── webservice5.py             # Python client: single API request
├── webservice6.py             # Python client: streaming/continuation loop
├── webservice5.sh             # curl-based HTTP client
├── conversation3.sh           # WasmEdge CLI chat (prompt continuation)
├── conversation4.sh           # WasmEdge interactive chat
├── URL_model_LLMA.txt         # Hugging Face model download URL
├── prompt_generate_one_answer.txt  # WasmEdge command template
├── README.md                  # Project description
└── *.png                      # Documentation screenshots
```

## Architecture

```
Clients (Python / curl / LobeChat UI on :3010)
        │
        ▼
llama.cpp HTTP Server (:8080)
  POST /v1/chat/completions    ← OpenAI-compatible API
        │
        ▼
Meta-Llama-3.1-8B-Instruct-Q5_K_M.gguf

Alternative path: WasmEdge runtime → llama-simple.wasm / llama-chat.wasm
```

## Key Files

| File | Purpose |
|------|---------|
| `server_llama.cpp` | Launches llama.cpp inference server (ctx=2048, 20 GPU layers, host 0.0.0.0:8080) |
| `webservice5.py` | Single-shot chat completion client (max_tokens=5000, temp=0.5) |
| `webservice6.py` | Streaming client that loops until `finish_reason != "length"` (max_tokens=1024) |
| `webservice5.sh` | Equivalent of webservice5.py using curl |
| `conversation3.sh` | WasmEdge with structured Llama-3 prompt tokens |
| `conversation4.sh` | WasmEdge interactive chat (300 token limit) |

## Running the Project

### Prerequisites

1. Download the model: `Meta-Llama-3.1-8B-Instruct-Q5_K_M.gguf` from Hugging Face (URL in `URL_model_LLMA.txt`)
2. Install [llama.cpp](https://github.com/ggerganov/llama.cpp) (for server mode)
3. Install [WasmEdge](https://wasmedge.org/) (for WASM mode, optional)
4. Python 3 with `requests` library (for Python clients)

### Start the Server

```bash
bash server_llama.cpp
```

This starts the llama.cpp inference server on `http://0.0.0.0:8080`.

### Client Usage

```bash
# Python - single request
python webservice5.py

# Python - streaming/continuation
python webservice6.py

# curl
bash webservice5.sh

# WasmEdge CLI (no server needed)
bash conversation3.sh   # scripted
bash conversation4.sh   # interactive
```

## API Contract

All clients use the OpenAI-compatible chat completion format:

```
POST http://localhost:8080/v1/chat/completions
Content-Type: application/json

{
  "model": "Meta-Llama-3.1-8B-Instruct-Q5_K_M.gguf",
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."}
  ],
  "max_tokens": 1024,
  "temperature": 0.5
}
```

## Hardcoded Configuration

| Parameter | Value | Location |
|-----------|-------|----------|
| API endpoint | `http://localhost:8080/v1/chat/completions` | Python & shell clients |
| Model name | `Meta-Llama-3.1-8B-Instruct-Q5_K_M.gguf` | All clients |
| Temperature | `0.5` | All clients |
| Context size | `2048` | server_llama.cpp |
| GPU layers | `20` | server_llama.cpp |
| Server port | `8080` | server_llama.cpp |
| LobeChat port | `3010` | External UI |

## Code Conventions

- **No package manager or build system** — scripts are run directly with `bash` or `python`
- **No test framework** — validation is manual via screenshots and expected output
- **No `.env` or config files** — all configuration is hardcoded in scripts
- **OpenAI-compatible API** — all clients follow the `/v1/chat/completions` contract
- **System prompt persona** — "You are a very successful entrepreneur..." used across scripts
- **Python style**: uses `requests` library, `json` for serialization, `print()` for output
- **Shell style**: curl with heredoc JSON payloads, WasmEdge with `--nn-preload` flags
- **Flat structure** — all source files live at the repository root

## Development Notes

- The `server_llama.cpp` file contains an absolute path (`/home/lnguyen/llama.cpp/build/bin/llama-server`) that must be updated to match the local llama.cpp installation
- Model file (~3GB+) is not in the repo; it must be downloaded separately
- No error handling or retry logic in clients — assumes the server is running and reachable
- `webservice6.py` includes a 0.1s delay between requests to avoid overloading the server
