# Getting Started

## Installation

### From the Plugin Store

1. Go to **Settings** &rarr; **Plugins** in your Craft control panel
2. Search for "Lens"
3. Click **Install**

### With Composer

```bash
composer require vitordiniz22/craft-lens
php craft plugin/install lens
```

## First-Time Setup

1. Navigate to **Lens** &rarr; **Settings** in the control panel
2. Select your AI provider (OpenAI, Gemini, or Claude)
3. Enter your API key (supports environment variables like `$OPENAI_API_KEY`)
4. Choose which volumes to enable for analysis
5. Upload an image - Lens analyzes it automatically and displays results in the analysis panel

## Adding the Analysis Panel

Add the **Lens Analysis** field layout element to any volume's field layout to see the full analysis panel directly in the asset editor:

1. Go to **Settings** &rarr; **Assets**
2. Click the volume you want to configure
3. Go to the **Field Layout** tab
4. Drag the **Lens Analysis** element into your layout
5. Save the volume

The panel shows all AI-generated metadata across 7 sections: content, taxonomy, quality, safety, OCR, technical details, and related assets. All fields are editable inline with revert-to-AI support.

## Applying AI Suggestions

Lens generates metadata but doesn't automatically overwrite your asset fields. Each suggestion has an **Apply** button that copies the AI-generated value to the actual Craft asset field:

- **Apply Title** — sets the asset's title to the AI suggestion
- **Apply Alt Text** — sets the asset's native alt text field to the AI suggestion
- **Apply Focal Point** — sets the asset's focal point to the AI-detected coordinates

With the Pro edition, you can enable `requireReviewBeforeApply` (on by default) so that assets go through the [Review Queue](Editions) before suggestions can be applied. This setting is ignored in Lite — assets are always marked as completed immediately.

You can also **reprocess** any individual asset from the analysis panel to get fresh results, for example after switching AI providers.

## Choosing an AI Provider

Lens supports three AI providers. All produce the same analysis fields; they differ in cost, speed, and quality.

| Provider | Recommended Model | Strengths |
|----------|------------------|-----------|
| **OpenAI** | GPT-5.4-mini | Good balance of cost and quality |
| **Google Gemini** | Gemini 2.5 Flash Lite | Lowest cost per image |
| **Anthropic Claude** | Claude Sonnet 4.6 | High accuracy, strong with nuanced content |

You can switch providers at any time. Re-analyze existing assets with the new provider using the console commands or Bulk Processing.

## Permissions

Lens registers one permission: `accessPlugin-lens`. Users need this permission to access the Lens CP section and see the analysis panel in asset editors. Assign it via **Settings** &rarr; **Users** &rarr; **Permissions**.

## Next Steps

- [Configuration](Configuration) - Customize settings via config file
- [Console Commands](Console-Commands) - Process assets from the CLI
- [Templating](Templating) - Use AI metadata in your Twig templates
