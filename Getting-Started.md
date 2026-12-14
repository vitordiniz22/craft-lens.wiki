## Requirements

- Craft CMS 5.0 or later
- PHP 8.2 or later
- MySQL 8.0+, MariaDB 10.6+, or PostgreSQL 14+
- An API key from OpenAI, Google (Gemini), or Anthropic (Claude)
- The Imagick PHP extension is recommended. See [Imagick and Image Assessment](#imagick-and-image-assessment-optional).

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
4. [Imagick and Image Assessment](#imagick-and-image-assessment-optional). Optionally enable local quality checks and Imagick-powered duplicate hashing.
5. [Enabling semantic search](#enabling-semantic-search) (Pro only). Let asset search find images by what they show.
6. [Analyzing your first image](#analyzing-your-first-image). Confirm the pipeline end to end.

### Lite vs Pro at a glance

The checklist applies to both editions, with two differences:

- **Step 5 (Semantic search)** only appears on Pro. Lite installs can skip it; the toggle is hidden in Settings.
- **Step 6 (First analysis)** runs single-asset on Lite and offers Bulk Processing on Pro.

Step 4 is optional. Image Assessment is disabled by default, and its Imagick checklist item appears only after you enable the setting. Imagick is also required for Pro duplicate detection. See [Editions](Editions) for the full feature matrix.

### How the banner works

Each item in the banner has a colored dot:

- **Red**: required. Analysis can't run until it's done.
- **Yellow**: recommended.
- **Blue**: optional next steps.

An item that depends on an earlier step shows a lock until that step is done. The banner goes away once every item is done.

---

## Configuring your AI provider

Lens delegates image analysis to an external AI provider. Without a valid API key, every automatic and manual analysis fails.

All three providers produce the same analysis fields. They differ in price, latency, and writing style. Each provider also exposes multiple models that trade cost against quality, so the final per-image cost depends on both the provider *and* the model selected.

| Provider | Available models | Recommended default | Use the recommended default when |
|---|---|---|---|
| **OpenAI** | `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.4`, `gpt-5.4-mini`, `gpt-5.4-nano` | `gpt-6-luna` | Cost matters most and quality is still strong. Move up to `gpt-6.1-terra` for richer captions on complex scenes, or `gpt-6.1-sol` when accuracy matters more than price. The `gpt-5.6` and `gpt-5.4` models stay available for sites that would rather not change a tuned result. |
| **Google Gemini** | `gemini-3.8-flash`, `gemini-3.1-pro-preview`, `gemini-3.5-flash-lite`, `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.5-flash-lite` | `gemini-3.8-flash` | Balanced cost and quality. Move down to `gemini-3.5-flash-lite` for the cheapest runs on large libraries, or up to `gemini-3.1-pro-preview` when accuracy matters more than throughput. The `gemini-2.5` models stay available for sites that would rather not change a tuned result, but Google only serves them to Google Cloud projects that already used them. |
| **Anthropic Claude** | `claude-opus-5-5`, `claude-sonnet-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-6`, `claude-sonnet-4-6` | `claude-sonnet-5` | Highest accuracy and nuanced content are needed. Use `claude-opus-5-5` for the strongest results, or `claude-haiku-4-5-20251001` for the cheapest runs. The 4.6 models stay available for sites that would rather not change a tuned result. |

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

### Excluding volumes

Common reasons to leave an image volume unchecked:

- **UI icon sets** and other decorative assets whose metadata is not consumed on the site.
- **Internal or staging volumes** whose images are never published.
- **Image volumes dedicated to another workflow** where AI-generated metadata adds no value.

### Reviewing what you enabled

Two places show which volumes Lens is currently watching:

- **Lens → Dashboard**. While setup is incomplete, the banner highlights volumes that still need the Lens Analysis panel and links each one straight to its field layout. Volumes that already have the panel are omitted, so an empty list under that check means every enabled volume is wired up.
- **Lens → Settings → Asset Processing**. The same checkboxes you ticked initially. Untick a volume to stop analyzing it. Existing analysis records are kept.

Volumes are stored by UID, so deleting and recreating a volume produces a new UID and silently drops the old entry from the enabled list. If a volume you expected is no longer being analyzed, re-enable the current one in **Lens → Settings**.

---

## Adding the analysis panel

Without the analysis panel in the asset field layout, analyses still run in the background, but their results are not visible on the asset edit page. An inline "Lens Analysis Available" notice appears on assets inside enabled volumes that don't yet have the panel.

### Adding the element

1. Go to **Settings → Assets** in Craft.
2. Click the volume to configure.
3. Scroll down to the **Field Layout** section on that volume's edit screen.
4. In the **Content** tab of the layout, click the **+ Add** button.
5. In the popover that appears, switch to the **UI Elements** tab and click **Lens Analysis**.
6. Click **Save** on the volume.

### Panel contents

Reloading any asset in the volume renders a panel with up to six sections: Description, Taxonomy (Pro), Focal Point, Image Assessment, Flags & Detection, and Extracted Text (Pro). Image Assessment appears only when enabled and Imagick is available. Fields are editable inline and support revert-to-AI, per-site translations, and reprocessing.

### Troubleshooting

- The volume must be saved after the element is dropped in. Field layouts persist only on save.
- Installs that manage config via `project.yaml` must deploy and run `php craft project-config/apply`.
- A hard refresh of the asset edit page loads the latest Twig.

Once every enabled volume has the element, the checklist item resolves. Until then, the banner lists the volumes still missing it.

---

<a name="enabling-imagick-recommended"></a>
## Imagick and Image Assessment (optional)

The [Imagick PHP extension](https://www.php.net/manual/en/book.imagick.php), linked to ImageMagick 6 or 7, powers bounded image normalization, optional local Image Assessment, and Pro duplicate hashing.

Image Assessment is disabled by default. To enable it, go to **Lens → Settings → Asset Processing**, turn on **Enable Image Assessment**, and save. The setting runs local sharpness, exposure, contrast, compression, and color-profile checks and needs enough free memory to decode a 1568px working image. Leave it disabled on memory-constrained servers; AI metadata analysis continues without local quality scores.

### Checking whether it is installed

Pick whichever is easier on your setup:

- **In Craft**: go to **Utilities → System Report → PHP Info** and search the page for `imagick`. If the extension is loaded it has its own section.
- **On the server**: run `php -m` and look for `imagick` in the module list.

When Image Assessment is enabled, Lens adds an Imagick item to the setup checklist. It resolves automatically when the extension is available.

### Installing it in production

Most local development environments (DDEV, Laravel Valet, Lando, and the official Craft Docker images) ship with Imagick preinstalled, so this is almost always a production or staging concern. Imagick requires the ImageMagick system library on the host, then the PHP extension on top of it. The exact commands depend on how your servers are provisioned:

- **Managed Craft hosts** (Servd, Fortrabbit): Imagick ships in the base image. If the checklist item still shows as unresolved, contact support to confirm it is enabled on your plan. For Craft Cloud and similar managed platforms, check with support since extension lists are not user-configurable.
- **Self-managed Debian / Ubuntu server**: `sudo apt install php-imagick`, then restart PHP-FPM matching your installed version (for example, `sudo systemctl restart php8.3-fpm`).
- **ploi.io**: open the server's PHP tab, click **Manage extensions**, check **Imagick**, and start the installation. No SSH required.
- **Laravel Forge**: there is no built-in toggle. Use a Forge Recipe (search for "Install & enable Imagick on PHP 8.x") or SSH in and run the apt command above.
- **RHEL, CentOS, AlmaLinux, Rocky Linux**: enable the [Remi repository](https://rpms.remirepo.net/), then `sudo dnf install php-pecl-imagick` (use the version-prefixed name like `php82-php-pecl-imagick` if you run Remi's parallel PHP installs). Restart PHP-FPM after install.
- **Custom Docker images**: on the official `php` image, install `libmagickwand-dev` (build headers, not the `imagemagick` runtime package), then `pecl install imagick && docker-php-ext-enable imagick`. Distro packages like `php-imagick` only work on plain `debian` / `ubuntu` bases that use the distro's PHP build, and conflict with the official `php` image.
- **Shared hosting (cPanel, Plesk, and similar)**: open the control panel's "PHP Selector" or "PHP Extensions" screen and enable `imagick`. The panel reloads PHP-FPM for you, so no manual restart is needed. If the checkbox is missing, the host has not built `imagick` for your PHP version and you will need to open a support ticket.

After installation, reload any Craft control-panel page. If Image Assessment is enabled, the Imagick checklist item resolves and the section starts appearing on freshly analyzed assets. Pro duplicate hashing also becomes available.

### Without Imagick

Lens cannot normalize images locally, run Image Assessment, or compute perceptual hashes. AI analysis can still submit the original image when it passes the selected provider's file-size limit and the available PHP and container memory checks. Quality UI and filters are hidden, and Pro duplicate UI is unavailable.

---

## Rebuilding duplicate hashes after upgrading

If you are upgrading from a version earlier than 1.0.1, existing duplicate hashes may not compare correctly with new ones. Run this once:

```bash
php craft lens/duplicates/rebuild-hashes
```

The command recomputes stored hashes, removes affected duplicate pairs, and rescans when any hash changes. It requires Imagick, makes no AI calls, and is safe to repeat.

---

## How image processing uses memory

Each asset stays in one queue job. Lens prepares the AI image first, then runs optional Image Assessment and computes the perceptual hash from the same bounded Imagick context. The working decode is limited to a 1568px longest edge, and Lens releases all Imagick resources before base64 encoding and contacting the provider.

Lens limits Imagick to half of the free memory it can detect, from the container limit or from `/proc/meminfo`, up to 384 MB. When neither is readable it allows 384 MB.

If normalization cannot run, Lens sends the original image only when the selected provider accepts its format and it fits the provider's file-size limit and the available PHP and container memory. Otherwise the analysis fails with a clear error instead of crashing the queue worker.

---

## Enabling semantic search

> Pro only. This step does not appear in Lite.

Craft's own asset search matches filenames, titles, and other searchable fields. With semantic search enabled, Lens also matches the AI-generated descriptions, tags, alt text, and OCR content.

### Turning it on

1. Go to **Lens → Settings**.
2. Scroll to the **Semantic Search** section.
3. Toggle **Use Lens for asset search** on.
4. Click **Save**.

### Behavior

Lens adds its matches to Craft's own search results instead of replacing them. This works in the Assets section, in every asset picker, and in asset searches in your templates.

For the technical details see [Configuration → Semantic Asset Search](Configuration#semantic-asset-search).

---

## Analyzing your first image

A single successful analysis confirms the provider key, enabled volume, and field layout are all configured correctly.

### Single asset (Lite and Pro)

1. Go to **Assets** in Craft.
2. Upload an image into an enabled volume, or open an existing one. With **Auto-Process on Upload** on (the default), uploading to an enabled volume immediately queues an analysis.
3. Open the asset's edit page. While the job is waiting or running, the Lens panel shows it as pending or processing and refreshes itself automatically; once the job finishes, the populated panel appears in place (see [Panel contents](#panel-contents)).

If the panel stays pending indefinitely, the Craft queue isn't being drained. See [Troubleshooting setup](#troubleshooting-setup).

### Bulk processing (Pro only)

1. Go to **Lens → Bulk Processing**.
2. If you have more than one enabled volume, narrow the run to a single volume with the **Filter by volume** dropdown, or leave it on **All Volumes**.
3. Review the estimated cost, per-image cost, and model shown above the action buttons.
4. Click **Start Processing**.

The completion screen reports failures from the current run separately from older failures already in the library. **Retry Failed** applies to the currently selected volume; when a successful run leaves older failures behind, the button identifies them as previously failed.

Once any asset completes, the "Analyze your first image" item resolves.

---

## Verifying your setup

A working install passes these checks. If any one fails, the matching entry in [Troubleshooting setup](#troubleshooting-setup) covers the cause.

1. **Setup banner is gone.** Open **Lens → Dashboard**. The banner only shows while a setup item is still open. See [How the banner works](#how-the-banner-works).
2. **API key is accepted by the provider.** Run `php craft lens/validate` to test the configured credentials directly. It reports whether the key is missing, invalid, rate-limited, or the service is down. This is faster than uploading an image and waiting for it to fail.
3. **The analysis panel renders on an asset.** Open any image inside an enabled volume. The Lens Analysis panel should appear with editable fields. If you see the smaller "Lens Analysis Available" notice in the sidebar instead, the volume's field layout still needs the panel; revisit [Adding the analysis panel](#adding-the-analysis-panel).
4. **At least one analysis is complete.** The "Analyze your first image" item on the dashboard banner resolves the moment any asset finishes. The dashboard's **Library Health** and **Recent Activity** sections also start populating.
5. **(Pro only) Semantic search returns content matches.** With **Use Lens for asset search** on and a few assets analyzed, search the asset picker for a term that appears in a generated description or tag rather than a filename. Visually relevant images should surface even when the filename does not match.

---

## Applying AI suggestions

Lens distinguishes between empty or default native Craft fields (which it fills in on its own) and human-set values (which it never overwrites without an explicit action).

### Automatic fill-in

After every analysis, Lens populates native Craft fields where doing so cannot destroy editor input. This runs in both Lite and Pro.

- **Title** is filled in if the current asset title is Craft's filename-derived default (for example `hero-banner-2.jpg` resolving to `Hero banner 2`).
- **Alt text** is filled in if the native alt field is empty.
- **Focal point** is set if the asset has no focal point.

A title or alt text that has been edited by a human is treated as authoritative and left alone.

### Explicit apply

When a native field already holds a human value, overwriting it with the AI suggestion is a deliberate action:

- **Title** and **Alt text** each show an **Apply to Asset** control next to the suggestion in the analysis panel. Translatable volumes expose the control per site so a different translation can be applied for each locale.
- **Focal point** has its own **Apply to Asset** control in the Focal Point section of the analysis panel.

### Reprocessing

You can re-run analysis on an asset whenever you want a fresh result: after switching providers or models, or when the initial output wasn't what you wanted.

- **Single asset**: open the asset edit page and click **Re-analyze** in the Lens Analysis panel header. The button is only visible when the analysis is idle (not pending, processing, or failed). The asset re-enters the queue with `pending` status.
- **Bulk**: run `php craft lens/process --reprocess` to re-analyze every already-analyzed image across enabled volumes, or `php craft lens/process/volume <handle> --reprocess` to scope the run to one volume.
- **Automatic on file replace**: if someone replaces the source file of an already-analyzed asset in an enabled volume, Lens detects the content change and re-queues analysis automatically. This needs **Auto-Process on Upload** to be on.

Reprocessing replaces AI-generated output with fresh results. Anything you've manually set or edited is preserved: user-added tags and any field you've touched on the analysis panel (including per-site translations). Only untouched AI values are overwritten.

---

## Permissions

Lens uses Craft's standard plugin-access permission: `accessPlugin-lens`. Craft generates this automatically (because Lens registers a CP section) and exposes it on every user group and user. A user without it cannot reach any Lens page (Dashboard, Settings, Bulk Processing, Logs), cannot see the analysis panel on asset edit pages, and cannot see the fallback "Lens AI" card in the asset sidebar.

Assign the permission at **Settings → Users → User Groups → [group] → Permissions** for a whole group, or at **Users → [user] → Permissions** for an individual user. The common setup is to grant Lens access to the editor group so content managers can use it without also granting admin rights.

The permission also opens **Lens → Settings**, so anyone who has it can change the AI provider, API keys, and enabled volumes. Grant it only to people you trust with those settings.

---

## Troubleshooting setup

**The Lens Analysis panel does not appear on the asset edit page.**
Lens only renders on image assets (`kind = image`) for users with the `accessPlugin-lens` permission. Check both first. Lens also only renders on volumes enabled in **Lens → Settings**. If the Lens Analysis UI element is on the volume's field layout, it renders as a full panel; if it isn't, a fallback "Lens AI" card is added to the asset sidebar automatically. If neither shows up: confirm the asset is an image and the user's group has "Access Lens" granted; if you added the element via the field layout designer, save the volume settings page (designer changes are staged until save); for `project.yaml`-driven deploys, run `php craft project-config/apply` on the target environment.

**"Invalid or expired [provider] API key" errors when an asset is processed.**
Run `php craft lens/validate` to test the configured credentials directly against the provider. It reports whether the key is missing, invalid, rate-limited, or the service is down. If the key is invalid, re-copy it from the provider dashboard (some providers only show the secret once). If it is reported as "not configured", the API key field in **Lens → Settings** is empty, or it references an environment variable (for example `$OPENAI_API_KEY`) that is not set in your `.env`. "Too many requests" or "Access denied" point to quota or permission issues on the provider account, not a bad key.

**Queued analyses never start.**
Lens pushes work onto Craft's queue; nothing runs until a worker drains it. Confirm the queue is being processed, either by `runQueueAutomatically` in Craft's general config, a background `php craft queue/listen` worker, or a cron'd `php craft queue/run`.

**An analysis is stuck in "Processing" or "Pending" and never completes.**
Per-asset jobs retry once. If a worker disappears after marking an asset as processing, the retry recovers the stale record instead of repeating the high-memory work: previously completed data is restored when possible; otherwise the record is marked failed and can be retried safely. The cleanup commands remain available for historical orphaned records: `php craft lens/cleanup/stuck-processing` and `php craft lens/cleanup/stuck-pending`.

**An analysis fails with "This image is too large".**
Lens normally normalizes the image to a maximum 1568px longest edge before upload. If normalization cannot run, the original still has to fit the provider ceiling: 7 MB for Claude, 15 MB for OpenAI, and 15 MB for Gemini. Install Imagick so Lens can normalize supported images, resize or recompress the source, or select a provider with a larger ceiling. Then retry the asset or the selected bulk volume.

**An analysis fails because the image could not be prepared within memory limits.**
Lens did not have enough safe PHP or container headroom to normalize the image or build the base64 request from the original. Keep Image Assessment disabled on that server, reduce the source image, or raise the memory available to the queue worker. Lens fails this check deliberately before an allocation can kill the worker.

**An analysis fails because the provider does not accept the image format.**
Lens converts images to JPEG or PNG while normalizing them. When that step cannot run, the original is sent only in a format the provider reads: JPEG, PNG, WebP, and GIF for OpenAI and Claude; JPEG, PNG, WebP, GIF, HEIC, and HEIF for Gemini. Other formats, such as AVIF, fail before any request is made. Check the log for the normalization error, which is usually missing Imagick support for that format or too little free memory.

**Image Assessment is missing or produces no quality scores.**
Confirm **Enable Image Assessment** is on under **Lens → Settings → Asset Processing**, then confirm `imagick` appears in `php -m`. The setting is disabled by default. Turning it off does not disable AI metadata analysis; future successful analyses omit and clear local quality values.

**Analyses fail with a rate-limit or "temporarily unavailable" message.**
Transient HTTP 429, 500, 502, 503, and 504 responses are retried automatically with backoff. If they still surface, the provider account has hit its quota or the provider's service is down. Wait, verify billing on the provider dashboard, then use **Retry Failed** or `php craft lens/process/retry-failed`.

**Edits in the analysis panel don't update the asset's Title, Alt, or Focal Point.**
Editing a suggestion in the panel updates the Lens record, not the asset's native fields. To push a suggestion to the asset, click the **Apply to Asset** button next to the Title, Alt, or Focal Point field in the analysis panel.

**Semantic Search returns no results even though the toggle is on.**
The index updates automatically on every analysis change (creation, edit, tag update, deletion), independent of the toggle state. You do not need to rebuild after a bulk run or after flipping the toggle. Run `php craft lens/search-index/rebuild` only to backfill analyses that existed before the Semantic Search feature was added to your installed Lens version, after changing your Craft primary site language (the index is stemmed against the primary language, so an old-language index won't match new-language queries), or to recover from a corrupted index. If a rebuild still returns nothing, confirm that your enabled volumes contain analyzed images.

**The Semantic Search section is missing from Settings.**
The entire section (heading, description, and toggle) is only rendered on Pro. On Lite it is hidden. Upgrade the edition at **Settings → Plugins → Lens** in the Craft control panel. If you just upgraded and still don't see the section, reload the settings page; on multi-environment installs where the edition change was committed through `project.yaml`, run `php craft project-config/apply` on the target environment. If the toggle is visible but changes have no effect, `config/lens.php` is overriding `enableSemanticSearch`. Lens does not display an override warning in the control panel, so the toggle appears editable even when the config file is in charge. See [Editions](Editions).

**A checklist item stays unresolved after the underlying issue is fixed.**
The checklist re-evaluates on every page load (nothing is cached across requests), so a reload usually clears a resolved item. If an item stays stuck, check the item-specific cause:
- **API key**: the setting references an environment variable that is not set or empty (for example, the Settings field is `$OPENAI_API_KEY` but `OPENAI_API_KEY` is missing from `.env`). Also check whether `config/lens.php` is setting the key to an empty string and overriding your CP value.
- **Volumes**: the check only counts volumes whose UIDs still exist in Craft. If the volume you enabled was later deleted or recreated (new UID), the stored UID no longer resolves and the item stays unresolved. Re-enable a current volume under **Lens → Settings**. On multi-environment installs, run `php craft project-config/apply` on the target environment.
- **Analysis panel**: every enabled volume needs the panel, not just one. Save the volume's field layout after dropping the Lens Analysis element in. On multi-environment installs, run `php craft project-config/apply` so the layout change is live.
- **Imagick**: this item appears only when Image Assessment is enabled. Install and enable Imagick for the PHP version used by both Craft and the queue worker.
- **First analysis**: the counter only moves once the queue job finishes and the analysis record is written. Wait for the job to complete before reloading.
- **Semantic search**: if `config/lens.php` is setting `enableSemanticSearch`, that file overrides the CP toggle. Update the config file or unset that key to change the effective value.

---

## Next steps

- [Configuration](Configuration). Every setting, with examples.
- [Custom Instructions](Configuration#custom-instructions). Describe your site and style guide so generated text fits it.
- [Console Commands](Console-Commands). Process and reprocess from the CLI.
- [Templating](Templating). Use AI metadata in Twig templates.
- [Editions](Editions). Lite versus Pro feature matrix.
