# TOKENIZER TOOL — Claude Code Prompt

## Project Overview
Build a standalone **LLM Tokenizer Visualizer** as a single `index.html` file.
The tool helps developers understand how text is tokenized across three major LLM providers — Anthropic, OpenAI, and DeepSeek — with visual token highlighting, vocabulary details, and cost estimates.

---

## MEMORY.md (Update after every build step)
After completing each major step, update `MEMORY.md` in the project root with:
- What was built
- What works
- What is pending
- Any known issues

---

## Project Structure
```
tokenizer-tool/
├── index.html        ← entire app lives here (HTML + CSS + JS)
├── MEMORY.md         ← Claude Code updates this after every step
└── README.md         ← basic usage instructions
```

---

## Tech Standards
- **Single file:** All HTML, CSS, and JS in `index.html`. No build tools, no npm, no frameworks.
- **No external CSS frameworks.** Write all styles inline or in a `<style>` tag.
- **Vanilla JS only.** No React, no Vue.
- **API calls** go directly from the browser to each provider's API endpoint.
- **API keys** are never hardcoded. Always read from in-memory settings object populated by the user via the settings panel.
- **No localStorage.** Keys stay in memory only (session-safe, privacy-safe).

---

## UI Layout

### Top Bar
- App title: **"Tokenizer"** (left)
- Subtitle: *"Visualize tokens across LLMs"*
- ⚙️ Settings gear icon (right) — opens settings modal

### Settings Modal (gear icon click)
- Three input fields:
  - Anthropic API Key
  - OpenAI API Key
  - DeepSeek API Key
- Save button — stores keys in a JS object in memory (not localStorage)
- Close button

### Input Section (below top bar)
- Large textarea: placeholder `"Paste your prompt or text here..."`
- **Tokenize** button — triggers tokenization on click only (not on type)
- Character count shown below textarea (live, as user types)

### Results Section (3 columns, side by side)
Each column = one LLM provider

**Column Header:**
- Provider name (Anthropic / OpenAI / DeepSeek)
- Model selector dropdown:
  - Anthropic: `claude-haiku-4-5` / `claude-sonnet-4-6` / `claude-opus-4-6`
  - OpenAI: `gpt-4o` / `gpt-4o-mini` / `gpt-3.5-turbo`
  - DeepSeek: `deepseek-chat` (V3) / `deepseek-reasoner` (R1)

**Token Display Box:**
- Each token rendered as a colored `<span>` with a distinct background color
- Colors cycle through a predefined palette (10-12 colors, soft pastels)
- Tokens are visually separated — space or slight gap between spans

