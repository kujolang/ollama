# Ollama for Kujo

[![Version](https://img.shields.io/badge/version-0.1.11-black)](https://github.com/kujolang/ollama/releases/tag/v0.1.11)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Native Ollama support for Kujo, with an optional normalized Kujo AI SDK integration.

## Install

The current source requires Kujo 1.6.0 or later. The commands below install the published release.

An operated public package registry is not available yet, so this release is installed from its immutable GitHub tag:

```sh
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/ollama@v0.1.11 \
  --alias ollama
kujo run /path/to/kennel/kennel.kujo -- install
```

The `[registry]` URLs in `kennel.toml` are intentionally empty until a public registry service is operated. Do not use `kennel add ollama` yet. Kujo automatically discovers installed roots from the nearest `kennel.lock`; see `scripts/verify_installed_package.sh` for the clean-room installation proof.

## 30-second quick start

```kujo
from ollama import chat

response := chat({
    "model": "some-installed-model",
    "messages": [
        {"role": "user", "content": "Hello!"}
    ]
})

print(response["data"]["message"]["content"])
```

Use an installed model name.

## Native API

create_client, chat, generate, embed, embeddings, list_models, running_models, show_model, pull, push, create_model, copy_model, delete_model, and version map to native Ollama API endpoints. Native results retain Ollama response data, including messages, tool calls, done, done_reason, counts, timings, and model metadata.

Use create_client with host, timeout, api_key, and transport options. HTTP is enabled for localhost and 127.0.0.1 unless disabled in client configuration. Remote endpoints require HTTPS. Native requests cap the response body at 8 MiB and disable redirects.

## AI SDK integration

ollama_provider({"model": "..."}) supplies an explicit ai-sdk-provider-driver 1.0.0 descriptor. It encodes Kujo messages for /api/chat and /api/embed, decodes native NDJSON, maps tool calls and usage, and leaves transport policy, retries, redaction, and final normalized contracts to AI SDK core.

Use ollama_provider for normalized workflows. Use the native API for model lifecycle, thinking controls, structured output, provider metadata, and other Ollama-specific behavior. The optional ollama_openai_compatible_provider targets /v1 and is not the primary implementation.

## Streaming, tools, structured output, embeddings

Native chat streaming uses newline-delimited JSON. `client_chat_stream` returns `events`, `output_text`, and `final` after the terminal `done` frame. Native calls that return a single JSON object default to `stream: false` for streaming-capable operations. Supply tools through `tools`, JSON or JSON Schema through `format`, thinking controls through `think`, and embedding inputs through `input`. The optional compatibility adapter continues to use SSE at `/v1`. [Ollama chat API](https://docs.ollama.com/api/chat)

## Authentication and security

Both native and SDK clients send bearer authentication only to the official `https://ollama.com` origin. The official origin reads `OLLAMA_API_KEY` when the caller supplies no explicit key. Local and custom HTTPS gateways remain unauthenticated. [Ollama authentication](https://docs.ollama.com/api/authentication)

## Testing and documentation

    bash scripts/release_quality_gate.sh

The default gate is offline and uses deterministic transports/fixtures. Optional live validation is separate and does not download or delete user resources.

See [the package documentation](docs/) for implementation reports and provider-package evidence.
