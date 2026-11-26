# local-models

This repository contains a collection of modelfiles in use by ollama to produce tweaked local models.

## Usage

Create and update a `Modelfile.usage` file, and then use ollama to create the modified model. You'll need to have already downloaded the source model locally. Here's an example:

```bash
ollama pull qwen3.6:latest
ollama create qwen3.6-vscode -f Modelfile.vscode
```

## Models

| Model | Based on | Purpose |
|---|---|---|
| `qwen3.6-vscode` | `qwen3.6:latest` (35B-A3B MoE) | Coding assistant for VS Code / GitHub Copilot Chat |

`Modelfile.vscode` only sets parameters (`num_ctx 32768`, `temperature 0.3`, `top_p 0.9`, `repeat_penalty 1.1`). It deliberately has no `SYSTEM` prompt, because Copilot Chat sends its own system prompt and tool instructions.

## Test machine

- GPU: NVIDIA GeForce RTX 5080 Laptop, 15.9 GiB VRAM (14.7 GiB free at the time of testing)
- CPU: Intel Core Ultra 9 275HX (24 cores)
- RAM: 31.5 GB
- Ollama 0.40.0 on Windows 11, CUDA backend; the Intel integrated GPU is ignored

## Benchmark results

Measured through the Ollama `/api/generate` endpoint with `think=false`, `num_predict=300` and a 32768-token context. The prompt was "Write a Python function that merges overlapping intervals, with a short explanation."

| Model | Generation | Load (cold) | In VRAM |
|---|---|---|---|
| `qwen3.6:latest` (35B-A3B MoE, Q4_K_M, 22.6 GB) | 87.8 tok/s | 27.4 s | 13.0 of 22.6 GB (57%) |
| `qwen3.6:27b-q4_K_M` (dense, 17.4 GB) | 10.7 tok/s | 18.6 s | 13.6 of 19.1 GB (71%) |
| `qwen3.6-vscode` (built from this repo, MoE) | 90.9 tok/s | 26.8 s | 13.0 of 22.6 GB (57%) |

Takeaways:

- **Neither Qwen model fits entirely in 16 GB of VRAM**, so both are partly offloaded to system RAM.
- **The MoE model is about 8x faster than the dense model** despite being the larger download. Only about 3B parameters are active per token, so layers held in system RAM cost little. The dense model has to run its spilled layers on the CPU for every token.
- **The Modelfile's context setting applies without the client passing `num_ctx`**: `ollama ps` showed a 32768 context for `qwen3.6-vscode` on a request that did not set one.
- Rebuilding on the MoE adds almost no disk space, because Ollama reuses the existing weight layers.

## Assumptions and limitations

- Each figure comes from a **single short run** (171 to 300 generated tokens). Differences of a few tok/s, such as 87.8 vs 90.9, are within noise.
- **Prompt-processing speed was not benchmarked reliably.** The prompt was only about 20 tokens, so those numbers are noisy.
- **Long outputs and large contexts were not tested.** Speed is likely lower with a full 32k context, since the KV cache takes VRAM away from the model.
- **Thinking mode was off** for all runs. Qwen 3.6 supports thinking, which spends extra tokens before answering and changes effective response time. A Modelfile cannot switch it off; it is a per-request setting.
- **The Ollama server default context is unclear.** The server is configured with `OLLAMA_CONTEXT_LENGTH=131072`, while its VRAM-based default is 4096. Which applies to a client that sets nothing was not checked. Pinning `num_ctx 32768` in the Modelfile avoids depending on it.
- `OLLAMA_FLASH_ATTENTION` and `OLLAMA_KV_CACHE_TYPE` were left at their defaults (off). Enabling them could reduce KV-cache memory but was not tested.
- Use from VS Code / Copilot Chat has **not been tested** end to end.
- Model quality was not evaluated, only speed and memory placement.
