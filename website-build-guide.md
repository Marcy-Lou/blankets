# Marcy-Lou's Blankets — Website Build Guide

**Purpose:** a step-by-step training guide for building and maintaining this website. Hand this document to any designer or AI and it should be able to rebuild the current site (**Design 2: `option-b.html`**, plus the loading screen `index.html`) to the agreed standard without breaking what the owner loves.

**Current owner brief — 2026-12-29:** a light, pastel-pink, Apple-esque shopping experience with elegant open listings, shared toolbars, subtle entrance/hover motion, moving shine, and a clearly present real blanket-7 photograph/texture in the background. This brief supersedes the earlier dark purple framing, heavy card treatment and static-picture rules. The previous files are preserved as restore points, not as instructions to restore those retired styles.

**Saved-version lineage:** `saved-versions/` contains `00`–`17` and `CHECKSUMS.txt`. Version `03` is the canonical earlier liked layout and Custom Blanket Studio reference. Versions `07`–`17` are pre-refinement restore points, not approved liked versions; version `08` also includes the original blanket-7 binary for a complete asset restore, version `09` preserves the pre-pink-texture HTML and texture, version `10` preserves the page before the pink-and-lemon listing removal, and version `11` preserves the page before the hero showcase removal; version `12` preserves the page before visible Gallery Expand controls and direct-image fallback links were added; version `13` preserves the page before the owner-approved blanket-7 hero/Standard Range images and How It Works icon change; version `14` preserves the page before the owner-requested Presentation yarn-basket image; version `15` preserves the page before the owner-approved chunky-yarn Presentation image; version `16` preserves the page before the Range thread icon was replaced with the hand-knitting yarn icon; version `17` preserves the page before the reused Range yarn emoji was replaced with a decorative purple yarn icon. The live files are the current pastel refinement pending owner review.

---

## 0. Standards and ethics overlay

Any AI or person working on this site must operate at a **bachelor's-degree level of web competency** and to the **smallest coherent scope that satisfies the current brief**. Usually that means only the named change. An explicit full-authority refinement brief may authorise coordinated changes to the named page and loading screen, but never invented products, claims, prices or unrelated features. The full bar and the design-ethics charter live in [`DESIGN-ETHICS.md`](DESIGN-ETHICS.md). That document is part of this guide's binding standard.

The owner decides; the contributor advises. A tentative “maybe” is not a brief. Preserve the Studio layout/behaviour and all real content unless she explicitly names a change.

## 1. Project facts (never change without the owner saying so)

- Business: **Marcy-Lou's Blankets** — UK home-based sole trader selling chunky blankets/throws that are **hand-knitted by hand**.
- Launch year: **2027**. Prices in GBP. Delivery: Royal Mail tracked, UK-wide.
- Contact email everywhere: **marcyloublankets@gmail.com**.
- Language: plain English, no jargon. The word **“bespoke” is banned** — say **“Custom orders”**.
- Emoji icons are liked and used in section/step headings.
- Font: **Georgia** throughout. Button text is **black `#000`**.
- No needles, hooks or tools in product photography.

## 2. Working rules — read first

1. **Owner approval:** nothing unapproved gets built. A design she loves is frozen until she explicitly authorises a change; her current full-authority brief is explicit authorisation for this pastel refinement.
2. **Scope:** usually make only the named change. An explicit full-authority refinement may coordinate the named page and its loading screen. Do not add unrelated features or silently change business facts.
3. **Ambiguity:** if “the same” or another referent is ambiguous, ask one short question before editing.
4. **Present the rendered result:** show the exact file just edited, not code or a look-alike.
5. **Verify the applied result:** inspect the actual winning CSS, run script/HTML/asset checks, curl the pages, and check the rendered suspects rather than trusting a grep count alone.
6. **Protect loved foundations:** verify the current fingerprint in Section 9, including real-photo ethics, the Studio and reduced-motion behaviour.
7. **Snapshot before editing; save after she loves it:** use `saved-versions/` + `CHECKSUMS.txt`. A restore point is not a liked version.
8. **When wrong, revert first:** apologise briefly and fix; do not stack another unverified override on top.
9. **Never fabricate a product.** Do not generate or use AI-created blanket/throw/workshop photos as her work. If a real photo is missing, leave an empty slot or write “photo coming soon”. A background texture derived from an owner-supplied real photograph is allowed only as a texture, not as a product listing. The sole narrow exception is the owner-approved blanket-7 cream-room presentation edit based on the supplied photograph, limited to the hero and Standard Range.

