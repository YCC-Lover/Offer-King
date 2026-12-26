# AI setup · Offer King 2.9.0

[简体中文](../../AI-SETUP.md) · [English](AI-SETUP.md) · [日本語](../ja/AI-SETUP.md) · [한국어](../ko/AI-SETUP.md)

[Get started](README.md) · [Downloads](DOWNLOAD.md) · [Detailed Chinese guide](../../AI-SETUP.md)

**Start without a key.** The schedule, interview notes, rankings, comparisons and backups work without AI. There is no shared key. Providers can charge for model calls, searches and tests; the preset name does not guarantee a free quota.

No shared API key is included. If you are upgrading, check your existing provider status before entering anything again.

## Which tool fits?

| What you have | What to do |
| --- | --- |
| Spreadsheet | **Paste jobs**. Local preview, no AI, even with automatic research enabled. |
| One job advertisement | Create an application and use **Recognize fields offline**. Check values before creation. Leave auto-research off to avoid a follow-up model request. |
| Long description | In the job details, paste the original text (up to 50,000 characters). Remove names, emails and private details first. Only the chosen job model receives it; there is no search. Review the evidence, select suggestions, then save the draft. |
| Only company and role | Enable a web route. Add the city or a precise listing URL to help distinguish matches. |

## Set up search

1. Open **Settings & backup → AI research → Start with free AI**. Enter **your own** [OpenRouter key](https://openrouter.ai/settings/keys) and [Tavily key](https://app.tavily.com/home) in the matching fields. Check both billing plans first.
2. Review the automatic research switch. **Save and enable free configuration** changes company, job and risk routes to this preset, using `openrouter/free` and Tavily. Saving does not run a search.
3. Check the active job route. The local configuration check costs nothing. A live check uses test content and may cost credits; consent only if you want to make those requests. Check model output and search separately.
4. Research one job manually, or opt in and save the automatic preference. It runs once after a single job is created, never while typing, importing a backup or pasting a table. Verify the company and sources, pay units and shared fields. Review or undo prefilled values and explicitly save. A failed request does not delete the job.

![Where to check the active model and search source, in Chinese](https://raw.githubusercontent.com/YCC-Lover/Offer-King/0877c9561f5be47bbc9ad1d6fd8326109f28555f/docs/images/38-ai.png)

## Bring a model

For a supported Chat Completions or Responses endpoint, enter a trusted public HTTPS API base URL, model ID and provider key. Save, test, then **activate** as the default or for a specific task. Task choices override the default. An endpoint still needs structured output support.

For local Ollama on Windows, run your own model at `http://127.0.0.1:11434/v1`. On a phone, loopback refers to the phone. No model server is bundled. Compatible and local models need a separately saved Tavily key for web research. A local model does not make web searches offline.

The original provider route still uses Bailian first for company research, with DeepSeek offline fallback. In this app version, original-route job and risk web tasks require DeepSeek V4 Pro. Flash is not silently upgraded to Pro. Both can extract pasted text.

If a test fails, check the saved task assignment, API base, model ID, quota and search key before retrying. Keys and AI configuration are not included in JSON backups. Never attach keys, private records or raw requests to [feedback](../../../CONTRIBUTING.md).
