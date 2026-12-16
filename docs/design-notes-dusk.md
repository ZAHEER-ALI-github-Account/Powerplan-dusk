# Design Notes: PowerPlan "Dusk" theme

These notes come from the five reference images in `theme/`. Hex values marked **(m)** were
measured: the median colour of a flat area of the image. JPEG compression and small image sizes
(259 to 738 px wide) make them approximate, so sizes are given **relative to the mock-up width**.
We copy the **style only**: no logo, brand name, text or picture from the references is used.

The notes for the older lavender theme stay in `design-notes.md`.

---

## 1. The references

### A. `images (2).jpg`: slate sky, yellow accent (main reference)
- **Sky:** desaturated teal-grey, `#798D8E` (m) at the top, `#6E8385` (m) in the middle, `#8C9698` (m)
  mist on the horizon. Soft horizontal cloud streaks, mountains fading into haze.
- **Ground:** almost black green, `#18231B` (m) to `#0C1511` (m). It covers the bottom third.
- **House:** dark slate volumes, glass glowing yellow `#E6D51D` (m), thin orange edge light.
- **Headline:** one line across the full width, about 11% of the width tall, hairline weight
  (about 200), white, geometric letters, with an icon between the two words.
- **Top bar:** pale glass strip `#A1B5B6` (m); logo left, 4 small links in the centre, lemon button
  `#FCEB6A` (m) with **black** uppercase text and a bolt icon on the right.
- **Callouts:** small white tags `#FBFFFF` (m) with black bold text, a hairline leader and a white dot.
- **Bottom row:** three cards rising out of the bottom edge: teal `#617679` (m), sage `#717D6F` (m)
  and solid white. The middle one is taller and they almost touch. Thin numerals ("4.8").

### B. `images (4).jpg`: storm and lightning
- **Frame:** flat charcoal `#2E353B` (m) around the picture.
- **Sky:** steel blue, `#597384` (m), `#3E6477` (m), `#3F5C71` (m), heavy clouds, one lightning bolt.
- **House:** long dark gable with **solar panels** on the roof; windows are soft orange `#C67A50` (m).
- **Headline:** weight 200, white, on a slightly darker glass band `#375867` (m).
- **Callouts:** white tag above the roof, **vertical** hairline down to a glowing dot on a panel.
- **Bottom cards:** one near-black glass card overlapping one off-white card.

### C. `images (5).jpg`: gable house at sunset
- **Layout:** text on the left third, gable house filling the right two thirds. The left side is
  darkened `#584F4A` (m) so text stays readable.
- **Headline:** two short sentences on two lines, about 5.5% of the width, tight line-height (1.05).
- **Buttons:** one solid accent pill next to one translucent glass button.
- **House details:** timber gable, full-height glazing with mullions, an LED line under the eave,
  a **white battery unit on the wall**.
- **Bottom strip:** translucent dark bar with four small icon + title + caption items.

### D. `images (6).jpg`: cabin in blue mist
- **Frame:** a thin light outline (about 0.5% of the width) with large rounded corners inset from the picture.
- **Sky:** `#79A8B8` (m) falling to `#5E8DA2` (m), dark edges `#04121D` (m), tree silhouettes in mist.
- **Windows:** saturated amber `#CA5604` (m), warm light spilling on the grass.
- **Headline:** three lines, weight 300, with **one word dimmed** to `#467183` (m)-like grey-blue.
- **Booking card:** dark glass `#04131F` (m), inner fields one step lighter `#1E272C` (m), about 24 px radius.

### E. `images (3).jpg`: live-site hero
- **Sky:** `#8F9EAA` (m) to warm `#956F4D` (m) at the horizon; warm windows `#E8BE24` (m).
- **Type:** light-weight sentence headline on the left, yellow button `#FBD604` (m) with dark text.
- Useful mostly as proof that a yellow CTA on a dusk photo is readable.

**Common thread:** cool desaturated surroundings, one warm light source, one sharp accent, hairline type.

---

## 2. Colour tokens (`static/css/theme.css`)

