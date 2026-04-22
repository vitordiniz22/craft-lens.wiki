Lens exposes a `lens` Twig global with helpers for reading AI-generated metadata, checking plugin status, and testing which features are available on your edition.

## Accessing Analysis Data

```twig
{% set analysis = lens.getAnalysis(asset.id) %}

{% if analysis %}
    {# Alt text with fallback #}
    <img src="{{ asset.url }}"
         alt="{{ analysis.altText ?? asset.title }}">

    {# Display suggested title #}
    {% if analysis.suggestedTitle %}
        <h3>{{ analysis.suggestedTitle }}</h3>
    {% endif %}

    {# Display AI-generated tags #}
    {% set tags = lens.getTagsForAnalysis(analysis.id) %}
    <div class="tags">
        {% for tag in tags %}
            <span class="tag" title="Confidence: {{ (tag.confidence * 100)|round }}%">
                {{ tag.tag }}
            </span>
        {% endfor %}
    </div>

    {# Display dominant colors #}
    {% set colors = lens.getColorsForAnalysis(analysis.id) %}
    <div class="color-palette">
        {% for color in colors %}
            <span class="color-swatch"
                  style="background: {{ color.hex }}"
                  title="{{ color.hex }} ({{ (color.percentage * 100)|round }}%)">
            </span>
        {% endfor %}
    </div>

    {# Check for duplicates #}
    {% set duplicateCount = lens.getDuplicateCount(asset.id) %}
    {% if duplicateCount > 0 %}
        <p class="warning">This asset has {{ duplicateCount }} potential duplicate(s)</p>
    {% endif %}
{% endif %}
```

## Analysis Record Properties

