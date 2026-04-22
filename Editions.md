Lens is available in two editions: **Lite** (free) and **Pro** (paid).

## Lite (Free)

Lite includes everything you need for AI-powered asset analysis on individual assets:

- Full AI analysis for every image (alt text, titles, descriptions, colors, focal points, people detection, NSFW scoring, watermark detection, brand recognition)
- Auto-processing on upload
- Analysis panel in the asset editor (field layout element)
- Inline editing with revert-to-AI
- Apply title, alt text, and focal point to assets
- Multisite translations (per-site alt text and titles)
- Dashboard with overview stats and setup guidance
- 7 condition rules for element sources (NSFW Flagged, Has Focal Point, Contains People, Watermark Flagged, Contains Brand Logo, Watermark Type, Web Readiness)
- 9 asset source filters in the native asset index under the Lens section (Not Analysed, Failed Analyses, Missing Alt Text, NSFW Flagged, File Too Large, Missing Focal Point, Contains People, Has Watermark, Has Brand Logo)
- 17 asset query methods for Twig templates
- All console commands
- Structured logging (dev installs)

## Pro (Paid)

Pro adds scale and discovery features for managing large asset libraries:

**Everything in Lite, plus:**

- **Semantic tag editing**: add and remove AI-generated tags inline in the analysis panel
- **OCR text editing and search**: edit extracted text on the analysis panel; the extracted text feeds the semantic search index
- **Semantic Asset Search** replaces Craft's native search in the asset index and in selector modals with BM25 ranking over AI-generated alt text, titles, descriptions, tags, and OCR text (also requires `enableSemanticSearch = true`; toggle it off in Settings to fall back to Craft's default filename search)
- **Review Queue** with Focus and Bulk modes, keyboard shortcuts (A/R), and inline editing (also requires `requireReviewBeforeApply = true`)
- **Bulk Processing** with real-time progress tracking, cost estimation, and failed-asset retry
- **Duplicate Detection** via perceptual hashing, with inline similar-asset alerts on the asset edit page
- **Analyze with Lens** bulk element action on the asset index (queues analysis for the selected assets)
- **3 additional condition rules**: Lens Status, Stock Provider, Has Text in Image
- **7 additional asset query methods** for Twig templates (`lensStatus`, `lensTag`, `lensColor`, `lensStockProvider`, `lensHasDuplicates`, `lensTextSearch`, `lensHasTextInImage`)
- **Cost projections and spend aggregates** across the library, with per-asset, per-provider, and monthly breakdowns on the dashboard

> _Screenshot: The native Craft asset index with the Lens sources rail expanded (Not Analysed, NSFW Flagged, Has Watermark, Contains People, and others) and a semantic search query active in the top search box._ **(work in progress)**

> _Screenshot: Review Queue in Focus mode, showing a single asset preview on the left, editable analysis fields on the right, and the A/R keyboard-shortcut hints in the footer for approve/reject._ **(work in progress)**

## Feature Availability

Use the `lens.isFeatureAvailable()` Twig method to check whether a feature is available in the current edition:

```twig
{% if lens.isFeatureAvailable('duplicates') %}
    {# Show duplicate detection UI #}
{% endif %}
```

Available feature keys: `analysis`, `duplicates`, `tag_extraction`, `title_generation`, `alt_text_generation`. Unknown keys return `true` by default.

## Purchase

Available on the [Craft Plugin Store](https://plugins.craftcms.com/lens).

## Related

- [Configuration](Configuration): Settings reference with edition-specific notes
- [Cost & Pricing](Cost-and-Pricing): Per-image costs by provider and model
- [Templating](Templating): Use AI metadata in your Twig templates
