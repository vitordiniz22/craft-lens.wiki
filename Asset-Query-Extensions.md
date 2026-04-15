# Asset Query Extensions

Lens extends Craft's asset queries with AI-powered filtering. All methods are chainable. The query behavior is registered on every `AssetQuery` regardless of edition, so these methods are callable in both Lite and Pro — but the underlying analysis data (and the condition-rule equivalents for `lensStatus`, `lensStockProvider`, and `lensHasTextInImage`) requires a Pro license to produce meaningful results.

## Usage Examples

```twig
{# Assets with people detected #}
{% set peoplePhotos = craft.assets()
    .lensContainsPeople(true)
    .all() %}

{# High-confidence analyses only #}
{% set trustedAssets = craft.assets()
    .lensConfidenceAbove(0.8)
    .all() %}

{# Assets containing specific text (OCR) #}
{% set textAssets = craft.assets()
    .lensTextSearch('invoice')
    .all() %}

{# Blurry assets that need attention #}
{% set poorAssets = craft.assets()
    .lensBlurry(true)
    .all() %}

{# Combine multiple filters #}
{% set results = craft.assets()
    .lensContainsPeople(true)
    .lensNsfwFlagged(false)
    .lensConfidenceAbove(0.7)
    .all() %}

{# Find assets with a specific tag #}
{% set sunsetPhotos = craft.assets()
    .lensTag('sunset')
    .all() %}

{# Find assets by dominant color #}
{% set redAssets = craft.assets()
    .lensColor('#FF0000')
    .all() %}

{# Assets with web readiness issues #}
{% set problematic = craft.assets()
    .lensWebReadinessIssues(['fileTooLarge', 'resolutionTooSmall'])
    .all() %}
```

## Full Method Reference

### Status & Confidence

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensStatus()` | `string\|array\|null` | Filter by analysis status (pending, processing, completed, failed, pending_review, approved, rejected) |
| `lensConfidenceBelow()` | `?float` | Filter by confidence score below threshold (0.0-1.0) |
| `lensConfidenceAbove()` | `?float` | Filter by confidence score above threshold (0.0-1.0) |

### Content & Tags

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensTag()` | `?string` | Filter by a specific AI tag name |
| `lensColor()` | `?string` | Filter by dominant color hex value (e.g. `'#FF5733'`) |
| `lensTextSearch()` | `?string` | Full-text search across extracted text (OCR) in images |

### People & Safety

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensContainsPeople()` | `?bool` | Filter by face/person detection |
| `lensNsfwFlagged()` | `?bool` | Filter by NSFW content flag |

### Watermarks & Brands

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensHasWatermark()` | `?bool` | Filter by watermark presence |
| `lensWatermarkType()` | `?string` | Filter by single watermark type (text, logo, stock, copyright) |
| `lensWatermarkTypes()` | `?array` | Filter by multiple watermark types |
| `lensContainsBrandLogo()` | `?bool` | Filter by brand/logo presence |
| `lensDetectedBrand()` | `?string` | Filter by a specific detected brand name |
| `lensStockProvider()` | `string\|array\|null` | Filter by stock photo provider (free-form strings from AI, e.g. "Shutterstock", "Getty", "iStock", "Adobe Stock") |

### Quality & Technical

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensSharpnessBelow()` | `?float` | Filter by sharpness score below threshold (0.0-1.0) |
| `lensExposureIssues()` | `?bool` | Filter assets with exposure problems (too dark or too bright) |
| `lensHasFocalPoint()` | `?bool` | Filter by focal point presence |
| `lensBlurry()` | `?bool` | Filter assets flagged as blurry (low sharpness score) |
| `lensTooDark()` | `?bool` | Filter assets flagged as too dark (underexposed) |
| `lensTooBright()` | `?bool` | Filter assets flagged as too bright (overexposed) |
| `lensLowContrast()` | `?bool` | Filter assets with low contrast |
| `lensTooLarge()` | `?bool` | Filter assets with file size >= 1MB |
| `lensWebReadinessIssues()` | `?array` | Filter by web readiness issues: `fileTooLarge`, `resolutionTooSmall`, `resolutionOversized`, `unsupportedFormat` |
| `lensHasTextInImage()` | `?bool` | Filter assets with embedded text detected via OCR |

### Duplicates

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensHasDuplicates()` | `?bool` | Filter by duplicate detection status |

## Notes

- All methods return the `AssetQuery` instance for chaining.
- Pass `null` to any method to remove that filter.
- The `lensApply*()` methods that exist on the behavior are internal and not meant for direct use. They are called automatically by condition rules.

## Related

- [Templating](Templating) — Twig global methods and analysis record properties
- [Condition Rules](Condition-Rules) — Use Lens conditions in element sources
