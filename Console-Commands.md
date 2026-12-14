## Processing

### Process all unprocessed assets

```bash
php craft lens/process
```

Queues all unprocessed image assets for AI analysis. Run `php craft queue/run` afterwards to process the queue.

### Reprocess already-analyzed assets

```bash
php craft lens/process --reprocess
```

Re-queues assets that already have analysis results. Useful when switching AI providers or when you want fresh results. The `--reprocess` flag also works with `lens/process/volume` below.

### Process a specific volume

```bash
php craft lens/process/volume <handle>
```

Queues only assets in the specified volume. Use `lens/stats/volumes` to see available volume handles. Add `--reprocess` to include assets that already have analysis results.

### Retry failed analyses

```bash
php craft lens/process/retry-failed
```

Re-queues all assets that failed during previous analysis attempts.

## Statistics

### Display analysis statistics

```bash
php craft lens/stats
```

Shows the number of unprocessed assets.

### List available volumes

```bash
php craft lens/stats/volumes
```

Lists all volumes with their handles and names.

### Scan for duplicate images

```bash
php craft lens/stats/scan-duplicates
```

Runs a full duplicate scan across all analyzed assets using perceptual hashing. Reports new duplicate pairs found and total unresolved duplicates. Requires the Pro edition. It compares hashes Lens has already stored, and new hashes are only made on servers with Imagick.

## Maintenance

### Rebuild perceptual hashes after updating

```bash
php craft lens/duplicates/rebuild-hashes
```

Recomputes stored perceptual hashes with the current Imagick implementation, removes affected duplicate pairs, and rescans when hashes change. Run this once when upgrading from a version earlier than 1.0.1. It makes no AI calls, requires Imagick, and is safe to repeat.

### Reset stuck pending records

```bash
php craft lens/cleanup/stuck-pending [minutes]
```

Marks analysis records stuck in `pending` status longer than the specified duration as `failed`. Run `lens/process/retry-failed` afterwards to re-queue them.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `minutes` | `10` | Minutes before a record is considered stuck |

### Reset stuck processing records

```bash
php craft lens/cleanup/stuck-processing [minutes]
```

Marks analysis records stuck in `processing` status longer than the specified duration as `failed`. Current per-asset jobs automatically retry once and recover an interrupted `processing` record; this command is for older orphaned records or manual cleanup. Run `lens/process/retry-failed` afterwards to re-queue them.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `minutes` | `30` | Minutes before a record is considered stuck |

## Other

### Validate AI provider credentials

```bash
php craft lens/validate
```

Tests the API connection with your configured AI provider. Reports whether credentials are valid or shows the error message.

### Rebuild the full-text search index

```bash
php craft lens/search-index/rebuild
```

Truncates the existing search index and re-indexes every analyzed asset. Safe to run multiple times. Useful after changing the primary site language, or to recover from a corrupted index.

## Related

- [Getting Started](Getting-Started): Installation and first-time setup
- [Configuration](Configuration): Settings reference
