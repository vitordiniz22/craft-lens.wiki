# Privacy & Data

## What Data Is Sent

When Lens analyzes an image, the plugin sends the following to your configured AI provider (OpenAI, Anthropic, or Google Gemini) over HTTPS:

- **The image bytes**, base64-encoded inline in the API request body (not a URL — Lens reads the asset stream and embeds the data directly).
- **A structured prompt** asking the model to return alt text, a long description, a suggested title, tags, extracted text from the image, face count, people-presence flag, NSFW score and categories, watermark detection, brand logos, and focal-point coordinates in a single JSON response.
- **Language hints** derived from your Craft site configuration (primary site language plus any additional site languages that need translated alt text / titles). These are locale codes like `en` or `pt-BR` — no user identity is included.

Nothing else is sent. In particular, Lens does not transmit Craft user accounts, asset filenames, element URLs, or your server environment to the provider.

## What Lens Stores Locally

Lens stores only the AI-generated metadata returned by the provider, in your own Craft database. The original image file is never copied or retained by Lens beyond the in-memory bytes used for the API call.

Persisted fields include: alt text, suggested title, long description, tags, extracted text regions, face count, people flag, NSFW score/categories, watermark metadata, brand logos, focal point, token usage, and a perceptual / file-content hash for duplicate detection. See `AssetAnalysisRecord` for the authoritative schema.

API keys are stored in the plugin's settings (Craft Project Config / database) or resolved from environment variables via `App::parseEnv()`. They are only transmitted to the matching provider as the request's auth header.

## How Each Provider Handles Your Data

Policies change — always confirm against the vendor's current terms. Summary as of **2026-04-15**:

### Anthropic (Claude)

Under Anthropic's Commercial Terms of Service, **Anthropic does not train its models on Customer Content submitted through the API**. Retention specifics are governed by the Data Processing Addendum rather than the Terms themselves.

- Commercial Terms: https://www.anthropic.com/legal/commercial-terms
- Privacy Policy: https://www.anthropic.com/legal/privacy

### Google (Gemini)

Google's Gemini API terms distinguish between paid and unpaid tiers:

- **Paid tier:** Google does not use prompts or responses to improve its products. Data is retained transiently only for abuse-prevention and security purposes.
- **Free / unpaid tier:** Google may use submitted content and generated responses to improve Google products and services.

If you are on the free Gemini API tier, images sent by Lens may be used to improve Google models. Upgrade to a paid tier (or switch providers) if this is not acceptable.

- Gemini API terms: https://ai.google.dev/gemini-api/terms

### OpenAI

OpenAI's published policy (as of the last confirmed public statement) is that **content submitted through the API is not used to train OpenAI models by default**, and API data is retained for a limited period for abuse monitoring unless you qualify for zero data retention. Because OpenAI's policy pages intermittently block automated fetches, verify the current terms directly before deploying at scale.

- Enterprise privacy: https://openai.com/enterprise-privacy/
- API data usage: https://openai.com/policies/api-data-usage-policies/

## Key Points

- Lens only sends data to the one AI provider you select in settings.
- The original image file is not persisted by Lens; only the generated metadata is written to your Craft database.
- API keys live in your Craft config / environment and are transmitted only as the provider's auth header.
- Deleting an asset's analysis record (via the UI or `craft lens/*` commands) removes all Lens-stored metadata for that asset.
- Lens does not send Craft user accounts, element URLs, or server environment data to providers.

## Related

- [Configuration](Configuration) — API key storage and environment variables