## 3. Current design system

The authoritative literal values are in [`DESIGN-TOKENS.md`](DESIGN-TOKENS.md). Use them rather than approximating colours.

### 3.1 Palette and surfaces

- Use **ivory, blush and pastel pink** for backgrounds, borders, buttons and controls. Dark berry is reserved for readable text.
- **No purple round borders and no purple background treatments.** Do not restore the old dark signature-pink/purple gradient or dark rounded product cards.
- Header and gallery filter toolbars both use the shared **`.toolbar`** rule: the same background, 1px pink border, 18px radius, padding, minimum height and soft shadow. The header's outer pink wrapper is transparent so the actual toolbar matches the filter bar.
- About, Order and Footer are light pink full-width bands. They are not dark rounded boxes.
- Collection, Gallery, Range, Process, Delivery and Studio use **open listings with whitespace and hairline separators**, not a bordered/shadowed card around every item.

### 3.2 Buttons and chrome

- Resting button gradient: `linear-gradient(135deg,#f9d4e1,#f2b3c9 55%,#eda0ba)`, black text, 1px pastel-pink border, pill shape and a soft shadow.
- Hover: reversed pastel gradient, a restrained 2px lift and a soft moving white/pink shine behind the label. The button highlight is deliberately lower-opacity (`rgba(255,255,255,.42)`); never use a dark overlay or purple button.
- Scroll progress, back-to-top, navigation/filter underlines, lightbox controls and toast use the same pastel family.
- The lightbox is a light ivory viewer, not a dark purple overlay. Its photograph may remain still for inspection.

### 3.3 Photography frames and motion

- Gallery/range images sit in `.photo-frame` with `overflow:hidden` and a 20px radius. Hero uses 24px; Presentation/About use 22px. The frame contains zoom and shine so captions never overlap.
- On precise pointers, gallery/range/hero/Presentation/About images may scale to **`scale(1.035)`**. Open text steps may lift **3px**; do not add heavy card shadows or dark boxes.
- `.photo-frame::after` and `.hero-inset::after` provide a diagonal white/pink **moving shine** on hover, using restrained highlights of `rgba(255,255,255,.42)` and `rgba(255,221,235,.22)`. Buttons have their own softer shine sweep. The hero also has a subtle entrance animation.
- Avoid pointer-follow tilt, cursor glow and scroll-reveal modules. `prefers-reduced-motion` must disable animation, hide the shine sweep and neutralise hover/focus transforms.
- **Zero `blur(`** anywhere in `option-b.html` or `index.html`; no `backdrop-filter` frost. Captions and labels remain crisp.

### 3.4 Real-photo background and knit texture

- Use the **supplied styled sofa photograph** at `images/sale-set-1/blanket-7-sale.jpg` — the top-right Blanket 7 image in the first full-range contact sheet. It is **not** the older bed photograph. Current SHA-256: `163b35372eb300e026353461be4cfd88df4b3db6e43b96beffa9fb454ac8aeae`.
- `images/blanket-7-knit-texture.png` is a 180×180 RGBA, pink-tinted knit crop derived from that same real photograph, with uniform alpha `107/255` (about 42%). It is a background texture, not a fabricated product or a new listing.
- Both pages use the actual photograph and derived pink texture beneath an ivory/pastel veil whose body gradient runs from `rgba(255,248,250,.48)` to `rgba(255,248,250,.68)`. The hero also has a clearly visible faded copy of the styled photograph behind a pastel gradient. No other product photo may become a page backdrop.
- All 17 supplied product photographs were audited against the styled `-sale` versions; blanket 7 was the only mismatch and has been corrected for its existing background/metadata uses. Blanket 7 remains absent from the Gallery. The owner-approved cream-room presentation at `images/blanket-7-cream-room.jpg` is used in the hero and Standard Range card only; the supplied styled photograph remains for background/metadata uses. Do not replace a styled image with its raw/older counterpart.

