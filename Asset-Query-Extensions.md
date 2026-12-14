Lens attaches a behavior to Craft's `AssetQuery` that adds filter methods for narrowing results by Lens analysis data (people detection, NSFW flag, watermarks, brands, quality metrics, tags, OCR text, duplicates, and more). All methods return the `AssetQuery` instance and are chainable.

Some methods require Pro; image-quality methods require enabled Image Assessment plus Imagick, and duplicate methods require Imagick. Calling a method that isn't available is a silent no-op: the query still runs, it just skips that filter.

## Usage Examples

```twig
{# Assets with people detected #}
{% set peoplePhotos = craft.assets()
    .lensContainsPeople(true)
    .all() %}

{# Assets where AI alt text confidence is high #}
{% set trustedAssets = craft.assets()
    .lensConfidenceAbove(0.8)
    .all() %}

{# Requires Pro. Substring match on text read from images (not a ranked full-text search) #}
{% set textAssets = craft.assets()
    .lensTextSearch('invoice')
    .all() %}

{# Blurry assets that need attention. Requires enabled Image Assessment and Imagick #}
{% set poorAssets = craft.assets()
    .lensBlurry(true)
    .all() %}

{# Combine multiple filters #}
{% set results = craft.assets()
    .lensContainsPeople(true)
    .lensNsfwFlagged(false)
    .lensConfidenceAbove(0.7)
    .all() %}

{# Requires Pro. Match assets tagged with 'sunset' #}
{% set sunsetPhotos = craft.assets()
    .lensTag('sunset')
    .all() %}
```

## Method Reference

### Analysis state

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensStatus()` | `string\|array\|null` | Pro | Filter by analysis status. Single values: `pending`, `processing`, `completed`, `failed`. Pseudo-values: `untagged` (no analysis record, or status `pending` or `failed`), `analyzed` (status `completed`). An array matches any of the given statuses; the pseudo-values only work as a single value, not inside an array. |
| `lensUnprocessed()` | `?bool` | Lite & Pro | `true`: assets Lens has never analyzed, plus those that are `pending` or `failed`. `false`: everything else. |
| `lensProcessedFrom()` | `?DateTimeInterface` | Lite & Pro | Start of the `processedAt` range (inclusive). |
| `lensProcessedTo()` | `?DateTimeInterface` | Lite & Pro | End of the `processedAt` range. The whole day you pass is included. |

### Confidence

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensConfidenceAbove()` | `?float` | Lite & Pro | Alt text confidence at or above threshold (0.0-1.0). |
| `lensConfidenceBelow()` | `?float` | Lite & Pro | Alt text confidence below threshold (0.0-1.0). |

### People and safety

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensContainsPeople()` | `?bool` | Lite & Pro | Filter by the `containsPeople` flag. |
| `lensFaceCountPreset()` | `?string` | Lite & Pro | Face count bucket: `'0'` (no people), `'1'` (individual), `'2-5'` (small group), `'6+'` (large group). |
| `lensNsfwFlagged()` | `?bool` | Lite & Pro | `true`: NSFW score ≥ 0.5. `false`: NSFW score < 0.5, or no score yet. Assets Lens has never analyzed are not included. |
| `lensNsfwScoreMin()` | `?float` | Lite & Pro | Minimum NSFW score (0.0-1.0, inclusive). |
| `lensNsfwScoreMax()` | `?float` | Lite & Pro | Maximum NSFW score (0.0-1.0, inclusive). |

### Watermarks and brands

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasWatermark()` | `?bool` | Lite & Pro | Filter by watermark presence. |
| `lensWatermarkType()` | `?string` | Lite & Pro | Single watermark type: `text`, `logo`, `stock`, `copyright`, or `unknown`. |
| `lensWatermarkTypes()` | `?array` | Lite & Pro | Multiple watermark types (same values as `lensWatermarkType`). |
| `lensStockProvider()` | `string\|array\|null` | Pro | Stock photo provider name (e.g. "Shutterstock", "Getty", "iStock", "Adobe Stock"). Case-insensitive. |
| `lensContainsBrandLogo()` | `?bool` | Lite & Pro | Filter by brand logo presence. |
| `lensDetectedBrand()` | `?string` | Lite & Pro | Match a specific detected brand name. |

