# AGENTS.md — READ THIS FIRST (any AI agent or contributor on Marcy-Lou's Blankets)

You are working on a small-business website owned by Marcy-Lou. She is hands-on and protective of her brand and her makes. These instructions are binding; read them and the linked documents before editing.

## What this repo is
A static site for **Marcy-Lou's Blankets** — a UK home-based sole trader selling chunky blankets/throws that are **hand-knitted by hand** (no needles, no machines). The current live design is **Design 2 = `option-b.html`** (HTML + CSS + JS). `index.html` is its branded loading interstitial; `policies.html` is a supporting page.

## Mandatory reading (in this order)
1. `website-build-guide.md` — the full build and maintenance standard.
2. `bug-report-self.md` — incident log and binding rules.
3. `DESIGN-TOKENS.md` — current CSS values and the owner-requested pastel direction.
4. `DESIGN-ETHICS.md` — the competency bar and design-ethics charter.
5. `README.md` — repository layout and preview instructions.

## Competency bar — bachelor's level, smallest coherent scope
Any AI or person editing this site must meet at least a **bachelor's-degree level of web design and development competency**: semantic HTML, modern responsive CSS, WCAG 2.1/2.2 AA habits, dependency-free JavaScript that passes `node --check`, git, and literal verification of a written specification. If it cannot do that, it should ask a human rather than guess.

Work to the **smallest coherent scope that satisfies the current brief**. Usually that is one named change. An explicit full-authority refinement brief may authorise coordinated changes to the named page and loading screen, but never invent products, claims, prices or unrelated features. A tentative “maybe” is not approval.

## The rules that are NEVER optional
- **Never show a product the owner has not made.** Do not generate, fabricate or use AI-created blanket/throw/workshop photos as her work. Missing real photography requires an empty slot or an honest “photo coming soon”; never a fake product. A texture derived from an owner-supplied real photograph is allowed only as a background texture, not as a new product listing. The sole narrow exception is the owner-approved blanket-7 cream-room presentation edit based on the supplied photograph, used only in the hero and Standard Range; it is not a new product design or Gallery listing.
- **The word “bespoke” is banned.** Say **“Custom orders”**.
- **Current pastel direction:** use ivory and pastel pink surfaces, pink borders and pink controls. Do not restore dark purple backgrounds, purple round borders, dark rounded product cards or heavy boxed listings. The latest owner brief supersedes the earlier dark signature-pink treatment.
- **Open, elegant listings:** use whitespace and hairline separators rather than a box around every product/step. Keep the shared `.toolbar` treatment identical on the header and gallery filter bar.
- **Refined motion:** include a subtle entrance, contained photo zoom and a restrained, lower-opacity white/pink shine on photography and buttons. Keep it classy and restrained; no pointer-follow tilt, cursor glow or scroll-reveal modules. Honour `prefers-reduced-motion`.
- **Zero `blur(`** anywhere on Design 2 or the loading screen. No frosted/translucent blur. Use solid or high-density label backgrounds where needed for readability.
- **Real-photo backdrop:** use the corrected, supplied styled blanket-7 sofa photograph and its pink-tinted, translucent derived knit texture beneath a light pastel veil (body veil `.48`–`.68`). Do not substitute the older bed photograph or another product image.
- **Present the rendered file** — the exact file edited, not code and not a look-alike.
- **Verify before claiming done:** HTML/CSS/JS checks, gallery = 16, range = 11 cards (all with photos), hero showcase uses the owner-approved blanket-7 cream-room image, JSON-LD parses, all local assets exist and serve 200, saved-version checksums pass, visible Gallery Expand controls and direct-image fallback work, and the Studio behaviour is preserved.
- **Snapshot before editing** (`saved-versions/` + `CHECKSUMS.txt`); save a new liked version only after she loves it.

## Current state
- Gallery shows **16 real sales photos**; Range shows **11 size/category cards**, all with photos. The owner-approved blanket-7 cream-room presentation (`images/blanket-7-cream-room.jpg`) appears in the hero and Standard Range card; blanket 7 remains absent from the Gallery. Its supplied styled image remains in the existing background/metadata uses. All 17 supplied product images were audited against the styled `-sale` versions. The corrected blanket-7 file is the sofa image from the top right of the first contact sheet, SHA-256 `163b35372eb300e026353461be4cfd88df4b3db6e43b96beffa9fb454ac8aeae`.
- The unnecessary contact-sheet preview boxes have been removed. Products remain in the Gallery and Range listings.
- Presentation uses the owner-requested decorative chunky-pink-yarn-in-a-wicker-basket image (`images/pink-chunky-yarn-wicker-basket.jpg`), not a product listing; About retains `images/packaging-still.jpg`.
- `index.html` is a pastel loading interstitial with animated stitches, a progress line and a manual fallback link; it redirects to `option-b.html` after two seconds.
- Saved versions are `00`–`16`. Version `03` remains the canonical earlier liked Studio reference. Versions `07`–`16` are pre-refinement restore points, **not liked versions**. The current pastel refinement is pending owner review.
- Branch: **`arena/98786e44-blankets`**. Push only to this branch.

## Workflow
1. Read the documents above.
2. Snapshot `option-b.html` and, when changing it, `index.html` into `saved-versions/`; record their SHA-256 values in `CHECKSUMS.txt`.
3. Make the current named brief. Prefer a clean, coherent stylesheet; verify the last winning rule and ensure no retired dark-card/static-picture rule survives.
4. Verify with the guide's checklist. Serve locally with `python3 -m http.server 8080 --directory /home/user/blankets --bind 0.0.0.0`; both pages and images should return `200`.
5. Present the rendered `option-b.html` and a working preview link; mention the loading screen too.
6. Commit to this branch and push: `git push origin arena/98786e44-blankets`. Open a PR to `main` only when the owner asks.
7. **A push is not a rendered preview.** If the owner asks for a GitHub Pages link, enable/verify Pages from this same branch and check the actual hosted page and assets. Never invent a URL. If the connected integration cannot administer Pages, tell the owner that the GitHub connection in Arena needs to be reconnected with Pages/admin permission.

## Facts that never change without the owner saying so
Contact email: **marcyloublankets@gmail.com**. Prices in GBP. Launch year **2027**. Delivery: Royal Mail tracked, UK-wide. Plain English, no jargon. Font: **Georgia** throughout. Emoji icons are liked in headings/steps. Preserve the Custom Blanket Studio layout and behaviour unless she explicitly names a change.