## 4. Page structure — Design 2, top to bottom

1. **`<head>`:** charset, viewport, title, meta description, SEO/JSON-LD block and one cohesive `<style>` block. Later rules must be checked when changing behaviour.
2. **`<body id="top">`:** skip link, scroll-progress bar and back-to-top button. The body background is dependency-free CSS using the real styled blanket-7 photograph and derived texture.
3. **Header:** real `images/logo-new-3d.jpg` + primary nav inside the shared `.toolbar`. Nav links: The Collection, Gallery, Sizing & Pricing, How It Works / Process, About, Questions, Delivery, Commission. Smooth scrolling and scrollspy are retained.
4. **`<main id="main">`**, sections in order:
   - **Hero:** editorial two-column layout on desktop — large Georgia headline with an italic pink accent, intro, CTA buttons and trust chips beside the owner-approved blanket-7 cream-room image. Stack cleanly on mobile. The faded photograph/texture backdrop remains visible without covering the logo or harming text contrast.
   - **Collection (`#collection`):** open text columns with emoji, titles and descriptions. **The old two contact-sheet preview boxes are removed**; products remain in the Gallery and Range listings.
   - **Gallery (`#gallery`):** shared `.toolbar` filter bar, status line and open 16-photo listing. See Section 5.1.
   - **Range (`#range`):** separate open 11-card listing with starting prices; all 11 cards have photos, with Standard using the owner-approved blanket-7 cream-room image. Never nest it inside the gallery.
   - **Pricing (`#pricing`):** sizing/pricing table with a pastel header and hairline rows, not a dark table card.
   - **Process / How it works:** open steps with pastel number circles.
   - **Presentation (`#presentation`):** owner-requested decorative `images/pink-chunky-yarn-wicker-basket.jpg` in a contained frame, with a matching pastel yarn label; it is not a product listing.
   - **About (`#about`):** light pink full-width band, open copy and real `images/packaging-still.jpg`. Never substitute a missing workshop image or a fabricated workshop photo.
   - **FAQ (`#faq`):** hairline-separated `<details>` items with +/× markers. Visible Q&A text must match the FAQPage schema word-for-word.
   - **Delivery (`#delivery`):** open delivery/returns/care/baby-safety/deposit/policy columns, then the four-step journey. Link to `policies.html`.
   - **Order (`#order`):** light pink band containing the heading/intro, **Custom Blanket Studio**, four enquiry steps and the email note. Preserve the Studio layout and behaviour.
5. **Footer:** light pink band, Explore/Good-to-know link columns, sole-trader smallprint and **© 2027**.
6. **Lightbox markup** at the end of the body, followed by the inline scripts.
7. **`index.html`:** a branded loading interstitial using the same real logo, styled blanket-7 backdrop and derived texture. It has animated stitches, a progress line, a manual fallback link and a two-second redirect to `option-b.html`. It is `noindex` and canonicalises to the main page.

## 5. Interactive components

### 5.1 Gallery

> **🚫 No fabricated product photos.** Only show blankets/throws the owner has actually made. Never pad the gallery with AI or placeholder products.

- Heading: **“My Blanket Gallery”**. Lead: “Sixteen real hand-knitted pieces, photographed on their own. Select a photo to see the full stitch detail.”
- Exactly **16 styled Gallery photos**: Set 1 blankets 1–6 in `images/sale-set-1/`, plus Set 2 ×10 in `images/sale-set-2/`.
- Known mapping: Set 1 Gallery = blankets 1–6; Set 2 = seventh baby, tenth throw ×2, ninth belly-time, eleventh throw ×3, crosshatch practice and Creeper blankets ×2. The last two are **Minecraft Creeper**, never “dog” or “sheep” in site copy unless the owner corrects that naming.
- Blanket 7 remains absent from the Gallery. Its supplied `images/sale-set-1/blanket-7-sale.jpg` remains for the existing background/metadata uses. The owner-approved `images/blanket-7-cream-room.jpg` presentation is used only in the hero showcase and Standard Range card.
- Filter bar: six filters — All / Pink / Blue / Yellow / Red / Neutral — bold black words, transparent buttons, pink underline on hover/active, no number badges. It uses the same `.toolbar` component as the header.
- Uniform gallery image display: `width:100%; height:auto; aspect-ratio:4/3; object-fit:cover`. Full uncropped photography opens in the lightbox.
- Captions are short, accurate and sit directly below the open image frame. “Expand photo” is a visible text link with a direct-image fallback, not another boxed card. Hover may zoom the contained image and sweep the shine; caption words stay unchanged.
- Filter JS toggles `aria-pressed`, filters by `data-tags`, and updates `#galleryCount` (“Showing N photos”).
- Photos use `loading="lazy" decoding="async"`; logo images are eager with explicit dimensions. The hero blanket-7 image is eager and uses the existing contained image treatment.

