# MAT 189 ~ Portfolio build, handoff document 01

Roberto Rejopachí. Written at the end of conversation 1 as the starting
point for conversation 2. This is a *supplement* to the raw conversation
log, not a replacement for it.

---

## 1. What we are building

An offline portfolio website (`portfolio/index.html` + `style.css`, no
build step, no dependencies, opens by double-click).

The concept is not "a portfolio with a theme." **The site is literally
hypnagogia.** It traces a sleep-to-waking narrative — falling asleep,
dreaming through synesthetic music, waking into daylight — and the three
works are sequenced as an album that performs that arc.

The visual language is a fusion of three references:

| reference | what was taken |
|---|---|
| Kurt Woerpel, *Mnemonic Plague* (TXTbooks, 2014) | illegible display type as body texture; the "thicket, then a plain readable colophon" structure; riso acid yellow |
| Studio Gruhl | one enormous typographic object on flat saturated color; blackletter as shape, not text |
| Mandelbrot set | self-similarity and infinite zoom; the violet→periwinkle→cyan palette |

A fourth supplied reference was set aside as not combinable with these.

**Working label for the opening aesthetic: BLACK TOPO** — white contour
linework on black, unicase blackletter, drawn on. Search terms for finding
related work: contour linework, isolines, suminagashi (Japanese ink
marbling), differential line growth, reaction-diffusion, blackwork tattoo,
black-metal zine, liquid-light projection.

---

## 2. Every decision, and why

### Structure

**Track order is Hypnagogia → Frantic Fusion → ABIGARRADO**, reversing the
original file. Why: it is the sleep-to-waking arc, and it is not imposed —
each work's *own* palette already sits at that point in the descent
(near-black / violet / full spectrum). Hypnagogia belongs first because it
is the only one that is *about* the state the opening screen creates.

**The site is an album, not a menu-driven portfolio.** One thing leads to
another; order is the argument. This is why there is no top navigation.

**The back cover.** The record ends and the facts start: plain type, flat
color, index of all three works with medium, dimensions, dates, course
credit, contact. This is the Woerpel colophon move, and it is also what a
reviewer needs after the atmosphere is over.

### The color spine

**Colors are OKLCH triplets `[Lightness, Chroma, Hue]`, interpolated per
scroll position.** Why OKLCH: hue interpolates as a *rotation*, so violet
reaches yellow by travelling through periwinkle, cyan and green — the
Mandelbrot palette, arriving at Woerpel's acid yellow. In RGB the same
transition passes through grey mud.

**Ink lightness NEVER interpolates — it snaps** when the ground crosses
`INK_FLIP_AT = 0.55`. Why: any continuous path from (dark ground, light
ink) to (light ground, dark ink) must cross a point where text and
background share a lightness and the text disappears. Snapping guarantees a
lightness gap instead. 0.55 is the break-even point: raising it starves the
light-ink side, lowering it starves the dark side.

**`#wake` exists so the snap happens where no text is on screen.** It is
the empty stretch between Fusion and ABIGARRADO — the side flip of the
record doing double duty as engineering. Currently 112vh.

**The wake/abigarrado anchors (0.20 / 0.75) are solved, not chosen.** With
a 112vh gap the flip must land inside the ~0.12-viewport window where the
viewport is entirely inside `#wake`. **If you change `#wake`'s height,
these must be re-solved** or text will be on screen when the ink flips.

**Chroma sags 30% at the midpoint of every transition.** Why: the long
rotation through cyan exceeds what sRGB can hold at high chroma; the
browser clamps, and a clamped color comes back *duller and hue-shifted* —
the opposite of the intent. Easing saturation down through the turn keeps
the path in gamut. Endpoints untouched.

**`MIN_GAP = 0.46`** floors how close the dim color may get to the ground,
so meta lines and captions never go soft mid-descent.

### Atmosphere

**`#topo` is a CSS mask filled with `--topo-color`, not an image.** Why:
a mask takes the page's own ink color at every stage, so the drawing
belongs to whatever stage you are standing in instead of sitting on top as
a grey photograph of a drawing.

**The bleed.** `#topo` is `inset: 0`, `mask-size: cover`, and its transform
is *exactly* identity at scroll 0 — matching the intro video's
`object-fit: cover` on an identically sized element. The two are the same
drawing in the same place, so at the handoff nothing transitions: the black
plate and the name fade off and the linework underneath is already
standing there. **Do not change `#topo`'s inset or mask framing without
re-matching the video, or the bleed becomes a cut.**

