Lens attaches a behavior to Craft's `AssetQuery` that adds filter methods for narrowing results by Lens analysis data (people detection, NSFW flag, watermarks, brands, quality metrics, tags, colors, OCR text, duplicates, and more). All methods return the `AssetQuery` instance and are chainable.

Some methods require Pro; some require the Imagick or GD PHP extension. Calling a method that isn't available (wrong edition, missing extension) is a silent no-op: the query still runs, it just skips that filter.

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

{# Requires Pro. Substring search across OCR text (LIKE, not full-text) #}
{% set textAssets = craft.assets()
    .lensTextSearch('invoice')
    .all() %}

{# Blurry assets that need attention. Requires Imagick or GD #}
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

{# Requires Pro. Assets containing a specific color (HSL-matched with tolerance) #}
{% set redAssets = craft.assets()
    .lensColor('#FF0000')
    .lensColorTolerance(15)
    .all() %}

{# Assets at or above 1 MB #}
{% set largeAssets = craft.assets()
    .lensTooLarge(true)
    .all() %}
```

## Method Reference

### Analysis state

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensStatus()` | `string\|array\|null` | Pro | Filter by analysis status. Single values: `pending`, `processing`, `completed`, `failed`, `pending_review`, `approved`, `rejected`. Pseudo-values: `untagged` (no analysis record, or pending/failed), `analyzed` (completed, pending_review, or approved). An array matches any of the given statuses. |
| `lensUnprocessed()` | `?bool` | Lite & Pro | `true`: assets with no analysis row or a status in `unprocessedStatuses()` (pending, failed, rejected). `false`: everything else. |
| `lensProcessedFrom()` | `?DateTimeInterface` | Lite & Pro | Start of the `processedAt` range (inclusive). |
| `lensProcessedTo()` | `?DateTimeInterface` | Lite & Pro | End of the `processedAt` range (inclusive to end-of-day). |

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
| `lensNsfwFlagged()` | `?bool` | Lite & Pro | `true`: NSFW score ≥ 0.5. `false`: NSFW score < 0.5 **or** NULL (unanalyzed). |
| `lensNsfwScoreMin()` | `?float` | Lite & Pro | Minimum NSFW score (0.0-1.0, inclusive). |
| `lensNsfwScoreMax()` | `?float` | Lite & Pro | Maximum NSFW score (0.0-1.0, inclusive). |

### Watermarks and brands

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasWatermark()` | `?bool` | Lite & Pro | Filter by watermark presence. |
| `lensWatermarkType()` | `?string` | Lite & Pro | Single watermark type: `text`, `logo`, `stock`, `copyright`, `ai`, or `unknown`. |
| `lensWatermarkTypes()` | `?array` | Lite & Pro | Multiple watermark types (same values as `lensWatermarkType`). |
| `lensStockProvider()` | `string\|array\|null` | Pro | Stock photo provider name (e.g. "Shutterstock", "Getty", "iStock", "Adobe Stock"). Case-insensitive. |
| `lensContainsBrandLogo()` | `?bool` | Lite & Pro | Filter by brand logo presence. |
| `lensDetectedBrand()` | `?string` | Lite & Pro | Match a specific detected brand name (JSON-path search on `detectedBrands`). |

### Tags (Pro)

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensTag()` | `string\|array\|null` | Pro | Filter by tag. An array matches assets tagged with **any** of the given tags. Case-insensitive. |
| `lensTagsAll()` | `?array` | Pro | Filter by tags. Matches assets tagged with **every** given tag. |

### Color (Pro)

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensColor()` | `?string` | Pro | Filter by hex color (e.g. `'#FF5733'`). Matches any stored color on the asset, not only the most prominent, using HSL-space tolerance. Requires Imagick or GD. |
| `lensColorTolerance()` | `?int` | Pro | HSL tolerance (0-100) paired with `lensColor()`. Falls back to `ColorMatcher::DEFAULT_TOLERANCE` when null. |

### Focal point

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasFocalPoint()` | `?bool` | Lite & Pro | Filter by Craft's native focal point on the asset (not AI-detected). `true` when a focal point is set. |

### File size

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensTooLarge()` | `?bool` | Lite & Pro | `true`: file size ≥ 1,000,000 bytes. Passing `false` has no filtering effect. |
| `lensFileSizeMinMb()` | `?float` | Lite & Pro | Minimum file size in MB (inclusive). 1 MB = 1,048,576 bytes. |
| `lensFileSizeMaxMb()` | `?float` | Lite & Pro | Maximum file size in MB (inclusive). |

### Image quality

All methods in this group require Imagick or GD. Without either, they are silent no-ops.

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
| `lensTextSearch()` | `?string` | Pro | Substring search across extracted OCR text using a `LIKE` query (not full-text). |

### Provider metadata

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensProvider()` | `string\|array\|null` | Lite & Pro | Filter by AI provider name (`openai`, `gemini`, `claude`). |
| `lensProviderModel()` | `string\|array\|null` | Lite & Pro | Filter by the provider model used for analysis. |

### Duplicates (Pro)

Both methods require `DuplicateSupport` (Imagick or GD, since perceptual hashing depends on it).

| Method | Parameter | Edition | Description |
|--------|-----------|---------|-------------|
| `lensHasDuplicates()` | `?bool` | Pro | `true`: asset belongs to an unresolved duplicate pair. `false`: no unresolved duplicates. |
| `lensSimilarTo()` | `?int` | Pro | Match images sharing a duplicate cluster with the given asset ID. |

## Notes

- All methods return the `AssetQuery` instance for chaining.
- Pass `null` to any method to remove that filter.
- Boolean filters that only apply on `true` (passing `false` is a no-op): `lensBlurry`, `lensTooDark`, `lensTooBright`, `lensLowContrast`, `lensTooLarge`.
- Boolean filters that branch on both `true` and `false`: `lensContainsPeople`, `lensNsfwFlagged`, `lensHasWatermark`, `lensContainsBrandLogo`, `lensHasFocalPoint`, `lensExposureIssues`, `lensHasTextInImage`, `lensHasDuplicates`, `lensUnprocessed`.
- When a Lens filter throws internally, the behavior restores the clean subquery, nulls the offending filter, logs a warning, and surfaces a one-time CP notice. The query still runs, just without that filter.
- The `lensApply*()` methods on the behavior are internal and meant for condition rules only.

## Related

- [Templating](Templating): Twig global methods and analysis record properties
- [Condition Rules](Condition-Rules): Use Lens conditions in element sources
