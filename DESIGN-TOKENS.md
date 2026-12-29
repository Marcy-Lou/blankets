# DESIGN-TOKENS.md — current Design 2 values

These values describe the **owner-requested pastel shop refinement of 2026-12-29**. This brief supersedes the earlier dark purple framing, heavy card treatment and static-picture rules. Do not restore those retired treatments. If this file and the live stylesheet disagree, inspect the last winning rule and correct the stylesheet; do not eyeball a replacement palette.

## 1. Root palette (`:root`)
```css
--cream:#fffaf9; --paper:#fffdfd; --ink:#4b2938; --brown:#8a5a70;
--terra:#c77791; --terra-d:#a84f70; --blush:#fce4ec; --sage:#e6d5df;
--gold:#f3c6d5; --line:#f0d4df; --fuchsia:#e890ad; --pink:#e890ad;
--ease:cubic-bezier(.22,1,.36,1);
--btn-grad:linear-gradient(135deg,#f9d4e1,#f2b3c9 55%,#eda0ba);
--btn-grad-rev:linear-gradient(135deg,#eda0ba,#f2b3c9 55%,#f9d4e1);
--ul-grad:linear-gradient(90deg,#f9c9d9,#e890ad);
--border-rest:#e9a4ba; --border-hover:#d87f9d;
--page:#fff8fa; --plum:#51303f; --muted:#8a6575; --soft-line:#f0d5df;
--card-shadow:0 14px 34px rgba(190,120,145,.10);
--knit-texture:url("images/blanket-7-knit-texture.png");
--photo-ease:cubic-bezier(.2,.8,.2,1);
```
Dark berry values are for **text**, not card or toolbar backgrounds. Backgrounds, borders and controls use ivory and pastel pink; there are no purple round borders or purple background treatments.

## 2. Light surfaces and the shared toolbar
The current `.sig-pink` surface is a light pink wash:
```css
.sig-pink{
  background-image:linear-gradient(135deg,rgba(255,246,250,.96),rgba(252,224,235,.94));
  background-color:#fff5f9;
  background-size:auto;
  background-repeat:no-repeat;
  background-position:0 0;
  background-attachment:scroll;
}
```
The header toolbar and gallery filter toolbar both use **`.toolbar`**:
```css
.toolbar{
  display:flex;align-items:center;gap:20px;min-height:64px;padding:9px 14px;
  background:rgba(255,244,248,.94);border:1px solid #efc4d3;border-radius:18px;
  box-shadow:0 8px 24px rgba(190,120,145,.10);
}
```
The header's outer `.site-header.sig-pink` is transparent so the actual toolbar is the same component as the filter bar. About, Order and Footer use light pink full-width bands, not dark rounded cards. Do not create a second toolbar visual language.

## 3. Buttons
```css
background:linear-gradient(135deg,#f9d4e1,#f2b3c9 55%,#eda0ba);
color:#000;                         /* black text ALWAYS */
border:1px solid rgba(168,79,112,.28);
border-radius:999px;
box-shadow:0 8px 20px rgba(190,120,145,.14);
```
Hover uses the reversed pastel gradient, a restrained 2px lift and a soft moving shine behind the label. The button shine highlight is `rgba(255,255,255,.42)`, deliberately lower-opacity than the previous `.65`; it is translucent white/pink, never a dark overlay. Keep the email address `marcyloublankets@gmail.com`.

## 4. Open listings, frames and picture motion
- Gallery, Range, Collection, Process, Delivery and Studio content use **open listings with hairline separators and whitespace**. Do not put every item in a bordered, shadowed, dark rounded card.
- Photography sits in `.photo-frame` (`overflow:hidden`, 20px radius); hero uses 24px and Presentation/About use 22px. The frame contains the image zoom and shine so captions never overlap.
- Presentation uses the owner-requested decorative `images/pink-chunky-yarn-wicker-basket.jpg` with a matching chunky-yarn caption; it is not a product listing. About retains `images/packaging-still.jpg`.
- On precise pointers, gallery/range/hero/Presentation/About images may scale to `scale(1.035)`. Open text steps may lift `3px`; there is no heavy card lift or shadow.
- `.photo-frame::after` and `.hero-inset::after` provide a diagonal white/pink moving shine on hover with lower-opacity highlights: white `.42` and pink `.22`. Buttons have their own soft shine sweep. Motion must be subtle, classy and reduced-motion safe.
- The hero and Standard Range card use the owner-approved blanket-7 cream-room image at `images/blanket-7-cream-room.jpg`. The hero image retains the existing responsive heights of 570px / 500px / 520px / 430px and contained zoom/shine; the Standard Range image uses the same 4:3 open-listing treatment as the other Range photos. This is a presentation edit based on the supplied blanket-7 photograph, not a new product design.
- The lightbox photograph may remain still for inspection; its controls use the same pastel palette. Each Gallery photo has a visible “Expand photo” link and a direct-image fallback.

