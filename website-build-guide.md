# Marcy-Lou's Blankets — Website Build Guide

**Purpose:** a step-by-step training guide for building and maintaining this website. Hand this document to any designer or AI and it should be able to rebuild the current site (Design 2: `option-b.html`) to the agreed standard, and keep working on it without breaking what the owner loves.

**Canonical earlier reference recorded:** Design 2 — uniform gallery photos + Custom Blanket Studio (133,387 bytes, SHA-256 `dbd79760c5a09080111a04718d958b99496ad5eb62733720904b0ccb03c37b8c`). Saved revert copies live in `saved-versions/` (00–07) with `CHECKSUMS.txt`. The live `option-b.html` is the current owner-requested premium refinement; the `07` files are its exact pre-refinement restore points, not liked versions.

---

## 0. Standards & ethics overlay (the bar for any AI/contributor)

Any AI or person working on this site must operate at a **bachelor's-degree level of web competency** and to the **smallest coherent scope that satisfies the current brief**. Usually that means only the named change; an explicit full-authority refinement brief may authorise coordinated changes to the named page and loading screen, with no invented products, claims or unrelated features. The full bar and the synthesised design-ethics charter (Rams, Norman, Nielsen, Krug, Marcotte, Kalbag/Mac, Papanek, Monteiro, Harris/Bowles, Ive, Frost, Drasner) live in [`DESIGN-ETHICS.md`](DESIGN-ETHICS.md). That document is part of this guide's binding standard.

The earlier "Design 2 current" reference is preserved as `saved-versions/03-design2-current-uniform-photos-studio.html`; its historical `.page-photo-bg` fingerprint is `bad77e508bfd2e3a` (verified). Treat that as the reference for the earlier liked layout — especially the Custom Blanket Studio, which is frozen unless the owner approves a change. The live `option-b.html` is the later owner-approved premium refinement with knitted-pink panels, a softly faded real blanket-7 backdrop and refined hover motion; version `07` preserves the exact pre-refinement files. Do not assume any two versions are byte-identical, and do not replace either file without a named instruction.

## 1. Project facts (never change these without the owner saying so)

- Business: **Marcy-Lou's Blankets** — UK home-based sole trader selling chunky blankets/throws that are **hand-knitted by hand**.
- Launch year: **2027**. Prices in GBP. Delivery: Royal Mail tracked, UK-wide.
- Contact email everywhere: **marcyloublankets@gmail.com**.
- Language: plain English, no jargon. The word **"bespoke" is banned** — say "Custom orders".
- Emoji icons are liked and used in section/step headings.
- Font: **Georgia** throughout.

## 2. Working rules — how to work with the owner (read first)

These rules exist because of past mistakes. Follow them every time:

1. **The owner approves changes. Nothing unapproved gets built.** "Maybe change X" is a suggestion to discuss, *not* a go-ahead. A design she has selected or said she loves is frozen until she explicitly authorises a change; her current full-authority refinement brief is explicit authorisation for the named Design 2/loading-screen work.
2. **Stay within the current brief.** Usually do the small, named change only. An explicit full-authority refinement may coordinate the named page and its loading screen; preserve the Studio behaviour, real content and loved business facts unless she names them for change.
3. **"The same" must never be guessed.** If a referent is ambiguous ("make it the same"), ask one short question first and wait. (Past incident: gallery *heading box* was meant, photo borders were changed.)
4. **Show the rendered website, not code**, when presenting work — and present the *exact* file just edited.
5. **Verify the applied result** — grep the actual applied rule/line, run scripts checks, curl the page. A grep count alone is not proof if something looks wrong on screen; check rendered suspects (overlays, hovers, cache).
6. **Protect loved foundations.** Before/after every edit, verify the protected fingerprint (Section 9), including the exact signature pink, real-photo ethics and reduced-motion behaviour, unless the owner explicitly named that thing.
7. **Snapshot before you edit, save after she loves it.** Working copies: `saved-versions/00…07` + `CHECKSUMS.txt` + README. To revert: copy the saved version back over the live file and verify its SHA-256. Version `07` is a restore point, not an approved liked version.
8. **When wrong, revert first**, apologise briefly, and fix — don't stack more changes on top.
9. This is the owner's project and business. Respect that. She decides; you advise.
10. **Never show a product the owner hasn't made.** Do not generate, fabricate, or use AI-created blanket/throw/workshop photos presented as if they were her work. If a real photo is missing, leave the slot empty or use a clearly-marked *"photo coming soon"* note — **never** a fake product. (Done once by mistake on 2026-12-29; the owner rejected it. The 4 fabricated images were removed; the gallery now shows only real makes.)

