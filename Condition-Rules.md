Lens registers 10 custom condition rules that you can use in element sources, custom asset indexes, and programmatic queries. All rules appear under the **Lens** group in the condition builder.

## Available Rules

### Lightswitch Rules (Yes/No)

These rules filter assets with a simple on/off toggle.

| Condition Rule | Description | Edition |
|----------------|-------------|---------|
| **Contains People** | `true` when the image contains visible people. | Lite & Pro |
| **NSFW Flagged** | `true` when the content safety score is at or above the flagging threshold (0.5). | Lite & Pro |
| **Has Focal Point** | `true` when the asset has a focal point set. | Lite & Pro |
| **Has Watermark** | `true` when a watermark is detected in the image. | Lite & Pro |
| **Contains Brand Logo** | `true` when the image contains a recognized brand logo. | Lite & Pro |
| **File Too Large (>1MB)** | `true` when the file size is 1 MB or larger. | Lite & Pro |
| **Has Text in Image** | `true` when OCR detects embedded text in the image. | Pro only |

### Multi-Select Rules

These rules let you select one or more values from a dropdown.

| Condition Rule | Selectable Values | Edition |
|----------------|-------------------|---------|
| **Watermark Type** | Stock Photo, Logo, Text, Copyright, AI-Generated, Unknown | Lite & Pro |
| **Status** | Pending, Processing, Analyzed, Failed, Pending Review, Approved, Rejected | Pro only |
| **Stock Provider** | Populated dynamically from providers detected across your analyzed assets. | Pro only |

## Using Condition Rules

### In Element Sources

Condition rules are available when creating custom asset sources in the control panel:

1. Go to **Settings** &rarr; **Assets**
2. Click **New custom source**
3. Add a Lens condition rule from the condition builder
4. Save

### In Twig (via Asset Queries)

For programmatic filtering, use the [Asset Query Extensions](Asset-Query-Extensions) instead. The query methods provide the same filtering capabilities with a more developer-friendly API.

## Asset Index Sources (Lite)

In the Lite edition, Lens adds 13 pre-built asset sources to the asset index sidebar:

- Not Analysed
- Failed Analyses
- Missing Alt Text
- NSFW Flagged
- Blurry
- Too Dark
- Too Bright
- Low Contrast
- File Too Large
- Missing Focal Point
- Contains People
- Has Watermark
- Has Brand Logo

These are visible in the asset index under the Lens section. Pro also hooks semantic search into the same asset index, so you can combine a Lens source with a typed query like "outdoor people" and get ranked results from AI-generated metadata.

## Related

- [Asset Query Extensions](Asset-Query-Extensions): Programmatic filtering in Twig queries
- [Editions](Editions): Which rules are available per edition