## 5. Real-photo background and derived knit texture
- The main page and loading screen use the **supplied styled sofa photograph** at `images/sale-set-1/blanket-7-sale.jpg`, SHA-256 `163b35372eb300e026353461be4cfd88df4b3db6e43b96beffa9fb454ac8aeae`. This is the top-right Blanket 7 image in the first full-range contact sheet, not the older bed photograph.
- `images/blanket-7-knit-texture.png` is a 180×180 RGBA, pink-tinted knit crop derived from that same real photograph, with uniform alpha `107/255` (about 42%). It is a texture, not a fabricated product. Use it with the actual photograph beneath an ivory/pastel veil; do not replace either with an AI image.
- The hero also has a clearly visible faded copy of the styled blanket-7 photograph behind a pastel gradient. Both pages retain the photograph and pink texture beneath a lighter body veil: `linear-gradient(180deg,rgba(255,248,250,.48),rgba(255,248,250,.68))`. No other product photo may become a page backdrop.
- All 17 supplied product photographs were audited against the styled `-sale` versions; blanket 7 was the only mismatch and has been corrected for its existing background/metadata uses. Blanket 7 remains absent from the Gallery. The owner-approved `images/blanket-7-cream-room.jpg` presentation (SHA-256 `1cc8e30955b162d793b83f9cc8ed8d2985a72e64d5b4145ee7aae0aa08868496`) is used only in the hero and Standard Range card. Never use a raw/older version when the styled version is requested.

## 6. Motion and zero-blur standard
- No `blur(` anywhere in `option-b.html` or `index.html`; no `backdrop-filter` frost.
- Use the subtle hero entrance, contained image zoom, lower-opacity moving photo shine, button shine and loading stitches/progress line. The hero blanket-7 image uses the same contained zoom and shine as other photography. Avoid pointer-follow tilt, cursor glow and scroll-reveal modules.
- `prefers-reduced-motion` must disable animation, hide the shine sweep and neutralise hover/focus transforms.

## 7. Logo and chrome
- Use `images/logo-new-3d.jpg` (1450×920) at 52px desktop / 48px mobile, with the existing transparent/multiply presentation. Do not substitute hand/logo variants.
- Scroll progress, back-to-top, navigation underlines, lightbox controls and toast all use the same pastel pink family. The lightbox itself is a light ivory viewer, not a dark purple overlay.

## 8. Pricing — do not change without the owner
- **Range starting prices:** Baby & Pram £115–£135 · Moses £105–£125 · Cot & Belly-Time £160–£185 · Prince & Princess £175–£200 · Standard £210–£240 · Queen £240–£270 · King £300–£340 · Christening £175–£200 · Baby Shower £175–£200 · His & Hers Duo from £230 · Custom Order quoted.
- **Studio estimator (50% deposit):** Baby & Pram £125 (£62.50) · Moses £115 (£57.50) · Cot & Belly-Time £172.50 (£86.25) · Prince & Princess £187.50 (£93.75) · Standard Throw £225 (£112.50) · Queen £255 (£127.50) · King £320 (£160) · Custom dimensions = quote by email. Balance due on photo sign-off, before dispatch.

## 9. Handover verification
- Use the current values above for both `option-b.html` and `index.html`; do not mix in retired dark-purple values.
- A Git push is not proof of a rendered preview. Verify the actual GitHub Pages URL, loading redirect and every hosted image before sharing it. If Pages cannot be administered, ask the owner to reconnect GitHub in Arena rather than inventing a link.
