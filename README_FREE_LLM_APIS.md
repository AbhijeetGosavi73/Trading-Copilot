# Trading Copilot — Using Free (or Free-Tier) Cloud LLM APIs

This guide explains how to run Trading Copilot with **free or free-tier cloud LLM options** when possible.

> Important: As of this project state, the built-in providers are **OpenAI, Anthropic, and DeepSeek**. There is no first-class `ollama-cloud` provider in code yet. This README shows practical ways to use low-cost/free-tier providers with minimal changes and clear tradeoffs.

---

## 1) Quick reality check

“Free LLM API” usually means one of these:

1. **Permanent free model tiers** (limited rate/usage).
2. **Monthly credits** for new/active accounts.
3. **Community-hosted endpoints** (variable reliability).
4. **Self-hosted open models** (not cloud-free; shifts cost to your own hardware).

For Trading Copilot, the easiest path is an **OpenAI-compatible API** because part of the backend already uses the OpenAI client interface.

---

## 2) Easiest path today: use DeepSeek key (often cheapest)

If you want minimal friction and low cost:

1. Create/get a DeepSeek API key.
2. Add it to either:
   - Web UI Settings, or
   - `backtester/.env` as `DEEPSEEK_API_KEY=...`
3. Select `deepseek` model alias in CLI/UI.

This requires **zero code changes** in the repo.

---

## 3) Using OpenAI-compatible free-tier providers (OpenRouter, Together, Groq, etc.)

Many providers expose an OpenAI-style endpoint (`/v1/chat/completions`).

### 3.1 What currently blocks plug-and-play

In `backtester/llm/openai_provider.py`, the OpenAI client is initialized without a configurable `base_url`, and `Config` currently has no generic `OPENAI_BASE_URL` field. So swapping endpoint vendors requires a small code patch.

### 3.2 Minimal patch approach (recommended)

Add two optional env vars:

- `OPENAI_BASE_URL` (e.g., provider endpoint)
- `OPENAI_MODEL` (provider model id, if needed)

Then pass `base_url` into `OpenAI(...)` and make model configurable.

Pseudo-example:

```python
self._client = OpenAI(api_key=api_key, base_url=os.getenv("OPENAI_BASE_URL") or None)
self._model = os.getenv("OPENAI_MODEL", model)
```

After patching, you can use providers that support OpenAI-compatible APIs and free-tier models.

---

## 4) “Ollama cloud” style usage

If by “olamma/ollama cloud” you mean a hosted endpoint exposing an OpenAI-compatible API:

1. Obtain endpoint URL + key.
2. Use the **minimal patch** above.
3. Set:

```env
OPENAI_API_KEY=your_gateway_key
OPENAI_BASE_URL=https://your-ollama-cloud-or-gateway/v1
OPENAI_MODEL=your-model-id
```

4. Run with `--model openai` alias so the existing OpenAI provider path is used.

If your endpoint is **not** OpenAI-compatible, you need a new provider implementation in `backtester/llm/`.

---

## 5) Full custom provider integration (clean long-term option)

For non-compatible APIs:

1. Create `backtester/llm/<provider>_provider.py` subclassing `BaseLLMProvider`.
2. Implement:
   - `generate(...)`
   - `generate_with_tools(...)` (if tool-calling supported)
3. Register alias in:
   - `backtester/config.py` (`MODEL_ALIASES`, `PROVIDER_FOR_ALIAS`)
   - `backtester/llm/router.py` provider construction logic
4. Add model IDs to `backtester/llm/model_catalog.py` for web allowlisting.
5. Add key field in settings storage/routes if needed.

This is the robust approach if you plan to use the provider in production.

---

## 6) Example `.env` patterns

### 6.1 Existing built-in providers (no code changes)

```env
OPENAI_API_KEY=...
ANTHROPIC_API_KEY=...
DEEPSEEK_API_KEY=...
DEFAULT_MODEL=deepseek
MAX_ITERATIONS=10
```

### 6.2 OpenAI-compatible gateway (requires tiny patch)

```env
OPENAI_API_KEY=provider-key
OPENAI_BASE_URL=https://api.your-provider.com/v1
OPENAI_MODEL=provider/free-model-name
DEFAULT_MODEL=openai
```

---

## 7) Operational guidance for free tiers

Free-tier endpoints are often unstable. To make runs more reliable:

- Keep prompts concise when possible.
- Lower iteration count (`MAX_ITERATIONS`) during experiments.
- Retry failed runs with same seed inputs.
- Prefer deterministic strategy language over ambiguous prose.
- Save good strategy versions quickly, then refine incrementally.

---

## 8) Security and compliance notes

- Never commit API keys.
- Use `.env` locally and secret managers in hosted deployments.
- Assume prompts and model outputs may be logged by provider according to their policies.
- Avoid sending proprietary strategy details to unknown community endpoints.

---

## 9) Suggested roadmap for this repository

If you want first-class “free provider” support in-project, implement:

1. Configurable `OPENAI_BASE_URL` for OpenAIProvider.
2. Optional “custom openai-compatible provider” alias in config/UI.
3. UI input for custom endpoint + model ID.
4. Validation + health-check endpoint for provider connectivity.

That yields the best developer experience while keeping current architecture intact.

---

## 10) TL;DR

- **Today, zero-code**: use DeepSeek with your key (often lowest cost).
- **Near-zero code**: patch OpenAI provider for configurable `base_url` + model to use free-tier OpenAI-compatible clouds.
- **Best long-term**: add a dedicated provider module and wire it through config/router/model catalog.