### 5.2 Lightbox

- Click/tap or Enter/Space on a gallery photo (they have `tabindex=0`, `role=button` and descriptive `aria-label`).
- Each Gallery caption has a visible “Expand photo” link; it opens the lightbox when JavaScript runs and otherwise opens the full image directly.
- Large responsive contain viewer, up to 1100px wide and 72vh high, preserving the full photograph. Light ivory background and pastel controls.
- Close with ×, backdrop click or Escape; previous/next buttons and ArrowLeft/ArrowRight; counter “Photo X of 16” for the full Gallery; caption and **“Enquire about this blanket”**.
- Focus returns to the opening photo; body scroll locks while open; `role="dialog" aria-modal="true"`.
- Enquire closes the lightbox, sets the Studio's “💗 Enquiring about: …” line and scrolls to `#order`.

### 5.3 Custom Blanket Studio — loved layout and behaviour

Inside `#order`, above the four step boxes:

- Size select (Section 7 prices) including Custom dimensions; Colour palette select (Blush & Soft Cream / Dusky Plum & Rose / Slate & Duck Egg / Meadow Moss / Honey Yellow / Minecraft Creeper); Gift presentation select (Folded & ribboned / Gift presentation box / Blanket only).
- Live aria-live totals: **Estimated total**, **50% deposit**, **Balance on photo sign-off**. Custom dimensions ⇒ total “To be confirmed”, deposit/balance “—”.
- **Email this custom order:** structured `mailto:marcyloublankets@gmail.com` with subject “Blanket enquiry — {size}” and a body listing blanket (if enquired from gallery), size, palette, presentation and money figures.
- **Copy order summary:** Clipboard API with textarea fallback, then toast **“Order summary copied to clipboard! ✨”**; honest fallback if copying fails.
- Styling may use pastel controls and open totals, but preserve the loved layout, labels, prices and all JavaScript behaviour. Controls have visible focus rings and ≥44–48px targets.

### 5.4 Delivery journey

Four numbered steps: 1 Consultation & Wool Sourcing · 2 100% Hand-Knitted (Bare Hands Only, No Needles) · 3 Gift Presentation & Ribboning · 4 Royal Mail Tracked 24/48 Dispatch. Use open steps with pastel circles and hairline separators, not dark cards.

## 6. SEO, structured data and accessibility

- **Meta:** description, canonical `https://marcylousblankets.co.uk/`, robots index,follow on the main page, Open Graph (website, en_GB, absolute blanket-7 image), Twitter `summary_large_image`, geo.region `GB`, geo.placename `United Kingdom`. The loading interstitial is `noindex` and canonicalises to `option-b.html`.
- **JSON-LD (`@graph`, one block):** truthful `CraftStore`, `ItemList` products (Baby & Pram £125.00, Cot & Belly-Time £172.50, Standard Throw £225.00, King Luxury Throw £320.00; GBP, PreOrder, NewCondition), eight matching FAQ entries and BreadcrumbList. No invented address, phone, coordinates, ratings or opening hours.
- **Accessibility:** skip link, semantic landmarks, descriptive alt text, labels tied to controls, `aria-pressed` filters, lightbox dialog semantics/focus return, visible `:focus-visible` rings, keyboard operability, ≥44px targets and reduced-motion support. Maintain AA contrast on the pastel surfaces.
- **Performance:** dependency-free CSS/JS, native lazy loading below the fold, eager logo, explicit dimensions/aspect ratios, Georgia/system fonts only, no webfont downloads and no autoplay media. The hero uses an honest placeholder rather than a product image.

