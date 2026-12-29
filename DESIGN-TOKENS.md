# DESIGN-TOKENS.md — copy these values verbatim

Any AI or contributor must use these exact strings. Do **not** approximate. If a value here and `website-build-guide.md` disagree, this file wins for CSS literals (it is the extracted source of truth).

## 1. Root palette (`:root`)
```css
--cream:#fbf4f9; --paper:#fffdfc; --ink:#33142c; --brown:#6b3b6b;
--terra:#a85a9e; --terra-d:#8a4482; --blush:#f3d3e0; --sage:#b08ac2;
--gold:#d98bb4; --line:#eed7e4; --fuchsia:#e829c8; --pink:#e855ab;
--ease:cubic-bezier(.22,1,.36,1)
```

## 2. Signature pink (header = filter bar = about = footer)
Apply the `.sig-pink` class. Copy these layers **word-for-word** (accepted only as an exact match):
```css
.sig-pink{
  background-image:
    linear-gradient(rgba(150,88,189,.18),rgba(140,70,180,.13)),
    linear-gradient(180deg,rgba(236,90,168,.55),rgba(214,51,132,.62) 55%,rgba(163,14,102,.72));
  background-color:transparent;
  background-size:auto;            /* NEVER remove — a leftover 100% 2px once squeezed this into a 2px hairline */
  background-repeat:repeat;
  background-position:0 0;
  background-attachment:scroll,scroll;
}
```
Near-miss pinks are rejected. Copy the layers; don't eyeball them.

## 3. Buttons (settled standard — do not redesign)
```css
/* resting */
background:linear-gradient(135deg,#9658bd,#b45fc0 45%,#db66b8);
color:#000;                 /* black text ALWAYS */
border:2px solid #000;      /* 2px black border */
box-shadow:0 4px 0 rgba(0,0,0,.35),0 6px 14px rgba(90,20,90,.25);  /* 3D shadow */
/* hover: a REVERSED pink→purple layer fades in (must not look striped/washed) */
background:hover:linear-gradient(135deg,#db66b8,#b45fc0 45%,#9658bd);
```
- Shine: a soft translucent sweep passing **behind** the text on hover (peak ~`rgba(255,255,255,.45)`). Shine must never change the box's own colour.
- Email button: `mailto:marcyloublankets@gmail.com?subject=Blanket%20enquiry`.
- Colours outside the pink/purple family (e.g. `#7c2099`, `#e75480` as a button colour) are rejected. Keep `#965…/#b45…/#db6…`.

## 4. Borders (settled scheme)
- Rest: `border:3px solid #d63384;` (photography) or `2px solid #d63384;` (boxes).
- Hover: `border-color:#5b1499;` with `transition:border-color .45s` — smooth pink→deep-grape.
- On photography the border sits **on the image itself** (`.ph-img`, `.feature-img`, `.about-photo`, `.range-item .ph`, `.lightbox-img`), *never* only on a wrapper.
- Pink boxes (header, filter bar, order/commission card, footer top edge) and all content boxes/cards/labels: `2px solid #d63384` → `#5b1499` on hover.

## 5. Menu & filter underlines
Signature pink underline:
```css
background:linear-gradient(90deg,#ff8fd4,#ec5aa8);  /* height 3px */
```
- Header nav: underline hidden at rest, **sweeps in on hover**; the scrollspy `.active` link keeps its line. Nav text stays dark `#2a0a1e`; only the underline reacts.
- Gallery filter words: same pink underline, sweeps in and thickens `3px`→`5px` on hover; selected filter keeps its line; the words stay **bold black** and never change size/colour. **No number badges** (delete any `.filter-count` span).

## 6. Background throw (most protected element)
```css
.page-photo-bg{position:fixed;inset:0;z-index:-1;background:url('images/sale-set-1/blanket-7-sale.jpg') center 35%/cover no-repeat;filter:saturate(1.12);-webkit-mask-image:linear-gradient(180deg,rgba(0,0,0,1),rgba(0,0,0,.7));mask-image:linear-gradient(180deg,rgba(0,0,0,1),rgba(0,0,0,.7))}
```
- Exactly one `blanket-7-sale` background url in that rule. `center 35%` is the owner's explicit choice — do not move it.
- The photo exists **only** in this layer. Never put it inside boxes. All boxes are see-through tints over it.
- Body backdrop: pale blush→rose gradient, fixed.

## 7. Logo
- `images/logo-new-3d.jpg` (1450×920; thick purple outer oval, thin pink inner oval, pink wool tagline, **no hands**). Height 58px (48px ≤820px), snug to the left (`header-inner` padding-left 14px).
- Presentation: transparent wrap + `mix-blend-mode:multiply` so the oval blends into the pink heading box.
- Brand name "Marcy-Lou's Blankets" in dark `#2a0a1e`; tagline `em` in `#8e0e56`.

## 8. Zero-blur guarantee (Design 2)
No `blur(` anywhere. No `backdrop-filter` frost. Captions/labels/badges use solid-translucent backgrounds (gallery figcaption `rgba(18,6,24,.92)`). Scroll reveals = subtle movement/opacity only, no blur-to-sharp. Gallery items stay still on hover.

## 9. Knit texture & chrome (part of the identity)
- Fixed knit-stitch SVG overlay on `body::after` (26×18). Keep on all pages.
- Pink scroll-progress bar (`#ec5aa8→#d63384`), floating back-to-top button, scrollspy nav highlighting, subtle cursor glow (desktop, reduced-motion guarded), tilt on selected cards only, soft cursor spotlight. All motion respects `prefers-reduced-motion`.

## 10. Pricing (two lists — don't mix)
- **Range starting prices:** Baby & Pram £115–£135 · Moses £105–£125 · Cot & Belly-Time £160–£185 · Prince & Princess £175–£200 · Standard £210–£240 · Queen £240–£270 · King £300–£340 · Christening £175–£200 · Baby Shower £175–£200 · His & Hers Duo from £230 · Custom Order quoted.
- **Studio estimator (50% deposit):** Baby & Pram £125 (£62.50) · Moses £115 (£57.50) · Cot & Belly-Time £172.50 (£86.25) · Prince & Princess £187.50 (£93.75) · Standard Throw £225 (£112.50) · Queen £255 (£127.50) · King £320 (£160) · Custom dimensions = quote by email. Balance due on photo sign-off, before dispatch.