### Tags (Pro)

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensTag()` | `string\|array\|null` | Pro | Filter by tag. An array matches assets tagged with **any** of the given tags. Case-insensitive. |
| `lensTagsAll()` | `?array` | Pro | Filter by tags. Matches assets tagged with **every** given tag. |

### Focal point

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasFocalPoint()` | `?bool` | Lite & Pro | Filter by Craft's native focal point on the asset (not AI-detected). `true` when a focal point is set. |

### Image quality

All methods in this group require Image Assessment to be enabled and Imagick to be available. Otherwise they are silent no-ops.

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensSharpnessBelow()` | `?float` | Lite & Pro | Sharpness score below threshold (0.0-1.0). Excludes assets with no sharpness data. |
| `lensBlurry()` | `?bool` | Lite & Pro | `true`: sharpness below the blurry threshold (0.3). Passing `false` has no filtering effect. |
| `lensExposureIssues()` | `?bool` | Lite & Pro | `true`: exposure outside 0.3-0.7 (too dark or too bright). `false`: within the normal range. |
| `lensTooDark()` | `?bool` | Lite & Pro | `true`: low exposure, high shadow clipping. Passing `false` has no filtering effect. |
| `lensTooBright()` | `?bool` | Lite & Pro | `true`: high exposure, high highlight clipping. Passing `false` has no filtering effect. |
| `lensLowContrast()` | `?bool` | Lite & Pro | `true`: contrast score below 0.45. Passing `false` has no filtering effect. |

### Text in image (Pro)

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasTextInImage()` | `?bool` | Pro | `true`: OCR-extracted text is present. `false`: no extracted text. |
| `lensTextSearch()` | `?string` | Pro | Substring match on text read from the image (not a ranked full-text search). |

### Provider metadata

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensProvider()` | `string\|array\|null` | Lite & Pro | Filter by AI provider name (`openai`, `gemini`, `claude`). |
| `lensProviderModel()` | `string\|array\|null` | Lite & Pro | Filter by the provider model used for analysis. |

### Duplicates (Pro)

Both methods require Imagick because perceptual hashing uses the bounded Imagick image pipeline.

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasDuplicates()` | `?bool` | Pro | `true`: asset belongs to an unresolved duplicate pair. `false`: no unresolved duplicates. |
| `lensSimilarTo()` | `?int` | Pro | Match images in the same duplicate group as the given asset ID. The given asset is included in the results. |

## Notes

- All methods return the `AssetQuery` instance for chaining.
- Pass `null` to any method to remove that filter.
- The date methods take a date, not text. In Twig, wrap the value: `.lensProcessedFrom(date('2026-01-01'))`.
- Filters that read analysis data skip assets Lens has never analyzed. For example, `lensContainsPeople(false)` returns analyzed images without people, not unanalyzed ones. `lensUnprocessed`, `lensStatus('untagged')`, `lensHasFocalPoint`, and `lensHasDuplicates` are the exceptions.
- Boolean filters that only apply on `true` (passing `false` is a no-op): `lensBlurry`, `lensTooDark`, `lensTooBright`, `lensLowContrast`.
- Boolean filters that branch on both `true` and `false`: `lensContainsPeople`, `lensNsfwFlagged`, `lensHasWatermark`, `lensContainsBrandLogo`, `lensHasFocalPoint`, `lensExposureIssues`, `lensHasTextInImage`, `lensHasDuplicates`, `lensUnprocessed`.
- If a Lens filter fails, Lens drops all Lens filters from that query, logs a warning, and shows a one-time notice in the control panel. The query still runs, just without the Lens filters.
- The `lensApply*()` and `lensAddRawWhere()` methods are internal and meant for condition rules only.

## Related

- [Templating](Templating): Twig global methods and analysis record properties
- [Condition Rules](Condition-Rules): Use Lens conditions in element sources
