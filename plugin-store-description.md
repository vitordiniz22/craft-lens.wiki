# Plugin Store Listing Content

Reference file for copy-pasting into Craft Console (console.craftcms.com).

---

## Short Description (~160 chars)

AI-powered image analysis for Craft CMS. Auto-generates alt text, titles, tags, colors, focal points, and detects faces, NSFW content, watermarks, and more.

---

## Long Description

Lens uses AI to analyze every image in your asset library, generating the metadata you need but never have time to write. Point it at your volumes, choose an AI provider, and let it work.

**What Lens generates for each image:**
- Alt text in your site's language (with multisite translations)
- Descriptive titles to replace Craft's auto-generated names
- Long descriptions for context and search
- 20-25 semantic tags scored by confidence
- A 6-color dominant palette with hex values and percentages
- Focal point coordinates for smart cropping

**What Lens detects:**
- Faces and people (6-tier: none, individual, duo, small group, large group)
- NSFW content with category breakdown
- Watermarks by type and position
- Brand logos
- Stock photo providers
- Embedded text via OCR

**Quality and web readiness:**
- Sharpness, brightness, contrast, and noise scoring via Imagick
- File size, resolution, and format checks
- Text-in-image accessibility warnings

**Search your library by what's in the images:**
- Full-text search across all AI metadata with relevance ranking and typo tolerance
- 20+ filters: tag, color, people, quality, NSFW, watermarks, brands, and more
- Duplicate detection via perceptual hashing
- Asset Browser with quick filter presets and CSV export

**Review before you apply:**
- Review Queue with Focus mode (one at a time) and Bulk mode (batch actions)
- Two-panel layout: image on the left, editable metadata on the right
- Keyboard shortcuts: A to approve, S to skip, R to reject
- Click-to-set focal point editing

**Multisite and multilingual:**
- Per-site alt text and titles for every language
- One AI request covers all languages at no extra cost
- Zero configuration: Lens reads your site settings automatically

**Works with your templates:**
- 23 asset query methods for filtering by AI metadata in Twig
- 12 condition rules for element sources
- Twig global with helpers for analysis data, tags, colors, and more

**Three AI providers, your choice:**
- OpenAI (GPT-5.2, GPT-5-mini, GPT-5-nano)
- Google Gemini (2.5 Flash, Flash Lite, Pro)
- Anthropic Claude (Sonnet 4.5, Opus 4.5, Haiku 4.5)

Lite edition is free. Pro adds the Asset Browser, Review Queue, Bulk Processing, duplicate detection, semantic tags, OCR, and enhanced asset search.
