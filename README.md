<div align="center">

# Tokenization & Context Window Analyzer

**See how large language models read your text, and what they keep when it does not fit.**
Compare how OpenAI, Llama and Gemma tokenizers split the same sentence, look at every token, ID and byte, simulate a context window overflowing, and measure what each language costs.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![tiktoken](https://img.shields.io/badge/tiktoken-OpenAI-412991)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-tokenizers-FFD21E?logo=huggingface&logoColor=black)

[![CI](https://github.com/MazenHisham1/Tokenization-Context-Window-Analyzer/actions/workflows/ci.yml/badge.svg)](https://github.com/MazenHisham1/Tokenization-Context-Window-Analyzer/actions/workflows/ci.yml)
[![Docker](https://github.com/MazenHisham1/Tokenization-Context-Window-Analyzer/actions/workflows/docker.yml/badge.svg)](https://github.com/MazenHisham1/Tokenization-Context-Window-Analyzer/actions/workflows/docker.yml)

[Screenshots](#screenshots) · [Compare view](#compare-view) · [Context simulator](#context-window-simulator) · [Multilingual study](#multilingual-token-cost-study) · [Quick start](#quick-start) · [Engineering](#engineering-quality) · [Roadmap](#roadmap)

</div>

---
## Why this project

An LLM never sees words. It sees **tokens**, and the tokenizer decides how many it takes to say something. That decides your **cost**, how much text fits in the **context window**, and even why models are weak at spelling and arithmetic.

This project is a working lab for that idea. It runs real tokenizers, shows exactly where each one cuts the text, simulates what happens when a conversation outgrows the window, and includes a **byte-level BPE tokenizer I wrote from scratch** to understand the algorithm instead of only using it.

**At a glance**

- Three real tokenizer families (OpenAI `o200k_base`, Llama 3, Gemma 3) and my own BPE behind **one interface**.
- A **context-window simulator** with four overflow strategies.
- A **multilingual study**: the same 1,012 sentences in 19 languages, with confidence intervals. A language can cost anywhere from 1.1 to 7.7 times the English token count.
- **Accessible** (automated axe checks, keyboard navigation), **tested** (about 95% backend coverage) and **containerized** (one Docker image, built and smoke-tested by CI).

> **Status:** complete local app, runs with one Docker command. A public hosting link is planned (see the [roadmap](#roadmap)).

## Screenshots

The same text, four tokenizers. Each colour block is one token.

<table>
  <tr>
    <td width="50%"><img src="docs/o200k_tokenization_example.png" alt="o200k_base (OpenAI) splitting the sample text into 20 tokens, with the emoji kept as one token"></td>
    <td width="50%"><img src="docs/llama_tokenization_example.png" alt="Llama 3 splitting the same text into 21 tokens, with the emoji split into byte tokens shown as a dashed block"></td>
  </tr>
  <tr>
    <td align="center"><b>o200k_base</b> (OpenAI): 20 tokens</td>
    <td align="center"><b>Llama 3</b> (Meta): 21 tokens</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/gemma-3.png" alt="Gemma 3 splitting the same text into 24 tokens, with every digit of 1234567 as its own token"></td>
    <td width="50%"><img src="docs/my-bpe.png" alt="My from-scratch BPE splitting the same text into 55 tokens, with the emoji and every Arabic letter shown as dashed byte-token blocks"></td>
  </tr>
  <tr>
    <td align="center"><b>Gemma 3</b> (Google): 24 tokens</td>
    <td align="center"><b>my-bpe</b> (written from scratch): 55 tokens</td>
  </tr>
</table>

- **Coloured text** with a tooltip for every token: ID, piece, text, byte span and character span.
- **Visible whitespace:** `·` is a space, `↵` a new line, `→` a tab.
- **Dashed blocks** mark a character the tokenizer had no token for, so it fell back to raw bytes (one emoji becomes several tokens).
- **Words split into several tokens**, for example `1234567 → 123 | 456 | 7`.
- Table view, **Copy token IDs**, light and dark mode, and a layout that works on a phone.

## Compare view

Switch to **Compare tokenizers** to run one text through every tokenizer at once.

![Token counts, a bar chart and the words each tokenizer cuts differently](docs/compare_tables.png)

![The same text as coloured tokens, one panel per tokenizer](docs/compare_panels.png)

- **Count table with bars**, a "vs fewest" column and a one-sentence summary (`my-bpe` needs 175% more tokens than `o200k_base`: 55 against 20).
- **Where the tokenizers disagree:** only the words that were cut differently, for example `1234567` is `123 | 456 | 7` in `o200k_base` and Llama but seven single digits in Gemma.
- **Side-by-side coloured panels**, one per tokenizer.
- **Honest about estimates.** Some vendors do not publish a tokenizer you can run (Anthropic, for example, offers a token-counting API whose docs call the result an estimate). Such entries are shown with a striped bar and an "estimate" badge, have no token list, and are never marked "fewest".
- **One failure does not break the rest.** A tokenizer that cannot load gets an error row; the others still run, in parallel.

## Context window simulator

A model can only read so much. The **Context** mode takes a conversation (system, user and assistant messages), a model from the config and a strategy, and shows what survives when the total does not fit.

| Strategy | What it does when the conversation is too long |
|---|---|
| `error` | refuses, like an API that rejects an oversized request |
| `drop_oldest` | removes whole messages from the start until it fits |
| `truncate_start` | cuts the beginning of the text, keeps the end |
| `truncate_end` | keeps the beginning, cuts the end |

Details that matter in practice:

- **System messages are pinned:** they are never dropped.
- **Per-message overhead** (4 tokens by default) is counted, because chat formats add tokens around every message.
- **`reserve_output`** keeps room for the answer, since the window holds input and output together.
- A message that is only partly kept reports the **character range** that survives.
- The server does the arithmetic (`POST /api/simulate`, logic in `src/context.py`); the page only draws the result.

## What I found

Real counts from this project (`run_compare.py`), one sentence per category:

| Sentence | Characters | `o200k_base` | Llama 3 | Gemma 3 | `my-bpe` |
|---|---:|---:|---:|---:|---:|
| English: `Tokenization turns text into tokens.` | 36 | 7 | 7 | 7 | 18 |
| Arabic sentence | 37 | 13 | 16 | 14 | 67 |
| Emoji: `Hello 😊🎉 great job 👍` | 20 | 7 | 10 | 6 | 28 |
| Code: `def add(a, b): return a + b` | 31 | 11 | 11 | 13 | 27 |
| Numbers: `The price is 1234567.89 on 2026-11-14.` | 38 | 18 | 18 | 27 | 34 |

`my-bpe` is the tokenizer I wrote from scratch, trained on about 400 characters of text, so it is far less efficient than the real ones. It is in the table to show the mechanism, not to compete (see [BPE from scratch](#bpe-from-scratch)).

1. **Gemma splits every digit; `o200k_base` and Llama group up to three.** For the numbers sentence the pieces are `1 | 2 | 3 | 4 | 5 | 6 | 7` in Gemma and `123 | 456 | 7` in the other two. That is 27 tokens against 18, and it changes what a model "sees" when it does arithmetic.
2. **The same count does not mean the same split.** All three give 7 tokens for the English sentence, but the pieces differ: a leading space is written `Ġ` in Llama, `▁` in Gemma and as a plain space in `o200k_base`.
3. **Emoji handling differs a lot.** Llama needs 10 tokens for the emoji sentence, `o200k_base` 7 and Gemma 6. In the screenshots above, Llama breaks 😊 into byte tokens (a dashed block), while `o200k_base` and Gemma keep it whole.
4. **Gemma pays for digits but not for Arabic.** On the longer sample text it needs 24 tokens against 20 (`o200k_base`) and 21 (Llama), mostly because of the digits. Yet it keeps the Arabic word `مرحبا` as a single token, while `o200k_base` and Llama split it in two. A tokenizer is a set of trade-offs, not simply better or worse.

> **A correction I made along the way.** In the first version of this table, the Arabic sentence cost about 1.9 to 2.3 times the English one. That sentence was not a translation of the English one, so the ratio was meaningless, and I said so at the time. The [parallel-corpus study below](#multilingual-token-cost-study) measures the real figure: **about 1.4 to 1.65 times for Arabic**. A single hand-picked sentence overstated it.

## Multilingual token cost study

The single-sentence table cannot support a claim like "language X costs N% more". So I measured it properly: the **same 1,012 sentences in 19 languages** ([FLORES+](https://huggingface.co/datasets/openlanguagedata/flores_plus), parallel translations), tokenized with each real tokenizer. The result is a ratio: *total tokens for a language divided by total tokens for the same sentences in English*, with a 95% bootstrap interval that resamples sentences.

![Tokens needed per language, as a multiple of English, for o200k_base, Llama 3 and Gemma 3](docs/multilingual_chart.png)

**What the table shows**

- **The range is large.** The cheapest case is Chinese on Gemma 3 (1.08 times English). The dearest are Tamil and Amharic on Llama 3 (about 7.6 times).
- **Llama 3 is steady, then it is not.** For 13 of the 18 languages it stays between 1.3 and 2.2 times English. For Hindi, Hebrew, Bengali, Tamil and Amharic it needs 2.5 to 7.7 times.
- **The same script can cost very different amounts.** Amharic needs 5.78 times English on `o200k_base` and 1.94 times on Gemma 3, about three times as much for the same sentences.
- **Gemma 3 has the lowest cost in 12 of the 18 languages.** `o200k_base` is lowest in the other 6 (French, German, Swahili, Greek, Arabic, Hebrew), by margins from 0.02 to 0.25.
- **Gemma 3 never goes above 2.2 times English** in this set, which fits it having a much larger vocabulary (about 262k tokens, against about 128k for Llama 3).

<details>
<summary><b>Full table</b> (tokens as a multiple of English; intervals are in <code>results/multilingual.md</code>)</summary>

| Language | `o200k_base` | Llama 3 | Gemma 3 |
|---|---:|---:|---:|
| English (baseline) | 1.00 | 1.00 | 1.00 |
| French | 1.37 | 1.60 | 1.41 |
| Spanish | 1.32 | 1.54 | 1.30 |
| German | 1.31 | 1.58 | 1.33 |
| Turkish | 1.43 | 1.40 | 1.37 |
| Vietnamese | 1.49 | 1.39 | 1.37 |
| Swahili | 1.49 | 1.93 | 1.64 |
| Russian | 1.42 | 1.62 | 1.37 |
| Greek | 2.13 | 2.23 | 2.18 |
| Arabic | 1.38 | 1.65 | 1.47 |
| Hebrew | 1.48 | 3.64 | 1.73 |
| Hindi | 1.57 | 2.52 | 1.31 |
| Bengali | 1.70 | 5.76 | 1.21 |
| Tamil | 1.98 | 7.65 | 1.47 |
| Thai | 1.95 | 2.18 | 1.60 |
| Amharic | 5.78 | 7.59 | 1.94 |
| Korean | 1.47 | 1.49 | 1.37 |
| Japanese | 1.66 | 1.51 | 1.21 |
| Chinese (Simplified) | 1.25 | 1.28 | 1.08 |

</details>

**How to read it (and what it does not say)**

- **A higher ratio is a higher cost, not a worse model.** It means more tokens for the same content: a bigger bill, and less text in the window. It says nothing about answer quality.
- **The intervals are narrow (about ±0.01 to ±0.05, up to ±0.09 for the largest ratios) but they only cover sentence sampling.** One corpus, one translation style and one version of each tokenizer are not covered.
- Special tokens are excluded, so only the text is counted.
- **Reproduce it:** `pip install -r requirements-study.txt`, accept the FLORES+ terms on Hugging Face, then `python -m study.run_study`. Method and limits: [docs/MULTILINGUAL_STUDY.md](docs/MULTILINGUAL_STUDY.md). Results: [`results/multilingual.md`](results/multilingual.md), [`results/multilingual.csv`](results/multilingual.csv).
- **Data terms:** FLORES+ is licensed CC BY-SA 4.0 and its terms ask that the text is not republished. This repository stores **counts only**, never its sentences.

## Quick start

### Option 1: Docker (one command)

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/).

```bash
git clone https://github.com/MazenHisham1/Tokenization-Context-Window-Analyzer.git
cd Tokenization-Context-Window-Analyzer
docker compose up --build          # then open http://localhost:7860
```

The image holds the built web app and the API, so there is one address and no CORS to configure. To load Llama and Gemma, pass your Hugging Face *Read* token from your shell (`set HF_TOKEN=hf_xxx` on Windows `cmd`, `export HF_TOKEN=hf_xxx` on macOS/Linux) before running the command. Without it the page still works with `o200k_base`, `my-bpe` and the estimate. More: [docs/DOCKER.md](docs/DOCKER.md).

GitHub Actions builds this same image on every push, starts it, runs a smoke test against the running container, and publishes it to `ghcr.io` from `main`:

```bash
docker pull ghcr.io/mazenhisham1/tokenization-context-window-analyzer:latest
```

### Option 2: run it for development

You need **Python 3.10+** and **Node.js 22 LTS**.

```bash
pip install -r requirements.txt
uvicorn api.server:app --reload        # terminal 1: http://127.0.0.1:8000  (docs at /docs)
```

```bash
cd frontend
npm install
npm run dev                            # terminal 2: open http://localhost:5173
```

**Llama and Gemma are gated models.** Accept their licenses on huggingface.co, create a *Read* token, and run `hf auth login` (or set `HF_TOKEN`) on the machine that runs the API. The token stays on the server and never reaches the browser. If a tokenizer cannot load, the app shows a clear error and the other tokenizers keep working.

**Run the tests:**

```bash
pytest                                 # backend (no internet needed)
cd frontend && npm test && npm run lint && npm run build   # front end: tests, lint, type check
pip install -r requirements-dev.txt && python -m pytest e2e   # browser tests (needs Chromium: playwright install chromium)
```

**Compare tokenizers from the command line:** `python run_compare.py` prints a table and saves `results.csv` and `results.md`.

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>React + TypeScript"] -- "page + /api/*" --> API["FastAPI<br/>(one Docker container)"]
    API --> SIM["Context simulator<br/>src/context.py"]
    API --> REG["TokenizerRegistry<br/>lazy loading"]
    CFG[("config/models.json<br/>tokenizers, context windows, sources")] --> REG
    REG --> A1["TiktokenAdapter<br/>o200k_base"]
    REG --> A2["HuggingFaceAdapter<br/>Llama 3, Gemma 3"]
    REG --> A3["CustomBPEAdapter<br/>my from-scratch BPE"]
    REG --> A4["HeuristicAdapter<br/>characters ÷ 4 (estimate)"]
```

Every tokenizer family sits behind one interface, so the app never needs to know where a token list came from:

```python
Token(id, text, start, end, piece)      # start/end are UTF-8 byte offsets
Tokenizer.encode(text) -> list[Token]   # one adapter per tokenizer family
```

**Design decisions**

- **Byte offsets, not character offsets.** Byte-level tokenizers can split one emoji across several tokens, and a character offset cannot describe half a character. The UI converts to characters when it draws.
- **Lazy loading.** Listing tokenizers never downloads a model. A gated or offline model fails only when it is used, and shows up as an error on that tokenizer alone.
- **Context windows live in `config/models.json`**, each with a `source_url` and a `last_verified` date, because vendors change them often. A validator rejects bad entries and flags ones older than 90 days.
- **The server does the maths, the page draws it.** The simulator and the token counts come from the API, so a client cannot disagree with the server.
- **Tested without the internet.** Tests build tiny tokenizers locally, and the same contract tests run against every adapter.
- **Robust, public-safe API.** Clear 404, 503 and 422 errors, a 50,000-character limit, validation errors that never echo the user's text back, and an optional per-visitor rate limit that reads the client address from `X-Forwarded-For` only from the trusted end of the header (the front part can be faked).

Models in the config, last verified 2026-11-14 against the vendors' pages:

| Model | Tokenizer | Context window | Source |
|---|---|---:|---|
| GPT-4o | `o200k_base` | 128,000 | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-4o) |
| Llama 3.1 8B | Llama 3 | 128K (rounded) | [Hugging Face blog](https://huggingface.co/blog/llama31) |
| Gemma 3 (4B, 12B, 27B) | Gemma 3 | 128K | [Gemma 3 model card](https://ai.google.dev/gemma/docs/core/model_card_3) |

## BPE from scratch

`src/bpe.py` is a byte-level BPE tokenizer written without any tokenizer library: it trains merges, encodes, decodes, and supports special tokens. A test builds a real `tiktoken.Encoding` from **my own merges** and checks that both produce identical token IDs on the test strings, which confirms the algorithm matches tiktoken's. The notebook in [`notebooks/`](notebooks/) walks through it step by step.

It is also in the app as **`my-bpe`**, trained when the server starts on a few short sentences (`data/bpe_training_text.txt`, about 400 characters, vocabulary of 300). Because of that tiny training text it uses roughly 1.3 to 5 times as many tokens as the real tokenizers (see the table above). The dashed blocks in its screenshot show why: it never saw an emoji or an Arabic letter, so each one falls back to raw bytes (4 tokens for 😊, 2 for each Arabic letter). That is a small, visible model of why scripts that are rare in a tokenizer's training data cost more tokens, which the multilingual study measures on real tokenizers.

To change what it learns, edit that text file and restart the server. `run_compare.py` uses the same file, so its numbers match the app.

## Engineering quality

This is a portfolio project, but it is built like a product.

| Area | What is in place |
|---|---|
| **Tests** | 147 backend tests (about 95% coverage, build fails under 90%), 77 front-end tests, 11 browser end-to-end tests. Coverage is measured on the backend. |
| **CI** (GitHub Actions) | separate jobs for the backend (Python version matrix), the front end (tests, lint, type check, production build), end-to-end browser tests (Chromium gates the build; Firefox and WebKit run without blocking), a dependency audit, and the Docker image build with a live smoke test. Dependabot keeps dependencies updated. |
| **Static checks** | `ruff` (Python) and Biome (TypeScript), plus strict TypeScript type checking. |
| **Accessibility** | automated checks with axe-core in the browser tests (landmarks, colour contrast in light and dark mode), keyboard navigation between tokens with arrow keys (roving focus), results announced to screen readers through a live region, and a Table view as an alternative. Not yet tested by hand with a screen reader. |
| **Performance** | I measured before changing anything. A 2.7 MB response was cut to 114 KB because the page only draws the first 2,000 tokens (the count stays complete), and an apparent one-second freeze turned out to be the test tool typing 50,000 characters, not the app. |
| **Security** | no secrets in the repository, validation errors never echo user text, dependency audits clean at the last check, the Docker image contains no model weights and no token. |
| **Licences** | the footer carries the Llama 3.1 and Gemma attributions and policy links; Llama and Gemma tokenizer files are downloaded at run time, not shipped. |

## API

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/tokenizers` | Names and metadata (never loads a model) |
| `POST` | `/api/tokenize` | `{text, tokenizer}` returns the full count and the first 2,000 tokens (id, text, piece, byte span), with a `truncated` flag |
| `POST` | `/api/compare` | `{text, tokenizers?}` returns one result per tokenizer: count, exact or estimate, first 1,000 tokens, or an error |
| `POST` | `/api/simulate` | `{messages, model, strategy, ...}` returns what is kept, dropped or cut for the chosen context window |
| `GET` | `/api/models` | Context windows from the config, with source and verification date |
| `GET` | `/api/limits`, `/api/health` | Limits and a health check |

```bash
curl -X POST http://127.0.0.1:8000/api/tokenize \
     -H "Content-Type: application/json" \
     -d '{"text": "Hello 😊", "tokenizer": "my-bpe"}'
```

## Project structure

```
config/models.json   tokenizers and models (context window, source URL, last_verified)
src/                 engine: from-scratch BPE, adapters, registry, context simulator
api/                 FastAPI server (hardening: rate limit, static serving)
frontend/            React + TypeScript (Vite): coloured view, compare view, context simulator
study/               multilingual study: analysis, corpus loader, chart, CLI
results/             study output (counts only)
tests/               pytest suite for the engine, the API and the study
e2e/                 browser tests (Playwright, axe) and a live smoke test
Dockerfile           one image: built web app + API
docker-compose.yml   one-command local run
.github/             CI and Docker workflows, Dependabot
notebooks/           BPE from scratch, tokenizer comparison
docs/                design notes and phase walkthroughs
```

More detail: [engine design](docs/DESIGN.md) · [web app](docs/PHASE3_WALKTHROUGH.md) · [coloured view](docs/PHASE4_WALKTHROUGH.md) · [compare view](docs/PHASE5_WALKTHROUGH.md) · [context simulator](docs/PHASE6_WALKTHROUGH.md) · [CI, accessibility, performance](docs/PHASE7_WALKTHROUGH.md) · [Docker and the study](docs/PHASE8_WALKTHROUGH.md) · [running with Docker](docs/DOCKER.md) · [multilingual method](docs/MULTILINGUAL_STUDY.md)

## Roadmap

- [x] **Phase 0:** BPE from scratch, notes on why subwords exist
- [x] **Phase 1:** core engine comparing tiktoken and Hugging Face tokenizers
- [x] **Phase 2:** common interface, adapters, registry, sourced config
- [x] **Phase 3:** API and web MVP
- [x] **Phase 4:** coloured token view, tooltips, word splits
- [x] **Phase 5:** side-by-side comparison with charts
- [x] **Phase 6:** context-window simulator (what is kept or dropped on overflow)
- [x] **Phase 7:** CI, accessibility and performance work
- [x] **Phase 8:** Docker image with CI smoke test, plus the multilingual token-cost study
- [ ] **Phase 9:** public hosting with a live demo link
- [ ] **Later:** more tokenizers, and a screen reader review

## Known limitations

- **Not hosted publicly yet.** Run it with Docker (above). A free host with no payment card is being chosen for Phase 9.
- The coloured view shows the first 2,000 tokens, and the table the first 1,000. In the compare view each panel shows the first 1,000. The counts are always complete.
- Tokenizers that are not published (some closed models) can only be estimated, not run. The interface has an `exact` flag for this, and a simple `characters ÷ 4` estimate is included to show how they are labelled. The study data show why such a rule is shaky: it is about right for English and far off for other scripts. No vendor-specific estimator exists yet.
- The multilingual study uses one corpus (FLORES+, 1,012 sentences per language), three tokenizers and 19 languages. It measures token cost, not model quality.
- Chromium is the browser that gates the build. Firefox and WebKit are tried in CI without blocking it, and the app has not been reviewed with a screen reader.
- Llama and Gemma need a Hugging Face token and accepted licences to load; without them those rows show an error and the rest keep working.

## License and credits

See [LICENSE](LICENSE). Built with [tiktoken](https://github.com/openai/tiktoken), [Hugging Face Transformers](https://github.com/huggingface/transformers), [FastAPI](https://fastapi.tiangolo.com) and [React](https://react.dev).

**Built with Llama.** Llama 3.1 is used under the [Llama 3.1 Community License](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/LICENSE) and its [Acceptable Use Policy](https://llama.meta.com/llama3_1/use-policy). **Gemma** is provided under the [Gemma Terms of Use](https://ai.google.dev/gemma/terms) and its [Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy). The Llama and Gemma tokenizers are loaded from Hugging Face at run time and are not included in this repository.

The multilingual study uses [FLORES+](https://huggingface.co/datasets/openlanguagedata/flores_plus) (CC BY-SA 4.0). Its sentences are read into memory only; this repository contains counts, not text.
