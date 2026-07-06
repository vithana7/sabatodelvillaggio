# Migration prompt — Sabato del Villaggio brochure

> Paste everything below into the new chat. It's written for the assistant that will continue the work.

---

You are continuing work on a **single-file, self-contained bilingual (IT/EN) event brochure** — a mobile-first web page for "Il Sabato del Villaggio · Praticando Futuri" (Terra Nuda, Montacuto, 11 July 2026). The user (Matteo, `vithana7`) is design-focused, iterates fast, and cares about pixel-level details (exact widths, seamless colors, alignment). **Mobile ~375px is the primary target; page max-width is 560px.**

## Files (absolute paths)
- **Brochure (edit this):** `/Users/Memo/Desktop/COCOEX/sabatodelvillaggio/sabato_del_villaggio_brochure (1).html` — note the space and `(1)` in the name; always quote it.
- **Map placement editor:** `/Users/Memo/Desktop/COCOEX/sabatodelvillaggio/map-editor.html` — a standalone tool that loads `assets/map.png`, lets the user drag the 9 numbered dots + text labels, and exports JSON. The user positions things there and pastes the JSON back; you bake it into the map.
- **`assets/`** (in the workspace):
  - `map.png` — the user's hand-drawn bold map (black on transparent, currently 3855×5260). This is the source of truth for the map art. The user has re-exported it before at a different size — if it changes, recompute the SVG `viewBox` height.
  - `map-placement.json` — current pin/label/star positions (percentages 0–100). Schema: `{pins:[{n,x,y,c,goto,name}], texts:[{t,x,y,size}], star:{x,y}}`.
  - `terra-nuda.png`, `vinili-vinelli.png`, `cocoex-mark-white.png`, `cocoex-text-white.png` — logos (white on transparent). Copied from the cocoex website.
- **Logo source (do NOT move anything out of it):** `/Users/Memo/Desktop/COCOEX/cocoex-website/public/assets/images/` (partnerships/TN.png = Terra Nuda, partnerships/Vinili e vinelli.png, logowhite.png / cocoex-text.png). `src/data.js` labels them.

## The brochure is ONE self-contained HTML file
All images are embedded as base64 `data:` URIs so the file works standalone. Consequences:
- **Reading the whole file fails** (base64 lines blow the token limit). Read specific line ranges, `grep -n` to locate things, and use `awk` to print lines while truncating long ones. The giant lines are: the hero `<img>` (JPEG, ~128KB) around the top of `<body>`, the map `<image>` inside `<svg id="map">`, and the two topbar logos.
- IT/EN is done with `body[data-lang="it"] .en{display:none!important}` / `body[data-lang="en"] .it{display:none!important}`. Every translatable element has a `.it` and `.en` span. A JS lang toggle flips `body.dataset.lang`. This class mechanism also works inside inline SVG (used for bilingual map labels).

## Page structure (top → bottom)
1. `.topbar` (sticky, plum): Vinili & Vinelli + cocoex **logos** (base64) with `×` separator, + language toggle button.
2. `header.hero`: base64 image with absolutely-positioned overlays — `.title` "Il Sabato / del Villaggio" (big, bold, `-webkit-text-stroke`), `.theme` subtitle ("PRATICANDO FUTURI" / "PRACTICING THE FUTURES"), and at the bottom `.badge` "11 Luglio 2026" above the `.info` line. Hero img bleeds ~3px each side (`width:calc(100% + 6px);margin:0 -3px` + `overflow:hidden`) to kill a thin edge line.
   - **Subtitle width is tuned to equal "del Villaggio" width.** IT `.theme` = `clamp(1.24rem,5.54vw,1.75rem)`; EN `.hero .theme.en` = `clamp(.97rem,4.35vw,1.375rem)`. These were derived by rendering the real Baloo font and measuring pixels (IT matches at 28px, EN at 22px, when "del Villaggio" is 57.6px). If the title size changes, re-measure.
3. `.prologue`: Leopardi poem in a `<details>` dropdown.
4. `#mappa`: the map (see below) + `.map-hint` + `.catlegend` + `.legend` buttons (`data-goto="aX"`).
5. `#programma`: `.timeline` list. Each row: `<time>` — `<i class="tag">N</i>` (number **inside** a colored dot, `vertical-align:middle`) — `<button class="go" data-goto="aX">text</button>` (`display:inline` so text wraps under the dot instead of the whole button dropping). 17:00 is a `.branch` group.
6. `#attivita`: activity descriptions **a1–a10 are `<details class="card">` dropdowns** (summary = number badge + title + `.chev`; body = `.cardbody`). a10 = Bingo, badge is a ★. The old "↑ back to the map" buttons were removed.
7. `#info` "Da sapere" (`.prac`, plum bg, white text): includes the **donation widget** (see below).
8. `.dayrecaps`: `<h2>` "Cos'è successo / What happened", then two `<details class="card recap">` — "09 Giovedì: Dormiveglia @Miralune" and "10 Venerdì: Aperiwalk @Cantine Volpi" (bodies are **placeholders**, with `#` mention links) — then a full-width **yellow `.dropbtn`** "Inviateci i vostri contenuti / Drop your content here" → Google Drive folder `https://drive.google.com/drive/folders/1hVNsheSTDQ_TQDsKw60r6XYO-re4WLTe?usp=sharing`.
9. `footer`: partners text + `.linkbtn` "Dona a Terra Nuda" (`data-goto="donate"` → scrolls to the widget).

