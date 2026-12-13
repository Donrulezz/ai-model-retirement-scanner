# ai-model-retirement-scanner

**Find every AI model ID in your code, config and n8n workflows that is about to be shut down (gpt-4o, gpt-4.1,
gpt-4o-mini, whisper-1, tts-1, Claude Sonnet 4.5, Gemini previews and more), with the date and what to move to.**

When a provider retires a model, requests to it fail. OpenAI shuts down `gpt-4o`, `gpt-4o-mini` and `gpt-4.1` on
14 January 2027, and other models go earlier. Model names hide in prompts, `.env` files, YAML, notebooks and in n8n
nodes whose export leaves the default model out. This scanner reads them all, offline, and can block a merge in CI.

```
node cli.js example --today 2026-12-13
```
```
where                                                         model        shutdown                 move to
example/summarize.py (line 8)                                 gpt-4o-mini  2027-01-14 (in 32 days)  gpt-6-luna
example/support-workflow.json (Support replies > Reply model)  gpt-4.1      2027-01-14 (in 32 days)  gpt-6-luna
example/support-workflow.json (Support replies > Transcribe call)  whisper-1    2027-02-26 (in 75 days)  gpt-transcribe or gpt-live-transcribe

3 finding(s) in 2 files, 3 due within 90 days (registry updated 2026-12-13).
```
(`example/` is in this repo: a Python file and an exported n8n workflow. The transcription node never names its model:
n8n hardcodes `whisper-1` for it.)

## Use it

Needs Node.js 18+. No install, no dependencies, nothing is uploaded.

```
git clone https://github.com/Donrulezz/ai-model-retirement-scanner
node ai-model-retirement-scanner/cli.js .                  # table
node ai-model-retirement-scanner/cli.js . --csv > models.csv
node ai-model-retirement-scanner/cli.js . --within 90      # only what shuts down in the next 90 days
```

| Option | What it does |
|---|---|
| `--within N` | Report only models that shut down within N days (already shut down always shows) |
| `--fail-within N` | Exit with code 1 if anything shuts down within N days |
| `--csv`, `--json` | Machine-readable output |
| `--today YYYY-MM-DD` | Pretend it is another day (for planning) |

It understands gateway and cloud spellings too: `openai/gpt-4o` (OpenRouter), `us.anthropic.claude-sonnet-4-5-20250929-v1:0`
(Bedrock), `claude-sonnet-4-5@20250929` (Vertex), `models/gemini-…` and fine-tunes such as `ft:gpt-4o-mini-2024-07-18:org::id`.

### In CI (GitHub Actions)

```yaml
name: AI model retirement check
on: [pull_request, workflow_dispatch]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: git clone --depth 1 https://github.com/Donrulezz/ai-model-retirement-scanner /tmp/amrs
      - run: node /tmp/amrs/cli.js . --fail-within 60
```

### n8n

Export your workflows (n8n CLI: `n8n export:workflow --all --output=workflows.json`, or Download in the editor) and scan
the file. Nodes that use a default model are reported too: n8n saves a parameter only when it differs from the default,
so `gpt-4o-mini` can be in use without appearing in the JSON.

## Upcoming shutdowns in the registry

`*` = the whole family (every ID that starts with it).