## 3. The standardised design system (codified likes/dislikes)

### 3.1 Colours and the signature pink

Root palette (both site files):

```css
--cream:#fbf4f9; --paper:#fffdfc; --ink:#33142c; --brown:#6b3b6b;
--terra:#a85a9e; --terra-d:#8a4482; --blush:#f3d3e0; --sage:#b08ac2;
--gold:#d98bb4; --line:#eed7e4; --fuchsia:#e829c8; --pink:#e855ab;
--ease:cubic-bezier(.22,1,.36,1)
```

**Signature pink gradient — copy these layers word-for-word** (accepted only when an exact match):

```css
background-image:
  linear-gradient(rgba(150,88,189,.18),rgba(140,70,180,.13)),
  linear-gradient(180deg,rgba(236,90,168,.55),rgba(214,51,132,.62) 55%,rgba(163,14,102,.72));
background-color:transparent;
background-size:auto;            /* NEVER remove — a leftover 100% 2px here once squeezed the gradient into a 2px hairline */
background-repeat:repeat;
background-position:0 0;
background-attachment:scroll,scroll;
```

Where it must match exactly: **site header (top heading box) = gallery filter bar = About box = footer**. Near-miss pinks are rejected; copy the layers, don't eyeball them.

**50/50 balance:** roughly half ivory, half pink. Big sections/cards use ivory/blush knit-textured panels, while heading/footer/buttons keep the strong pink. The body combines a pale blush/rose veil, a fine inline knit pattern and the owner-approved faded real blanket-7 photograph; keep text surfaces readable.

### 3.2 Buttons (settled palette & lettering)

- Resting: `linear-gradient(135deg,#9658bd,#b45fc0 45%,#db66b8)`, **black text `#000` always**, 2px black border and a soft refined shadow.
- Hover: a reversed pink→purple `::before` layer fades in over the resting gradient, with a restrained 2px lift (must not look striped or washed out).
- Shine: a soft translucent sweep passing **behind** the text on hover (peak ~.45). Shine must never change a box's own colour.
- The email button follows the same standard, with `mailto:marcyloublankets@gmail.com?subject=Blanket%20enquiry`.
- Colours outside the pink/purple family (e.g. `#7c2099`, `#e75480` as a button colour) have been rejected. Keep `#964…/#b45…/#db6…` family exactly.

### 3.3 Borders & refined picture interactions

- Photography uses a crisp pink frame or the settled border treatment. Gallery/range images are contained by `.photo-frame`; hero images by `.hero-inset`, so zoom never spills into captions.
- On precise pointers, cards may lift `4px`, gallery/range/hero photographs may zoom to `scale(1.035)`, and contact/About/Presentation photographs may zoom gently to `scale(1.018)`. Use consistent easing and soft shadows.
- Non-picture boxes may use the settled `2px solid #d63384` → `#5b1499` hover treatment; header, filter bar, commission/order card and footer top edge follow the shared box scheme. No pointer-follow tilt or cursor glow. All motion respects `prefers-reduced-motion`; the lightbox photo may remain still for inspection.

### 3.4 Menu and filter underlines

- Signature pink: `linear-gradient(90deg,#ff8fd4,#ec5aa8)`, 3px.
- Header nav: underline is hidden at rest, **sweeps in on hover**; the current section (scrollspy `.active`) keeps its line. Nav text stays dark `#2a0a1e`; only the underline reacts.
- Gallery filter words: same pink underline, sweeps in and thickens 3px→5px on hover; selected filter keeps its line; the words themselves stay **bold black** and never change size/colour.

