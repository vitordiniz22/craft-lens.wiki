# Templating

Lens provides a `lens` Twig global with methods for accessing AI-generated metadata in your templates.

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

The analysis record returned by `lens.getAnalysis()` has the following properties. Fields with an `*Ai` suffix store the original AI value and are used internally for revert-to-AI — use the base field name (without `Ai`) in your templates.

### Text

| Property | Type | Description |
|----------|------|-------------|
| `altText` | `string\|null` | AI-generated alt text (may be user-edited) |
| `suggestedTitle` | `string\|null` | AI-suggested title |
| `longDescription` | `string\|null` | Detailed image description |
| `extractedText` | `string\|null` | Text extracted from the image via OCR (Pro) |

### People Detection

| Property | Type | Description |
|----------|------|-------------|
| `containsPeople` | `bool` | Whether people were detected |
| `faceCount` | `int` | Number of faces detected (0-6+) |
| `containsPeopleConfidence` | `float\|null` | Confidence score (0.0-1.0) |

### Safety

| Property | Type | Description |
|----------|------|-------------|
| `nsfwScore` | `float\|null` | NSFW score (0.0-1.0) |
| `isFlaggedNsfw` | `bool` | Whether the image is flagged as NSFW |
| `nsfwConfidence` | `float\|null` | Confidence score |
| `nsfwCategories` | `array\|null` | Breakdown of NSFW categories |

### Watermarks

| Property | Type | Description |
|----------|------|-------------|
| `hasWatermark` | `bool` | Whether a watermark was detected |
| `watermarkType` | `string\|null` | Type: `text`, `logo`, `stock`, or `copyright` |
| `watermarkDetails` | `array\|null` | Additional watermark details |
| `watermarkConfidence` | `float\|null` | Confidence score |

### Brands

| Property | Type | Description |
|----------|------|-------------|
| `containsBrandLogo` | `bool` | Whether a brand logo was detected |
| `detectedBrands` | `array\|null` | List of detected brand names |
| `containsBrandLogoConfidence` | `float\|null` | Confidence score |

### Quality

| Property | Type | Description |
|----------|------|-------------|
| `sharpnessScore` | `float\|null` | Sharpness score (0.0-1.0) |
| `exposureScore` | `float\|null` | Exposure score (0.0-1.0) |
| `noiseScore` | `float\|null` | Contrast score (0.0-1.0). Despite the property name, this stores contrast analysis data |
| `overallQualityScore` | `float\|null` | Overall quality score (0.0-1.0) |
| `compressionQuality` | `int\|null` | Compression quality for JPEG and TIFF-JPEG formats (0-100) |
| `colorProfile` | `string\|null` | Color profile name (e.g. sRGB) |

### Focal Point

| Property | Type | Description |
|----------|------|-------------|
| `focalPointX` | `float\|null` | Focal point X coordinate (0.0-1.0) |
| `focalPointY` | `float\|null` | Focal point Y coordinate (0.0-1.0) |
| `focalPointConfidence` | `float\|null` | Confidence score |

### Confidence Scores

| Property | Type | Description |
|----------|------|-------------|
| `altTextConfidence` | `float\|null` | Confidence for alt text generation |
| `titleConfidence` | `float\|null` | Confidence for title suggestion |
| `longDescriptionConfidence` | `float\|null` | Confidence for long description |

### Metadata

| Property | Type | Description |
|----------|------|-------------|
| `status` | `string` | Analysis status (see Status Helpers below) |
| `provider` | `string\|null` | AI provider used (`openai`, `gemini`, `claude`) |
| `providerModel` | `string\|null` | Specific model used |
| `inputTokens` | `int\|null` | Input tokens consumed |
| `outputTokens` | `int\|null` | Output tokens consumed |
| `actualCost` | `float\|null` | Cost in USD for this analysis |
| `processedAt` | `DateTime\|null` | When the analysis completed |
| `perceptualHash` | `string\|null` | Perceptual hash for duplicate detection |
| `fileContentHash` | `string\|null` | MD5 hash of the file content, used for change detection during reprocessing |

### Record Convenience Methods

The analysis record provides these helper methods:

| Method | Returns | Description |
|--------|---------|-------------|
| `isStockWatermark()` | `bool` | Returns `true` when the watermark type is `stock` |
| `getStockProvider()` | `string\|null` | Returns the stock provider name extracted from watermark details |
| `isFieldEdited(fieldName)` | `bool` | Returns `true` if the field was user-edited (differs from the original AI value) |

