# MEMORY.md — Tokenizer Tool Build Log

## Status: COMPLETE ✓

---

## What Was Built

### Steps 1–2: Scaffold + Settings Modal
- `index.html` created with full HTML/CSS/JS in one file.
- Top bar with app title and ⚙️ settings button.
- Settings modal: three password inputs (Anthropic, OpenAI, DeepSeek API keys).
- Keys stored in a plain JS object (`apiKeys`) in memory — never in localStorage.
- Modal closes on Escape key, backdrop click, or Close button.

### Steps 3–5: Tokenizers
- **OpenAI**: `tiktoken` cl100k_base via `esm.sh` CDN (`type="module"`). Decodes token IDs back to strings for per-token display.
- **Anthropic**: `@anthropic-ai/tokenizer` via jsDelivr CDN. Falls back to tiktoken if CDN unavailable.
- **DeepSeek**: Reuses tiktoken cl100k_base; labeled "Approx. via cl100k_base" in UI.
- **Fallback**: word-boundary regex split if all CDNs fail — per-column, no page crash.

### Steps 6–7: Token Rendering + Stats Bar
- `renderTokens()` cycles through 12 pastel colors; each token is a `<span>` with tooltip showing raw token string.
- Whitespace rendered as `·` (space) and `↵` (newline) for clarity.
- Stats bar shows: token count, estimated input cost (6 decimal places), tokenizer type, vocab size.
- `calculateCost()` uses hardcoded `PRICING` table.

### Step 8: UI Polish
- Responsive via CSS Flexbox + `flex-wrap`.
- Desktop: 3 columns side by side.
- Tablet (≤1024px): 2 columns.
- Mobile (≤768px): 1 column stacked.
- All text in `rem` units; buttons/dropdowns min-height 44px.
- Token box has `overflow-x: auto` for long token runs.

---

## What Works
- Single `index.html` opens in browser with no server.
- Settings modal saves keys to memory.
- Tokenize button runs all 3 columns simultaneously via `Promise.all`.
- Colored token spans rendered for all providers.
- Stats bar updates per provider per run.
- Errors shown per-column without crashing others.
- tiktoken pre-warmed on page load (non-blocking).

## Known Issues / Limitations
- Anthropic's `@anthropic-ai/tokenizer` npm package may not expose a per-token split function via the ESM build; the code falls back to tiktoken in that case, so token counts are approximations for Anthropic (similar tokenizer family).
- DeepSeek token counts are approximations by design (cl100k_base).
- API keys in the settings modal are not used for any actual API calls — tokenization is fully client-side. Keys were included per spec but no API calls are made.

## Pending
- Nothing. All 10 build steps completed.