**Moiré** = two copies of the same mask (`.topo-a` / `.topo-b`) offset by
1–3% scale and a fraction of a degree of rotation, drifting on a 41s cycle.
The shimmer exists only in the interference between them. Offsets must stay
tiny — larger ones read as a blurry double image, not interference.

**One continuous zoom** from scale 1.0 to ~2.25 across the whole scroll:
same structure, deeper in. This is the Mandelbrot idea and it is what makes
one track lead into the next.

**Scroll is the light source, not the cursor.** Model C ("dark room, lit by
cursor") was rejected because it is dead on touch devices. Figures brighten
as they reach the middle of the screen and sink as they leave.

**Light falls on the work, not on the words.** Text is never dimmed by
scroll position — that would undo the contrast floor the color spine exists
to guarantee.

**`#veil` sits BELOW the content (`z-index: -1`).** It was originally above
at z-index 50, where it washed ground color over text near the screen
edges and silently destroyed the contrast floor. It vignettes the
atmosphere, not the reading surface.

**Drift.** Figures ease toward their target 5.5% per frame, ±26px, so the
work lags a beat behind the scroll and settles. Suspended, not pinned.

**Text reveal is one-time** (IntersectionObserver, `.reveal` → `.is-in`),
not continuous, for the same legibility reason. **There is a mandatory
bottom-of-page safety net**: with a negative bottom `rootMargin`, elements
resting in the last sliver of the page can never intersect — the page has
run out of scroll. That is where the contact line lives, and it was
invisible forever until the safety net was added.

### Typography

**Three registers, nothing between them:**

- `--font-display` — Gothic War (titles, name)
- `--font-text` — system-ui stack (prose)
- `--font-data` — `ui-monospace` (medium, dimensions, dates, index, ticks)

Mono for the data register because dimensions and materials are catalogue
information and that is how catalogue information is set. It reads archival
rather than decorative, which keeps this a portfolio and not a poster. It
ships at 0 KB (SF Mono on macOS, Menlo/Consolas elsewhere).

**Gothic War is UNICASE** — uppercase and lowercase draw identical glyphs,
verified by rendering `ABC abc`. There is no capital R; the name always
sets lowercase. It has `í`. By Woodcutter Manero (woodcutter.es), free for
personal use.

**Hard hierarchy**: titles at `clamp(3.25rem, 11vw, 7rem)`, everything
around them small and tracked. Middle sizes are what make a page read as
timid.

### Layout

**`.column` sets ONLY `margin-inline` / `padding-inline`.** Why: `.column`
is a class and outranks element selectors like `header {}`, so the
shorthands `margin: 0 auto` / `padding: 0 1.5rem` were silently discarding
the header's `padding-top` and the footer's vertical padding. Inline-only
means element rules own the block axis and the two can never collide.
**Do not reintroduce shorthand margin/padding on `.column`.**

### Assets

| | before | after | why |
|---|---|---|---|
| WVES | 27 MB, 4K, 51 Mbps, with audio | `wves_01.mp4` 1.7 MB, 1080p, silent | autoplay requires muted anyway |
| topo layer | — | `wves_topo.png` 232 KB, 1200×675, gray+alpha, 16 alpha levels | alpha so CSS can tint it; LA not RGBA because RGB was constant white |
| font | `Gothic War.otf` 127 KB | `gothic-war.woff2` 24 KB | |
| project images | 5–11 MB each | ≤840 KB, 2000px | |

Full-resolution masters live **outside** the deliverable at
`~/Desktop/MAT189_originals/` so they stay out of the zip.

**Autoplay fallback**: phones frequently refuse autoplay even when muted +
playsinline. If the video has not advanced past 0.2s after 900ms, `#intro`
gets `.no-video` and falls back to the poster (the finished drawing), so
the opening is never a black screen with a name on it. Verified this
actually fires at 375px.

---

## 3. Current state of the code

```
MAT189/
  README.txt                     Karl's original instructions
  rejopachi_handoff_01.md        this file
  .claude/launch.json            dev server config (python http.server :8189)
  portfolio/
    index.html                   markup + the whole colour/atmosphere engine
    style.css                    all styling
    gothic-war.woff2             24 KB display face
    media/
      hypnagogia_01.jpg  hypnagogia_02.jpg  hypnagogia_README.txt
      fusion_01.jpg                          fusion_README.txt
      abigarrado_01.jpg                      abigarrado_README.txt
      wves_01.mp4  wves_poster.jpg  wves_topo.png
```

Total ~4.6 MB. Page is ~7.4 viewports tall.

**Run it:** `python3 -m http.server 8189 --directory portfolio`
It also works by double-clicking `index.html`.

**Cache gotcha:** the stylesheet is linked as `style.css?v=N`. **Bump N
every time you edit the CSS** or the browser serves a stale copy — this
cost real debugging time once already.

### Where the tunables are

All in the `COLOUR SPINE` block at the bottom of `index.html`:

- `STAGES` — one row per stage: `anchor`, `ground [L,C,H]`, `inkHue [C,H]`,
  `accent [L,C,H]`, `topo`, `veil`
- `INK_LIGHT` 0.97 / `INK_DARK` 0.14 / `INK_FLIP_AT` 0.55
- `MIN_GAP` 0.46

Current stage colors:

| stage | ground L,C,H | role |
|---|---|---|
| intro | 0.00, 0.000, 300 | black |
| hypnagogia | 0.17, 0.045, 295 | violet-black |
| fusion | 0.40, 0.185, 306 | electric violet |
| wake | 0.31, 0.150, 302 | the blink before waking |
| abigarrado | 0.93, 0.190, 105 | daylight / acid yellow |

### Verified state (measured, not assumed)

Sampled 161 scroll positions at 1100×800 and 375×812:

- minimum ink contrast **9.2:1**, minimum dim contrast **6.5:1**
- **zero** positions below WCAG AA
- ink flip occurs with **zero** text on screen
- **zero** reveal elements stuck invisible
- no horizontal overflow at any width
- only 404 is `favicon.ico`

### Bugs found and fixed during the build (do not reintroduce)

1. Unclosed `<section>` in the original file.
2. `.project { margin: 0 0 9rem }` overriding `.column { margin: 0 auto }` —
   whole page was left-aligned, invisible at narrow widths.
3. `.column` shorthands eating `header` padding-top and `footer` padding.
4. `#veil` above content, washing out text.
5. Reveal `rootMargin: -12%` making the contact line permanently invisible.
6. Fusion's purple out of sRGB gamut through the cyan transit.
7. Ink flip landing on text after the wake gap was shortened.

---

## 4. Open items

**Decided, not yet built:** the timeline becomes real navigation on
desktop — actual `<a href="#...">` links, keyboard focusable, `aria-hidden`
removed. On mobile it stays a non-interactive progress hairline and the
back cover index serves as the jump list, because an album is linear.

**From the faculty critique, mine to fix:**
- `"acrylic on mural"` is not a medium — should be acrylic on wall / acrylic mural (wrong in the README too)
- use `×` not `x` for dimensions
- give images an edge so ABIGARRADO stops dissolving into the yellow ground
- `width`/`height` on every `<img>` (prevents layout shift, which also perturbs the measured scroll anchors), `loading="lazy"`, `srcset`
- focus-visible styles, skip link, `aria-labelledby` on sections, `lang="es"` on ABIGARRADO
- favicon, meta description, Open Graph

**From the critique, needs files/facts only Roberto has:**
- a detail crop of ABIGARRADO (the work's thesis is "look closer" and there is no close-up)
- let the mural break the column — 4×12 ft currently renders ~207px tall
- name the Hypnagogia collaborators and state his own contribution
- a second image for Frantic Fusion
- process documentation

**Known open design questions:**
- the atmosphere runs at one constant level; an album needs dynamics
- the 112vh wake gap may read as "broken" to a fast scroller — it wants one mark in it

---

## 5. Course requirements not to forget

- Zip the whole `MAT189` folder as `rejopachi_MAT189.zip` and upload.
- Share the **raw** conversation log — prompt, whole conversation,
  original un-improved words. Not a summary, not the good parts.
- `/export rejopachi_hw2_NN.txt` at the end of every working session,
  **before** `/compact`, so the raw log is on disk.
- Pair any share link with a saved PDF; share links are snapshots and rot.
- Number conversations, keep all of them, delete none.
