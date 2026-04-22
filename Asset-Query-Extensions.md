Lens extends Craft's asset queries with AI-powered filtering, letting you narrow `craft.assets()` results by analysis data (people detection, NSFW flag, watermark and brand presence, quality scores, and more). All methods return the `AssetQuery` instance and are chainable. Some methods require Pro; calling a Pro method on a Lite install is a silent no-op, so the query runs as if that filter were not applied.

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

{# Requires Pro #}
{# Assets containing specific text (OCR substring match) #}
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

{# Requires Pro #}
{# Find assets with a specific tag #}
{% set sunsetPhotos = craft.assets()
    .lensTag('sunset')
    .all() %}

{# Requires Pro #}
{# Find assets that include a specific color #}
{% set redAssets = craft.assets()
    .lensColor('#FF0000')
    .all() %}

{# Assets with file size >= 1,000,000 bytes #}
{% set largeAssets = craft.assets()
    .lensTooLarge(true)
    .all() %}
```

## Full Method Reference

### Free methods

#### Status & Confidence

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensConfidenceBelow()` | `?float` | Filter by alt text confidence below threshold (0.0-1.0). Returns assets where the AI's confidence in its generated alt text is below the given value. |
| `lensConfidenceAbove()` | `?float` | Filter by alt text confidence at or above threshold (0.0-1.0). Returns assets where the AI's confidence in its generated alt text meets or exceeds the given value. |

#### People & Safety

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensContainsPeople()` | `?bool` | Filter by face/person detection |
| `lensNsfwFlagged()` | `?bool` | Filter by NSFW content flag |

#### Watermarks & Brands

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensHasWatermark()` | `?bool` | Filter by watermark presence |
| `lensWatermarkType()` | `?string` | Filter by single watermark type: `text`, `logo`, `stock`, `copyright`, `ai`, or `unknown` |
| `lensWatermarkTypes()` | `?array` | Filter by multiple watermark types (same values as `lensWatermarkType`) |
| `lensContainsBrandLogo()` | `?bool` | Filter by brand/logo presence |
| `lensDetectedBrand()` | `?string` | Filter by a specific detected brand name |

#### Quality & Technical

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensSharpnessBelow()` | `?float` | Filter by sharpness score below threshold (0.0-1.0). Excludes assets with no sharpness data. |
| `lensExposureIssues()` | `?bool` | `true`: assets with exposure outside the 0.3-0.7 range (too dark or too bright). `false`: assets within the normal exposure range. |
| `lensHasFocalPoint()` | `?bool` | Filter by Craft's native focal point on the asset (not AI-detected). `true` when a focal point is set. |
| `lensBlurry()` | `?bool` | `true`: assets with sharpness below the blurry threshold (0.3). Passing `false` has no filtering effect. |
| `lensTooDark()` | `?bool` | `true`: assets flagged as too dark (low exposure, high shadow clipping, low contrast). Passing `false` has no filtering effect. |
| `lensTooBright()` | `?bool` | `true`: assets flagged as too bright (high exposure, high highlight clipping, low contrast). Passing `false` has no filtering effect. |
| `lensLowContrast()` | `?bool` | `true`: assets with contrast score below 0.45. Passing `false` has no filtering effect. |
| `lensTooLarge()` | `?bool` | `true`: assets with file size >= 1,000,000 bytes. Passing `false` has no filtering effect. |

### Pro methods

All Free methods are also available in Pro. Calling any Pro method on a Lite install is a silent no-op.

#### Status & Confidence

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensStatus()` | `string\|array\|null` | Filter by analysis status. Single values: `pending`, `processing`, `completed`, `failed`, `pending_review`, `approved`, `rejected`. Pseudo-values: `untagged` (no analysis record, or pending/failed), `analyzed` (completed, pending_review, or approved). Also accepts an array of status strings. |

#### Content & Tags

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensTag()` | `?string` | Filter by a specific AI tag name |
| `lensColor()` | `?string` | Filter by color hex value (e.g. `'#FF5733'`). Matches any color stored for the asset, not only the most prominent one. |
| `lensTextSearch()` | `?string` | Substring search across extracted text (OCR) in images. Uses a `LIKE` query, not full-text search. |

#### Watermarks & Brands

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensStockProvider()` | `string\|array\|null` | Filter by stock photo provider (free-form strings from AI, e.g. "Shutterstock", "Getty", "iStock", "Adobe Stock") |

#### Quality & Technical

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensHasTextInImage()` | `?bool` | `true`: assets with OCR-extracted text. `false`: assets with no extracted text. |

#### Duplicates

| Method | Parameter | Description |
|--------|-----------|-------------|
| `lensHasDuplicates()` | `?bool` | Filter by duplicate detection status |

## Notes

- All methods return the `AssetQuery` instance for chaining.
- Pass `null` to any method to remove that filter.
- Several boolean filters (`lensBlurry`, `lensTooDark`, `lensTooBright`, `lensLowContrast`, `lensTooLarge`) only apply a constraint when passed `true`. Passing `false` to these methods has no filtering effect.
- `lensExposureIssues`, `lensHasTextInImage`, `lensContainsPeople`, `lensNsfwFlagged`, `lensHasWatermark`, `lensContainsBrandLogo`, `lensHasFocalPoint`, and `lensHasDuplicates` support both `true` and `false` to filter in either direction.
- The `lensApply*()` methods that exist on the behavior are internal and not meant for direct use. They are called automatically by condition rules.

## Related

- [Templating](Templating): Twig global methods and analysis record properties
- [Condition Rules](Condition-Rules): Use Lens conditions in element sources
