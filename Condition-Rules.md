Lens registers 18 custom condition rules that you can use in element sources, custom asset indexes, and programmatic queries. All rules appear under the **Lens** group in the condition builder. 11 are available in both editions; 7 are Pro only.

## Available Rules

### Content & safety

| Rule | Type | Edition |
|------|------|---------|
| **NSFW Flagged** | Lightswitch | Lite & Pro |
| **Contains People** | Lightswitch | Lite & Pro |
| **Face Count** | Single select: No people, Individual (1), Small group (2-5), Large group (6+) | Lite & Pro |
| **Has Text in Image** | Lightswitch (OCR-based) | Pro only |

`NSFW Flagged` is `true` when the NSFW score is at or above 0.5.

### Watermarks & brands

| Rule | Type | Edition |
|------|------|---------|
| **Has Watermark** | Lightswitch | Lite & Pro |
| **Stock Provider** | Multi-select, populated from providers detected across your library | Pro only |
| **Contains Brand Logo** | Lightswitch | Lite & Pro |

### Focal point & quality

| Rule | Type | Edition |
|------|------|---------|
| **Has Focal Point** | Lightswitch | Lite & Pro |
| **Quality Issue** | Multi-select: Blurry, Too dark, Too bright, Low contrast | Lite & Pro |

`Quality Issue` requires Image Assessment to be enabled and the Imagick extension to be available. The rule is skipped when either requirement is missing.

### Processing state

| Rule | Type | Edition |
|------|------|---------|
| **Unprocessed** | Lightswitch | Lite & Pro |
| **Status** | Multi-select: Pending, Processing, Analyzed, Failed | Pro only |
| **Processed Date** | Date range | Lite & Pro |

### Provider metadata

| Rule | Type | Edition |
|------|------|---------|
| **AI Provider** | Multi-select, populated from providers used on analyzed assets | Lite & Pro |
| **AI Model** | Multi-select, populated from models used on analyzed assets | Lite & Pro |

### Tags (Pro)

| Rule | Type | Edition |
|------|------|---------|
| **Tags (any of)** | Pick from your most-used tags or type any other tag; matches assets tagged with any of them | Pro only |
| **Tags (all of)** | Pick from your most-used tags or type any other tag; matches assets tagged with every one | Pro only |

### Duplicates (Pro)

| Rule | Type | Edition |
|------|------|---------|
| **Has Duplicates** | Lightswitch | Pro only |
| **Similar To** | Asset picker, matches images in the same duplicate group as the selected one | Pro only |

Both rules need the Imagick extension. Without it they are skipped.

## Using Condition Rules

### In Element Sources

Condition rules are available when creating custom asset sources in the control panel:

1. Go to **Assets**
2. Click the gear icon at the bottom of the sources sidebar (**Customize sources**) and choose **New custom source**
3. Add a Lens condition rule from the condition builder
4. Save

### In Twig (via Asset Queries)

For programmatic filtering, use the [Asset Query Extensions](Asset-Query-Extensions) instead. The query methods provide the same filtering capabilities with a more developer-friendly API.

## Pre-built Asset Sources

When at least one volume is enabled for Lens, the asset index sidebar gains these sources, marked with the Lens icon:

- All Images (scoped to Lens-enabled volumes)
- Not Analyzed
- Failed Analyses
- Missing Alt Text
- NSFW Flagged
- Missing Focal Point
- Contains People
- Has Watermark
- Has Brand Logo

**Has Duplicates** is added when the Pro edition is active and the Imagick extension is installed. Without any enabled volume, no Lens sources appear.

In Pro, semantic search is layered on top of the same asset index when `enableSemanticSearch` is on, so you can combine a Lens source with a typed query like "outdoor people" and get results ranked by AI-generated metadata.

## Related

- [Asset Query Extensions](Asset-Query-Extensions): Programmatic filtering in Twig queries
- [Editions](Editions): Which rules are available per edition