## 7. Pricing data (two lists — do not mix them up)

**Range starting prices (`#range`):** Baby & Pram £115–£135 · Moses £105–£125 · Cot & Belly-Time £160–£185 · Prince & Princess £175–£200 · Standard £210–£240 · Queen £240–£270 · King £300–£340 · Christening £175–£200 · Baby Shower £175–£200 · His & Hers Duo from £230 · Custom Order quoted.

**Studio estimator (suggested selling prices, 50% deposit):** Baby & Pram £125 (£62.50) · Moses £115 (£57.50) · Cot & Belly-Time £172.50 (£86.25) · Prince & Princess £187.50 (£93.75) · Standard Throw £225 (£112.50) · Queen £255 (£127.50) · King £320 (£160) · Custom dimensions = quote by email. Balance due on photo sign-off before tracked dispatch. Pricing is the owner's domain; do not change it without her.

## 8. JavaScript modules (small, guarded, dependency-free)

All inline scripts must pass `node --check`:

1. **Filters + lightbox suite:** filter logic/count; lightbox open/close, previous/next and arrow keys, counter and enquiry hand-off.
2. **Scroll chrome:** progress bar width, header state, back-to-top show/hide and click.
3. **Menu scrollspy:** IntersectionObserver sets `.active` nav link.
4. **Custom Blanket Studio:** estimator calculations, email builder, copy-to-clipboard + toast and `window.setEstimatorBlanket()`.

There are deliberately **no scroll-reveal, pointer-tilt or cursor-glow modules**. Refined motion is CSS-only; do not reintroduce pointer-follow behaviour.

Local preview: `python3 -m http.server 8080 --directory /home/user/blankets --bind 0.0.0.0`; check both pages and all assets with HTTP 200.

## 9. Verification checklist — run before presenting anything

```text
[ ] Current pastel brief: no purple round borders, purple background treatments,
    dark rounded product cards or heavy boxed listings; open listings are present.
[ ] Shared toolbars: header-inner and filter-bar both use .toolbar with the same
    background, border, radius, padding, minimum height and shadow.
[ ] Real background: option-b.html and index.html reference the corrected styled
    blanket-7 sofa image and the pink-tinted translucent images/blanket-7-knit-texture.png;
    the hero has a visible faded photo treatment. No substitute product backdrop.
[ ] Motion: contained image zoom + lower-opacity moving photo shine + button shine +
    subtle entrance are present; reduced-motion rules neutralise them.
[ ] Blur count = 0 on option-b.html and index.html; no backdrop-filter.
[ ] Gallery = 16 figures; Range = 11 cards, all with photos; hero and Standard Range use
    the owner-approved blanket-7 cream-room image. Contact-strip preview boxes absent.
    Blanket 7 remains absent from the Gallery.
[ ] All 16 Gallery images match the supplied styled versions; the retained blanket-7
    background/metadata asset SHA-256 is 163b35372eb300e026353461be4cfd88df4b3db6e43b96beffa9fb454ac8aeae.
[ ] No filter-count spans; enquiry step boxes centred; logo multiply rule present.
[ ] All inline scripts pass node --check; JSON-LD parses; visible FAQ count = 8.
[ ] No duplicate IDs; all referenced local images exist and both pages/images serve 200.
[ ] Studio markup, prices and JavaScript behaviour are preserved.
[ ] SHA-256 recorded; saved-version checksums 00–17 pass.
[ ] Present the exact rendered file just edited and wait for owner approval before
    saving a new liked version.
```

## 10. Known failure modes

