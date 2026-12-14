## Quick Start

Lens keeps a structured log of every AI call, asset analysis, and queue-job lifecycle event. Database-backed logging is opt-in. Enable it by adding the env var to your `.env`:

```
LENS_LOGS=true
```

The **Logs** entry then appears under the Lens nav at `/admin/lens/logs`. With the variable unset, `false`, or `0`, the link is hidden, the page is unreachable, and nothing is written to the database. Warnings and errors still go to the log files, so there is always a record of problems.

## File vs Database

Two logging surfaces run independently.

| Surface | Levels captured | Gated by `LENS_LOGS`? |
|---------|-----------------|------------------------|
| Log files: `storage/logs/lens-*.log`, plus Craft's own `web-`, `console-`, or `queue-*.log` | warning, error | No, always on |
| Database + the **Logs** page | info, warning, error | Yes, only when `=true` |

Info-level events (job started, asset queued, analysis completed) are database-only. Warnings and errors go to both.

Recommendation: leave `LENS_LOGS=false` in production unless you are actively debugging. The viewer captures full request and response payloads (with image bytes redacted), and that data adds up.

## The Logs Page

The list view shows Date, Level, Category, Message, Asset, and Actions. Filters at the top narrow by level, category, or asset ID. The **Logs** item in the Lens menu shows how many errors were logged in the last 24 hours.

Each row that has detail data exposes a **Details** button. Expanding a row reveals, in order:

1. A **Diagnostics** definition list summarising the most useful context fields (error type, model, HTTP status, response time, provider, payload size, asset metadata, per-stage timings, exception class, etc.).
2. The full stack trace, if one was captured.
3. The request and response payloads as pretty-printed JSON.
4. The complete `context` JSON blob, including any keys not surfaced in Diagnostics.

A **Retry** button appears next to retryable rows (failed `AnalyzeAssetJob` and `BulkAnalyzeAssetsJob` entries). It re-pushes the original job onto the queue with the same parameters. **Delete All** wipes every row in the table.

If an asset has been deleted since the row was written, the Asset column falls back to the filename stored on the row so the entry stays identifiable.

## Categories

Every entry is tagged with one of the categories below. Filter by category to scope your search to a specific subsystem.

| Category | When it fires |
|----------|---------------|
| `api_request` | Every call to an AI provider (success, retry, failure) |
| `asset_processing` | Per-asset pipeline events: preprocessed, completed, failed |
| `job_started` | A queue job was enqueued |
| `job_status` | Bulk-processing queue monitoring (e.g. queue-info query failed) |
| `job_failed` | A queue job threw an exception that bubbled out |
| `cancellation` | A user cancelled an in-progress analysis |
| `configuration` | Plugin settings saved or a configuration error was thrown |
| `normalization_error` | An AI response could not be read |
| `duplicate` | Duplicate-detection events |
| `search_index` | Search-index build, update, or query events |
| `query_filter` | A Lens filter on an asset query failed and was skipped |

## Diagnostic Context

The Diagnostics block on the details panel shows the most useful keys; the full context is available below it. Common keys:

| Key | Meaning |
|-----|---------|
| `errorType` | Coarse failure category (see taxonomy below) |
| `model` | AI model that handled the request, e.g. `gpt-6-luna` |
| `attemptNumber` | Retry counter, 1 for the initial attempt |
| `payloadSizeBytes` | Size of the encoded image payload sent to the provider |
| `providerErrorCode` | Structured `error.code` from the provider's response envelope |
| `providerErrorType` | Structured `error.type` from the provider's response envelope |
| `assetFilename` | Asset filename, preserved even if the asset element is later deleted |
| `assetWidth`, `assetHeight` | Image dimensions in pixels |
| `assetSize` | File size in bytes |
| `assetMimeType` | Detected MIME type |
| `prepMs`, `aiMs`, `finalizeMs`, `totalMs` | Per-stage timing in milliseconds |
| `exceptionClass` | Fully-qualified PHP class of the thrown exception |

The `asset_processing` category also records whether Lens sent a resized image or the original file to the provider. Normalization decode failures include the asset dimensions and size, Imagick memory and area limits, ImageMagick version, detected container memory usage and limit, and the server's available memory, which helps distinguish a damaged file from a memory-constrained worker.

Bulk completion errors use stable codes. `image_processing_failed` means Lens could not prepare either payload safely within the server memory limits; `worker_interrupted` means the queue worker disappeared and the job retry recovered the stale processing record. Both can be retried after correcting the underlying memory or worker issue.

### errorType Taxonomy

| Value | When |
|-------|------|
| `auth` | HTTP 401 or 403 from the provider |
| `rate_limit` | HTTP 429 from the provider |
| `quota` | HTTP 4xx where the provider's message contains "quota" |
| `provider_error` | Other 4xx (400, 404) or any 5xx from the provider |
| `timeout` | Connection failed or read timed out before any response arrived |
| `bad_image` | Image preparation failed on a malformed or unsupported file |
| `config` | `ConfigurationException` (missing API key, invalid setting, etc.) |
| `cancelled` | User cancelled the analysis mid-flight |
| `unknown` | Anything else, including unexpected runtime exceptions |

## Retention

When `LENS_LOGS=true`, Lens deletes entries older than the **Log Retention (days)** setting (default `15`, from 1 to 365). The setting is on the Lens settings page and only shows while logging is on. Cleanup runs at most once a day, the next time something is logged, so no cron job is needed.

When `LENS_LOGS=false`, no new rows are written and no automatic cleanup runs, so existing history is preserved if you turn logging off temporarily.

`Delete All` from the CP page clears the entire table immediately.

## Privacy

Request and response payloads are stored with each successful AI call. The image is removed first and replaced with a short note giving its size, but the prompt (including your Custom Instructions) and the provider's response are stored as they are. If your prompts or generated metadata are sensitive, keep `LENS_LOGS=false` in production and rely on the file log for forensic data.

See [Privacy & Data](Privacy-and-Data) for the full data-flow story.

## Related

- [Configuration](Configuration): API keys, models, and other plugin settings
- [Privacy & Data](Privacy-and-Data): What Lens sends to providers and stores locally
