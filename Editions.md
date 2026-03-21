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
- 10 condition rules for element sources
- 10 asset source filters in the asset index
- 23 asset query methods for Twig templates
- All console commands
- Structured logging (dev installs)

## Pro (Paid)

Pro adds scale and discovery features for managing large asset libraries:

**Everything in Lite, plus:**

- **Semantic tags** (20-25 per asset with confidence scoring)
- **OCR text extraction** (extract and search text from images)
- **Asset Browser** with advanced search, 20+ filters, quick filter presets, and CSV export
- **Review Queue** with Focus and Bulk modes, keyboard shortcuts (A/S/R), and inline editing
- **Bulk Processing** with real-time progress tracking, cost estimation, and failed asset retry
- **Duplicate Detection** via perceptual hashing, with group management and resolution tracking
- **Semantic Asset Search** replaces native search in asset selector modals with AI metadata search
- **Find Duplicates** element action on the asset index
- **2 additional condition rules**: Stock Provider, Has Text in Image
- **Cost tracking** with per-asset costs, total spend, and projections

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
