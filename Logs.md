## Quick Start

Lens keeps a structured log of every AI call, asset analysis, and queue-job lifecycle event. Database-backed logging is opt-in. Enable it by adding the env var to your `.env`:

```
LENS_LOGS=true
```

The **Logs** entry then appears under the Lens nav at `/admin/lens/logs`. With the variable unset, `false`, or `0`, the link is hidden, the page is unreachable, and nothing is written to the `lens_logs` table. Warnings and errors still go to Craft's regular file log so a forensic trail always exists.

## File vs Database

Two logging surfaces run independently.

| Surface | Levels captured | Gated by `LENS_LOGS`? |
|---------|-----------------|------------------------|
| `storage/logs/web-*.log` (Craft's file logger) | warning, error, critical | No, always on |
| `lens_logs` table + `/admin/lens/logs` viewer | info, warning, error, critical | Yes, only when `=true` |

Info-level events (job started, asset queued, analysis completed) are database-only. Warnings and errors hit both surfaces.

Recommendation: leave `LENS_LOGS=false` in production unless you are actively debugging. The viewer captures full request and response payloads (with image bytes redacted), and that data adds up.

## The Logs Page

The list view shows Date, Level, Category, Message, Asset, and Actions. Filters at the top narrow by level, category, or asset ID.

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
| `asset_processing` | Per-asset pipeline events: queued, preprocessed, completed, failed |
| `job_started` | A queue job was enqueued |
| `job_status` | Bulk-processing queue monitoring (e.g. queue-info query failed) |
| `job_completed` | A queue job finished successfully |
| `job_failed` | A queue job threw an exception that bubbled out |
| `cancellation` | A user cancelled an in-progress analysis |
| `configuration` | Plugin settings saved or a configuration error was thrown |
| `normalization_error` | An AI response failed shape validation |
| `duplicate` | Duplicate-detection events |
| `search_index` | Search-index build, update, or query events |
| `query_filter` | Element-query filter activity |

## Diagnostic Context

Every row that has structured diagnostics stores them in the `context` JSON column. The Diagnostics block on the details panel renders the most-asked keys; the full blob is available below it. Common keys:

| Key | Meaning |
|-----|---------|
| `errorType` | Coarse failure category (see taxonomy below) |
| `model` | AI model that handled the request, e.g. `gpt-5.6-luna` |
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

The `jobType`, `provider`, `httpStatusCode`, and `responseTimeMs` values are stored as their own columns on the log record (not inside `context`), so they remain searchable without parsing JSON.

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

The same vocabulary is used regardless of where the failure originates, so filtering by `context.errorType=auth` finds every authentication failure across providers.

## Retention

When `LENS_LOGS=true`, Lens deletes rows older than the **Log Retention (days)** setting (default `15`, configurable from 1 to 365 on the Lens settings page). Cleanup runs inline at most once every 24 hours: the next log write after the window expires claims an atomic cache lock and prunes old rows. There is no separate cron job or queue dependency.

When `LENS_LOGS=false`, no new rows are written and no automatic cleanup runs, so existing history is preserved if you turn logging off temporarily.

`Delete All` from the CP page clears the entire table immediately.

## Privacy

Request and response payloads are persisted to the `requestPayload` and `responsePayload` columns. Image bytes are stripped before storage (replaced with a `[base64 image removed - N bytes]` placeholder), but the textual prompt and the provider's textual response are stored verbatim. If your prompts or generated metadata are sensitive, keep `LENS_LOGS=false` in production and rely on the file log for forensic data.

See [Privacy & Data](Privacy-and-Data) for the full data-flow story.

## Related

- [Configuration](Configuration): API keys, models, and other plugin settings
- [Privacy & Data](Privacy-and-Data): What Lens sends to providers and stores locally
