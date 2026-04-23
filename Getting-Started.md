## Installation

### From the Craft Plugin Store

1. Go to **Settings → Plugins** in the control panel.
2. Search for **Lens**.
3. Click **Install**.

### With Composer

```bash
composer require vitordiniz22/craft-lens
php craft plugin/install lens
```

---

## Setup checklist

Once the plugin is installed, open **Lens → Dashboard**. The setup banner lists the steps below. Each item has a "Learn more" link that points to the matching section on this page.

1. [Configuring your AI provider](#configuring-your-ai-provider). Pick a provider and add an API key.
2. [Enabling asset volumes](#enabling-asset-volumes). Tell Lens which volumes to analyze.
3. [Adding the analysis panel](#adding-the-analysis-panel). Show AI results on asset edit pages.
4. [Enabling Imagick (recommended)](#enabling-imagick-recommended). Unlock local image quality checks.
5. [Enabling GD (recommended)](#enabling-gd-recommended). Unlock duplicate detection and the color fallback.
6. [Enabling semantic search](#enabling-semantic-search) (Pro only). Upgrade the asset picker's search.
7. [Analyzing your first image](#analyzing-your-first-image). Confirm the pipeline end to end.

![Lens Dashboard setup checklist](images/setup-checklist.jpg)

---

## Configuring your AI provider

Lens delegates image analysis to an external AI provider. Without a valid API key, every automatic and manual analysis fails.

All three providers produce the same analysis fields. They differ in price, latency, and writing style. Each provider also exposes multiple models that trade cost against quality, so the final per-image cost depends on both the provider *and* the model selected.

| Provider | Available models | Recommended default | Use the recommended default when |
|---|---|---|---|
| **OpenAI** | `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano` | `gpt-5.4-mini` | Balanced cost and quality is the priority. Move to `gpt-5.4` for the best captions, or `gpt-5.4-nano` for the cheapest runs. |
| **Google Gemini** | `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.5-flash-lite` | `gemini-2.5-flash` | Balanced cost and quality. Move down to `gemini-2.5-flash-lite` for the cheapest runs on large libraries, or up to `gemini-2.5-pro` when accuracy matters more than throughput. |
| **Anthropic Claude** | `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-haiku-4-5-20251001` | `claude-sonnet-4-6` | Highest accuracy and nuanced content are needed. Use `claude-opus-4-6` for the strongest results, or `claude-haiku-4-5-20251001` for the cheapest runs. |

Providers and models can be switched later; existing assets can be reprocessed with the new selection. See [Cost & Pricing](Cost-and-Pricing) for per-image numbers per model.

### Getting an API key

Create an API key on the provider's own dashboard: [OpenAI](https://platform.openai.com/api-keys), [Google AI Studio](https://aistudio.google.com/app/apikey), or [Anthropic Console](https://console.anthropic.com/). Ensure the account has billing configured. Copy the key immediately; most providers display it once.

### Storing the key

Store API keys as environment variables rather than pasting them into the control panel. In `.env`:

```
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=AIza...
ANTHROPIC_API_KEY=sk-ant-...
```

### Entering the key in Lens

1. Go to **Lens → Settings** in the control panel.
2. Scroll to the **AI Provider** section.
3. Select the provider in the **AI Provider** radio group (OpenAI, Gemini, or Claude).
4. In the provider's API key field, enter `$OPENAI_API_KEY`, `$GEMINI_API_KEY`, or `$ANTHROPIC_API_KEY` (matching the provider you selected).
5. Choose a model from the dropdown. The defaults in the table above are good starting points.
6. Click **Save**.

![Lens Settings AI Provider tab](images/setup-ai-privider.png)

---

## Enabling asset volumes

Lens analyzes only the asset volumes that are explicitly ticked in **Lens → Settings**. The default state is empty: on a fresh install, no volume is enabled and Lens does not analyze anything until volumes are selected. Explicit selection exists so you can exclude image volumes whose contents do not need AI metadata, such as UI icon sets or images never shown on the public site.

If no asset volumes exist yet, create one under **Settings → Assets** before coming back to this screen.

### Configuring volumes in the UI

1. Go to **Lens → Settings**.
2. Scroll to the **Asset Processing** section.
3. Under **Volumes to Process**, check each volume Lens should analyze.
4. Click **Save**.

An empty selection is a valid state and disables analysis entirely. The setup banner surfaces a critical reminder until at least one volume is selected.

![Lens Settings Volumes to Process](images/setup-volumes.png)

### Excluding volumes

Common reasons to leave an image volume unchecked:

- **UI icon sets** and other decorative assets whose metadata is not consumed on the site.
- **Internal or staging volumes** whose images are never published.
- **Image volumes dedicated to another workflow** where AI-generated metadata adds no value.

---

## Adding the analysis panel

Without the analysis panel in the asset field layout, analyses still run in the background, but their results are not visible on the asset edit page. An inline "Lens Analysis Available" notice appears on assets inside volumes that don't yet have the panel.

### Adding the element

1. Go to **Settings → Assets** in Craft.
2. Click the volume to configure.
3. Scroll down to the **Field Layout** section on that volume's edit screen.
4. In the **Content** tab of the layout, click the **+ Add** button.
5. In the popover that appears, switch to the **UI Elements** tab and click **Lens Analysis**.
6. Click **Save** on the volume.

<table border="0" cellspacing="0" cellpadding="0" style="border: none; background: transparent;">
    <tr style="border: none;">
        <td style="border: none; background: transparent;">
            <img src="images/setup-ui-component-before.png" alt="UI Elements popover with Lens Analysis highlighted"></td>
        <td style="border: none; background: transparent;">
            <img src="images/setup-ui-component-after.png" alt="Field layout with Lens Analysis added">
        </td>
    </tr>
</table>

### Panel contents

Reloading any asset in the volume renders a panel with up to six sections: Description, Taxonomy (Pro), Focal Point, Image Assessment, Flags & Detection, and Extracted Text (Pro). Lite sees the four non-gated sections. Fields are editable inline and support revert-to-AI, per-site translations, and reprocessing.

> _Screenshot: Craft asset edit page showing the Lens Analysis panel fully populated: AI-generated title, alt text, tag chips, extracted colors, and confidence badges, docked in the right-hand sidebar of the asset editor._

### Troubleshooting

- The volume must be saved after the element is dropped in. Field layouts persist only on save.
- Installs that manage config via `project.yaml` must deploy and run `php craft project-config/apply`.
- A hard refresh of the asset edit page loads the latest Twig.

Once the element is present on at least one volume, the checklist item resolves and the sidebar notice disappears for that volume.

---

## Enabling Imagick (recommended)

The [Imagick PHP extension](https://www.php.net/manual/en/book.imagick.php) powers Lens's local image quality checks. Without it, Lens still runs every AI analysis, tagging, OCR, description, and translation feature. What it cannot do is measure the pixels directly, so the **Quality** group on the analysis panel (sharpness, exposure, contrast, compression quality, color profile) is hidden until Imagick is available. Future versions of Lens plan to lean more heavily on local metrics, so installing it now keeps your installation ready.

### Checking whether it is installed

Pick whichever is easier on your setup:

- **In Craft**: go to **Utilities → System Report → PHP Info** and search the page for `imagick`. If the extension is loaded it has its own section.
- **On the server**: run `php -m` and look for `imagick` in the module list.

If Imagick is present, the setup checklist item resolves automatically on the next page load.

### Installing it in production

Most local development environments (DDEV, Laravel Valet, Lando, and the official Craft Docker images) ship with Imagick preinstalled, so this is almost always a production or staging concern. Imagick requires the ImageMagick system library on the host, then the PHP extension on top of it. The exact commands depend on how your servers are provisioned:

- **Managed Craft hosts** (Craft Cloud, Servd, Fortrabbit, and similar): Imagick is typically included by default. If the checklist item still shows as unresolved, check the host's extensions panel or contact support to confirm it is enabled on your plan.
- **Laravel Forge, ploi.io, or a self-managed Debian / Ubuntu server**: `sudo apt install php-imagick`, then restart PHP-FPM (for example, `sudo systemctl restart php8.2-fpm`). Most PaaS dashboards expose the same package through their "PHP extensions" screen, which avoids SSH entirely.
- **RHEL, CentOS, AlmaLinux, Rocky Linux**: `sudo dnf install php-pecl-imagick` (or `php-imagick` depending on your repo), then restart PHP-FPM.
- **Custom Docker images**: install the `imagemagick` system package and the `imagick` PHP extension in your Dockerfile, then rebuild and redeploy. PECL (`pecl install imagick`) is the most portable route; distro packages (`php-imagick`) work when the base image uses them.
- **Shared hosting (cPanel, Plesk, and similar)**: open the control panel's "PHP Selector" or "PHP Extensions" screen and enable `imagick`. No deploy or restart is needed on most shared hosts.

After installation, reload any Craft control-panel page. The Imagick checklist item on the Lens dashboard flips to resolved, and the **Quality** group starts appearing on freshly analyzed assets.

### What you lose without it

The Quality metrics block (sharpness, exposure, contrast, compression quality, color profile) is hidden from the analysis panel, the dashboard's attention cards for blurry / too dark / too bright / low contrast, and the search filter that uses those metrics. Everything else on the analysis panel, including Web Readiness, Accessibility, taxonomy, detections, OCR, and per-site translations, keeps working because those features run remotely through the AI provider or use different local helpers.

---

## Enabling GD (recommended)

The [GD PHP extension](https://www.php.net/manual/en/book.image.php) powers two local features: perceptual-hash **duplicate detection** and **dominant-color extraction** as a fallback when Imagick is unavailable. Without GD, Lens still runs every AI feature (tagging, OCR, descriptions, translations) and every Imagick-based feature (quality metrics). What it cannot do is compare images pixel-to-pixel for duplicates.

### Checking whether it is installed

Pick whichever is easier on your setup:

- **In Craft**: go to **Utilities → System Report → PHP Info** and search the page for `gd`. If the extension is loaded it has its own section.
- **On the server**: run `php -m` and look for `gd` in the module list.

If GD is present, the setup checklist item resolves automatically on the next page load.

### Installing it in production

GD is part of PHP itself and ships enabled on almost every distribution. You usually only need to install it as a separate package on minimal server images. The exact commands depend on how your servers are provisioned:

- **Managed Craft hosts** (Craft Cloud, Servd, Fortrabbit, and similar): GD is included by default on every plan we are aware of. If the checklist item still shows as unresolved, check the host's extensions panel or contact support.
- **Laravel Forge, ploi.io, or a self-managed Debian / Ubuntu server**: `sudo apt install php-gd`, then restart PHP-FPM (for example, `sudo systemctl restart php8.2-fpm`).
- **RHEL, CentOS, AlmaLinux, Rocky Linux**: `sudo dnf install php-gd`, then restart PHP-FPM.
- **Custom Docker images**: install `php-gd` (or enable the `gd` extension via `docker-php-ext-install gd` in the official PHP images), then rebuild and redeploy.
- **Shared hosting (cPanel, Plesk, and similar)**: open the control panel's "PHP Selector" or "PHP Extensions" screen and enable `gd`. No deploy or restart is needed on most shared hosts.

After installation, reload any Craft control-panel page. The GD checklist item on the Lens dashboard flips to resolved, and duplicate detection starts computing perceptual hashes on freshly analyzed assets.

### What you lose without it

Duplicate detection is disabled end-to-end: no perceptual hashes are computed during analysis, the "Duplicates" card in the dashboard is hidden, the "Has Duplicates" attention card never appears in the Needs Attention panel, the "Has Duplicates" asset source is not registered, the "Has duplicates" search filter is removed, and the Similar Assets notice on the analysis panel does not render even when old duplicate records exist in the database. Dominant-color extraction still works if Imagick is installed, since Lens prefers Imagick when both are available; if neither extension is installed, color extraction is disabled too.

---

## Enabling semantic search

> Pro only. This step does not appear in Lite.

Native asset picker search matches filenames. With semantic search enabled, the same picker queries AI-generated descriptions, tags, alt text, and OCR content.

### Turning it on

1. Go to **Lens → Settings**.
2. Scroll to the **Semantic Search** section.
3. Toggle **Enable Semantic Asset Search** on.
4. Click **Save**.

> _Screenshot: Lens Settings page scrolled to the Semantic Search section with the "Enable Semantic Asset Search" toggle switched on and the Save button visible._

### Behavior

The asset selector modal (opened from a relation field) routes queries through Lens's BM25 search index instead of Craft's native filename search.

> _Screenshot: Side-by-side comparison of the Craft asset picker modal opened from a relation field. Left panel: native search results for the query "bike" showing only filename matches. Right panel: the same query with Lens Semantic Search enabled, returning visually relevant bicycle images regardless of filename._

For the technical details see [Configuration → Semantic Asset Search](Configuration#semantic-asset-search).

---

## Analyzing your first image

A single successful analysis confirms the provider key, enabled volume, and field layout are all configured correctly.

### Single asset (Lite and Pro)

1. Go to **Assets** in Craft.
2. Upload an image into an enabled volume, or open an existing one. With **Auto-Process on Upload** on (the default), uploading to an enabled volume immediately queues an analysis.
3. Open the asset's edit page. While the job is queued or running, the Lens panel shows a "queued" or "processing" state and refreshes itself automatically; once the job finishes, the populated panel appears in place (see [Panel contents](#panel-contents)).

If the panel stays in the "queued" state indefinitely, the Craft queue isn't being drained. See [Troubleshooting setup](#troubleshooting-setup).

> _Screenshot: Asset edit page for a freshly uploaded image with the Lens Analysis panel populated after the first successful run. AI-generated title, alt text, tag chips, and extracted color swatches all visible in the sidebar panel._

### Bulk processing (Pro only)

1. Go to **Lens → Bulk Processing**.
2. If you have more than one enabled volume, narrow the run to a single volume with the **Filter by volume** dropdown, or leave it on **All Volumes**.
3. Review the estimated cost, per-image cost, and model shown above the action buttons.
4. Click **Start Processing**.

> _Screenshot: Lens Bulk Processing screen mid-run. Large percentage indicator with a "{completed} of {total} images" line beneath it, a stat strip showing time remaining, processing speed, and running cost, and a "failed so far" warning when any analyses have errored._

Once any asset completes, the checklist item resolves and the setup banner collapses.

---

## Applying AI suggestions

Lens distinguishes between empty or default native Craft fields (which it fills in on its own) and human-set values (which it never overwrites without an explicit action).

### Automatic fill-in

After every analysis, Lens populates native Craft fields where doing so cannot destroy editor input. This runs in both Lite and Pro, including when Require Human Review is enabled.

- **Title** is filled in if the current asset title is Craft's filename-derived default (for example `hero-banner-2.jpg` resolving to `Hero banner 2`).
- **Alt text** is filled in if the native alt field is empty.
- **Focal point** is set if the asset has no focal point.

A title or alt text that has been edited by a human is treated as authoritative and left alone.

### Explicit apply

When a native field already holds a human value, overwriting it with the AI suggestion is a deliberate action:

- **Title** and **Alt text** each show an **Apply to Asset** control next to the suggestion in the analysis panel. Translatable volumes expose the control per site so a different translation can be applied for each locale.
- **Focal point** has its own **Apply to Asset** control in the Focal Point section of the analysis panel.

### Review workflow (Pro)

With **Require Human Review** enabled (the default in Pro), the explicit-apply step moves from the asset edit page into the [Review Queue](Editions). A new analysis lands in `pending_review` status; the panel stays read-only on the asset edit page until the analysis is approved, and the review form shows per-field **Apply to asset** checkboxes in place of the panel buttons. After approval the panel unlocks, and any further edits or Apply actions happen from the asset edit page. Automatic fill-in of empty fields still runs before review; reviewers are only gating replacement of existing values.

### Reprocessing

You can re-run analysis on an asset whenever you want a fresh result: after switching providers or models, or when the initial output wasn't what you wanted.

- **Single asset**: open the asset edit page and click **Re-analyze** in the Lens Analysis panel header. The button is only visible when the analysis is idle (not pending, processing, or failed). The asset re-enters the queue with `pending` status.
- **Bulk**: run `php craft lens/process --reprocess` to re-analyze every already-analyzed image across enabled volumes, or `php craft lens/process/volume <handle> --reprocess` to scope the run to one volume.
- **Automatic on file replace**: if someone replaces the source file of an already-analyzed asset, Lens detects the content change and re-queues analysis automatically.

Reprocessing replaces AI-generated output with fresh results. Anything you've manually set or edited is preserved: user-added tags, user-set colors, and any field you've touched on the analysis panel (including per-site translations). Only untouched AI values are overwritten.

---

## Permissions

Lens uses Craft's standard plugin-access permission: `accessPlugin-lens`. Craft generates this automatically (because Lens registers a CP section) and exposes it on every user group and user. A user without it cannot reach any Lens page (Dashboard, Settings, Bulk Processing, Review Queue, Logs), cannot see the analysis panel on asset edit pages, and cannot see the fallback "Lens AI" card in the asset sidebar.

Assign the permission at **Settings → Users → User Groups → [group] → Permissions** for a whole group, or at **Users → [user] → Permissions** for an individual user. The common setup is to grant Lens access to the editor group so content managers can use it without also granting admin rights.

![Craft user group permissions screen scrolled to the Lens plugin section, with the "Access Lens" checkbox ticked and highlighted](images/permissions-lens.jpg)

---

## Troubleshooting setup

**The Lens Analysis panel does not appear on the asset edit page.**
Lens only renders on image assets (`kind = image`) for users with the `accessPlugin-lens` permission. Check both first. If the Lens Analysis UI element is on the volume's field layout, it renders as a full panel; if it isn't, a fallback "Lens AI" card is injected into the asset sidebar automatically. If neither shows up: confirm the asset is an image and the user's group has "Access Lens" granted; if you added the element via the field layout designer, save the volume settings page (designer changes are staged until save); for `project.yaml`-driven deploys, run `php craft project-config/apply` on the target environment.

**"Invalid or expired [provider] API key" errors when an asset is processed.**
Run `php craft lens/validate` to test the configured credentials directly against the provider. It reports whether the key is missing, invalid, rate-limited, or the service is down. If the key is invalid, re-copy it from the provider dashboard (some providers only show the secret once). If it is reported as "not configured", the API key field in **Lens → Settings** is empty, or it references an environment variable (for example `$OPENAI_API_KEY`) that is not set in your `.env`. "Too many requests" or "Access denied" point to quota or permission issues on the provider account, not a bad key.

**Queued analyses never start.**
Lens pushes work onto Craft's queue; nothing runs until a worker drains it. Confirm the queue is being processed, either by `runQueueAutomatically` in Craft's general config, a background `php craft queue/listen` worker, or a cron'd `php craft queue/run`.

**An analysis is stuck in "Processing" or "Pending" and never completes.**
The queue worker likely died mid-job or was never running. Reset stuck records with `php craft lens/cleanup/stuck-processing` (records processing for more than 30 minutes) or `php craft lens/cleanup/stuck-pending` (pending for more than 10 minutes), then ensure the queue is live (see previous entry) before re-running.

**An analysis fails with "This image is too large".**
Lens enforces a per-provider file-size ceiling before sending the image: 3 MB for Claude, 15 MB for OpenAI, 15 MB for Gemini. Resize or re-compress the source image, or (for images over 3 MB) switch from Claude to OpenAI or Gemini in **Lens → Settings**. Re-run with Bulk Processing → **Retry Failed**.

**Analyses fail with a rate-limit or "temporarily unavailable" message.**
Transient HTTP 429 / 502 / 503 responses are retried automatically with backoff. If they still surface, the provider account has hit its quota or the provider's service is down. Wait, verify billing on the provider dashboard, then use **Retry Failed** or `php craft lens/process/retry-failed`.

**Edits in the analysis panel don't update the asset's Title, Alt, or Focal Point.**
Editing a suggestion in the panel updates the Lens record, not the asset's native fields. To push a suggestion to the asset, click the **Apply to Asset** button next to the Title, Alt, or Focal Point field in the analysis panel. In the Review Queue (Pro with **Require Human Review** enabled), each field has an **Apply to asset** checkbox at approval time; only ticked fields are written to the asset when you approve the analysis.

**The analysis panel is read-only and I can't type in the fields.**
The analysis is in `pending_review` awaiting approval in the Review Queue (Pro with **Require Human Review** enabled). Approve it there to unlock editing from the asset edit page.

**Semantic Search returns no results even though the toggle is on.**
The index updates automatically on every analysis change (creation, edit, tag update, review approval, deletion), independent of the toggle state. You do not need to rebuild after a bulk run or after flipping the toggle. Run `php craft lens/search-index/rebuild` only to backfill analyses that existed before the Semantic Search feature was added to your installed Lens version, after changing your Craft primary site language (the index is stemmed against the primary language, so an old-language index won't match new-language queries), or to recover from a corrupted index. If a rebuild still returns nothing, confirm that your enabled volumes contain analyzed images.

**The Semantic Search section is missing from Settings.**
The entire section (heading, description, and toggle) is only rendered on Pro. On Lite it is hidden. Upgrade the edition at **Settings → Plugins → Lens** in the Craft control panel. If you just upgraded and still don't see the section, reload the settings page; on multi-environment installs where the edition change was committed through `project.yaml`, run `php craft project-config/apply` on the target environment. If the toggle is visible but changes have no effect, `config/lens.php` is overriding `enableSemanticSearch`. Lens does not display an override warning in the control panel, so the toggle appears editable even when the config file is in charge. See [Editions](Editions).

**A checklist item stays unresolved after the underlying issue is fixed.**
The checklist re-evaluates on every page load (nothing is cached across requests), so a reload usually clears a resolved item. If an item stays stuck, check the item-specific cause:
- **Configure API Key**: the setting references an environment variable that is not set or empty (for example, the Settings field is `$OPENAI_API_KEY` but `OPENAI_API_KEY` is missing from `.env`). Also check whether `config/lens.php` is setting the key to an empty string and overriding your CP value.
- **Enable Volumes**: the check only counts volumes whose UIDs still exist in Craft. If the volume you enabled was later deleted or recreated (new UID), the stored UID no longer resolves and the item stays unresolved. Re-enable a current volume under **Lens → Settings**. On multi-environment installs, run `php craft project-config/apply` on the target environment.
- **Add the analysis panel**: save the volume's field layout after dropping the Lens Analysis element in. On multi-environment installs, run `php craft project-config/apply` so the layout change is live.
- **Analyze your first image**: the counter only moves once the queue job finishes and the analysis record is written. Wait for the job to complete before reloading.
- **Enable Semantic Search**: if `config/lens.php` is setting `enableSemanticSearch`, that file overrides the CP toggle. Update the config file or unset that key to change the effective value.

---

## Next steps

- [Configuration](Configuration). Every setting, with examples.
- [Console Commands](Console-Commands). Process and reprocess from the CLI.
- [Templating](Templating). Use AI metadata in Twig templates.
- [Editions](Editions). Lite versus Pro feature matrix.