### 3.5 Zero-blur guarantee & refined motion (Design 2)

- **Zero `blur(` anywhere** in Design 2 and the loading screen — no `filter: blur()`, no translucent `backdrop-filter` frost. Verify with grep before presenting.
- Captions/labels/badges use solid or high-density backgrounds so words stay crisp. The gallery uses light knitted-pink caption cards with dark text.
- **Use restrained, consistent hover effects:** subtle card lifts, contained photo zooms, gentle contact/About/Presentation zooms and polished action affordances. Do not use pointer-follow tilt, scroll reveals or cursor glow.
- Keyboard focus outlines remain for accessibility. `prefers-reduced-motion` must disable animation and neutralise hover/focus transforms; the full-photo lightbox may remain still for inspection.

### 3.6 Background & surface (current owner-approved premium refinement)

- The main page uses a **softly faded real blanket-7 photograph** (`images/sale-set-1/blanket-7-sale.jpg`) beneath an ivory/blush/rose veil, plus a fine inline SVG knit-stitch pattern. This is the owner's explicit current instruction; do not restore the earlier harsh/unfiltered backdrop or substitute another product photo.
- Use `--knit-texture` on the body and inner panels. Knitted-pink box backgrounds should be subtle, warm and readable, with dark plum/ink copy.
- Real product photographs otherwise belong in honest hero, gallery, range, contact-sheet, About and Presentation frames. The faded blanket-7 backdrop is decorative and must not be presented as a different make.
- Text uses dark plum/ink on light surfaces. The exact signature-pink rule remains shared by header, filter bar, About and footer; light inner panels keep navigation and copy readable.

### 3.7 Header and logo

- Header: exact signature pink (Section 3.1) as the outer frame, with a knitted-pink/ivory inner navigation panel for readable dark text. Sticky, with a soft shadow that deepens slightly on scroll; no picture effects on the logo.
- Logo lockup is **snug to the left** (`header-inner` padding-left 14px): `images/logo-new-3d.jpg` (1450×920; thick purple outer oval, thin pink inner oval, pink wool tagline, **no hands** — hand variants were rejected), height 58px (48px ≤820px).
- Logo presentation: **transparent wrap + `mix-blend-mode:multiply`** so the oval blends into the heading area. Do not restore old hand/logo variants.
- Brand name "Marcy-Lou's Blankets" in dark `#2a0a1e`; tagline `em` in deep pink `#8e0e56`.

### 3.8 Knit texture & chrome that are part of the identity

- `--knit-texture` is a subtle inline knit-stitch SVG used on the body and inner panels; keep it non-interactive and do not place a fixed stitch overlay on top of photographs.
- Pink scroll-progress bar (`#ec5aa8→#d63384`), floating back-to-top button and scrollspy nav highlighting. **No cursor glow, soft spotlight, pointer-follow tilt or scroll reveals.** All motion respects `prefers-reduced-motion`.

## 4. Page structure — build order (Design 2, top to bottom)