**Stats Bar (below token box):**
- Token count
- Estimated input cost (based on selected model's per-token pricing)
- Tokenizer type (BPE / SentencePiece etc.)
- Vocab size

---

## Tokenization Logic

Since browser-side tokenizers are not available for all models, use this approach:

### Anthropic
- Use `@anthropic-ai/tokenizer` via CDN (jsDelivr):
  `https://cdn.jsdelivr.net/npm/@anthropic-ai/tokenizer/...`
- If CDN unavailable, fall back to word-boundary approximation

### OpenAI
- Use `tiktoken` via CDN (jsDelivr or esm.sh):
  `https://esm.sh/tiktoken`
- Use `cl100k_base` encoding for GPT-4o and GPT-3.5

### DeepSeek
- DeepSeek uses a BPE tokenizer similar to OpenAI's `cl100k_base`
- Use `tiktoken` with `cl100k_base` as approximation for DeepSeek models
- Label it clearly in UI: *"Approx. via cl100k_base"*

---

## Pricing Table (hardcoded in JS)
```js
const PRICING = {
  "claude-haiku-4-5":    { input: 0.80,  output: 4.00  }, // per 1M tokens
  "claude-sonnet-4-6":   { input: 3.00,  output: 15.00 },
  "claude-opus-4-6":     { input: 15.00, output: 75.00 },
  "gpt-4o":              { input: 2.50,  output: 10.00 },
  "gpt-4o-mini":         { input: 0.15,  output: 0.60  },
  "gpt-3.5-turbo":       { input: 0.50,  output: 1.50  },
  "deepseek-chat":       { input: 0.27,  output: 1.10  },
  "deepseek-reasoner":   { input: 0.55,  output: 2.19  },
};
```
Cost display formula: `(tokenCount / 1_000_000) * PRICING[model].input`
Show as: `$0.000042` format (6 decimal places)

---

## Vocabulary Details (per provider)
Show below stats bar:

| Provider | Tokenizer | Vocab Size |
|----------|-----------|------------|
| Anthropic | BPE (custom) | ~100,000 |
| OpenAI | BPE (tiktoken) | 100,277 |
| DeepSeek | BPE (cl100k approx) | ~100,000 |

---

## Color Palette for Token Highlights
Use soft, readable pastels — cycle through this list:
```js
const TOKEN_COLORS = [
  "#FFD6D6", "#FFE8C2", "#FFF5B1", "#D6F5D6",
  "#D6EAF8", "#E8D6F5", "#D6F5F0", "#F5D6EA",
  "#F0F5D6", "#D6D6F5", "#F5EED6", "#D6F5E8"
];
```

---

## Error Handling
- If API key is missing when Tokenize is clicked → show inline error inside that column: *"API key missing. Open ⚙️ settings."*
- If tokenizer CDN fails to load → show: *"Tokenizer unavailable. Using word approximation."* and fall back gracefully
- Never crash the full page — errors are per-column only

---

## Build Steps (do in order)
1. Scaffold `index.html` with layout, top bar, settings modal, textarea, button, 3 empty columns
2. Wire settings modal — open/close, save keys to memory object
3. Implement OpenAI tokenizer (tiktoken via CDN) — get it working in one column first
4. Implement Anthropic tokenizer
5. Implement DeepSeek (reuse tiktoken cl100k_base)
6. Add color token rendering to all three columns
7. Add stats bar — token count, cost, tokenizer type, vocab size
8. Polish UI — responsive, readable on laptop screen
9. Update MEMORY.md
10. Write README.md

---

## Responsive Design
- **Desktop (>1024px):** 3 columns side by side
- **Tablet (768px–1024px):** 2 columns, third wraps below
- **Mobile (<768px):** 1 column stacked, full width
- Use CSS Flexbox with `flex-wrap: wrap` for the 3-column layout
- Textarea and Tokenize button must be full width on all screen sizes
- Token display box must scroll horizontally if tokens overflow (`overflow-x: auto`)
- Settings modal must be centered and max-width `480px`, scrollable on small screens
- All font sizes must use `rem` units — never `px` for text
- Minimum tap target size: `44px` for buttons and dropdowns (mobile friendly)

---

## Cross-Browser Compatibility
- Must work on: **Chrome, Firefox, Safari, Edge** (latest 2 versions each)
- Do NOT use any Chrome-only or Safari-only CSS features
- Use `type="module"` for ES module imports (tiktoken via esm.sh uses this)
- Add `<meta charset="UTF-8">` and `<meta name="viewport" content="width=device-width, initial-scale=1.0">` in `<head>`
- Test CDN imports with a fallback — if `import` fails, catch the error and use word-boundary approximation
- Avoid `webkit`-only properties — use standard CSS with `-webkit-` prefix only where truly needed (e.g. `-webkit-overflow-scrolling`)
- Modal overlay must use `position: fixed` with `z-index: 1000` to work across all browsers
- Use `gap` for flex spacing (supported in all modern browsers)

---

## Coding Standards
- Use `const` and `let` — no `var`
- Async/await for all API or CDN calls
- All functions named clearly: `tokenizeWithTiktoken()`, `renderTokens()`, `calculateCost()`
- Add a comment block at top of `<script>` explaining the architecture
- No inline `onclick` attributes — use `addEventListener` only

---

## Done When
- [ ] Single `index.html` runs by opening in browser (no server needed)
- [ ] Settings gear saves keys to memory
- [ ] Tokenize button triggers all 3 columns simultaneously
- [ ] Each column shows colored token spans
- [ ] Stats bar shows token count, cost, tokenizer type, vocab size
- [ ] Errors shown per-column without crashing
- [ ] Responsive — 3 col on desktop, 2 col on tablet, 1 col on mobile
- [ ] Works on Chrome, Firefox, Safari, Edge
- [ ] MEMORY.md updated
- [ ] README.md written
