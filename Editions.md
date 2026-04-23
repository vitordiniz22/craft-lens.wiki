Lens is available in two editions: **Lite** (free) and **Pro** (paid).

## Lite (Free)

Lite includes everything you need to run AI analysis and wire the results into Craft:

- Full AI analysis for every image: alt text, titles, dominant colors, focal points, people detection, face counts, NSFW scoring, watermark detection, brand recognition.
- Auto-processing on upload, replace, and restore.
- Analysis panel in the asset editor (field layout element), with four sections visible on Lite: Description, Focal Point, Image Assessment, Flags & Detection.
- Inline editing for every editable AI field, with one-click revert to the AI's original value.
- Apply suggested title, alt text, and focal point to the asset's native Craft fields.
- Multisite translations: per-site alt text and titles generated in a single AI request, deduplicated by base language.
- Dashboard with coverage, health, and setup guidance.
- **15 condition rules** for element sources (see [Condition Rules](Condition-Rules) for the full list).
- **9 pre-built asset sources** under the Lens section in the asset index: Not Analysed, Failed Analyses, Missing Alt Text, NSFW Flagged, File Too Large, Missing Focal Point, Contains People, Has Watermark, Has Brand Logo. Plus the scoped "All Images" view.
- **28 asset query methods** for Twig templates (see [Asset Query Extensions](Asset-Query-Extensions)).
- Console commands (every command except `lens/stats/scan-duplicates`, which is Pro).

## Pro (Paid)

Pro adds scale, discovery, and review features for managing large asset libraries.

**Everything in Lite, plus:**

- **Long descriptions**: AI-generated, paragraph-length descriptions of each image, displayed and editable in the Description section of the analysis panel.
- **Tag editing**: manage the tag list inline in the analysis panel, adding your own or removing ones the AI got wrong. The Taxonomy and Extracted Text sections of the panel also become visible on Pro.
- **OCR text extraction and indexing**: extracted text is read off every image, stored on the analysis record, and fed into the search index. Display is read-only.
- **Semantic asset search** over alt text, titles, descriptions, tags, and OCR text. Lens's matches are merged into Craft's native search results everywhere Craft runs an asset search, including the asset browser and the picker modals used on relation fields, so a query like "outdoor" also ranks assets whose tags or descriptions describe outdoor scenes. Requires `enableSemanticSearch = true` in settings.
- **Review Queue** with two modes, Focus View (single-asset review) and Bulk Actions (grid with checkboxes). Every field stays editable inline during review. The queue only populates when `requireReviewBeforeApply = true` in settings; the nav item is also gated on that setting being on.
- **Bulk Processing** across entire volumes with real-time progress tracking, cost estimation, and failed-asset retry.
- **Duplicate Detection** via perceptual hashing, with inline similar-asset alerts on the asset edit page.
- **"Analyze with Lens"** bulk element action on the asset index, which queues analysis for the selected assets.
- **8 additional condition rules**: Status, Stock Provider, Has Text in Image, Tags (any of), Tags (all of), Dominant Color, Has Duplicates, Similar To.
- **9 additional asset query methods**: `lensStatus`, `lensTag`, `lensTagsAll`, `lensColor`, `lensStockProvider`, `lensHasDuplicates`, `lensSimilarTo`, `lensTextSearch`, `lensHasTextInImage`.
- **Usage & Costs section** on the dashboard: total spend, per-asset average, token usage, provider breakdown, and monthly trends.
- **`Needs Review`** source listed in the asset index's Lens sidebar when `requireReviewBeforeApply = true`.
- **`Has Duplicates`** source listed in the asset index's Lens sidebar when GD is installed, showing images with unresolved duplicate pairs.
- **`lens/stats/scan-duplicates`** console command for a full perceptual-hash scan across the library.

> _Screenshot: The native Craft asset browser with the Lens sources rail expanded (Not Analysed, NSFW Flagged, Has Watermark, Contains People, and others) and a typed query ranking results by Lens metadata._

> _Screenshot: Review Queue Focus View, showing a single asset preview on the left, editable analysis fields on the right, and the A / R / ← / → keyboard-shortcut hints in the footer._

## Purchase

Available on the [Craft Plugin Store](https://plugins.craftcms.com/lens).

## Related

- [Configuration](Configuration): Settings reference with edition-specific notes
- [Cost & Pricing](Cost-and-Pricing): Per-image costs by provider and model
- [Templating](Templating): Use AI metadata in your Twig templates
