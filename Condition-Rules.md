# Condition Rules

Lens registers 12 custom condition rules that you can use in element sources, custom asset indexes, and programmatic queries.

## Available Rules

| Condition Rule | Description | Edition |
|----------------|-------------|---------|
| **Lens - Status** | Filter by analysis status (pending, processing, completed, failed, pending_review, approved, rejected) | Lite & Pro |
| **Lens - Has AI Tags** | Filter assets with or without AI-generated tags | Lite & Pro |
| **Lens - Contains People** | Filter by face/person detection | Lite & Pro |
| **Lens - NSFW Flagged** | Filter by content safety scoring | Lite & Pro |
| **Lens - Has Focal Point** | Filter by focal point presence | Lite & Pro |
| **Lens - Has Watermark** | Filter by watermark detection | Lite & Pro |
| **Lens - Watermark Type** | Filter by watermark classification (text, logo, stock, copyright) | Lite & Pro |
| **Lens - Contains Brand Logo** | Filter by brand/logo detection | Lite & Pro |
| **Lens - Low Quality** | Filter by quality scoring threshold | Lite & Pro |
| **Lens - Web Readiness** | Filter by web readiness issues (file size, resolution, format) | Lite & Pro |
| **Lens - Stock Provider** | Filter by detected stock photo source | Pro only |
| **Lens - Has Text in Image** | Filter by embedded text detection (OCR) | Pro only |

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

In the Lite edition, Lens adds 14 pre-built asset sources to the asset index sidebar:

- Not Analysed
- Failed Analyses
- Missing Alt Text
- NSFW Flagged
- Low Quality
- Blurry
- Too Dark
- Too Bright
- Low Contrast
- File Too Large
- Missing Focal Point
- Contains People
- Has Watermark
- Has Brand Logo

These are visible in the asset index under the Lens section. In the Pro edition, the Asset Browser replaces these with a more powerful search and filter interface.

## Related

- [Asset Query Extensions](Asset-Query-Extensions) — Programmatic filtering in Twig queries
- [Editions](Editions) — Which rules are available per edition