| Date | Provider | Model IDs | Move to |
|---|---|---|---|
| 2026-11-06 | Google | `gemini-embedding-2-preview` | gemini-embedding-2 |
| 2026-11-17 | Azure OpenAI | `codex-mini` | a current model (Microsoft names none) |
| 2026-11-19 | Azure OpenAI | `o3-deep-research` | gpt-5.6-sol |
| 2026-11-24 | Microsoft Foundry | `MAI-Image-2.5-Pro`, `MAI-Image-2.5-Flash`, `MAI-Image-2.5` | a current model (Microsoft names none) |
| 2026-11-30 | Anthropic | `claude-sonnet-4-5-20250929` | claude-sonnet-5-5 |
| 2026-11-30 | Microsoft Foundry | `claude-sonnet-4-5` | claude-sonnet-5-5 |
| 2026-11-30 | OpenAI | `/v1/prompts` | prompts kept in your own code |
| 2026-11-30 | OpenAI | `/v1/evals` | your own eval runner (OpenAI points to Promptfoo) |
| 2026-12-01 | Google | `gemini-2.5-flash` | gemini-3.5-flash-lite |
| 2026-12-01 | Google | `gemini-2.5-pro` | gemini-3.8-flash |
| 2026-12-01 | OpenAI | `gpt-image-1-mini`, `gpt-image-1.5`, `gpt-image-1.5-2025-12-16`, `chatgpt-image-latest` | gpt-image-2.6-sunburst or gpt-image-2.6-flare |
| 2026-12-03 | Microsoft Foundry | `DeepSeek-V4-Flash-0731` | a current model (Microsoft names none) |
| 2026-12-04 | Microsoft Foundry | `MAI-Transcribe-2-Streaming` | a current model (Microsoft names none) |
| 2026-12-09 | Microsoft Foundry | `Ministral-3B` | ministral-ministral-4b-instruct |
| 2026-12-09 | Microsoft Foundry | `mistral-medium-2505` | mistral-medium-3-5 |
| 2026-12-10 | Google | `gemini-omni-1.1-flash` | gemini-omni-1.2-flash |
| 2026-12-11 | OpenAI | `gpt-5-nano`, `gpt-5-nano-2025-08-07` | gpt-6-luna |
| 2026-12-11 | OpenAI | `gpt-5-mini`, `gpt-5-mini-2025-08-07` | gpt-6.1-terra |
| 2026-12-11 | OpenAI | `gpt-5`, `gpt-5-2025-08-07`, `o3`, `o3-2025-04-16`, `gpt-5-pro`, `gpt-5-pro-2025-10-06`, `o3-pro`, `o3-pro-2025-06-10` | gpt-6.2-sol |
| 2026-12-15 | Google | `gemini-4-argon` | gemini-4-carbon |
| 2026-12-15 | Google | `lyria-realtime-exp` | lyria-3.5 or lyria-3-clip-preview (not real-time) |
| 2026-12-15 | Microsoft Foundry | `DeepSeek-V4-Pro-0813` | a current model (Microsoft names none) |
| 2026-12-18 | Google | `gemini-3.1-flash-tts-preview`, `gemini-2.5-flash-preview-tts`, `gemini-2.5-pro-preview-tts` | gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts |
| 2027-01-05 | Microsoft Foundry | `FLUX-1.1-pro`, `FLUX.1-Kontext-pro` | a current model (Microsoft names none) |
| 2027-01-06 | OpenAI | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`, `gpt-4o-mini-tts-2025-03-20`, `gpt-4o-mini-tts-2025-12-15` | gpt-realtime-2.1-mini |
| 2027-01-14 | OpenAI | `gpt-4o-2024-08-06`, `gpt-4o-2024-11-20`, `gpt-4o-mini-2024-07-18`, `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14`, `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini` | gpt-6-luna |
| 2027-01-15 | Microsoft Foundry | `claude-opus-5-5-fast`, `Cohere-parse-v5` | a current model (Microsoft names none) |
| 2027-01-17 | Microsoft Foundry | `Phi-4`, `Phi-4-mini-instruct`, `Phi-4-mini-reasoning`, `Phi-4-multimodal-instruct`, `Phi-4-reasoning` | microsoft--phi-4 on Foundry Managed Compute |
| 2027-01-20 | Azure OpenAI | `tts`, `tts-hd` | Azure Text to speech, Azure Speech DragonHD or MAI-Voice-2.1 |
| 2027-01-20 | Azure OpenAI | `gpt-realtime-2` | gpt-realtime-2.1 |
| 2027-01-20 | Microsoft Foundry | `FLUX.2-flex`, `FLUX.2-pro` | a current model (Microsoft names none) |
| 2027-01-20 | OpenAI | `gpt-4o-mini-transcribe-2025-03-20` | gpt-4o-mini-transcribe-2025-12-15 |
| 2027-01-20 | OpenAI | `gpt-audio`, `gpt-audio-2025-08-28`, `gpt-audio-mini`, `gpt-audio-mini-2025-12-15`, `gpt-4o-audio*`, `gpt-4o-mini-audio*` | gpt-audio-1.5 |
| 2027-01-20 | OpenAI | `gpt-realtime`, `gpt-realtime-2025-08-28`, `gpt-4o-realtime*` | gpt-realtime-2.1 |
| 2027-01-20 | OpenAI | `gpt-realtime-mini`, `gpt-realtime-mini-2025-12-15`, `gpt-4o-mini-realtime*` | gpt-realtime-2.1-mini |
| 2027-01-22 | Anthropic | `claude-opus-4-5-20251101`, `claude-opus-4-5` | claude-opus-5-5 |
| 2027-01-26 | Microsoft Foundry | `Kimi-K2.5` | a current model (Microsoft names none) |
| 2027-01-27 | Microsoft Foundry | `model-router` | a current model (Microsoft names none) |
| 2027-02-01 | OpenAI | `gpt-5.5-cyber-preview` | the most capable cyber model available to you |
| 2027-02-02 | Microsoft Foundry | `claude-opus-4-6` | a current model (Microsoft names none) |
| 2027-02-03 | Microsoft Foundry | `Llama-3.3-70B-Instruct`, `Llama-4-Maverick-17B-128E-Instruct-FP8`, `Llama-4-Scout-17B-16E-Instruct`, `grok-4`, `grok-code-fast-1` | a current model (Microsoft names none) |
| 2027-02-04 | Microsoft Foundry | `Microsoft-Decision-1` | a current model (Microsoft names none) |
| 2027-02-10 | Microsoft Foundry | `claude-sonnet-4-6` | a current model (Microsoft names none) |
| 2027-02-10 | OpenAI | `gpt-image-2`, `gpt-image-2-2026-04-21` | gpt-image-2.6-sunburst or gpt-image-2.6-flare |
| 2027-02-15 | Microsoft Foundry | `Cohere-embed-v3-english`, `Cohere-embed-v3-multilingual` | Cohere-embed-v5-fast or Cohere-embed-v5-pro |
| 2027-02-15 | Microsoft Foundry | `cohere-command-a` | coherelabs-command-a-plus-05-2026 (fp8, bf16 or w4a4) |
| 2027-02-15 | Microsoft Foundry | `Codestral-2501` | mistral-large-4-latest |
| 2027-02-15 | Microsoft Foundry | `mistral-document-ai-2512` | mistral-ocr-4-0 |
| 2027-02-15 | Microsoft Foundry | `mistral-small-2503` | mistralai-mistral-small-4-119b-2603 |
| 2027-02-26 | Azure OpenAI | `whisper` | gpt-transcribe or gpt-live-transcribe (translation: gpt-realtime-translate) |
| 2027-02-26 | OpenAI | `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-mini-transcribe-2025-12-15`, `gpt-4o-transcribe-diarize` | gpt-transcribe or gpt-live-transcribe |
| 2027-02-26 | OpenAI | `/v1/audio/translations` | v1/realtime/translations |
| 2027-03-02 | Microsoft Foundry | `MAI-Thinking-1` | a current model (Microsoft names none) |
| 2027-03-06 | Microsoft Foundry | `DeepSeek-V4.1-Flash-1017`, `DeepSeek-V4.1-Flash` | a current model (Microsoft names none) |
| 2027-03-15 | Google | `gemini-2.5-flash-image` | gemini-3.1-flash-lite-image |
| 2027-03-17 | Azure OpenAI | `gpt-5-codex` | a current model (Microsoft names none) |
| 2027-03-31 | Google | `gemini-2.5-flash-native-audio-preview-12-2025` | gemini-4-live |
| 2027-04-01 | OpenAI | `gpt-5.4-nano`, `gpt-5.4-nano-2026-03-17` | gpt-6-luna |
| 2027-04-01 | OpenAI | `gpt-5.3-codex`, `gpt-5.1`, `gpt-5.1-2025-11-13` | gpt-6.2-sol |
| 2027-05-07 | Google | `gemini-3.1-flash-lite` | gemini-3.5-flash-lite |
| 2027-06-01 | OpenAI | `gpt-live-1` | gpt-live-1.1 |
| 2027-08-10 | Microsoft Foundry | `Cohere-rerank-v5-fast`, `Cohere-rerank-v5-pro`, `Cohere-Embed-V5-Fast`, `Cohere-Embed-V5-Pro` | a current model (Microsoft names none) |
| 2028-05-14 | Google | `gemini-embedding-001` | gemini-embedding-2 |

Sources (each entry links its own in `registry.json`):
- https://aistudio.google.com/docs/deprecations
- https://developers.openai.com/api/docs/deprecations
- https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
- https://platform.claude.com/docs/en/about-claude/model-deprecations

The same scanner runs in the browser at [deadlinefix.com/ai-model-retirement](https://deadlinefix.com/ai-model-retirement)
(paste code or drop an n8n export). Found something missing or a date that moved? Open an issue with the provider's link.

## Tests

```
node test_scanner.js && node test_cli.js
```

MIT licensed. Not affiliated with OpenAI, Anthropic, Google or n8n.