1. **`<head>`:** charset, viewport, title, meta description, then SEO block (Section 6), one `<style>` ending with cascade blocks in chronological order (later blocks override earlier ones — when changing behaviour, append an override block rather than editing history, and verify the *last* winning rule).
2. **`<body id="top">`:** skip link (`<a class="skip-link" href="#main">Skip to main content</a>`), scroll-progress bar and back-to-top button. The body background is dependency-free CSS: a faded real blanket-7 photograph under an ivory/blush veil plus the knit texture.
3. **Header:** logo (Section 3.7) + nav (The Collection, Gallery, Sizing & Pricing, How It Works / Process, About, Questions, Delivery, Commission). Nav links smooth-scroll to sections; scrollspy adds `.active`.
4. **`<main id="main">`**, sections in order:
   - **Hero:** editorial two-column layout on desktop — large Georgia headline with an italic pink accent, intro, primary CTA buttons and trust chips, beside one real portrait photograph in a framed card. Stack cleanly on mobile. The hero picture must not cover the logo; its restrained hover zoom stays inside `.hero-inset`.
   - **Collection (`#collection`):** cards (`🛏️` etc. emoji), knitted-pink/ivory panels, dark text.
   - **Gallery (`#gallery`)** — see Section 5.
   - **Range (`#range`)** — product frames *separate from and after* the gallery (never inside it). 11 frames with starting prices (Section 7).
   - **Pricing (`#pricing`):** sizing/pricing table in `.table-wrap`.
   - **Process / How it works:** steps.
   - **Presentation (`#presentation`):** `.feature-figure` with `images/packaging-still.jpg` (folded ribboned blanket + blush gift box; no needles/tools), `.feature-chip` solid label.
   - **About (`#about`):** `.about-card` — **exact signature pink background, dark readable text** (white-on-dark was unreadable; black-on-black rejected). Photo `images/packaging-still.jpg` (the real folded/ribboned blanket and gift box; no needles/tools). Never substitute the deleted `workshop-still.jpg` or a fabricated workshop image.
   - **FAQ (`#faq`):** purple shine `<details>` boxes, summary with +/× marker. Visible Q&A text must match the FAQPage schema word-for-word.
   - **Delivery (`#delivery`):** "Good to know, in plain English" — delivery/returns/care/baby-safety/details/questions cards (Royal Mail tracked, 50% deposit, 2–4 weeks to knit…), link to `policies.html`, then the **journey visualiser** (Section 5.4).
   - **Order (`#order`):** `.order-card` (exact pink family) containing, in order: heading + intro, **Custom Blanket Studio estimator** (Section 5.3), the **4 enquiry step boxes** (💬 Say hello / 📝 Get a quote / 💳 Pay the deposit / 📦 Receive it) with **words centred horizontally and vertically** (`.order-steps{text-align:center}` + flex column `justify-content:center` — verified loved), then the email note (dark readable text).
5. **Footer:** exact signature pink, dark text, Explore/Good-to-know link columns, sole-trader smallprint, © 2027. Pink only — paler footer versions were rejected three times; if revisited, darken, never lighten. Footer also has an inset top highlight and 2px top borderline in the settled scheme.
6. **Lightbox markup** (end of body), then scripts (Section 8).

## 5. Interactive components — exact behaviour

### 5.1 Gallery

> **🚫 No fabricated product photos.** Only show blankets/throws the owner has actually made. If a real photo is missing, leave the slot empty or use a clearly-marked *"photo coming soon"* note — never an AI-generated or placeholder product. The live gallery shows **17 real sales photos** (full Set 1 ×7 + Set 2 ×10). Never pad with fakes.

- Heading: **"My Blanket Gallery"**.
- Lead line: "Seventeen real hand-knitted pieces, photographed on their own. Select a photo to see the full stitch detail."
- **Exactly 17 styled photos, originals removed** (Set 1 ×7 in `images/sale-set-1/`, Set 2 ×10 in `images/sale-set-2/`). Product identity must look like the same blanket; only setting/presentation changes. Known mapping:
  - Set 1: 1 pink+grey marled bands · 2 mottled blue/white · 3 sage/lilac-grey/cream · 4 sage/grey/cream, white end borders · 5 caramel, two white stripes + white ends · 6 blue/white/taupe · 7 two-tone pink, lemon pinstripes + yellow end band (also the site background photo).
  - Set 2: seventh baby blanket (yellow panels, grey/white marl, braided border) · tenth throw ×2 (Jamaican saltire; yellow border on one) · ninth belly-time (cream + lilac butterflies) · eleventh throw ×3 (red/cream stripes, black-edged; white border ×2; one ribboned folded) · crosshatch practice (yellow/sage/white) · **Creeper blankets ×2** (pale blue/white marl, black face, red ear centres; blue border on one only). **The last two are Minecraft Creeper — never "dog" or "sheep".**
