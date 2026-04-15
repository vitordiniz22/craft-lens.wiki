# Editions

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
- 13 asset source filters in the asset index (Lite-only; Pro replaces these with the Asset Browser)
- 25 asset query methods for Twig templates
- All console commands
- Structured logging (dev installs)

## Pro (Paid)

Pro adds scale and discovery features for managing large asset libraries:

**Everything in Lite, plus:**

- **Semantic tag editing** — add and remove AI-generated tags inline in the analysis panel (tag generation itself runs in both editions)
- **OCR text editing and search** — edit extracted text on the analysis panel and search it via the Asset Browser (extraction runs in both editions)
- **Asset Browser** with advanced search, 20+ filters, quick filter presets, and CSV export (replaces Lite's pre-built asset-index sources)
- **Review Queue** with Focus and Bulk modes, keyboard shortcuts (A/R), and inline editing (also requires `requireReviewBeforeApply = true`)
- **Bulk Processing** with real-time progress tracking, cost estimation, and failed-asset retry
- **Duplicate Detection** via perceptual hashing, with group management and resolution tracking
- **Semantic Asset Search** replaces native search in asset selector modals with AI metadata search (also requires `enableSemanticSearch = true`)
- **Analyze with Lens** bulk element action on the asset index (queues analysis for the selected assets)
- **3 additional condition rules**: Lens Status, Stock Provider, Has Text in Image
- **Cost projections and spend aggregates** across the library (per-asset costs are tracked in both editions)

> _Screenshot: Pro Asset Browser with the left-hand filter rail expanded (NSFW, People, Watermark, Stock Provider, OCR text, etc.), a grid of thumbnails in the centre pane, and the quick-filter presets row above the grid._ **(work in progress)**

> _Screenshot: Review Queue in Focus mode — single asset preview on the left, editable analysis fields on the right, and the A/R keyboard-shortcut hints in the footer for approve/reject._ **(work in progress)**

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

- [Configuration](Configuration) — Settings reference with edition-specific notes
- [Cost & Pricing](Cost-and-Pricing) — Per-image costs by provider and model
- [Templating](Templating) — Use AI metadata in your Twig templates