The analysis record returned by `lens.getAnalysis()` has the following properties. Fields like `altText` always hold the effective value: the user's edit if there is one, otherwise the AI's output. The original AI value is preserved on a sibling `*Ai` property (for example `altTextAi`). See [Editable Fields & AI Originals](#editable-fields--ai-originals) below.

### Text

| Property | Type | Description |
|----------|------|-------------|
| `altText` | `string\|null` | Alt text for the image. Max 500 characters. |
| `suggestedTitle` | `string\|null` | A short, descriptive title. Max 255 characters. |
| `longDescription` | `string\|null` | A longer, paragraph-length description of the image. Max 5,000 characters. |
| `extractedTextAi` | `array<string>\|null` | Text Lens read off the image (OCR). Each entry in the array is one physical block such as a sign, panel, or label; lines within that block are joined with `\n`. Not user-editable. |

### People Detection

| Property | Type | Description |
|----------|------|-------------|
| `containsPeople` | `bool` | `true` when the image contains visible people. |
| `faceCount` | `int` | Number of human faces detected in the image. |
| `containsPeopleConfidence` | `float\|null` | Confidence for `containsPeople` (0.0-1.0). |

### Safety

| Property | Type | Description |
|----------|------|-------------|
| `nsfwScore` | `float\|null` | How likely the image contains adult or otherwise unsafe content (0.0-1.0). Lens treats `>= 0.5` as flagged in its built-in filters. |
| `nsfwConfidence` | `float\|null` | Confidence in `nsfwScore` (0.0-1.0). |
| `nsfwCategories` | `array\|null` | List of categories the image triggered, as objects in the shape `{ category: string, confidence: float }`. The `category` is one of `adult`, `violence`, `hate`, `self-harm`, or `drugs`; `confidence` is 0.0-1.0. Only categories above a low threshold are included. |

### Watermarks

| Property | Type | Description |
|----------|------|-------------|
| `hasWatermark` | `bool` | `true` when the image carries a watermark, logo, or visible copyright mark. |
| `watermarkType` | `string\|null` | Kind of watermark: `text`, `logo`, `stock`, `copyright`, `ai` (AI-generated image marker), or `unknown`. |
| `watermarkDetails` | `array\|null` | Extra metadata about the watermark. For stock photos, this usually contains a `stockProvider` key; use `getStockProvider()` to read it. |
| `watermarkConfidence` | `float\|null` | Confidence for `hasWatermark` (0.0-1.0). |

### Brands

| Property | Type | Description |
|----------|------|-------------|
| `containsBrandLogo` | `bool` | `true` when a recognizable brand logo is visible in the image. |
| `detectedBrands` | `array\|null` | List of detected brands. Each entry has `brand` (string) and `confidence` (float, 0.0-1.0). Access the name as `entry.brand` in Twig. |
| `containsBrandLogoConfidence` | `float\|null` | Confidence for `containsBrandLogo` (0.0-1.0). |

### Quality

| Property | Type | Description |
|----------|------|-------------|
| `sharpnessScore` | `float\|null` | How sharp the image is (0.0-1.0). Higher is sharper. |
| `exposureScore` | `float\|null` | Median brightness of the image (0.0-1.0). 0.0 is pure black, 1.0 is pure white. Values below about 0.2 suggest underexposure; above about 0.85 suggests overexposure. |
| `shadowClipRatio` | `float\|null` | Fraction of pixels crushed to pure black (0.0-1.0). High values indicate lost detail in the shadows. |
| `highlightClipRatio` | `float\|null` | Fraction of pixels blown out to pure white (0.0-1.0). High values indicate lost detail in the highlights. |
| `noiseScore` | `float\|null` | Contrast score (0.0-1.0). Higher values mean a wider tonal range; lower values mean a flatter image. |
| `compressionQuality` | `int\|null` | JPEG and TIFF-JPEG quality setting (0-100). `null` for formats where this is not meaningful. |
| `colorProfile` | `string\|null` | Name of the embedded ICC color profile (for example `sRGB`). |

### Focal Point

| Property | Type | Description |
|----------|------|-------------|
| `focalPointX` | `float\|null` | Horizontal focal point, where `0.0` is the left edge and `1.0` is the right edge. |
| `focalPointY` | `float\|null` | Vertical focal point, where `0.0` is the top edge and `1.0` is the bottom edge. |
| `focalPointConfidence` | `float\|null` | Confidence in the detected focal point (0.0-1.0). |

### Confidence Scores

| Property | Type | Description |
|----------|------|-------------|
| `altTextConfidence` | `float\|null` | How confident Lens is in the generated alt text (0.0-1.0). |
| `titleConfidence` | `float\|null` | How confident Lens is in the suggested title (0.0-1.0). |
| `longDescriptionConfidence` | `float\|null` | How confident Lens is in the long description (0.0-1.0). |

### Metadata

| Property | Type | Description |
|----------|------|-------------|
| `status` | `string` | Current lifecycle state of the analysis. See [Status Helpers](#status-helpers) below. |
| `provider` | `string\|null` | Which AI provider ran the analysis: `openai`, `gemini`, or `claude`. |
| `providerModel` | `string\|null` | Exact model identifier reported by the provider. |
| `inputTokens` | `int\|null` | Prompt tokens billed for this analysis. |
| `outputTokens` | `int\|null` | Response tokens billed for this analysis. |
| `actualCost` | `float\|null` | Cost of the analysis in USD, based on the provider's token pricing. |
| `processedAt` | `DateTime\|null` | Timestamp of when the analysis finished. |
| `perceptualHash` | `string\|null` | Perceptual hash used for near-duplicate detection across visually similar images. |
| `fileContentHash` | `string\|null` | SHA-256 hash of the source file. Lens compares it on each run and skips re-analysis when the file has not changed. |

### Record Convenience Methods

The analysis record provides these helper methods:

| Method | Returns | Description |
|--------|---------|-------------|
| `isStockWatermark()` | `bool` | `true` when the image was detected as a stock photo (`watermarkType === 'stock'`). Useful for filtering out licensed imagery. |
| `getStockProvider()` | `string\|null` | When the image is a stock photo, returns the provider's name (for example `Shutterstock`, `Getty Images`). Returns `null` otherwise. |
| `isFieldEdited(fieldName)` | `bool` | `true` when a reviewer has changed the given field from the AI's original value. Pass one of the editable field names listed above. |

```twig
{% set analysis = lens.getAnalysis(asset.id) %}
{% if analysis.isStockWatermark() %}
    <p>Stock photo from {{ analysis.getStockProvider() }}</p>
{% endif %}
```

### Editable Fields & AI Originals

These are the fields a reviewer can edit in the Control Panel:

`altText`, `suggestedTitle`, `longDescription`, `faceCount`, `containsPeople`, `nsfwScore`, `hasWatermark`, `containsBrandLogo`, `focalPointX`, `focalPointY`.

For each one, reading the property (for example `altText`) gives the effective value. Lens keeps the AI's original output on a sibling property with an `Ai` suffix (`altTextAi`) so reviewers can revert. Call `isFieldEdited()` to check whether a reviewer has changed the value:

```twig
{% if analysis.isFieldEdited('altText') %}
    <span class="badge">Edited</span>
{% endif %}
```

### Text Field Limits

| Field | Max Length |
|-------|-----------|
| `altText` | 500 characters |
| `suggestedTitle` | 255 characters |
| `longDescription` | 5,000 characters |
| `extractedTextAi` | 50,000 characters across all entries combined. |

## Twig Global Methods

### Analysis Data

| Name | Parameter | Returns | Description |
|------|-----------|---------|-------------|
| `lens.getAnalysis()` | `int $assetId` | `AssetAnalysisRecord\|null` | Fetches the full analysis record for the given asset, or `null` if the asset has not been analyzed. |
| `lens.getTagsForAnalysis()` | `int $analysisId` | `array` | All tags for the given analysis. Each entry exposes `tag` (string), `confidence` (float), and `isAi` (bool; `false` for tags added by a reviewer). |
| `lens.getColorsForAnalysis()` | `int $analysisId` | `array` | All dominant colors for the given analysis. Each entry exposes `hex` (string like `#1a2b3c`), `percentage` (0.0-1.0 share of the image), and `isAutoGenerated` (bool). |
| `lens.getDuplicateCount()` | `int $assetId` | `int` | Number of unresolved near-duplicate pairs that include this asset. Returns 0 when there are none. |
| `lens.isAutoGeneratedTitle()` | `Asset $asset` | `bool` | Returns `true` when the asset's title is still the one Craft auto-generated from the filename, and no one has renamed it. |

```twig
{# Only show the AI suggested title when Craft's title is a filename stub #}
{% set analysis = lens.getAnalysis(asset.id) %}
{% if lens.isAutoGeneratedTitle(asset) and analysis.suggestedTitle %}
    <h3>{{ analysis.suggestedTitle }}</h3>
{% else %}
    <h3>{{ asset.title }}</h3>
{% endif %}
```

### Status Helpers

| Name | Returns | Description |
|------|---------|-------------|
| `lens.status` | `array<string, string>` | Map of friendly names to the stored status value. `lens.status.pendingReview` returns `'pending_review'`. Use this when filtering queries so you never hard-code status strings. |
| `lens.statusLabels` | `array<string, string>` | Map of status values to their translated, user-facing labels. |
| `lens.statusLabel(value)` | `string` | Translated label for a single status value. |

Keys available on `lens.status`: `pending`, `processing`, `completed`, `failed`, `pendingReview`, `approved`, `rejected`.

```twig
{# Filter assets by status (lensStatus is a query method; see Asset Query Extensions) #}
{% set pending = craft.assets()
    .lensStatus(lens.status.pendingReview)
    .all() %}

{# Display a status label #}
{% set analysis = lens.getAnalysis(asset.id) %}
{% if analysis %}
    <span class="badge">{{ lens.statusLabel(analysis.status) }}</span>
{% endif %}
```

Lens labels `completed` as **"Analyzed"** in the Control Panel. Use `lens.statusLabel()` if you want your templates to match the Control Panel wording exactly.

### Setup & Feature Checks

| Method | Parameter | Returns | Description |
|--------|-----------|---------|-------------|
| `lens.hasCriticalIssues()` | | `bool` | `true` when Lens has unresolved problems that prevent it from working, such as a missing API key. |
| `lens.getCriticalIssues()` | | `array` | The list of critical issues. Each entry has `key`, `message`, `actionLabel`, `actionUrl`, and `isResolved`. |
| `lens.getSetupStatus()` | | `array` | Full setup checklist, including non-critical items. |
| `lens.isFeatureAvailable()` | `string $feature` | `bool` | `true` when the given feature is both configured and available on the current edition. See feature keys below. |
| `lens.getFeatureRequirements()` | `string $feature` | `array` | What is needed to unlock a feature. Each entry has `key`, `message`, `actionLabel`, `actionUrl`, and `isResolved`. |

`isFeatureAvailable()` and `getFeatureRequirements()` understand these feature keys:

- `analysis`: available when an AI provider is configured **and** at least one asset volume is enabled for Lens.
- `duplicates`, `tag_extraction`, `title_generation`, `alt_text_generation`: each available when an AI provider is configured.

Any other key is treated as always-available, so stick to the list above for meaningful results.

```twig
{# Show a warning if plugin needs configuration #}
{% if lens.hasCriticalIssues() %}
    <div class="alert">Lens requires configuration</div>
{% endif %}

{# Check feature availability before rendering UI #}
{% if lens.isFeatureAvailable('duplicates') %}
    {# Show duplicate detection UI #}
{% endif %}
```

### Edition Checks

| Method | Returns | Description |
|--------|---------|-------------|
| `lens.isPro` | `bool` | `true` when the site is running the Pro edition. |
| `lens.isLite` | `bool` | `true` when the site is running the Lite edition. |
| `lens.isReviewActive` | `bool` | `true` when the site is on the Pro edition **and** the "Require Human Review" setting is on. Use this to gate UI that only makes sense while the review workflow is active. |

```twig
{% if lens.isPro %}
    {# Show Pro-only features #}
{% endif %}
```

### Environment Checks

These return `true` when the host has the extension or library Lens needs for a given group of features. Use them before rendering UI that depends on Imagick or GD.

| Property | Returns | Description |
|----------|---------|-------------|
| `lens.hasColorSupport` | `bool` | Imagick or GD is loaded, so dominant-color extraction and the color filter work. |
| `lens.hasQualitySupport` | `bool` | Imagick or GD is loaded, so sharpness / exposure / contrast metrics and the `lensBlurry` / `lensTooDark` / `lensTooBright` / `lensLowContrast` filters work. |
| `lens.hasDuplicateSupport` | `bool` | Perceptual-hash dependencies are available, so duplicate detection and `lensSimilarTo` / `lensHasDuplicates` work. |

### Counts and Labels

| Method | Parameter | Returns | Description |
|--------|-----------|---------|-------------|
| `lens.pendingReviewCount` | | `int` | Number of assets currently waiting in the Review Queue. Useful for badges. |
| `lens.filterLabel()` | `string $key` | `string` | Translated label for a Lens filter field key (for example `lens.filterLabel('hasDuplicates')` returns `"Duplicates"`). Falls back to the key when no translation exists. |

## Field Layout Element

Drop the **Lens Analysis** element into any asset volume's field layout to show the full AI analysis inside Craft's asset editor. Notes:

- Renders only on image assets, and only for users with the `accessPlugin-lens` permission.
- Organized into up to six sections: Description, Taxonomy (Pro), Focal Point, Image Assessment (Quality, Web Readiness, Accessibility), Flags & Detection, and Extracted Text (Pro). Lite sees the four non-gated sections.
- On secondary multisite pages, only the Description section is rendered; the other sections stay on the primary site.
- Every editable field can be changed inline, with one click to revert to the AI's original value.
- On multi-site setups, the Description section shows the translation for the site currently being edited, and saves your changes into that site's record.
- On the Pro edition, the panel also surfaces duplicate and visually similar assets.

## Related

- [Asset Query Extensions](Asset-Query-Extensions): Filter assets by Lens analysis data in Twig queries
- [Condition Rules](Condition-Rules): Use Lens conditions in element sources