- **Filter bar:** uses the exact header-pink layers in a crisp rounded frame over the textured gallery surface. Inside it: **words only** — six filters (All / Pink / Blue / Yellow / Red / Neutral), bold black words, transparent buttons (no coloured sections, no borders/shadows), **no number badges** (all `.filter-count` spans deleted; dead CSS may remain), pink underline on hover/active only (Section 3.4). No `blur(` or frosted effect.
- **Uniform photo size (current standard):** every gallery photo displays at the same size — `.gallery-item .ph-img{width:100%;height:auto;aspect-ratio:4/3;object-fit:cover}`. Full uncropped photo opens in the lightbox.
- Captions: short accurate visible descriptions (guessed captions caused errors before). Current cards use knitted-pink/ivory caption panels with dark text and a polished "View full photo" affordance. Caption words stay unchanged on hover; the contained photo zoom and card lift follow Section 3.5.
- Filter JS: toggles `.active` + `aria-pressed`, filters by `data-tags`, updates `#galleryCount` ("Showing N photos").
- Photos lazy-load (`loading="lazy" decoding="async"`); hero/logo images eager with explicit width/height.

### 5.2 Lightbox

- Click/tap or Enter/Space on a gallery photo (they get `tabindex=0`, `role=button`, descriptive `aria-label`).
- Image: a large responsive contain viewer (up to `1100px` wide and `72vh` high), big enough to see stitch detail while preserving the full uncropped photograph. The lightbox image itself has no hover treatment.
- Close: small × button top-right of the photo (settled gradient, black border/text), backdrop click, or `Escape`. Focus returns to the opening photo; body scroll locks while open; `role="dialog" aria-modal="true"`.
- **Suite:** Previous/Next arrow buttons, keyboard `ArrowLeft/ArrowRight`, counter "Photo X of 17", caption, and **"Enquire about this blanket"** — closes the lightbox, sets the Studio's "💗 Enquiring about: …" line, scrolls to `#order`.

### 5.3 Custom Blanket Studio (commission estimator) — loved layout, do not change without approval

Inside `#order`, above the 4 step boxes:

- Size select (prices in Section 7) incl. Custom dimensions; Colour palette select (Blush & Soft Cream / Dusky Plum & Rose / Slate & Duck Egg / Meadow Moss / Honey Yellow / Minecraft Creeper); Gift presentation select (Folded & ribboned / Gift presentation box / Blanket only).
- Live totals (aria-live): **Estimated total**, **50% deposit**, **Balance on photo sign-off** — with the note that balance is payable on photo sign-off before Royal Mail tracked dispatch. Custom dimensions ⇒ total "To be confirmed", deposit/balance "—".
- **Email this custom order:** builds a structured `mailto:marcyloublankets@gmail.com` with subject "Blanket enquiry — {size}" and a body listing blanket (if enquired from gallery), size, palette, presentation and money figures.
- **Copy order summary:** copies the same text (Clipboard API with textarea fallback), then shows the toast **"Order summary copied to clipboard! ✨"** (honest fallback message if copy truly fails).
- Styling: knitted-pink/ivory panel, crisp pink border, dark text, ≥48px controls, visible focus rings (`outline:3px solid #5b1499`), settled `.btn` buttons with ≥44–48px targets. Preserve the loved layout and all estimator behaviour.

### 5.4 Delivery journey visualiser

In `#delivery` below the cards: 4 numbered steps — 1 Consultation & Wool Sourcing · 2 100% Hand-Knitted (Bare Hands Only, No Needles) · 3 Gift Presentation & Ribboning · 4 Royal Mail Tracked 24/48 Dispatch. The current journey uses blush number circles on deep plum cards; subtle hover lift/shadow is allowed and reduced-motion is respected.

## 6. SEO, structured data and accessibility standard

