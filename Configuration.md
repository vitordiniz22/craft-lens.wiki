## Config File

You can override Lens settings via a config file. Create `config/lens.php` in your Craft project:

```php
<?php

return [
    'aiProvider' => 'openai',
    'openaiApiKey' => '$OPENAI_API_KEY',
    'openaiModel' => 'gpt-6-luna',
    'autoProcessOnUpload' => true,
    'enableQualityAnalysis' => false,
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
| `openaiModel` | `gpt-6-luna` | OpenAI model: GPT-6 Luna (`gpt-6-luna`), GPT-6.1 Terra (`gpt-6.1-terra`), GPT-6.1 Sol (`gpt-6.1-sol`), or the previous generations GPT-5.6 Sol (`gpt-5.6-sol`), Terra (`gpt-5.6-terra`), Luna (`gpt-5.6-luna`) and GPT-5.4 (`gpt-5.4`), Mini (`gpt-5.4-mini`), Nano (`gpt-5.4-nano`). Sites that already picked a model keep it. |
| `geminiApiKey` | | Google Gemini API key |
| `geminiModel` | `gemini-3.8-flash` | Gemini model: 3.8 Flash (`gemini-3.8-flash`), 3.1 Pro (`gemini-3.1-pro-preview`), 3.5 Flash Lite (`gemini-3.5-flash-lite`), or the previous generation 2.5 Flash (`gemini-2.5-flash`), 2.5 Flash Lite (`gemini-2.5-flash-lite`), 2.5 Pro (`gemini-2.5-pro`) |
| `claudeApiKey` | | Anthropic Claude API key |
| `claudeModel` | `claude-sonnet-5` | Claude model: Sonnet 5 (`claude-sonnet-5`), Opus 5.5 (`claude-opus-5-5`), Haiku 4.5 (`claude-haiku-4-5-20251001`), or the previous generation Sonnet 4.6 (`claude-sonnet-4-6`), Opus 4.6 (`claude-opus-4-6`) |
| `autoProcessOnUpload` | `true` | Analyze assets automatically when uploaded, replaced, or restored |
| `enableQualityAnalysis` | `false` | Run local sharpness, exposure, contrast, compression, and color-profile checks. Requires Imagick and enough free memory for a 1568px working image. |
| `customInstructions` | `''` | Extra guidance added to every analysis prompt, such as site context or a style guide. Max 5,000 characters. See [Custom Instructions](#custom-instructions). |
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

## Image Assessment

`enableQualityAnalysis` is disabled by default so local image decoding does not add memory pressure on constrained servers. Enable it in **Lens &rarr; Settings &rarr; Asset Processing** or in `config/lens.php` only when Imagick is installed and the server has enough free memory for a 1568px working image.

When disabled, AI metadata analysis continues normally. Lens does not calculate or display sharpness, exposure, contrast, compression, or color-profile results, and quality filters and condition rules become silent no-ops. A later successful analysis also clears any quality values previously stored for that asset, preventing stale results after an image is replaced.

Image Assessment requires Imagick.

## Custom Instructions

`customInstructions` lets you describe your site and how generated text should read. Set it in **Lens &rarr; Settings &rarr; Asset Processing** or in `config/lens.php`. Lens adds it near the top of every analysis prompt and applies it to alt text, titles, long descriptions, tags, and per-site translations.

Good uses:

- **Site context**, so the AI understands your images: "Photos are from a veterinary clinic; most animals are cats and dogs."
- **Style guide rules**: spelling variant, tone, words to avoid, how to refer to people.

```php
'customInstructions' => 'Photos are from a veterinary clinic. Use British English. Neutral tone, no mood words. Refer to people only as "a person", never describing age, gender, appearance or clothing.',
```

Do not ask for other fields, a different response format, or a different output language. Lens expects a fixed response shape and writes each field in the language of its site, so those requests can make analyses fail.

Rules work best when they are specific. For example, "never describe appearance" may still let the AI mention clothing or glasses; "never describe appearance, clothing or accessories" leaves no room for that.

Changes apply to new analyses. Reanalyze existing assets to update their metadata.

## Image Preparation and Memory

Lens resizes each image to a maximum 1568px longest edge before sending it to the AI provider, and reuses that working image for Image Assessment and duplicate hashing. See [How image processing uses memory](Getting-Started#how-image-processing-uses-memory) for what happens when resizing is not possible.

## Semantic Asset Search

When `enableSemanticSearch` is enabled (Pro only), Lens searches across the titles, alt text, descriptions, tags, detected brands, and text extracted from every image.

Lens does not replace Craft's search. Craft runs its normal search first, then Lens adds its own matches to the results. A query like "outdoor" therefore still finds assets with "outdoor" in the filename, and also ranks assets whose tags or descriptions describe outdoor scenes. Every filter already on the query (volume, source, site, condition rules, Lens filters) still applies, so Lens never adds an asset the query would otherwise exclude.

This applies everywhere Craft runs an asset search:

- **The Assets section** in the control panel.
- **Asset picker modals** (the modal that opens when you pick an asset from a relation field). The search box stays Craft's own; a small Lens badge appears next to it to show that Lens is adding matches.
- **Asset queries with a search term in your own templates or code**, for example `craft.assets().search('outdoor')`.

Terms shorter than 2 characters and excluded terms (`-word`) are ignored on the Lens side.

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
