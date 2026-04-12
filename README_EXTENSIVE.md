# Trading Copilot — Extensive README

A practical, execution-first AI workspace for turning natural-language trading ideas into reproducible backtests.

This document is a deeper companion to the main `README.md` and is meant for developers, power users, and contributors who want to understand architecture, data flow, model routing, and extension points.

---

## 1) What Trading Copilot is (and isn’t)

Trading Copilot is an **LLM-assisted strategy authoring and backtesting system** with two interfaces:

- A **web app** (Next.js frontend + FastAPI backend) for chat-first iteration.
- A **CLI** (`backtester`) for scripting and batch-style runs.

It is designed to:

- Convert plain-English strategy requirements into Python strategy code.
- Execute that code in a constrained harness on historical market data.
- Return concrete outputs (signals, summaries, charts, artifacts) you can inspect and refine.

It is **not** a live broker integration, automated order execution engine, or financial advice product.

---

## 2) Core workflow

The product’s main loop is:

1. **Describe strategy** in plain language.
2. **Generate strategy code** (LLM).
3. **Run against historical data** in a controlled backtest harness.
4. **Inspect outputs** (signals table, chart markers, summary).
5. **Refine via chat** and save as versioned iterations.

This “generate → execute → inspect → refine” loop is implemented consistently across web and CLI experiences.

---

## 3) Repository layout

High-level map:

- `backtester/` — Python package with API, engine, LLM providers, harness, compliance, and agent logic.
- `frontend/` — Next.js UI, chat components, chart view, strategy panels, key settings.
- `docker/` — Compose setup for local full-stack run.
- `recordings/` — demo media and README screenshots.
- `STRATEGIES.md` — large prompt library with natural-language strategy ideas.

Notable backend modules:

- `backtester/api/` — FastAPI server and routes.
- `backtester/engine/` — strategy generation/refinement/execution pipeline.
- `backtester/harness/` — strategy base class, indicators, runner.
- `backtester/llm/` — provider implementations and routing.
- `backtester/data/` — market and corporate data fetching/normalization.
- `backtester/agent/` — orchestration, tools, prompts, session flow.

---

## 4) LLM architecture and model routing

Trading Copilot currently supports three provider families:

- OpenAI
- Anthropic
- DeepSeek

### 4.1 Aliases and defaults

Model aliases are centrally defined in `backtester/config.py`:

- `openai` → default `gpt-4o`
- `opus` (Anthropic alias) → default `claude-sonnet-4-20250514`
- `deepseek` → default `deepseek-chat`

### 4.2 Provider resolution

`backtester/llm/router.py` chooses provider implementation based on alias and execution mode:

- **Web mode**: keys are pulled from in-memory key store (`Settings` in UI).
- **CLI mode**: keys are loaded from env/`.env` via config.

For web sessions, the router can fall back to another configured provider key if the requested alias is missing.

### 4.3 Web model allowlist

`backtester/llm/model_catalog.py` defines allowed API model IDs for each provider so the UI cannot pass arbitrary model names.

---

## 5) Data and strategy context

Backtests consume OHLCV history and can include corporate-event context when strategy text implies it:

- Earnings (announcement dates, surprises where available)
- Dividends (ex-dividend timing, amounts)
- Splits (ratios and split-day flags)

This allows natural-language instructions to reference both price/indicator behavior and event-driven signals in one strategy.

---

## 6) Web application behavior

The web app is built for iterative strategy engineering:

- **Session sidebar**: multiple chats/workspaces.
- **Versioned strategy code**: inspect, copy, compare old/new variants.
- **Chart markers**: map buy/sell events directly onto price series.
- **Action chips**: rerun strategy with new symbols/ranges or launch broader runs.
- **Token/cost metadata**: visibility into per-turn model usage.

The frontend stores provider keys through backend settings endpoints and uses them for subsequent model calls in that running backend process.

---

## 7) CLI usage patterns

CLI is ideal for:

- reproducible runs from shell scripts,
- quick model/provider comparisons,
- artifact generation into CI-like workflows,
- debugging prompt/strategy changes without UI overhead.

Typical call:

```bash
backtester run \
  --strategy "Buy when RSI < 30 and MACD crosses above signal line, sell when RSI > 70" \
  --ticker AAPL \
  --start 2020-01-01 \
  --end 2025-01-01 \
  --model deepseek
```

---

## 8) Running the project

### Option A (recommended): Docker Compose

```bash
docker compose -f docker/docker-compose.yml up --build
```

Then open:

- Frontend: `http://localhost:3000`
- API health: `http://localhost:6700/api/health`

### Option B: Local development mode

Use editable install (`pip install -e .`) plus frontend dev server in `frontend/`. This gives tighter iteration if you are changing Python/TS code frequently.

---

## 9) Configuration model

Environment-driven settings include:

- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `DEEPSEEK_API_KEY`
- `DEFAULT_MODEL`
- `MAX_ITERATIONS`

For CLI usage, keep secrets in `backtester/.env` (loaded via `python-dotenv`). For web usage, keys can be entered in-app through Settings and are held by backend key storage.

---

## 10) Extending provider support (developer note)

If you want additional providers:

1. Add provider implementation in `backtester/llm/` (subclass `BaseLLMProvider`).
2. Register alias/provider mapping in `backtester/config.py`.
3. Add UI/web allowlist entries in `backtester/llm/model_catalog.py`.
4. Update settings/API handling if new credential fields are needed.

This keeps provider additions explicit and reduces accidental misconfiguration.

---

## 11) Practical quality checklist

Before trusting a strategy iteration:

- Validate signal density (too sparse/too dense may indicate logic errors).
- Inspect chart alignment of entries/exits with indicator states.
- Re-run on different date windows and symbols.
- Check robustness around earnings/dividend/split edge cases.
- Compare at least two model runs if output appears unstable.

---

## 12) Common pitfalls

- Missing provider key for selected model alias.
- Assuming chat explanation equals executed logic (always inspect generated code + outputs).
- Overfitting to one ticker or one market regime.
- Ignoring indicator warmup periods and event-date alignment.

---

## 13) Contribution guidance

When submitting changes:

- Keep strategy execution deterministic where possible.
- Preserve backward compatibility for CLI flags and API routes.
- Add/adjust tests near changed behavior.
- Document user-visible changes in README/docs.

---

## 14) License and responsibility

Project is MIT licensed (see `LICENSE`). Use responsibly and treat generated strategies as hypotheses that require independent validation.