```twig
{% set analysis = lens.getAnalysis(asset.id) %}
{% if analysis.isStockWatermark() %}
    <p>Stock photo from {{ analysis.getStockProvider() }}</p>
{% endif %}
```

### Editable Fields & AI Originals

Lens stores both the user-facing value and the original AI-generated value for editable fields. The AI original is stored in a property with an `Ai` suffix (e.g., `altText` is the current value, `altTextAi` is what the AI originally generated). Use `isFieldEdited()` to check if a field was modified by a user.

**Editable fields**: `altText`, `suggestedTitle`, `longDescription`, `faceCount`, `containsPeople`, `nsfwScore`, `hasWatermark`, `containsBrandLogo`, `focalPointX`, `focalPointY`, `extractedText`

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
| `extractedText` | 50,000 characters |

## Twig Global Methods

### Analysis Data

| Method | Parameter | Returns | Description |
|--------|-----------|---------|-------------|
| `lens.getAnalysis()` | `int $assetId` | `AssetAnalysisRecord\|null` | Get the full analysis record for an asset |
| `lens.getTagsForAnalysis()` | `int $analysisId` | `array` | Get all AI-generated tags for an analysis |
| `lens.getColorsForAnalysis()` | `int $analysisId` | `array` | Get all dominant colors for an analysis |
| `lens.getDuplicateCount()` | `int $assetId` | `int` | Get the number of unresolved duplicates for an asset |
| `lens.isAutoGeneratedTitle()` | `Asset $asset` | `bool` | Check if the asset's title was auto-generated by Craft (e.g. from the filename) |

### Status Helpers

| Method | Parameter | Returns | Description |
|--------|-----------|---------|-------------|
| `lens.status` | | `array` | Map of status names to values (e.g. `lens.status.pendingReview` returns `'pending_review'`) |
| `lens.statusLabels` | | `array` | Map of status values to translated labels |
| `lens.statusLabel()` | `string $value` | `string` | Get the translated label for a status value |

```twig
{# Filter assets by status #}
{% set pending = craft.assets()
    .lensStatus(lens.status.pendingReview)
    .all() %}

{# Display a status label #}
{% set analysis = lens.getAnalysis(asset.id) %}
{% if analysis %}
    <span class="badge">{{ lens.statusLabel(analysis.status) }}</span>
{% endif %}
```

Available status values: `pending`, `processing`, `completed`, `failed`, `pendingReview`, `approved`, `rejected`.

### Setup & Feature Checks

| Method | Parameter | Returns | Description |
|--------|-----------|---------|-------------|
| `lens.hasCriticalIssues()` | | `bool` | Check if the plugin has critical setup issues (e.g. missing API key) |
| `lens.getCriticalIssues()` | | `array` | Get the list of critical setup issues |
| `lens.getSetupStatus()` | | `array` | Get the full setup status (all checks, not just critical) |
| `lens.isFeatureAvailable()` | `string $feature` | `bool` | Check if a specific feature is available (configured and edition-gated) |
| `lens.getFeatureRequirements()` | `string $feature` | `array` | Get requirements for a feature (what's needed to enable it) |

```twig
{# Show a warning if plugin needs configuration #}
{% if lens.hasCriticalIssues() %}
    <div class="alert">Lens requires configuration</div>
{% endif %}

{# Check feature availability before rendering UI #}
{% if lens.isFeatureAvailable('duplicateDetection') %}
    {# Show duplicate detection UI #}
{% endif %}
```

### Edition Checks

| Method | Returns | Description |
|--------|---------|-------------|
| `lens.isPro` | `bool` | Check if the Pro edition is active |
| `lens.isLite` | `bool` | Check if the Lite edition is active |
| `lens.isReviewActive` | `bool` | Check if the review workflow is active (Pro edition with `requireReviewBeforeApply` enabled) |

```twig
{% if lens.isPro %}
    {# Show Pro-only features #}
{% endif %}
```

## Field Layout Element

Add the **Lens Analysis** element to any asset volume's field layout to display the full AI analysis panel directly in the asset editor. The element:

- Only renders for image assets
- Requires the `accessPlugin-lens` permission
- Shows all 7 analysis sections: content, taxonomy, quality, safety, OCR, technical details, and related assets
- Supports inline editing with revert-to-AI
- Handles multisite content automatically
- Shows duplicate/similar assets when using Pro edition

## Related

- [Asset Query Extensions](Asset-Query-Extensions) - Filter assets by AI metadata in Twig queries
- [Condition Rules](Condition-Rules) - Use Lens conditions in element sources
