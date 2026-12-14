Lens uses your own AI provider API keys. You pay the AI provider directly for each image analyzed.

## Typical Costs Per Image

Cost is billed strictly per token. Each analysis consumes some input tokens (mostly driven by the image's resolution, plus a fixed prompt; each provider has its own image-to-token encoding) and some output tokens (length of the AI response). The per-image estimates below assume typical inputs; your actual costs will shift with image dimensions and response length. Check your provider's pricing page for current rates.

A few things lower or raise the cost of each image. Lens shrinks large images before sending them, which keeps input tokens down. Lite analyses cost a little less than Pro ones, because Lite does not ask for descriptions, tags, or text in the image. Custom Instructions are added to every request, so long ones raise the cost slightly.

| Provider | Model | Input (per 1M tokens) | Output (per 1M tokens) | Approximate Cost Per Image |
|----------|-------|-----------------------|------------------------|----------------------------|
| OpenAI | GPT-6.1 Sol | $2.00 | $10.00 | ~$0.01-0.03 |
| OpenAI | GPT-6.1 Terra | $1.00 | $5.00 | ~$0.005-0.015 |
| OpenAI | GPT-6 Luna | $0.10 | $0.50 | ~$0.0005-0.002 |
| OpenAI | GPT-5.6 Sol | $4.00 | $20.00 | ~$0.02-0.05 |
| OpenAI | GPT-5.6 Terra | $2.00 | $12.00 | ~$0.01-0.03 |
| OpenAI | GPT-5.6 Luna | $0.20 | $1.20 | ~$0.001-0.003 |
| OpenAI | GPT-5.4 | $2.50 | $15.00 | ~$0.01-0.03 |
| OpenAI | GPT-5.4-mini | $0.75 | $4.50 | ~$0.003-0.01 |
| OpenAI | GPT-5.4-nano | $0.20 | $1.25 | ~$0.001-0.003 |
| Google | Gemini 3.8 Flash | $0.75 | $3.75 | ~$0.003-0.01 |
| Google | Gemini 3.1 Pro | $2.00 (≤200k) / $4.00 (>200k) | $12.00 (≤200k) / $18.00 (>200k) | ~$0.01-0.03 |
| Google | Gemini 3.5 Flash Lite | $0.30 | $2.50 | ~$0.002-0.006 |
| Google | Gemini 2.5 Flash | $0.30 | $2.50 | ~$0.001-0.005 |
| Google | Gemini 2.5 Flash Lite | $0.10 | $0.40 | ~$0.0005-0.002 |
| Google | Gemini 2.5 Pro | $1.25 (≤200k) / $2.50 (>200k) | $10.00 (≤200k) / $15.00 (>200k) | ~$0.01-0.03 |
| Anthropic | Claude Sonnet 5 | $2.00 | $10.00 | ~$0.01-0.03 |
| Anthropic | Claude Opus 5.5 | $4.00 | $20.00 | ~$0.02-0.05 |
| Anthropic | Claude Sonnet 4.6 | $3.00 | $15.00 | ~$0.01-0.03 |
| Anthropic | Claude Opus 4.6 | $5.00 | $25.00 | ~$0.02-0.05 |
| Anthropic | Claude Haiku 4.5 | $1.00 | $5.00 | ~$0.003-0.01 |

> Prices verified 2026-09-26 against the official OpenAI, Anthropic, and Google Gemini pricing pages. The GPT-6 rates were added with Lens 1.1.2 on 2026-10-29. Vendor rates change; always confirm on the provider's site before budgeting.
>
> OpenAI rates are the short-context tier. OpenAI charges 2x input and 1.5x output on requests above 272k input tokens. A single-image analysis is a few thousand tokens, so that tier never applies here.
>
> The GPT-5.6 and GPT-5.4 models are not deprecated and stay selectable. GPT-6 Luna costs less than any of them, so most sites on an older OpenAI model are better off moving to a GPT-6 one.
>
> Gemini 3.8 Flash is on introductory pricing through December 31, 2026. From January 1, 2027 it costs $1.50 input and $7.50 output per 1M tokens. Gemini 3 models can spend thinking tokens, which Google bills as output; Lens includes them in the cost it records.
>
> Gemini 3.1 Pro is a preview model (`gemini-3.1-pro-preview`) and the newest Pro model Google offers.
>
> Claude Sonnet 4.6, Opus 4.6, and the Gemini 2.5 models are not deprecated and stay selectable. Since September 18, 2026, Google only serves Gemini 2.5 to Google Cloud projects that used it before; newer projects get a "no longer available to new users" error, so pick a Gemini 3 model instead.

## Token Tracking

Lens tracks input and output tokens for every analysis. You can see:

- **Provider and model** in the analysis panel header, alongside the analyzed-at timestamp
- **Per-asset cost** in the same header (Pro only)
- **Total spent, processed count, average per asset, and tokens used** on the dashboard's Usage & Costs strip, with a Monthly Trend table below when enough history exists (Pro only)
- **Cost projection** before starting bulk processing: estimated total, per-image, and model (Pro only)

The totals cover each image's latest analysis. Re-analyzing an image replaces its earlier cost, and failed or cancelled requests are not counted, so use your provider's billing page for exact spend.

## Cost Optimization Tips

- Start with a cheaper model (GPT-6 Luna, Gemini 3.5 Flash Lite, Claude Haiku 4.5) to test results before committing to a more expensive one
- Multisite translations are generated in a single AI request, so additional languages don't multiply costs
- Edit AI suggestions directly in the analysis panel instead of re-analyzing. Inline edits don't use tokens. Anything that runs an analysis does: uploads and file replacements (with Auto-Process on Upload on), **Re-analyze**, bulk processing, the **Analyze with Lens** action, and retrying failed analyses

## Related

- [Configuration](Configuration): Set up your AI provider and API key
- [Editions](Editions): Lite vs Pro feature comparison