| Token | Value | From |
|---|---|---|
| `--ink` | `#0F171B` | near-black of the ground (A, D); also text on lemon |
| `--slate-900` | `#172026` | page edge |
| `--slate-800` | `#1E2830` | dark glass base |
| `--slate-700` | `#2E3A40` | frame charcoal (B) |
| `--slate-500` | `#4A5A5E` | cloud shadow |
| `--slate-300` | `#8C9A9B` | horizon mist (A) |
| `--text` | `#F3F6F4` | headings and main text |
| `--text-soft` | `#C9D3D3` | body text |
| `--text-faint` | `#A9B7B9` | captions |
| `--lemon` | `#F2E14B` | button (A `#FCEB6A`, E `#FBD604`), pulled slightly cooler |
| `--amber` | `#FFB547` | window glow (A, B, D) |
| `--ember` | `#F0913A` | deep end of the glow |
| `--paper` | `#F1F2EC` | white card, taken off pure white |
| `--sage` | `#717D6F` (card uses `#5C685B`) | sage card (A), darkened so white text passes 4.5:1 |
| `--teal` | `#617679` (card uses `#4E6165`) | teal card (A), darkened for the same reason |
| `--danger` | `#FF9B8A` | our own: errors and "battery dies" on dark glass |

**Power sources** (timeline, ring and charts, always with a legend)

| Source | Colour |
|---|---|
| Grid | soft teal-white `#CFE3E0` |
| Solar | lemon `#F2E14B` |
| Battery | warm amber `#F0913A` to `#FFB547` |
| Off / cut | dark slate `#3A4850` with a light outline |

**Accent rule:** lemon marks only the most important thing on a page (primary button, smart-plan line,
key result). Amber means "battery or load-shedding". Everything else is white, slate, sage or paper.

---

## 3. Type

- **Display:** Outfit (variable, local), weight 200 to 300, letter-spacing -0.035em, line-height 0.95 to 1.05.
  It has the same round geometric build as A.
- **Body and UI:** Manrope (variable, local), weight 400 to 700.
- Both are SIL Open Font License; licences are saved beside the font files.

| Style | Size | Weight |
|---|---|---|
| Landing headline | `clamp(60px, 9.2vw, 156px)`, also limited by screen height | 200 |
| Page title | 40 to 56 px | 200 |
| Big number | 38 to 96 px | 200 |
| Card title | 17 px | 500 |
| Body / caption | 15 px / 12.5 to 13 px | 400 to 500 |

## 4. Shape, depth, spacing

| Token | Value | Use |
|---|---|---|
| `--radius-xl` | 28 px | outer frame |
| `--radius-lg` | 24 px | cards |
| `--radius-md` | 16 px | inner tiles |
| `--radius-sm` | 10 px | callout tags, table ends |
| `--radius-pill` | 999 px | buttons, inputs, chips |
| `--blur` | `blur(22px) saturate(125%)` | glass |
| `--line` | `rgba(255,255,255,.16)` | 1 px border on every glass element |
| `--shadow-card` | `0 18px 40px rgba(6,11,14,.28)` | cards |
| `--shadow-lift` | `0 26px 56px rgba(6,11,14,.42)` | hover |
| Spacing | 4 / 8 / 12 / 16 / 24 / 32 / 48 px | card padding 24, grid gap 20 |

---

## 5. Pattern to PowerPlan page map

| Pattern (reference) | Where it goes |
|---|---|
| Thin light frame with inset picture (D, B) | `.glass-panel` in `base.html`, every page |
| Pale glass bar, quiet links, lemon pill + icon (A) | `.topbar` |
| Huge hairline headline, text left / house right (A, C) | `landing.html` |
| White tags, vertical leader, dot on the house (A, B) | landing callouts: battery, next cut, solar |
| Cards rising from the bottom edge, overlapping (A, B) | landing stats row |
| One dimmed word in a headline (D) | page titles on inner pages |
| Dark booking card with darker fields (D) | forms on house and schedule, every `.card` |
| Sage and white solid cards (A) | house total (sage), startup order (sage), history day (paper or teal), normal plan (paper) |
| Thin numerals (A) | dashboard battery %, compare results, ring centre |
| Wall battery and LED line (C) | details in our own hero drawing |

## 5b. Hero art files (`static/img/`, all drawn for this project)

| File | Use |
|---|---|
| `hero.svg` | Landing picture: our own drawing, plotted from a 3D model of a gable house |
| `hero-glow.svg`, `hero-mist.svg`, `hero-lightning.svg` | Separate layers, so only opacity/transform animate |
| `backdrop.webp` | The same landscape without the house, behind every page |
| `hero-card.webp` | Small copy of the hero for the dashboard battery card |

**Using a photo:** save it as `static/img/hero.jpg` (16:9, house on the right). The landing page and
the dashboard card then use it instead of the drawing. Callout dots are placed with `left` / `top`
percentages in `templates/landing.html`; adjust them to fit the photo.

## 6. Motion
- Mist drifts over 60 to 90 s; window glow breathes over 7 s; one faint lightning flash every 17 s.
- Hover: cards rise 3 px. Sidebar bump: unchanged, 400 ms.
- `prefers-reduced-motion: reduce` turns all of it off.