1. **Retired dark styling returns:** the old purple gradient, dark cards or heavy borders are not approved by the latest brief. Remove them rather than layering another dark override.
2. **Wrong blanket-7 asset or showcase:** the older bed photograph is not the requested top-right contact-sheet image. Verify the file hash and rendered background, and confirm blanket 7 is absent from the Gallery and appears only in the approved hero/Standard Range presentation and existing background/metadata uses.
3. **Texture substituted with a fake product:** only the committed crop derived from the real styled blanket-7 photograph is approved for the background texture.
4. **Preview-box clutter:** do not restore the removed contact-sheet preview boxes; the Gallery and Range are the product listings.
5. **Inconsistent toolbars:** header and filter must share `.toolbar`, including responsive padding.
6. **Motion too loud or inaccessible:** use contained, restrained shine/zoom/entrance animation and verify reduced-motion behaviour. Never use pointer-follow tilt or cursor glow.
7. **“Blur” that wasn't `blur(`:** translucent labels or excessive motion can make text soft. Use crisp labels and restrained motion; grep counts alone are not enough.
8. **Unapproved scope or fake content:** confirm the brief, snapshot first, and never invent products, claims or pricing.
9. **Image deliverable not visible in chat:** verify the JPEG and a direct image URL. A successful file presentation or HTTP 200 does not prove chat rendering; record the incident and use a direct GitHub image link when the viewer is unreliable.

## 11. Photo and artwork rules

- Saleable recreations must show exactly the same product; only setting/presentation may change.
- Use the supplied styled `-sale` versions for the live product images. The current audit mapping is: Set 1 base filenames map to their corresponding `-sale` sources; Set 2 maps `seventh-baby.jpg` → `seventh-baby-blanket-sale.jpg`, `ninth-belly-time.jpg` → `ninth-belly-time-blanket-sale.jpg`, `tenth-throw.jpg` → `tenth-throw-no-border-sale.jpg`, and remove other Set 2 `-sale` suffixes in the live filenames. Keep the corrected `blanket-7-sale.jpg` styled sofa asset for its existing background/metadata uses. Use the owner-approved cream-room presentation only in the hero and Standard Range, never in the Gallery.
- Logo: settled `logo-new-3d.jpg`; do not restore hand/logo variants. About retains real `packaging-still.jpg`; the Presentation chunky-yarn image is decorative only and is never a product listing. Never restore a missing workshop image or invent one.
- The derived knit texture is allowed only as a background texture. It must never be presented as another blanket or used to pad the gallery.

## 12. Handover — how another AI/designer should start

1. Read this guide, `bug-report-self.md`, `DESIGN-TOKENS.md` and `DESIGN-ETHICS.md`.
2. Open `option-b.html` (Design 2), `index.html` (loading interstitial), `policies.html` and `saved-versions/` (00–17). Work on Design 2 and its loading screen unless the owner says otherwise.
3. Snapshot before editing, make the current named brief, verify with Section 9, present the exact rendered result and a working preview link. Wait for her judgement before saving a liked version.
4. Keep the theme coherent: pastel pink/ivory, open listings, shared toolbars, real styled photography and derived texture, subtle moving shine, Georgia words, zero blur, preserved Studio and real content.

## 13. GitHub and rendered-preview handover

1. Commit and push only to **`arena/98786e44-blankets`** in this session. Repository: **https://github.com/Marcy-Lou/blankets**.
2. If the owner requests a GitHub Pages webpage, configure Pages from that same branch with source path `/`; do not switch to or push another branch for this session.
3. Confirm the API-returned Pages `html_url`, then request the hosted `index.html`, `option-b.html` and every referenced image. The loading screen's relative redirect must resolve under the project-site path.
4. Record the confirmed URL in `README.md` and present it only after it works. **A successful push is not proof of a Pages deployment.** If the GitHub integration returns a Pages permission error, tell the owner to reconnect GitHub in Arena with Pages/admin permission; never invent a URL.
5. Keep the owner's approval workflow separate from deployment: publishing a preview does not make it a liked/saved version. Save a liked version only after the owner approves it.

## Open owner copy questions (do not silently change)

- Confirm the tenth-throw colour wording: the supplied contact sheet shows grey/black/yellow, while some current HTML alt/caption text says blue/white.
- Confirm the final two product names: the contact sheet labels them “Dog Blanket”, while the site/guide currently uses “Minecraft Creeper”. Owner confirmation is needed before changing either.
