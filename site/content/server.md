# Serve a model on localhost

After the [install](./download.html), give `llama-blood-server` one GGUF path. Every client talks to the model you loaded.

## Start the server

```sh
./llama-blood-server models/l32-3b-q4_0.gguf
```

Leave it running. In another terminal, check the queue and send a streaming request.

```sh
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"In one sentence, what does mmap do?"}],"stream":true}'
```

## OpenAI SDK

With the `openai` Python package installed, include `/v1` in the base URL. The server accepts a placeholder key.

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local")
for chunk in client.chat.completions.create(
    model="local", stream=True,
    messages=[{"role": "user", "content": "In one sentence, what does mmap do?"}]
):
    for choice in chunk.choices:
        print(choice.delta.content or "", end="", flush=True)
```

## Anthropic SDK

With the `anthropic` Python package installed, use the server root.

```python
from anthropic import Anthropic

client = Anthropic(base_url="http://127.0.0.1:8080", api_key="local")
reply = client.messages.create(
    model="local", max_tokens=256,
    messages=[{"role": "user", "content": "In one sentence, what does mmap do?"}]
)
print(reply.content[0].text)
```

## Claude Code

Stop the previous server first. Claude Code’s opening prompt can exceed the default context. This example gives one request more room. The download script fetches about 8.5 GB, including other test models.

```sh
bash tests/fetch_models_v2.sh
./llama-blood-server models/qwen3-4b-q4_k_m.gguf \
  --ctx 40960 --tail 4096 --agents 1 --no-think
```

In a second terminal, run the installed Claude Code client.

```sh
ANTHROPIC_BASE_URL=http://127.0.0.1:8080 ANTHROPIC_API_KEY=local claude --model local
```

We verified that Claude Code connects and gets a reply from Qwen3 4B. That test says little about the quality of its edits. Review them before applying them.

## Batch requests over HTTP

Put shared instructions and files first. Send the questions together. An idle server waits 5 ms to collect requests (`--join-ms`, or `0` to disable). It compares tokens from the start and leaves at least one token private per request.

To batch together, each request must have at most 256 tokens after the shared part, and those tokens must fit in the configured tail. A late arrival also needs a free slot and an exact match for the running group’s entire shared prefix. If a request started alone, that prefix can include almost all of its question.

## Save the prompt cache

Stop the first server before reusing its port.

The KV cache holds the model’s memory of earlier tokens. To reuse it after a restart, start the server with a private cache directory.

```sh
./llama-blood-server models/l32-3b-q4_0.gguf \
  --kv-cache-dir ~/.cache/llama-blood-kv --kv-cache-size 20
```

Resend the full prompt. The server restores complete blocks of 256 shared tokens for the same model file. Change a token and reuse stops at the block containing the edit. The server recomputes missing or damaged blocks.

The default limit is 20 GB. The server evicts the least recently used files first and normally leaves 10 GB free. Cached values can reveal prompt contents. Stop the server and remove the dedicated cache directory to clear them.

## Server flags

| Flag | Default | Meaning |
| --- | --- | --- |
| `--port` | 8080 | Set to 0 to pick a free port. |
| `--ctx` | 8192 | Maximum input tokens per request. The model’s declared context can lower this limit. |
| `--tail` | 1024 | Private cache slots per request. A longer private prompt leaves less space for the reply. |
| `--agents` | 16 | Allow 1 to 16 requests to run together. |
| `--join-ms` | 5 | How long an idle engine waits to collect requests for the first batch; 0 disables. |
| `--chat-template` | Detect from GGUF | Choose a template by name. A template alone can’t add a model architecture. |
| `--no-think` | Off | Skip Qwen3’s thinking preamble. |
| `--allow-origin` | None | Repeat for each browser origin you trust. |
| `--kv-cache-dir` | Off | Enable the disk cache in this directory. |
| `--kv-cache-size` | 20 | Limit cache size in decimal GB. |

## Routes

| Method and path | Result |
| --- | --- |
| `POST /v1/chat/completions` | OpenAI chat, streamed or complete, with tool calls |
| `POST /v1/messages` | Anthropic messages, streamed or complete, with tool calls |
| `POST /v1/messages/count_tokens` | Input token count for an Anthropic request |
| `GET /v1/models` | The loaded model |
| `GET /health` | Status, active requests, queued requests, and step count |

## Limits

- A private ending of P tokens leaves at most `tail - P + 1` output tokens. The final token needs no cache slot. The request’s own output limit can stop it earlier.
- A reply also stops at the model’s trained context length. A prompt that fills it gets HTTP 400.
- Send text only. Images return HTTP 400. For OpenAI, `tool_choice` accepts `"auto"`, `"none"`, `"required"`, and `{"type":"function","function":{"name":"..."}}`; invalid values, unknown tool names, and `"required"` without tools get HTTP 400. For Anthropic, use `"tool_choice": {"type":"none"}` to disable tools. Selection is otherwise left to the model.
- Validation errors return 4xx before streaming. Check the response body even on HTTP 200: a GPU error after streaming starts arrives as an `event: error` SSE event (and an error object in non-streaming JSON).

## Local access

The server listens on `127.0.0.1` and accepts any API key. Other local processes can call it. It checks the Host header, rejects unlisted browser origins and requires JSON for POST requests. The body limit is 16 MiB.

[Inspect the CLI and verification checks](./cli.html#check-the-executables).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| HTTP 403 | Use `127.0.0.1` or `localhost` with the listening port. For browser requests, allow the exact origin. |
| HTTP 415 | Set `Content-Type: application/json`. |
| Prompt too long | Shorten the input or raise `--ctx` within the model’s limit. |
| Reply ends with `length` or `max_tokens` | Check the request limit and `--tail`. Raising the tail costs memory per agent. |
| A second request waits | Check `/health`. Compare the first tokens of both prompts and send them together. Long private histories can force separate batches. |

[Open an issue](https://github.com/Heman10x-NGU/llama.blood/issues) or [read the server source](https://github.com/Heman10x-NGU/llama.blood/tree/main/server).
