# Tokenizer — LLM Token Visualizer

A single-file browser tool that visualizes how text is tokenized across **Anthropic**, **OpenAI**, and **DeepSeek** models — with colored token highlighting, token counts, and estimated input costs.

## Quick Start

1. Download or clone this repo.
2. Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge). **No server needed.**
3. Click ⚙️ to enter your API keys (optional — tokenization is fully client-side).
4. Paste text into the textarea and click **Tokenize**.

## Features

| Feature | Detail |
|---|---|
| Providers | Anthropic, OpenAI, DeepSeek |
| Token highlighting | 12-color pastel palette, per-token colored spans |
| Stats | Token count, estimated input cost, tokenizer type, vocab size |
| Responsive | 3-col desktop · 2-col tablet · 1-col mobile |
| Privacy | API keys stored in memory only — never on disk or localStorage |

## Models

**Anthropic**
- `claude-haiku-4-5` — $0.80 / 1M input tokens
- `claude-sonnet-4-6` — $3.00 / 1M input tokens
- `claude-opus-4-6` — $15.00 / 1M input tokens

**OpenAI**
- `gpt-4o` — $2.50 / 1M input tokens
- `gpt-4o-mini` — $0.15 / 1M input tokens
- `gpt-3.5-turbo` — $0.50 / 1M input tokens

**DeepSeek**
- `deepseek-chat` (V3) — $0.27 / 1M input tokens
- `deepseek-reasoner` (R1) — $0.55 / 1M input tokens

## Tokenizers Used

| Provider | Library | Note |
|---|---|---|
| Anthropic | `@anthropic-ai/tokenizer` via jsDelivr | Falls back to tiktoken if CDN unavailable |
| OpenAI | `tiktoken` cl100k_base via esm.sh | Exact tokenization |
| DeepSeek | `tiktoken` cl100k_base via esm.sh | Approximation — labeled in UI |

If any CDN fails, the tool falls back to a word-boundary approximation and shows a warning in that column only.

## Tech

- Vanilla HTML + CSS + JS — no build tools, no npm, no frameworks
- ES Modules (`type="module"`) for CDN imports
- All tokenization runs in the browser — no text is sent to any server
