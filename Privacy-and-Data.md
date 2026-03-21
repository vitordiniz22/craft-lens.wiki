# Privacy & Data

## What Data Is Sent

When Lens analyzes an image, it sends the image data to your chosen AI provider (OpenAI, Google, or Anthropic) via their API. The image is included in the API request for the AI to generate metadata.

## What Lens Stores

Lens stores only the AI-generated metadata (alt text, tags, colors, scores, etc.) in your Craft database. Your original images are never copied or retained by Lens beyond the API request.

## What the AI Provider Receives

The AI provider receives:
- The image file (for analysis)
- A structured prompt requesting specific metadata fields
- Your site's language configuration (to generate text in the correct language)

## Provider Data Policies

Each AI provider has their own data handling policies. Review them to understand how your images are processed:

- [OpenAI API Data Usage](https://openai.com/enterprise-privacy/)
- [Google AI Data Policies](https://ai.google.dev/terms)
- [Anthropic API Privacy](https://www.anthropic.com/privacy)

## Key Points

- Lens does not send images to any service other than your chosen AI provider
- No image data is stored by Lens beyond the generated metadata
- API keys are stored in your Craft database or environment variables and never transmitted to third parties
- You can delete all Lens data for an asset by deleting its analysis record

## Related

- [Configuration](Configuration) — API key storage and environment variables
