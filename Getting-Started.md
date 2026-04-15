# Getting Started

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
4. [Enabling semantic search](#enabling-semantic-search) (Pro only). Upgrade the asset picker's search.
5. [Analyzing your first image](#analyzing-your-first-image). Confirm the pipeline end to end.

![Lens Dashboard setup checklist](images/setup-checklist.png)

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

Reloading any asset in the volume renders a panel with seven sections: content, taxonomy, quality, safety, OCR, technical details, and relationships. Fields are editable inline and support revert-to-AI, per-site translations, and reprocessing.

> _Screenshot: Craft asset edit page showing the Lens Analysis panel fully populated — AI-generated title, alt text, long description, tag chips, extracted colors, and confidence badges — docked in the right-hand sidebar of the asset editor._ **(work in progress)**

### Troubleshooting

- The volume must be saved after the element is dropped in. Field layouts persist only on save.
- Installs that manage config via `project.yaml` must deploy and run `php craft project-config/apply`.
- A hard refresh of the asset edit page loads the latest Twig.

Once the element is present on at least one volume, the checklist item resolves and the sidebar notice disappears for that volume.

---

## Enabling semantic search

> Pro only. This step does not appear in Lite.

Native asset picker search matches filenames. With semantic search enabled, the same picker queries AI-generated descriptions, tags, alt text, and OCR content.

### Turning it on

1. Go to **Lens → Settings**.
2. Scroll to the **Semantic Search** section.
3. Toggle **Enable Semantic Asset Search** on.
4. Click **Save**.

> _Screenshot: Lens Settings page scrolled to the Semantic Search section with the "Enable Semantic Asset Search" toggle switched on and the Save button visible._ **(work in progress)**

### Behavior

The asset selector modal (opened from a relation field) routes queries through Lens's BM25 search index instead of Craft's native filename search.

> _Screenshot: Side-by-side comparison of the Craft asset picker modal opened from a relation field. Left panel: native search results for the query "bike" showing only filename matches. Right panel: the same query with Lens Semantic Search enabled, returning visually relevant bicycle images regardless of filename._ **(work in progress)**

For the technical details see [Configuration → Semantic Asset Search](Configuration#semantic-asset-search).

---

## Analyzing your first image

A single successful analysis confirms the provider key, enabled volume, and field layout are all configured correctly.

### Single asset (Lite and Pro)

1. Go to **Assets** in Craft.
2. Upload an image into an enabled volume, or open an existing one.
3. Reload the asset edit page after a few seconds. The analysis panel populates with AI output.

> _Screenshot: Asset edit page for a freshly uploaded image with the Lens Analysis panel populated after the first successful run — AI-generated title, alt text, tag chips, and extracted color swatches all visible in the sidebar panel._ **(work in progress)**

### Bulk processing (Pro only)

1. Go to **Lens → Bulk Processing**.
2. Select volumes and any filters (status, date range, and so on).
3. Review the estimated cost shown at the top.
4. Click **Start**.

> _Screenshot: Lens Bulk Processing screen mid-run — a volume selected in the source picker, estimated cost displayed at the top, and the progress bar showing "42 / 200 complete" with live counters for succeeded, failed, and remaining assets._ **(work in progress)**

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
- **Focal point** is applied from the analysis panel's focal point section.

### Review workflow (Pro)

With **Require Human Review** enabled (the default in Pro), a new analysis lands in `pending_review` status. The panel stays read-only on the asset edit page until the analysis is approved in the [Review Queue](Editions); on the review form, per-field "Apply to asset" checkboxes let the reviewer push suggestions onto the native fields as part of approval. After approval the panel unlocks and further edits and applies happen on the asset edit page. Automatic fill-in of empty fields still runs before review; reviewers are only gating replacement of existing values.

### Reprocessing

Individual assets can be reprocessed from the analysis panel after switching providers or models.

---

## Permissions

Lens registers one permission: `accessPlugin-lens`. Users need this permission to access the Lens CP section and see the analysis panel in asset editors. Assign it under **Settings → Users → Permissions**.

> _Screenshot: Craft user group permissions screen scrolled to the Lens plugin section, with the "Access Lens" checkbox ticked and highlighted._ **(work in progress)**

---

## Troubleshooting setup

**"Invalid API key" errors when an asset is processed.**
Re-copy the key (some providers only show it once), verify the environment variable name, and confirm the provider account has credit.

**Bulk Processing reports "no images found".**
Either no volumes are enabled under **Lens → Settings**, or the enabled volumes contain no images. See [Enabling asset volumes](#enabling-asset-volumes).

**The panel does not appear after adding the Lens Analysis element.**
Confirm the volume was saved after the element was dropped in. Installs using `project.yaml` must deploy and run `php craft project-config/apply`. Hard-refresh the asset edit page.

**A checklist item stays unresolved after the underlying issue is fixed.**
Reload the dashboard; checks are evaluated on page load. If a dismissible notice keeps reappearing, clear `lens_dismissed_notices` from the browser's localStorage.

**The semantic search toggle is missing.**
The current installation is Lite. Upgrade to Pro from the Craft Plugin Store. See [Editions](Editions).

---

## Next steps

- [Configuration](Configuration). Every setting, with examples.
- [Console Commands](Console-Commands). Process and reprocess from the CLI.
- [Templating](Templating). Use AI metadata in Twig templates.
- [Editions](Editions). Lite versus Pro feature matrix.
