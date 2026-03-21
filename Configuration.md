# Configuration

## Config File

You can override Lens settings via a config file. Create `config/lens.php` in your Craft project:

```php
<?php

return [
    'aiProvider' => 'openai',
    'openaiApiKey' => '$OPENAI_API_KEY',
    'openaiModel' => 'gpt-5-mini',
    'autoProcessOnUpload' => true,
    'requireReviewBeforeApply' => true,
    'enabledVolumes' => ['*'],
];
```

All API key fields support Craft's environment variable syntax (`$ENV_VAR`).

## Settings Reference

| Setting | Default | Description |
|---------|---------|-------------|
| `aiProvider` | `openai` | AI provider: `openai`, `gemini`, or `claude` |
| `openaiApiKey` | | OpenAI API key (supports `$ENV_VAR` syntax) |
| `openaiModel` | `gpt-5-mini` | Model: `gpt-5.2`, `gpt-5-mini`, `gpt-5-nano` |
| `geminiApiKey` | | Google Gemini API key |
| `geminiModel` | `gemini-2.5-flash` | Model: `gemini-2.5-flash`, `gemini-2.5-flash-lite`, `gemini-2.5-pro` |
| `claudeApiKey` | | Anthropic Claude API key |
| `claudeModel` | `claude-sonnet-4-5-20250929` | Model: `claude-sonnet-4-5-*`, `claude-opus-4-5-*`, `claude-haiku-4-5-*` |
| `autoProcessOnUpload` | `true` | Analyze assets automatically when uploaded or replaced |
| `requireReviewBeforeApply` | `true` | Require manual approval before applying AI suggestions |
| `enabledVolumes` | `['*']` | Volume UIDs to process, or `['*']` for all |
| `enableSemanticSearch` | `false` | Replace native search in asset selector modals with Lens AI search |
| `logRetentionDays` | `30` | Days to retain log entries |

## Volume Configuration

By default, Lens processes images in all volumes (`['*']`). To limit processing to specific volumes, pass an array of volume UIDs:

```php
'enabledVolumes' => [
    'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
    'b2c3d4e5-f6a7-8901-bcde-f12345678901',
],
```

You can find volume UIDs in **Settings** &rarr; **Filesystems & Volumes** or in your `project.yaml`.

## Environment Variables

Store API keys in your `.env` file:

```
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AIza...
CLAUDE_API_KEY=sk-ant-...
```

Then reference them in your config:

```php
'openaiApiKey' => '$OPENAI_API_KEY',
```
