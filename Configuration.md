## Config File

You can override Lens settings via a config file. Create `config/lens.php` in your Craft project:

```php
<?php

return [
    'aiProvider' => 'openai',
    'openaiApiKey' => '$OPENAI_API_KEY',
    'openaiModel' => 'gpt-5.4-mini',
    'autoProcessOnUpload' => true,
    'enabledVolumes' => [
        // Volume UIDs (see "Volume Configuration" below)
    ],
];
```

All API key fields support Craft's environment variable syntax (`$ENV_VAR`).

## Settings Reference

| Setting | Default | Description |
|---------|---------|-------------|
| `aiProvider` | `openai` | AI provider: `openai`, `gemini`, or `claude` |
| `openaiApiKey` | | OpenAI API key |
| `openaiModel` | `gpt-5.4-mini` | OpenAI model: GPT-5.4 (`gpt-5.4`), GPT-5.4-mini (`gpt-5.4-mini`), GPT-5.4-nano (`gpt-5.4-nano`) |
| `geminiApiKey` | | Google Gemini API key |
| `geminiModel` | `gemini-2.5-flash` | Gemini model: 2.5 Flash (`gemini-2.5-flash`), 2.5 Flash Lite (`gemini-2.5-flash-lite`), 2.5 Pro (`gemini-2.5-pro`) |
| `claudeApiKey` | | Anthropic Claude API key |
| `claudeModel` | `claude-sonnet-4-6` | Claude model: Sonnet 4.6 (`claude-sonnet-4-6`), Opus 4.6 (`claude-opus-4-6`), Haiku 4.5 (`claude-haiku-4-5-20251001`) |
| `autoProcessOnUpload` | `true` | Analyze assets automatically when uploaded, replaced, or restored |
| `enabledVolumes` | `[]` | Volume UIDs Lens should analyze. Empty disables analysis; Lens only processes volumes whose UID is listed. |
| `enableSemanticSearch` | `false` | Make Craft's asset search smarter by matching on descriptions, tags, and text extracted from every image. Works in the Assets section and in every asset picker. Pro only. |
| `logRetentionDays` | `15` | Days of log history to keep when `LENS_LOGS=true`. Older rows are pruned inline (max once per 24h). Range: 1–365. |

## Volume Configuration

`enabledVolumes` is an explicit opt-in list. The default is `[]`, which means Lens analyzes no assets until a volume is selected. To enable analysis, list the volume UIDs to process:

```php
'enabledVolumes' => [
    'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
    'b2c3d4e5-f6a7-8901-bcde-f12345678901',
],
```

Volume UIDs are available in **Settings** &rarr; **Assets** or in `project.yaml`.

## Semantic Asset Search

When `enableSemanticSearch` is enabled (Pro only), Lens searches across the alt text, descriptions, tags, and text extracted from every image. It affects two places:

- **The main asset browser.** Lens matches are merged into Craft's native search results, so a query like "outdoor" ranks assets whose tags or descriptions describe outdoor scenes, not only assets with "outdoor" in the filename. Every filter already on the element query (volume, source, site, condition rules, Lens filters) still applies.
- **Asset selector modals** (the modal that opens when you pick an asset from a relation field). The modal's search input is switched to Lens search so editors can find the right image by what it depicts.

## Environment Variables

Store API keys in your `.env` file:

```
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AIza...
ANTHROPIC_API_KEY=sk-ant-...
```

Then reference them in your config:

```php
'openaiApiKey' => '$OPENAI_API_KEY',
'claudeApiKey' => '$ANTHROPIC_API_KEY',
```

Lens also reads one of its own env vars:

```
LENS_LOGS=true
```

`LENS_LOGS=true` opts the site into database-backed logging and exposes the **Logs** page in the Lens nav. See the [Logs](Logs) page for the full diagnostic surface.

## Related

- [Getting Started](Getting-Started): Installation and first-time setup
- [Editions](Editions): Lite vs Pro feature comparison
- [Logs](Logs): Diagnosing analysis failures via the in-CP log viewer