## The map (important — it's an embedded image + SVG overlay)
`<svg id="map" viewBox="0 0 440 600">` contains:
- `<image>` = `map.png` **flattened onto cream `#FDF6E3`, resized to 1000px wide, quantized to 16 colors, PNG-optimized, base64** (~95KB). Do NOT use an alpha-mask/"LA" encoding — that rendered inverted (black fill). Flatten-onto-cream is the correct approach. `.map-wrap` background is `var(--cream)` so it's seamless to the purple border (no white ring).
- Small **dark Terra Nuda logo** top-right (`terra-nuda.png` alpha filled `#2E2A26`), at `x=404 y=7 w=30 h=27` (sized to the drawing's "P").
- Bilingual room labels (`.it`/`.en` `<text>` pairs), `dominant-baseline="central"`, cream halo via `stroke="#FFFDF7" paint-order="stroke"`. IT→EN dict: CORTILE→COURTYARD, GARAGE→GARAGE, RIPOSTIGLIO→STOREROOM, PICCOLA SALA→SMALL ROOM, UFFICIO→OFFICE, CUCINA→KITCHEN, BAR→BAR, SALONE→HALL, WC→WC, TERRAZZA→TERRACE, GIARDINO SOTTO→LOWER GARDEN.
- **Bingo star** (5-point path, fill `#F2D24B`, `data-goto="a10"`) near dots 6 & 8 (default star pos 44,30).
- 9 numbered pins: `<g class="pin" data-goto="aX"><circle class="dot" cx cy r=12 fill=CATEGORYCOLOR/><text y=cy+4.5>N</text></g>`. Pin center = `x%/100*440`, `y%/100*600`.
  - **Pin numbers must be white via `svg#map .pin text{fill:#fff}`** — a plain `.pin text{fill:#fff}` LOSES to `svg#map text{fill:#2E2A26}` on specificity, so numbers render dark. Keep the `svg#map .pin` selector.
- Category colors: `--c-act:#F0A458` (orange), `--c-game:#F2D24B` (yellow), `--c-stand:#7FB069` (green), `--c-music:#8B6FC0` (purple), `--c-food:#5E97D0` (blue). Pin→color: 1,2 stand; 3,4,5,6 act; 7 food; 8,9 music.
- **Clicking a map number/star opens the matching description dropdown** (`data-goto="aX"`; `goTo()` sets `el.open=true` when the target is a `<details>`, then smooth-scrolls).

**To reposition dots/labels:** the user drags in `map-editor.html` and pastes JSON. Save it to `assets/map-placement.json`, then regenerate the whole `<svg id="map">` block with a Python script (flatten+embed the image, build labels/star/pins from JSON) and splice it into the HTML via `re.sub(r'<svg id="map"[\s\S]*?</svg>', ...)`. Editor does NOT yet have a handle for the bingo star (deferred) — the star lives only in the JSON/default.

## Donation widget (replaced PayPal; PayPal is fully removed)
Inside `#info`: a `.donate-btn` "Dona a Terra Nuda / Donate to Terra Nuda" toggles a `.donate-box` (hidden by default) with two `.copyfield` buttons — **IBAN** and **Causale/Reference** — each copies its `data-copy` text to clipboard on click (with `execCommand` fallback for `file://`), showing "copiato!/copied!". **Both values are placeholders**: IBAN `IT00 X000 00000 000000000000`, Causale `Donazione Il Sabato del Villaggio 2026`. `.donate-note` inherits white (it's on the plum section).

## Workflow / tooling (no browser automation available)
- **Render for visual checks with macOS Quick Look:** `qlmanage -t -s <px> -o <outdir> <file.html>` → produces `<file>.png`. It loads Google Fonts and relative `assets/`. It only captures the **top** of a long page, so to check a lower section, extract the `<style>` + that section into a temp HTML and render it. For SVG, render a standalone `.svg`. For precise text-width matching, render isolated text lines and analyze pixel extents with PIL.
- **Open for the user:** `open "<file>"`. Then tell them to hit Cmd+R (an already-open tab won't auto-reload).
- **Editing:** small/surgical changes → Edit tool. Bulk/repeated-pattern changes and anything involving large base64 → Python scripts operating on the file string. **Gotcha:** after you modify the file with Python/Bash, you must `Read` it again before the Edit tool will work (harness read-state resets on external writes).
- Scratchpad from the previous session is gone; regenerate any base64 (map image, dark TN logo, logo thumbnails) from `assets/` when needed. PIL is available; `node --check` works for JS sanity; `cairosvg`/`rsvg-convert` are NOT installed (use `qlmanage`).

## Open placeholders / deferred items
- Donation **IBAN + Causale** are placeholders — swap for real values when provided.
- The two **recap dropdown bodies** (Thu/Fri) and their "Menzioni e link" are placeholders.
- **Editor bingo-star handle** not implemented; reposition the star via JSON or ask.
- Activity-card "back to map" buttons were intentionally removed.

## User working style
Bilingual everything. Wants his actual hand-drawn map embedded (not AI-traced). Precise about type sizing and color continuity. Sends changes in quick batches — expect follow-ups. Always show a rendered check before declaring done, and reopen the file in the browser after each batch.

**Start by confirming you can read the brochure file and render it with qlmanage, then ask what edits are next.**
