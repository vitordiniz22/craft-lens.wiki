# Cost & Pricing

Lens uses your own AI provider API keys. You pay the AI provider directly for each image analyzed.

## Typical Costs Per Image

Estimates vary by image complexity and resolution. Check your provider's pricing page for current rates.

| Provider | Model | Approximate Cost |
|----------|-------|------------------|
| OpenAI | GPT-5.2 | ~$0.01-0.03 |
| OpenAI | GPT-5-mini | ~$0.003-0.01 |
| OpenAI | GPT-5-nano | ~$0.001-0.005 |
| Google | Gemini 2.5 Flash | ~$0.001-0.005 |
| Google | Gemini 2.5 Flash Lite | ~$0.0005-0.003 |
| Google | Gemini 2.5 Pro | ~$0.01-0.03 |
| Anthropic | Claude Sonnet 4.5 | ~$0.01-0.02 |
| Anthropic | Claude Opus 4.5 | ~$0.03-0.06 |
| Anthropic | Claude Haiku 4.5 | ~$0.003-0.01 |

## Token Tracking

Lens tracks input and output tokens for every analysis. You can see:

- **Per-asset cost** in the analysis panel header (provider, model, and cost)
- **Total spend** on the dashboard
- **Average cost per asset** on the dashboard
- **Cost projection** before starting bulk processing (Pro only)

## Cost Optimization Tips

- Start with a cheaper model (GPT-5-mini, Gemini 2.5 Flash) to test results before committing to a more expensive one
- Multisite translations are generated in a single AI request, so additional languages don't multiply costs
- Use `requireReviewBeforeApply` to review results before they're applied, avoiding re-analysis

## Related

- [Configuration](Configuration) — Set up your AI provider and API key
- [Editions](Editions) — Lite vs Pro feature comparison
