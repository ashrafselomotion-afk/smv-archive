# SMV — THE ARCHIVE (Concept 02)

Source for **https://super-mousse-d9ef81.netlify.app/gallery/**

Editorial light-theme portfolio for Singer Media Vision with an AI-curated masonry gallery.

## The whole site is one file

`index.html` — HTML, CSS and JS all inline, ~825 lines. No build step, no npm, no framework. Open it in any editor, double-click it to preview in a browser. That's the entire workflow.

Three libraries load from CDN (lines 597–599):

- **GSAP + ScrollTrigger** — scroll reveals, clip-path wipes, counters, marquee skew
- **Lenis** — smooth scroll

Everything degrades gracefully: if the CDNs fail or the user has `prefers-reduced-motion` on, the site still renders and reads correctly (`.no-js` fallbacks + reduced-motion block at the end of the CSS).

## File map

| Lines | What |
|---|---|
| 12–37 | `:root` design tokens — colors, fonts |
| 39–312 | All CSS, grouped by section with `/* ---------- NAME ---------- */` headers |
| 132–172 | **Gallery (masonry) styles** |
| 314–330 | Loader + nav markup |
| 332–356 | Hero + marquee |
| **358–482** | **Work / archive tiles** ← project data lives here |
| 484–570 | Capabilities, clients, numbers, process |
| 556–570 | Contact + footer |
| 572–595 | Case-study overlay markup |
| 600–825 | All JavaScript, one IIFE, commented by feature |

## Common edits

### Colors and type

Line 12. Change the variable, it propagates everywhere.

```css
:root{
  --bg:#FFFFFF;   /* page background */
  --ink:#101010;  /* text */
  --dim:#8A867D;  /* secondary text */
  --hot:#FF4A1F;  /* brand accent — used sparingly, on purpose */
  --display:'Anton',sans-serif;         /* headlines */
  --body:'Space Grotesk',sans-serif;    /* body */
  --mono:'JetBrains Mono',monospace;    /* labels, HUD */
}
```

Fonts load from Google Fonts in `<head>` — swap the `<link>` and these three variables together.

### Adding / editing a project

Each tile in the archive is one `<article class="tile">` block (lines 358–482). Copy an existing one and change the attributes — the `data-*` attributes feed the case-study overlay, the markup inside feeds the gallery card.

```html
<article class="tile" data-cursor="VIEW" data-reveal
  data-title="PROJECT NAME"
  data-client="CLIENT NAME"
  data-year="2026"
  data-loc="VENUE · CITY"
  data-deliv="WHAT WAS DELIVERED"
  data-cat="GOVERNMENT"
  data-fill="g1"
  data-img="LARGE_IMAGE_URL_FOR_THE_CASE_STUDY"
  data-desc="One paragraph shown in the case-study overlay."
  data-meta="TAG ONE,TAG TWO,TAG THREE">
  <div class="visual">
    <img loading="lazy" onerror="this.remove()" src="THUMBNAIL_URL" alt="Project name">
    <span class="cat">GOVERNMENT</span>
    <span class="play">▶</span>          <!-- delete this line for photo-only projects -->
    <span class="ph">[ PROJECT VIDEO ]</span>
    <div class="info">
      <div><h3>PROJECT NAME</h3><div class="cl">CLIENT NAME</div></div>
      <span class="yr">2026</span>
    </div>
  </div>
</article>
```

Notes:

- **Masonry layout is pure CSS columns** (`#work .grid{columns:3 300px}` at line 133). Tile height follows the image's natural aspect ratio — mix portrait and landscape images and the wall composes itself. No JS layout, nothing to re-init.
- `data-img` is the full-size image used in the case-study hero and the two shots below it. The `<img src>` inside is the thumbnail — keep it smaller (~1200px wide) for load speed.
- `data-cursor="VIEW"` or `"PLAY"` sets the label inside the custom cursor on hover.
- `onerror="this.remove()"` is deliberate — if an image 404s the tile falls back to a clean background instead of a broken-image icon.
- Order in the HTML = order on the page. Reordering is cut and paste.

### Swapping in real media

Current images are Unsplash placeholders. Replace both `src` (thumbnail) and `data-img` (full size) per tile. If hosting images alongside the file, put them in an `images/` folder next to `index.html` and use relative paths like `images/eid-01.jpg`.

For real video: the `.play` badge and `[ PROJECT VIDEO ]` tag are placeholders. To autoplay a preview on hover, swap the `<img>` for a `<video muted loop playsinline preload="none" poster="...">` and add play/pause on the tile's `mouseenter`/`mouseleave` — the hover handlers are already wired in the cursor section of the JS (~line 700).

### Other content

- **Services** — lines 490–500, one `.cap-row` each.
- **Clients** — lines 508–520. Each marquee row duplicates its `.unit` twice; keep both copies identical or the infinite loop will visibly jump.
- **Stats** — lines 528–537. Change `data-count="70"` and the label; the count-up animation reads that attribute.
- **Process** — lines 545–553.
- **Contact** — lines 556–570. Email is in two places: the `mailto:` button and the `.mail` link.

## Deploying an update

The live site is on Netlify. Drag the updated folder onto **app.netlify.com/drop** (creates a new URL), or connect the site to a Git repo for automatic deploys on push. If it goes to GitHub Pages instead, no config is needed — it's a plain static file.

## Browser support

Chrome/Edge/Safari/Firefox current. Uses CSS `columns`, `clip-path`, `aspect-ratio`, `backdrop-filter`. Custom cursor and magnetic buttons are disabled on touch devices; the masonry collapses to 2 columns under 1100px and 1 column under 640px.
