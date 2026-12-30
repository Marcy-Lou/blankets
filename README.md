# Marcy-Lou's Blankets

Hand-knitted chunky blankets & throws, made by bare hands in the UK. This repository holds the website.

**👋 Any AI agent or contributor:** start with [`AGENTS.md`](AGENTS.md), then read the build guide, incident log and current design tokens.

## Live site
- Root: `index.html` — branded loading interstitial redirecting to the current design.
- Current design (Design 2): **`option-b.html`**.
- Policies: `policies.html`.

## Project layout
```
index.html            # pastel loading interstitial — redirects to option-b.html
option-b.html         # Design 2 — working site (HTML + CSS + JS)
policies.html         # delivery / returns / care / baby-safety
images/               # real logo, packaging still and the corrected blanket-7 knit texture
images/sale-set-1/    # supplied Set 1 photos; blanket-7-sale.jpg remains for background/metadata
images/sale-set-2/    # gallery Set 2 (×10)
saved-versions/       # revert points 00–16 + CHECKSUMS.txt; 07–16 are restore points, not liked versions
website-build-guide.md# full current build and maintenance guide
bug-report-self.md    # incident log and binding rules
DESIGN-TOKENS.md      # current pastel values and component rules
DESIGN-ETHICS.md      # competency bar and design-ethics charter
```

## Current design direction
The latest owner brief is a **pastel-pink, Apple-esque shopping experience**: ivory/blush surfaces, open listings rather than heavy boxes, one shared toolbar treatment, subtle entrance/hover motion and a restrained moving white/pink shine. Dark purple backgrounds, purple round borders and dark rounded product cards are retired.

The main page and loading screen use the **corrected supplied styled blanket-7 sofa photograph** and a small, pink-tinted translucent knit texture derived from that same real photograph beneath a light pastel veil. The unnecessary contact-sheet preview boxes have been removed; products remain in the Gallery and Range listings.

## How to work on it
1. Read `website-build-guide.md`, `bug-report-self.md` and `DESIGN-TOKENS.md` first.
2. Snapshot `option-b.html` and, when changing it, `index.html` into `saved-versions/`; record SHA-256 values in `CHECKSUMS.txt`.
3. Make the current named brief. Verify against the Section 9 checklist in the guide.
4. Present the **rendered** file and a working preview link. Save a new liked version only after approval.

## GitHub and rendered preview
- Repository: **https://github.com/Marcy-Lou/blankets**.
- Work is committed and pushed only to **`arena/98786e44-blankets`** in this session; do not switch or push another branch.
- To publish a GitHub Pages preview, configure Pages with source branch `arena/98786e44-blankets` and root path `/`, then verify the actual hosted `index.html`, `option-b.html` and images. A successful `git push` alone does **not** prove that Pages is live.
- The expected project-site URL is determined by GitHub after Pages is enabled; record the API-confirmed URL here before sharing it. If the connected integration cannot administer Pages, reconnect GitHub in Arena with Pages/admin permission rather than inventing a link.

## Local preview
```
python3 -m http.server 8080 --directory /home/user/blankets --bind 0.0.0.0
# open http://localhost:8080/option-b.html
# loading screen: http://localhost:8080/index.html
```

## Notes
- **Real supplied photos and the owner-approved blanket-7 presentation:** the Gallery displays **16 real sales photos** (Set 1 ×6 + Set 2 ×10). The owner-approved cream-room presentation based on the supplied blanket-7 photograph appears in the hero and Standard Range card; blanket 7 remains absent from the Gallery. Never add new fabricated product photos. The derived background texture is not a product listing. Gallery photos have visible “Expand photo” controls with direct-image fallback.
- The Presentation section uses the owner-requested decorative chunky-pink-yarn-in-a-wicker-basket image (`images/pink-chunky-yarn-wicker-basket.jpg`), not a product listing; About retains `images/packaging-still.jpg`.
- All 17 supplied product images were audited against the styled `-sale` versions. Blanket 7 was the only mismatch; its supplied styled image remains for background/metadata uses, and the approved cream-room presentation is limited to the hero and Standard Range.
- `index.html` has animated stitches, a progress line and a manual link to the site. It redirects after two seconds and respects reduced-motion preferences.
- The Custom Blanket Studio remains available for live estimates and email enquiries.
- Contact: marcyloublankets@gmail.com · UK delivery via Royal Mail tracked · Prices in GBP · Launch year 2027.