- **Meta:** description, canonical `https://marcylousblankets.co.uk/`, robots index,follow, Open Graph (type website, locale `en_GB`, title/description/url/image absolute URL on blanket-7), Twitter `summary_large_image`, geo.region `GB`, geo.placename `United Kingdom`. (Domain purchase/trademark checks are the owner's business tasks — `.co.uk` was free, `.com` unresolved in brand check.)
- **JSON-LD (`@graph`, one block in `<head>`):**
  - `CraftStore` business node (`@id …/#business`): name, description, email, `priceRange ££`, `currenciesAccepted GBP`, url, image, `areaServed United Kingdom`, `addressCountry GB`. **Truthful fields only** — no invented street address, phone, geo-coordinates, ratings or opening hours (home-based sole trader, online-only).
  - `ItemList` of products (Baby & Pram £125.00, Cot & Belly-Time £172.50, Standard Throw £225.00, King Luxury Throw £320.00; GBP offers, `PreOrder`, NewCondition).
  - `FAQPage`: generated from the *visible* FAQ Q&As (8 entries), word-for-word. Note: Google discontinued FAQ rich dropdowns in 2026 — the markup now chiefly helps crawlers/AI understanding; the visible FAQ is the value.
  - `BreadcrumbList`: Home → My Blanket Gallery → Sizing & pricing → Commission a blanket.
  - Validate: JSON must parse; one block, no duplicates.
- **Accessibility (WCAG 2.1/2.2 AA habits):** skip link to `#main`; semantic header/main/nav/figure/footer; descriptive alt text (never "image of…"); labels tied to every control (`<label for>`); `aria-pressed` filters; lightbox dialog semantics + focus return; visible `:focus-visible` rings; keyboard operable everything; tap targets ≥44px (new controls 48px); `prefers-reduced-motion` respected; black text contrast on light/pink surfaces.
- **Performance:** dependency-free CSS/JS (no frameworks), native lazy loading below the fold, eager hero/logo, explicit dimensions/aspect-ratio to prevent layout shift, system/Georgia fonts only (no webfont downloads), no autoplay media.

## 7. Pricing data (two different lists — don't mix them up)

**Range starting prices (`#range` frames):** Baby & Pram £115–£135 · Moses £105–£125 · Cot & Belly-Time £160–£185 · Prince & Princess £175–£200 · Standard £210–£240 · Queen £240–£270 · King £300–£340 · Christening £175–£200 · Baby Shower £175–£200 · His & Hers Duo from £230 · Custom Order quoted.

**Studio estimator prices (suggested selling prices, 50% deposit):** Baby & Pram £125 (deposit £62.50) · Moses £115 (£57.50) · Cot & Belly-Time £172.50 (£86.25) · Prince & Princess £187.50 (£93.75) · Standard Throw £225 (£112.50) · Queen £255 (£127.50) · King £320 (£160) · Custom dimensions = quote by email. Balance due on photo sign-off, before tracked dispatch. (Business note from modelling: at £12/hr most sizes lose money; break-even ≈15 blankets — pricing is the owner's domain, don't change prices without her.)

## 8. JavaScript modules (keep them small, guarded, dependency-free)

Current inline scripts in Design 2 (all must pass `node --check`):

1. **Filters + lightbox suite** — filter logic/count; lightbox open/close, prev/next + arrow keys, counter, enquire hand-off.
2. **Scroll chrome** — progress bar width, header state, back-to-top show/hide + click.
3. **Menu light-up (scrollspy)** — IntersectionObserver sets `.active` nav link (rootMargin band around viewport middle).
4. **Custom Blanket Studio** — estimator calculations, email builder, copy-to-clipboard + toast, `window.setEstimatorBlanket()` hook used by the lightbox.

There are deliberately **no scroll-reveal, pointer-tilt or cursor-glow modules**. Refined hover motion is CSS-only; do not reintroduce pointer-follow behaviour.

Server for local preview: `python3 -m http.server 8080 --directory /home/user/blankets --bind 0.0.0.0` (check `curl` 200 after edits).

## 9. Verification checklist — run before presenting anything

```text
[ ] Approved backdrop: the body uses only the real blanket-7 photograph beneath the ivory/blush veil, with no `.page-photo-bg` or substitute product image.
[ ] Refined motion: contained gallery/range/hero zooms and restrained card/control effects are present; no pointer-follow tilt, reveal or cursor-glow JS; reduced-motion rules are present.
[ ] Design 2 + loading-screen blur count = 0: grep -o 'blur(' option-b.html index.html | wc -l
[ ] Gallery = 17 figures; range = 11:   grep -c '<figure class="gallery-item"' / '<figure class="range-item"'
[ ] No filter-count spans in HTML; enquiry step boxes centred; logo multiply rule present.
[ ] Exact signature pink rule is copied once, and .sig-pink is on header/filter bar/About/footer.
[ ] All inline scripts pass node --check (extract <script>…</script> blocks to temp .js files).
[ ] JSON-LD parses (json.loads) and FAQ count matches visible FAQs (8).
[ ] All referenced local images exist and the page serves HTTP 200.
[ ] SHA-256 recorded; approved version copied into saved-versions/ with CHECKSUMS updated.
[ ] Present the rendered website file that was just edited — not code, not a look-alike file.
```

## 10. Known failure modes — the bugs this guide exists to prevent

1. **2px hairline trap:** a leftover `background-size:100% 2px` silently squeezes header gradients. Fix: copy footer layers word-for-word *and* reset size/repeat/position/attachment.
2. **Hover regression:** uncontrolled zoom, tilt, brightness flashing, caption overlap or inconsistent motion is rejected. Fix: contained photo frames, the shared restrained hover rules and reduced-motion fallbacks — not another override.
3. **"Blur" that wasn't `blur(`:** frosted/translucent labels or excessive motion can make words look soft. Fix: solid/high-density labels, restrained contained motion and no reveal/tilt effects. Grep counts alone are not enough — inspect the rendered suspects.
4. **"Maybe" treated as go-ahead** (black shadow-outline borders episode): tentative words are not instructions. Confirm first.
5. **Presenting a substitute file as the owner's favourite:** verify the picked/edited file exists (name, size, SHA-256) and show that exact file. Never assume a pre-existing file is her pick.
6. **Colour drift on animation asks:** shine/UI passes must leave colours and loved states identical; verify fingerprint + spot-check rendered colours.
7. **Guessed referents** ("the same", "the heading"): ask one short question before editing.
8. **Unapproved wholesale rebuilds:** even good ideas wait for her word. An explicit full-authority brief may authorise a coordinated refinement; otherwise snapshot first, make the named change, verify and save only after approval.

## 11. Photo/artwork rules

- Saleable recreations must show **exactly the same product** — only setting/presentation may change.
- **No needles, hooks or tools in any picture** (hand-knitting by bare hands).
- Gallery = styled photos only; originals stay out of the gallery.
- Logo: settled oval (Section 3.7); old logo variants with hands are fallbacks/rejects — hands stay brown if ever used, recolours rejected.
- Still-life photos: use the real `packaging-still.jpg` for Presentation/About; do not restore the deleted `workshop-still.jpg` or invent a workshop image. All pictures must be needle-free, ribboned gift presentation where applicable.

## 12. Handover — how another AI/designer should start

1. Read this whole guide, then read `bug-report-self.md` (incident log + binding checklist) in the project folder.
2. Open the live files (`option-b.html` = Design 2 working file; `index.html` = branded loading interstitial redirecting to it; `policies.html` = supporting page; `saved-versions/` = revert points 00–07). **Work on Design 2 and its loading screen unless the owner says otherwise.**
3. Snapshot (copy + SHA-256) before any edit. Make only the change the owner specified. Verify with Section 9. Present the rendered result and a working preview link. Wait for her judgement before saving it as a new liked version.
4. Keep the theme coherent: same exact signature pink, settled pink/purple buttons with black text, Georgia words, zero blur, knitted-pink panels, the approved faded real blanket-7 backdrop, and restrained reduced-motion-safe hover effects. Preserve the Studio layout/behaviour and all real content.
