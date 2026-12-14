**Lens** is a Craft CMS plugin that uses AI to generate metadata for images in your asset library (alt text, titles, descriptions, tags, focal points, and content detection for faces, NSFW, watermarks, and brands) and makes that metadata searchable from the native asset browser and image picker, with pre-built views, custom filters, and full-text search across tags, titles, descriptions, alt text, and OCR.

Descriptions, tags, OCR, and search are part of Pro. See [Editions](Editions) for what each edition includes.

Editors edit every generated field inline on the asset edit page, add their own tags alongside AI tags, and revert any field to its AI value in one click. Edits and user-added tags survive re-analysis.

Image Assessment (local sharpness, exposure, contrast, compression, and color profile checks) is optional and disabled by default. It requires the Imagick PHP extension, which Lens also uses to resize images before upload and, in Pro, to detect duplicates.

## Setup

- [Getting Started](Getting-Started). Installation, first-time setup, and choosing an AI provider.
- [Configuration](Configuration). Config file settings and environment variables.
- [Editions](Editions). Lite (free) versus Pro feature comparison.

## Developer

- [Templating](Templating). Twig global methods and analysis record properties.
- [Asset Query Extensions](Asset-Query-Extensions). Filter assets by AI metadata in Twig queries.
- [Condition Rules](Condition-Rules). Custom condition rules for element sources.
- [Console Commands](Console-Commands). CLI commands for processing, stats, and maintenance.

## Reference

- [Cost & Pricing](Cost-and-Pricing). Per-image costs by provider and model.
- [Privacy & Data](Privacy-and-Data). What data is sent, stored, and how providers handle it.
- [Logs](Logs). Turning on detailed logs and reading them when something goes wrong.
