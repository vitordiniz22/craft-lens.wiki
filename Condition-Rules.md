Lens registers 23 custom condition rules that you can use in element sources, custom asset indexes, and programmatic queries. All rules appear under the **Lens** group in the condition builder. 15 are available in both editions; 8 are Pro only.

## Available Rules

### Content & safety

| Rule | Type | Edition |
|------|------|---------|
| **NSFW Flagged** | Lightswitch | Lite & Pro |
| **NSFW Score** | Number range (0.0-1.0) | Lite & Pro |
| **Contains People** | Lightswitch | Lite & Pro |
| **Face Count** | Single select: No people, Individual (1), Small group (2-5), Large group (6+) | Lite & Pro |
| **Has Text in Image** | Lightswitch (OCR-based) | Pro only |

`NSFW Flagged` is `true` when the NSFW score is at or above 0.5.

### Watermarks & brands

| Rule | Type | Edition |
|------|------|---------|
| **Has Watermark** | Lightswitch | Lite & Pro |
| **Watermark Type** | Multi-select: Stock Photo, Logo, Text, Copyright, AI-Generated, Unknown | Lite & Pro |
| **Stock Provider** | Multi-select, populated from providers detected across your library | Pro only |
| **Contains Brand Logo** | Lightswitch | Lite & Pro |

### Focal point & file

| Rule | Type | Edition |
|------|------|---------|
| **Has Focal Point** | Lightswitch | Lite & Pro |
| **File Too Large (>1MB)** | Lightswitch | Lite & Pro |
| **File Size (MB)** | Number range | Lite & Pro |
| **Quality Issue** | Multi-select: Blurry, Too dark, Too bright, Low contrast | Lite & Pro |

`File Too Large` matches assets at or above 1,000,000 bytes. `Quality Issue` requires the Imagick or GD extension; options are skipped when neither is available.

### Processing state

| Rule | Type | Edition |
|------|------|---------|
| **Unprocessed** | Lightswitch | Lite & Pro |
| **Status** | Multi-select: Pending, Processing, Analyzed, Failed, Pending Review, Approved, Rejected | Pro only |
| **Processed Date** | Date range | Lite & Pro |

### Provider metadata

| Rule | Type | Edition |
|------|------|---------|
| **AI Provider** | Multi-select, populated from providers used on analyzed assets | Lite & Pro |
| **AI Model** | Multi-select, populated from models used on analyzed assets | Lite & Pro |

### Tags (Pro)

| Rule | Type | Edition |
|------|------|---------|
| **Tags (any of)** | Multi-select, matches assets tagged with any of the selected tags | Pro only |
| **Tags (all of)** | Multi-select, matches assets tagged with every selected tag | Pro only |

### Duplicates (Pro)

| Rule | Type | Edition |
|------|------|---------|
| **Has Duplicates** | Lightswitch | Pro only |
| **Similar To** | Asset picker, matches images visually similar to the selected one | Pro only |

## Using Condition Rules

### In Element Sources

Condition rules are available when creating custom asset sources in the control panel:

1. Go to **Settings** &rarr; **Assets**
2. Click **New custom source**
3. Add a Lens condition rule from the condition builder
4. Save

### In Twig (via Asset Queries)

For programmatic filtering, use the [Asset Query Extensions](Asset-Query-Extensions) instead. The query methods provide the same filtering capabilities with a more developer-friendly API.

## Pre-built Asset Sources

When at least one volume is enabled for Lens, the asset index sidebar gains a Lens section with these sources:

- All Images (scoped to Lens-enabled volumes)
- Not Analyzed
- Failed Analyses
- Missing Alt Text
- NSFW Flagged
- Missing Focal Point
- Contains People
- Has Watermark
- Has Brand Logo

**Needs Review** is added on top of the list when the Pro edition is active and `requireReviewBeforeApply` is on. **Has Duplicates** is added when the Pro edition is active and the GD extension is installed. Without any enabled volume, no Lens sources appear.

In Pro, semantic search is layered on top of the same asset index when `enableSemanticSearch` is on, so you can combine a Lens source with a typed query like "outdoor people" and get results ranked by AI-generated metadata.

## Related

- [Asset Query Extensions](Asset-Query-Extensions): Programmatic filtering in Twig queries
- [Editions](Editions): Which rules are available per edition
