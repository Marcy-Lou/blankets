# AGENTS.md — READ THIS FIRST (any AI agent or contributor on Marcy-Lou's Blankets)

You are about to work on a small-business website. The owner (Marcy-Lou) is hands-on and protective of her brand and her makes. These instructions are **binding**. Read them, then read the linked docs, *before* you change anything.

## What this repo is
A static site for **Marcy-Lou's Blankets** — a UK home-based sole trader selling chunky blankets/throws that are **hand-knitted by hand** (no needles, no machines). The current live design is **Design 2 = `option-b.html`** (one file: HTML + CSS + JS). `index.html` is its branded loading interstitial; `policies.html` is a supporting page.

## Mandatory reading (in this order)
1. `website-build-guide.md` — the full build & maintenance standard. This is the source of truth.
2. `bug-report-self.md` — incident log + binding rules. Learn from past mistakes so you don't repeat them.
3. `DESIGN-TOKENS.md` — exact, copy-paste CSS values. Use these **verbatim**; never eyeball a colour.
4. `DESIGN-ETHICS.md` — the competency bar (bachelor's-level, bare minimum) and the synthesised design-ethics charter. **Read before editing.**
5. `README.md` — repo layout and how to preview locally.

## Competency bar — bachelor's level, bare minimum
Any AI or person editing this site must meet at least a **bachelor's-degree level of web design & development competency** (semantic HTML, modern CSS layout, responsive/mobile-first, WCAG 2.1/2.2 AA, dependency-free JS that passes `node --check`, git, and the ability to follow a written spec literally). If it can't, it should ask a human — not guess.

It must also work to the **bare minimum needed to satisfy the owner's current brief**. Usually that means only the named change, with no scope creep or unrequested features. When she explicitly grants full authority for a coordinated refinement, refine the named page and its loading screen as one coherent design brief; never invent products, copy claims, or unrelated features. Full detail and the ethics charter: [`DESIGN-ETHICS.md`](DESIGN-ETHICS.md).

## The rules that are NEVER optional
- **Never show a product the owner hasn't made.** Do **not** generate, fabricate, or use AI-created blanket/throw/workshop photos as if they were her work. If a real photo is missing, leave the slot empty or use a clearly-marked *"photo coming soon"* note — **never** a fake product. (This was done once by mistake; the owner rejected it outright.)
- **The word "bespoke" is banned.** Say *"Custom orders"*.
- **Exact signature pink** must appear identically on header = filter bar = about = footer. Copy the layered gradient from `DESIGN-TOKENS.md` word-for-word. Near-miss pinks are rejected.
- **Zero `blur(` anywhere** on Design 2 and the loading screen. No frosted/translucent blur. Use solid high-density label backgrounds so text stays crisp.
- **Use refined, consistent hover motion.** Subtle card lifts, contained photo zooms (about 3.5% for gallery/range/hero), polished action affordances and soft shadows are the current standard. Keep motion restrained; no pointer-follow tilt, scroll reveals or cursor glow. Honour `prefers-reduced-motion`; the full-photo lightbox may remain still for inspection.
- **Owner approval and explicit refinement briefs.** "Maybe change X" is *not* approval. A design she loves is frozen until she explicitly says to change it; her 2026-12-29 full-authority refinement request authorises coordinated changes within Design 2 and `index.html`.
- **Present the rendered file** — the exact one you edited, not code and not a look-alike.
- **Verify before claiming done** using the Section 9 checklist in the guide: `blur(` count = 0 on both pages, gallery count correct, range count correct, JSON-LD parses, all JS passes `node --check`, pages and images serve `200`.
- **Snapshot before editing** (`saved-versions/` + `CHECKSUMS.txt`); save a new liked version only after she loves it.

## Current state (as of the latest commit)
- Gallery shows **17 real sales photos** (full Set 1 ×7 + Set 2 ×10). Use the actual repo paths: most Set 1/Set 2 files use base names; `blanket-7-sale.jpg` is the exception. Never fabricate; if a product photo is ever missing, leave the slot empty or mark "photo coming soon".
- About uses `images/packaging-still.jpg` (a real photo). Every other image is a real photo the owner provided.
- **Saved versions** live in `saved-versions/`: `00` pre-standardisation, `01` frozen-loved, `02` standardised, `03` canonical liked Design 2 reference, `04` Design 1/A, `05` pre-merge restore point, `06` pre-editorial-reset restore point, and **`07` = pre-premium-refinement restore points for Design 2 and the loading screen**. The live working files are `option-b.html` and the branded `index.html` interstitial; the premium refinement is pending owner review. The current page uses a knitted-pink surface and a softly faded real blanket-7 backdrop.
- Branch you are on: **`arena/98786e44-blankets`**. Push only to this branch.

## Workflow
1. Read the docs above.
2. Snapshot `option-b.html` and, when changing it, `index.html` into `saved-versions/`; update `CHECKSUMS.txt` with their SHA-256 values.
3. Make the **current named brief**. Prefer a clean, coherent stylesheet over stacking override layers; always verify the *last* winning rule and check that the approved knit texture, faded blanket-7 backdrop and refined hover rules survive.
4. Verify with the Section 9 checklist. Serve locally: `python3 -m http.server 8080`, then `curl -s -o /dev/null -w '%{http_code}' http://localhost:8080/option-b.html` → should be `200`.
5. Present the rendered `option-b.html` and a working preview link.
6. Commit to this branch and push: `git push origin arena/98786e44-blankets`. Open a PR to `main` **only** when the owner asks.

## Facts that never change without the owner saying so
Contact email everywhere: **marcyloublankets@gmail.com**. Prices in GBP. Launch year **2027**. Delivery: Royal Mail tracked, UK-wide. Language: plain English, no jargon. Font: **Georgia** throughout. Emoji icons are liked in headings/steps.
