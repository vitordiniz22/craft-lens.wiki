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

Re-queues assets that already have analysis results. Useful when switching AI providers or when you want fresh results.

### Process a specific volume

```bash
php craft lens/process/volume <handle>
```

Queues only assets in the specified volume. Use `lens/stats/volumes` to see available volume handles.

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

Shows the number of unprocessed assets and assets pending review.

### List available volumes

```bash
php craft lens/stats/volumes
```

Lists all volumes with their handles and names.

### View tag frequency statistics

```bash
php craft lens/stats/tags [limit]
```

Shows the most frequently used AI tags across all analyzed assets.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit` | `20` | Number of tags to display |

### View color palette statistics

```bash
php craft lens/stats/colors [limit]
```

Shows the most common dominant colors across all analyzed assets.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `limit` | `15` | Number of colors to display |

### Scan for duplicate images

```bash
php craft lens/stats/scan-duplicates
```

Runs a full duplicate scan across all analyzed assets using perceptual hashing. Reports new duplicate pairs found and total unresolved duplicates. Requires the Pro edition.

## Maintenance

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

Marks analysis records stuck in `processing` status longer than the specified duration as `failed`. Run `lens/process/retry-failed` afterwards to re-queue them.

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

- [Getting Started](Getting-Started) — Installation and first-time setup
- [Configuration](Configuration) — Settings reference
