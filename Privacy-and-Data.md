## What Data Is Sent

When Lens analyzes an image, the plugin sends the following to your configured AI provider (OpenAI, Anthropic, or Google Gemini) over HTTPS:

- **The prepared image bytes**, base64-encoded inline in the API request body. Lens normally sends a version normalized to a maximum 1568px longest edge. If normalization cannot run, it sends the original only when provider file-size and server-memory checks pass. No URL is given to the provider.
- **A structured prompt** asking the model to return alt text, a long description, a suggested title, tags, extracted text from the image, face count, people-presence flag, NSFW score and categories, watermark detection, brand logos, and focal-point coordinates in a single JSON response.
- **Language hints** derived from your Craft site configuration (primary site language plus any additional site languages that need translated alt text / titles). These are language identifiers (display name plus locale code, e.g. `English (en)` or `Portuguese (pt-BR)`); no user identity is included.

Nothing else is sent. In particular, Lens does not transmit Craft user accounts, asset filenames, element URLs, or your server environment to the provider.

## What Lens Stores Locally

Lens stores AI-generated metadata and, when Image Assessment is enabled, locally computed image metrics in your own Craft database. Lens does not keep its own copy of the original image file. Image preparation, optional quality checks, and perceptual hashing share one short-lived working copy of the image. It is released before the provider request, and the temporary file is deleted when processing finishes.

Persisted fields include: alt text, suggested title, long description, tags, extracted text regions, face count, people flag, NSFW score and categories, watermark metadata, brand logos, focal point, per-site translations of alt text and title, optional locally computed image quality metrics (sharpness, exposure, contrast, compression quality, color profile), provider and model used, token usage and cost, and perceptual / file-content hashes for duplicate detection. See `AssetAnalysisRecord` and the related per-site and tag records for the authoritative schema.

API keys are stored in the plugin's settings (Craft Project Config / database) or resolved from environment variables via `App::parseEnv()`. Lens sends them only to the provider you have selected, in whatever authentication header that provider's API expects (`Authorization: Bearer` for OpenAI, `x-api-key` for Anthropic, `x-goog-api-key` for Gemini; Gemini's model-list credential check also passes the key as a `?key=` URL parameter).

Deleting an asset in Craft removes its Lens-stored metadata automatically: the analysis record, per-site translations, tags, the search-index entry, and related content rows are all cleaned up. Cancelling an in-progress analysis from the panel does the same for the partial record.

## How Each Provider Handles Your Data

Policies change. Always confirm against the vendor's current terms. Summary as of **2026-04-16**:

### Anthropic (Claude)

Under Anthropic's Commercial Terms of Service, **Anthropic may not train models on Customer Content submitted through the API**. Data is processed under the separately-incorporated Data Processing Addendum (DPA), which holds the retention specifics.

- Commercial Terms: https://www.anthropic.com/legal/commercial-terms
- Data Processing Addendum: https://www.anthropic.com/legal/data-processing-addendum

### Google (Gemini)

Under Google's Gemini API terms (paid tier), Google does not use prompts, system instructions, cached content, or files (including images) you send, nor the generated responses, to improve its products. Prompts and responses are logged for a limited period solely for abuse-prevention and security, and may be stored transiently or cached in any country where Google or its agents operate facilities.

- Gemini API terms: https://ai.google.dev/gemini-api/terms

### OpenAI

Per OpenAI's Enterprise Privacy page (last published **2026-01-08**), **OpenAI does not train its models on your data by default**, and API Platform is explicitly in scope of that commitment alongside the ChatGPT Business / Enterprise / Healthcare / Edu / Teachers products. API data is retained for a limited window for abuse monitoring; eligible customers can qualify for a Zero Data Retention arrangement. The published FAQs on OpenAI's site are authoritative for current retention specifics; OpenAI's policy pages tend to 403 automated fetches, so confirm the wording in a browser before relying on it for compliance work.

- Enterprise privacy: https://openai.com/enterprise-privacy/

## Related

- [Configuration](Configuration): API key storage and environment variables
