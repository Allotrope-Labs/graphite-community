<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/graphite-banner-light.svg"><img src="docs/assets/graphite-banner.svg" width="960" alt="Graphite — Paper never needed a toolbar. A local-first, pen-first canvas for Obsidian."></picture></p>

<p align="center">
  <a href="#under-the-hood"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/engine-light.svg"><img src="docs/assets/badges/engine.svg" width="224" alt="Engine: 2D VDB · Sparse"></picture></a>
  <a href="LICENSE"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/license-light.svg"><img src="docs/assets/badges/license.svg" width="224" alt="AGPL-3.0-only"></picture></a>
  <a href="#storage-and-recovery"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/format-light.svg"><img src="docs/assets/badges/format.svg" width="224" alt="GRPH · JSON"></picture></a>
</p>
<p align="center">
  <a href="#install"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/install-light.svg"><img src="docs/assets/badges/install.svg" width="224" alt="Install"></picture></a>
  <a href="#reviewer-notes"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/badges/reviewer-notes-light.svg"><img src="docs/assets/badges/reviewer-notes.svg" width="224" alt="Reviewer Notes: Security disclosure"></picture></a>
</p>

Write by hand in Obsidian, move a word like a paragraph and link the ink to a passage in your notes.

[Русский](README.ru.md) · **[Graphite Community Edition 1.1.3](https://github.com/Allotrope-Labs/graphite-community/releases/tag/1.1.3)** · Obsidian Desktop 1.5.3+ · [Graphite Full](https://github.com/Allotrope-Labs/graphite)

**[Add to Obsidian](https://community.obsidian.md/plugins/graphite-community)** · [Install or update](#install) · **[Quick Guide](docs/QUICK_GUIDE.md)** · [Switch editions](docs/SWITCHING-EDITIONS.md) · [Build and verify](#build-and-verify)

[Support the Project](#support-the-project) · [Roadmap](#roadmap) · [Telegram](https://t.me/AllotropeLabs) · [Discord](https://discord.gg/YRmB8wxTX)

[Download the Pulse Links trailer (65 s, MP4, 1080p60)](https://github.com/Allotrope-Labs/graphite/releases/download/1.0.0/Graphite-Pulse-Links.mp4)

## The old way / The Graphite solution

| The old way | The Graphite solution |
| --- | --- |
| Clumsy lasso selection just to move a word. | **Move words without a lasso.** Ink is grouped into editable fields; split, merge and transform fields manually when needed. |
| Toolbars, sliders and panels competing with the page. | A contextual **Pie Menu** appears when you ask for it and then gets out of the way. |
| Isolated canvas files disconnected from notes. | **Live Graphite nodes** participate in Obsidian's native Graph and backlinks. |
| Colour palettes that break when a theme changes. | **12 theme-aware colour roles**, plus exact HEX overrides and comment ink. |
| Accounts, cloud lock-in and fragile exports. | **Local-first storage** in readable JSON or compact GRPH, with no required account, backend or telemetry. |

The lasso remains available as a convenient gesture eraser. It is not required to group, select, move or edit text and fields.

## Highlights

Recorded in Graphite in a test Obsidian vault with scripted pen gestures and the standard 5 px pen. The ring turns gold on contact. The stylus in the corner shows the gesture; button assignments depend on your profile.

### Scissors & Paperclip

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/fields-poster.webp"><img src="docs/assets/highlights/fields.webp" alt="A dashed Paperclip stroke joins Echo and Space. Scissors cuts the link, then Undo restores it." width="100%"></picture>

Split fields, connect ideas, and keep the structure editable.

### Field Transformation

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/transform-poster.webp"><img src="docs/assets/highlights/transform.webp" alt="The selected word Echo moves across the canvas. Dragging a corner handle enlarges it proportionally." width="100%"></picture>

Transform fields, not pixels.

### Adaptive Live Geometry

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/geometry-poster.webp"><img src="docs/assets/highlights/geometry.webp" alt="Graphite smooths a rough arrow, wave and ellipse as the pen lifts after each shape." width="100%"></picture>

Your stroke stays yours. The geometry gets out of the way.

### Whisper Ink

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/whisper-poster.webp"><img src="docs/assets/highlights/whisper.webp" alt="Tapping the eye beside the zoom level hides the handwritten comment Time? and brings it back." width="100%"></picture>

Leave quiet thoughts in the margin without competing with the page.

### Deep Spatial Links

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/links-poster.webp"><img src="docs/assets/highlights/links.webp" alt="Circle Echo and preview a heading from Acoustics" width="100%"></picture>

Connect ink to files, headings, blocks and native Graph nodes.

### Markdown Embeds

<picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/assets/highlights/embed-poster.webp"><img src="docs/assets/highlights/embed.webp" alt="The ink inside the frame is saved and Acoustics is embedded. The frame menu makes the note collapsible. Double-tap to read, scroll and double-tap again to fold it." width="100%"></picture>

Double-tap the frame and choose **Embed → Make collapsible**. Confirm both sizes, then double-tap the title to read the note or the open page to fold it.

<a name="install"></a>

## Install or update

**Coming from Full?** [Switch editions](docs/SWITCHING-EDITIONS.md) before enabling Community to bring over settings, calibration and hotkeys. Enable only one edition per vault.

1. Open the [Obsidian directory listing](https://community.obsidian.md/plugins/graphite-community) and select **Add to Obsidian**. If the plugin does not appear in the app, use the manual steps below.
2. Check that the plugin is **Graphite Community Edition** by **Allotrope**, then select **Install** and **Enable**.
3. Right-click a folder in the file explorer and choose **New Graphite file**.

**Already using Community?** Check for updates under **Settings → Community plugins**. The plugin ID is still `graphite-community`, so no transfer is needed. Version 1.1.3 improves theme compatibility in setup and the Pie menu and fixes Whisper Ink visibility when hiding or selecting comments.

### Manual installation and updates

1. Download **`main.js`, `manifest.json` and `styles.css`** from the [latest Community release](https://github.com/Allotrope-Labs/graphite-community/releases/latest) or [build them together](#build-and-verify).
2. Close Obsidian and copy the three files into `<vault>/.obsidian/plugins/graphite-community/`. Use your vault’s configuration folder if you changed it. When updating, replace only these files and keep `data.json`.
3. Reopen Obsidian and enable **Graphite Community Edition** under **Settings → Community plugins**.

**Obsidian Sync Standard:** `main.js` exceeds the 5 MB per-file limit. Install or update Community on each desktop separately.

## Support the Project

Graphite is 100% free and licensed under AGPL-3.0-only. To bring native high-frequency pen performance to mobile devices, I need dedicated testing hardware and focused dev-sprint time. Toss a coin and add a platform tag to your donation comment to help accelerate the feature you care about. Every contribution matters. Thank you for staying with us. ::)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/DM-13-Prod/Graphite-Resources/main/output/current/still.webp">
  <img src="https://raw.githubusercontent.com/DM-13-Prod/Graphite-Resources/main/output/current/loop.webp" alt="Funding progress for Graphite Core, Android and iPad tracks" width="100%">
</picture>

Support is voluntary. All features are free. Your browser loads the chart in this README from Graphite-Resources on GitHub. The Community plugin never requests funding data. The button below opens Lava.top.

| Tag | Track and goal | What it accelerates |
| --- | --- | --- |
| **#Core** | Graphite Major Updates — **$350** | Advanced tools, procedural algorithms and deep Zero-UI polish. |
| **#Android** | Android Tablet & S-Pen Port — **$1,000** | Android optimisation sprint plus Samsung tablet and stylus testing hardware. |
| **#iPad** | iPadOS & macOS Port — **$1,500** | Apple ecosystem sprint plus iPad and Apple Pencil testing hardware. |

Leave the comment empty for general support: 100% goes to the current leading track so the nearest goal closes faster.

<p align="center"><a href="https://app.lava.top/allotrope?tabId=about"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/support-allotrope-light.svg"><img src="docs/assets/support-allotrope.svg" width="335" alt="Support Allotrope on Lava.top"></picture></a></p>

P.S. Once all three tracks reach 100%, they merge to unlock the next allotropes: **Graphene & Carbyne**.

## Roadmap

Work on these features is already underway. Support for **#Core** helps us move faster across the roadmap. The **#Android** and **#iPad** tracks also fund development and testing on those devices.

1. **Faster previews** for Graphite drawings.
2. **Android** — bring Graphite to Android tablets.
3. **iPad** — bring Graphite to iPadOS with Apple Pencil support.
4. **Smoother interface animations** for menus, tools and transitions.
5. **Drafting and handwritten tables** — precision drawing tools and more ways to create and edit tables by hand.
6. **Graphite drawings in Markdown** — embed `.gph` files directly in `.md` notes.
7. **Export** drawings as SVG, PDF and PNG.
8. **Import** notes and drawings from Goodnotes, Nebo, Excalidraw and other note-taking apps.
9. **Better recognition and everyday usability** — improve recognition algorithms and make common tasks easier.

<a name="try-the-tutorial"></a>

## First three minutes

Finish setup and accept the tutorial offer, or open **Guides & setup** later. `Welcome to Graphite!.graphite` is included offline, down to the handwritten Hall of Fame, the wizard cat and Noti. Continue opens an existing copy. Replacing an edited sheet requires a separate confirmation. The optional Founders layer does not rewrite the drawing.

1. Write two words and pause. Use **Transform** to move one word, then **Paperclip** to join them. **Scissors** separates them again.
2. Hold the pen still, slide towards a Pie sector and lift to select it. Hold `F9` and hover to pan. Use `Ctrl` + wheel to zoom and `Esc` to cancel.
3. Circle a word with an ellipse and tap `F9` → **Link to a note or file**. Pick a note, heading, block or website.
4. Draw a rectangle and tap `F9` → **Embed a note**. Write on top of the frame without editing the Markdown source.

## Tablet and touch controls

Choose a device profile under **Hardware**. With a two-button pen, match the driver’s lower button to **F9** and upper to **F8**, or change the pair under **Controls → Tablet and pen**. Use the side button on Surface or a single-button pen. Try the local pen and touch pads before drawing. The [Quick Guide](docs/QUICK_GUIDE.md#01-pen) includes mouse controls.

Pressure comes from Pointer Events. Hold the pen still to open Pie. Intent Hold compensates for missing pressure packets without altering ink. Set **Compensation packets** to zero to disable it. Huion Fix and personal symbol calibration are available. Full’s separate Windows pressure helper and developer recording commands are excluded.

<a name="storage-and-recovery"></a>

## Files and recovery

Both editions use `.gph` and `.graphite` for GRPH Exact, Compact and readable JSON. They share fields, Whisper Ink, Pulse Links, flashcards, Markdown embeds and recovery. Back up linked notes and the configuration folder too. [Format, conversion and recovery](docs/format/README.md) explains how to restore a copy beside the original. Hidden answers and comments are still in the file.

**Files outside your vault.** When you explicitly choose to import a drawing or personal symbol calibration library, Graphite reads the JSON file you select using the system file picker. The selected file may be outside your vault. You can also export personal calibration samples as a JSON download. These operations are performed locally, and the files are not uploaded.

New drawings use **GRPH 2.0 Exact**. Choose **Compact GRPH** for smaller files or **Full JSON** for readable diffs. Existing drawings keep their format until you convert them. You can also use the [offline tool](tools/graphite.py):

```sh
python tools/graphite.py verify Lecture.graphite
python tools/graphite.py export Lecture.graphite --pretty -o Lecture.json
```

## Under the hood

<details><summary><strong>How ink becomes a field · sparse 2D VDB and workers</strong></summary>

Graphite stores each stroke as a vector path with pressure and timing. A sparse grid groups nearby strokes into fields. Drag a field and the original strokes move with it. Hiding the grid only changes its visibility. Empty space needs no page-sized bitmap. The background engine, storage codec and tile renderer can run in local workers.

</details>
<details><summary><strong>Graph and backlinks · what happens when a note moves?</strong></summary>

Rename a note in Obsidian and Graphite can update references in other drawings. Website links stay separate from vault nodes. Graph, Search, Backlinks and Tags use internal Obsidian interfaces that vary by version. Graph Banner and Breadcrumbs are optional. Check **Advanced** if a view changes after updating Obsidian.

</details>
<details><summary><strong>Markdown embeds · where do my annotations go?</strong></summary>

Obsidian renders the note, heading or block inside the frame. Ink already inside the frame goes into a restorable reserve. New handwriting belongs to the drawing. To edit the text, open the source note.

</details>

<a name="reviewer-notes"></a>

## Network access

**Off by default** in **Network settings**. An existing vault’s choice is respected. When enabled, Graphite checks `/data/news.json` at startup and every 6 hours, and Hall of Fame ink in `/data/founders.json` at startup and every 24 hours. Both paths use Cloudflare Pages (`https://graphite-resources-dgk.pages.dev`), falling back to GitHub Raw (`https://raw.githubusercontent.com/DM-13-Prod/Graphite-Resources/main`). Servers see ordinary HTTPS metadata including your IP address. Graphite sends no drawings, notes, vault paths, credentials or calibration samples.

Turning access off cancels checks and keeps the last valid copies. News can only open release details or settings. Following a website link yourself or rendering external Markdown content is separate. See [limits and local storage](docs/reviewer-notes/README.md#optional-network-access).

**[Reviewer notes and security disclosure](docs/reviewer-notes/README.md)** · [Local data](docs/reviewer-notes/README.md#local-work-and-data) · [Host integrations](docs/reviewer-notes/README.md#internal-host-interfaces-and-updates)

## Build and verify

To reproduce a release, check out its tag (for example, `git checkout 1.1.3`). Run the commands below from the repository root with Node.js and Bun installed. Keep optional platform packages enabled: they supply the **Bun 1.3.14** compiler even if your global Bun is newer. The first check compares the committed bundles before rebuilding.

```sh
bun install --frozen-lockfile
bun run check:build
bun run build
bun run lint
bun run test
bun run check:build
```

The build writes `main.js` and `engine-worker.js` in the root. The worker, templates, artwork and licences are embedded in `main.js`. [SOURCE.json](SOURCE.json) identifies the development commit, toolchain and SHA-256 digests of the exported files. Submit changes to the [development project](https://github.com/Allotrope-Labs/graphite); this tree is generated from it.

## License

[GNU Affero General Public License v3.0-only](LICENSE) · [Third-party notices](docs/THIRD_PARTY_NOTICES.md) · README lettering: [Caveat](docs/assets/quick-guide/CAVEAT-LICENSE.txt) · [DM Sans](docs/assets/DM-SANS-LICENSE.txt)

---

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="docs/assets/noti-light.svg"><img src="docs/assets/noti.svg" alt="Noti, the Graphite cat mascot" width="180"></picture><br><em>Check out this cool kitty!</em><br><strong>Crafted with obsession by Allotrope.</strong><br><a href="docs/AUTHORS.md">Authors</a> · <a href="LICENSE">AGPL-3.0-only</a> · <a href="docs/reviewer-notes/README.md">Security</a></p>
