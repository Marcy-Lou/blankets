# Marcy-Lou's Blankets

Hand-knitted chunky blankets & throws, made by bare hands in the UK. This repository holds the website.

**👋 Any AI agent or contributor:** start with [`AGENTS.md`](AGENTS.md) — it points to the full standards and the rules that are never optional (including: never show a product the owner hasn't made).

## Live site
- Root: `index.html` (redirects to the current design)
- Current design (Design 2): **`option-b.html`**
- Policies: `policies.html`

## Project layout
```
index.html            # live root — redirects to option-b.html
option-b.html         # Design 2 — the working site (single file: HTML + CSS + JS)
policies.html         # delivery / returns / care / baby-safety
images/               # logo, packaging still, and the two real contact sheets (no workshop-still.jpg)
images/sale-set-1/    # gallery Set 1 (×7; blanket-7-sale.jpg also appears in the hero/content, never as the page backdrop)
images/sale-set-2/    # gallery Set 2 (×10)
saved-versions/       # revert points 00–06, including 03 canonical earlier Design 2 and 06 pre-editorial-reset + CHECKSUMS.txt
website-build-guide.md# Full build & maintenance guide (read before editing)
bug-report-self.md    # Incident log + binding rules
DESIGN-ETHICS.md     # Competency bar (bachelor's-level, bare minimum) + design-ethics charter (Rams, Norman, Nielsen, Papanek, Monteiro, Harris…)
```

## How to work on it
1. Read `website-build-guide.md` and `bug-report-self.md` first.
2. Snapshot `option-b.html` into `saved-versions/` and record its SHA-256 in `CHECKSUMS.txt` before editing.
3. Make the one named change. Verify against the Section 9 checklist in the guide.
4. Present the **rendered** file and a working preview link. Save a new liked version only after approval.

## Local preview
```
python3 -m http.server 8080
# then open http://localhost:8080/option-b.html
```

## Notes
- **Only real, supplied photos are shown.** The gallery displays all **17 real sales photos** (Set 1 ×7 + Set 2 ×10). Never add AI-generated or fabricated product photos — leave gaps or mark "photo coming soon" instead.
- The page uses a **CSS-only ivory/blush stitch-textured background**, not a photographic backdrop. All pictures are static on hover; the Custom Blanket Studio remains available for live estimates and email enquiries.
- Contact: marcyloublankets@gmail.com · UK delivery via Royal Mail tracked · Prices in GBP · Launch year 2027.
