# Swarm Rebuild

A cross-browser extension for Chrome and Firefox with two ways to transform a page: rebuild it visually with a swarm of animated cursors, or use AI to redesign the layout, typography and responsive styling with your own OpenRouter key.

![Swarm Rebuild rebuilding a page](media/demo.webp)

**[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/swarm-rebuild/diaeaocnhdhbknkbfbnkjikfcgokainm)** · [Full demo video (36s)](media/demo.mp4) · [Demo with sound (60s)](media/demo-with-sound.mp4)

## Credit

This is a tribute to **[Swarm](https://califa.github.io/swarm-site/)** by **[Joel Califa](https://joelcalifa.com)** ([@califa](https://github.com/califa), [source](https://github.com/califa/swarm-site)), a website that builds itself as you scroll.

The motion design is his: the cursor set, the swarm and flocking physics, the build choreography (rects, typing, guides, duplicates), the rulers and the overall look. Large parts of the animation engine here are adapted directly from his site. What this project adds is the part that points it at *any* page: snapshotting a live DOM into a blueprint the swarm can rebuild, plus the extension around it.

Go look at the original. It's better than this.

## Install

**[Add it from the Chrome Web Store](https://chromewebstore.google.com/detail/swarm-rebuild/diaeaocnhdhbknkbfbnkjikfcgokainm)**, then pin it (puzzle icon → pin).

The store version can lag behind this repo while an update is in review. To run the latest code, load it unpacked:

1. Clone or download this repo.
2. Open `chrome://extensions` and turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the [`swarm-rebuild/`](swarm-rebuild) folder.
4. Pin it (puzzle icon → pin).

## Use

- Click the toolbar icon or press **Alt+Shift+S** to open the Swarm Rebuild panel.
- Add your own OpenRouter API key, then choose **AI redesign page** or **Improve current design**.
- The default model, `openrouter/free`, automatically routes to an available free model. Use **↻** to refresh the live free-model catalogue, or type a model ID ending in `:free`.
- Describe the visual changes you want. The extension sends a limited page summary and your instructions directly to OpenRouter only when you start a redesign.
- The AI creates a temporary preview over the original page. Close the preview to reveal the untouched original website.
- Choose **Launch original swarm animation** to use the classic cursor-swarm rebuild. Once it starts:
  - **Scroll** and the swarm chases you, with more agents joining the faster you go.
  - **Tour** auto-scrolls at the pace the swarm can keep up with. Good for screen recordings.
  - **1× / 2× / 3×** changes build speed.
  - **Sound** is on by default (🔊 in the toolbar, or press **M**).
  - **Hide** hides the toolbar for clean screen recordings (or press **H**).
  - **Go live** fades back to the real, clickable page; **Replay** builds it again.
  - **Esc** or **✕** exits at any time.
- **Play automatically** (off by default): open **Options** and choose *on sites I choose* or *on every site*. Your browser asks you to allow access to those sites first.

There's a self-contained test page in [`demo/index.html`](demo/index.html) (an inner-scrolling app shell with floats, forms, cards and media). Opening local files needs **Allow access to file URLs** enabled for the extension.

## How it works

1. **Snapshot.** [`swarm.js`](swarm-rebuild/swarm.js) walks the live DOM, including open shadow roots, and turns it into a blueprint:
   - boxes with fills, borders, radii, shadows, gradients, masks and backdrop blur → **rects**
   - text blocks → **text layers**, cloned with their computed styles (fonts, links, inline code, icons, `::before`/`::after`)
   - single-side borders and `<hr>` → **pen-tool lines**
   - `<img>`, `<svg>`, `<video>`, `<canvas>`, iframes → **media**. WebGL canvases, playing video and cross-origin iframes are cropped from a screenshot taken at click time while only those elements are visible.
   - repeated siblings (nav links, cards, list rows, logos) → one **master** plus **duplicates**
   - shared left edges and baselines → **ruler guides** that text snaps to
2. **Blank.** A full-viewport layer, isolated from the page's CSS in a shadow root, covers the page with its own background color. A quick hidden scroll pass first triggers lazy images and reveal-on-scroll content.
3. **Rebuild.** Each cursor runs a small generator script per task. Tasks unlock top-down as you scroll, children wait for their parent box, and duplicates wait for their master:
   - **rect / media:** crosshair drag with a live `W × H` badge and a gray placeholder, then the real fill fades in (images sweep top to bottom)
   - **text:** drag a text box, type with an I-beam and a blinking caret; big headings start at 18px and step up
   - **lines:** pen tool, anchor points, rubber band to the cursor
   - **guides:** Figma-style rulers slide in, a red guide is dragged out, and text snaps onto it
   - **duplicates:** select the master, ⌥-drag a copy with red spacing measurements, then retype its text, swap its image or restyle it
   - **swarm physics:** orbiting, alignment and mouse-avoiding flocking for the intro and the finale
4. **Sound.** Synthesized live with the Web Audio API (no audio files), mostly clicky, a little musical:
   - typing is a mechanical keyboard (a sharp click over a short thock, deeper on spaces), and every mouse press is a press-and-release click
   - guides snap with a crisp click, and growing headings tick up in pitch
   - boxes, images and duplicates add a sparse, quiet glass-piano note from the E major pentatonic, on an eighth-note grid: big sections play low, small things high, pitch rises left to right, and every sound is panned to its cursor
   - an airy swell as the page dissolves, a short arpeggio as the swarm fans out, a soft E major chord when the page is done, and a falling sweep for Go live

### Files

| Path | What it is |
| --- | --- |
| `swarm-rebuild/manifest.json` | Manifest V3; grants active-tab scripting, local settings storage and access to OpenRouter. Website-wide access remains optional for autoplay |
| `swarm-rebuild/background.js` | Handles swarm toggling, autoplay and extension messages |\n| `swarm-rebuild/popup.html`, `popup.js` | AI controls, OpenRouter settings, page analysis and temporary redesign preview |
| `swarm-rebuild/swarm.js` | Snapshot, renderer and swarm engine (one dependency-free content script) |
| `swarm-rebuild/options.html`, `options.js` | Automatic play setting |
| `swarm-rebuild/autoplay.js` | Tiny loader registered only on the sites where automatic play is on |
| `demo/index.html` | Edge-case test page |
| `store/` | Chrome Web Store listing copy, screenshots and promo tile |
| `scripts/package.sh` | Builds the zip to upload to the Web Store |

## Limits

- Chrome doesn't let extensions run on `chrome://` pages, the Web Store or the PDF viewer. The icon shows a red × there.
- It's a visual rebuild, not a clone. Animations freeze at the moment you click, decorative pseudo-elements are skipped when their position can't be worked out, and canvases, videos and iframes below the first screen become placeholders.
- Web components are rebuilt as plain styled elements, so none of the page's scripts run inside the swarm's layer.
- Very long pages are capped at about 4,000 layers / 40,000px.
- When the swarm starts by itself on a site you chose (rather than on every site), canvases, videos and embedded frames become placeholders: Chrome only allows the screenshot after a click, or with access to all sites.

## Firefox

The same Manifest V3 build supports Firefox and Chrome. Firefox uses the `background.scripts` fallback while Chromium uses the service worker; the extension logic and page renderer are shared.

To install in Firefox during development:

1. Open `about:debugging#/runtime/this-firefox`.
2. Choose **Load Temporary Add-on...**.
3. Select `swarm-rebuild/manifest.json`.
4. Open a normal website and click the Swarm Rebuild toolbar button (or press **Alt+Shift+S**).

To build an upload for Firefox Add-ons, run `./scripts/package-firefox.sh`. The output is `dist/swarm-rebuild-firefox-<version>.zip`. The Chrome package remains `./scripts/package.sh`.

Firefox notes:

- Firefox 121 or newer is required for the Manifest V3 action/background setup.
- Automatic playback requests optional site access in the options page, just like Chrome.
- Browser-protected pages (such as `about:` pages and Add-ons Manager) cannot be scripted.

## Publishing

`./scripts/package.sh` writes `dist/swarm-rebuild-<version>.zip` for the [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole). Listing text, permission justifications and assets are in [`store/`](store), and the privacy policy is [`PRIVACY.md`](PRIVACY.md).

## License

None yet. The original Swarm site is published without a license and this project adapts parts of it, so please don't reuse this code without checking with [Joel Califa](https://joelcalifa.com) as well.
