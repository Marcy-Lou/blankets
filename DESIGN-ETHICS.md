# DESIGN-ETHICS.md — Competency bar & design-ethics charter

This document is **binding** for any AI or human contributor to Marcy-Lou's Blankets. It sets (a) the minimum competence an editor must have, and (b) the design ethics the work must embody. It is referenced by `AGENTS.md` and `website-build-guide.md`.

---

## 1. The competency bar — bachelor's degree, bare minimum

Any AI or person editing this site must operate at **at least the level of a bachelor's-degree graduate in web design & development** (UK QCF Level 6 / US baccalaureate). Concretely, before writing a line they must be able to:

- Author **semantic, valid HTML5** — `header/main/nav/section/figure/footer`, labelled form controls (`<label for>`), descriptive `alt` text (never "image of…").
- Use **modern CSS** correctly — flexbox & grid, relative units, `clamp()`, media queries, and `prefers-reduced-motion`.
- Build **responsive, mobile-first** layouts that hold up from ~320px to wide desktop.
- Meet **WCAG 2.1/2.2 AA** unaided — contrast, visible `:focus-visible`, keyboard operability, tap targets ≥44px, reduced-motion.
- Write **small, dependency-free vanilla JS** that passes `node --check`; no frameworks, no CDNs.
- Use **git** confidently — branch, commit, push, and perform a revert from `saved-versions/`.
- **Follow a written spec literally** — copy exact values (colours, gradients, sizes) from `DESIGN-TOKENS.md` rather than eyeballing; then verify against the checklist.

If a contributor cannot do all of the above, it is **below the bar** — it should ask a human, not guess.

### "Bare minimum" working rule
Do the smallest coherent change that satisfies the owner's current brief. Usually that is only the named change, with no scope creep or unrequested features. An explicit full-authority refinement brief may authorise coordinated changes to the named page and loading screen; a tentative "maybe" is **not** a brief. Never invent products, claims or unrelated features.

---

## 2. Design ethics — synthesised from leading practitioners

The values below are non-negotiable. Each is attributed to a recognised source so the standard is auditable and can be defended.

| # | Principle | Source | What it means on THIS site |
|---|-----------|--------|---------------------------|
| 1 | **Honesty** — good design is honest; it never makes a product seem more than it is | Dieter Rams, *10 Principles of Good Design*; Victor Papanek, *Design for the Real World* | Never show a blanket the owner hasn't made. **No AI/fake product photos.** Prices, lead times and "hand-knitted by hand" claims are literally true. |
| 2 | **Restraint — "less but better"** | Dieter Rams; Jony Ive (Apple HIG: clarity, deference, depth); Ethan Marcotte (responsive, lightweight) | Ivory/pastel-pink surfaces, open listings, shared toolbars, the real styled blanket-7 backdrop and its pink-tinted translucent derived knit texture, plus restrained entrance/hover motion and lower-opacity moving shine. **Zero `blur(`.** No dark purple boxes, pointer-follow tilt or decoration that doesn't serve. |
| 3 | **User-centred & usable** | Don Norman, *Design of Everyday Things* (affordances, mental models); Jakob Nielsen (10 usability heuristics); Steve Krug, *Don't Make Me Think* | Clear nav, visible system status (scroll progress, scrollspy), recognition over recall, obvious CTAs. |
| 4 | **Accessibility & inclusion** | Laura Kalbag, *Accessibility for Everyone*; Tatiana Mac (inclusive design); Eric Meyer & Sara Wachter-Boettcher, *Design for Real Life*; WCAG | AA contrast, keyboard + screen-reader support, honour reduced-motion, design for stress cases, never exclude. |
| 5 | **Humane — no dark patterns** | Tristan Harris / Center for Humane Technology ("Time Well Spent"); Cennydd Bowles, *Ethics for Designers* | No fake scarcity, no manipulative defaults, no trap CTAs. The "enquire" flow is honest and easy to leave. Respect the visitor's attention. |
| 6 | **Ethical responsibility to the client** | Mike Monteiro, *Design is a Job*; *You're My Favourite Client* | The owner decides; we advise. Protect her business, her customers, and their data. Flag anything that could harm her. |
| 7 | **Craft & care** | Frank Chimero, *The Shape of Design*; the maker's own hand-knit ethos | Treat the work with the patience of a hand-knitted blanket — consistency, tidiness, no rushed corners. |
| 8 | **Consistency via a system** | Brad Frost, *Atomic Design*; this repo's `DESIGN-TOKENS.md` | Every colour, button, border and underline comes from the tokens. No one-off values. |
| 9 | **Sustainable & performant** | Dieter Rams (long-lasting); web-performance practice | Small payload, no frameworks, lazy-load below the fold, system/Georgia fonts only. |

---

## 3. How the ethics show up in this site (non-exhaustive)

- **Honesty:** gallery = only real makes; product photographs appear in honest content frames and the supplied styled real blanket 7 remains the faded page backdrop/texture source. The owner-approved blanket-7 cream-room presentation is based on that supplied photograph, preserves the product, and is used only in the hero and Standard Range; it is not a new product design or a fake Gallery listing. Never use a fake product; copy says "hand-knitted by hand", never "bespoke".
- **Decorative artwork:** the Presentation yarn-basket image is decorative only and is not represented as a blanket or owner-made product; the About section retains the supplied packaging photograph.
- **Restraint:** pastel pink/ivory surfaces, open listings, identical header/filter toolbars, zero `blur(`, the real blanket-7 backdrop and pink-tinted translucent derived texture, and refined reduced-motion-safe entrance/hover/lower-opacity-shine interactions. The latest owner brief supersedes the earlier dark signature-pink treatment.
- **Usability:** skip link, scrollspy nav, scroll-progress bar, back-to-top, lightbox with keyboard + focus return.
- **Accessibility:** semantic landmarks, labelled controls, `aria-pressed` filters, `role="dialog"` lightbox, visible focus rings, reduced-motion.
- **Humane:** the Custom Blanket Studio's email/copy actions are transparent; no pressure tactics; deposit/balance wording is truthful.
- **Responsibility:** contact is `mailto:` only — no analytics, no cookies, no data capture beyond what the owner reads in her inbox.
- **Care & consistency:** all visual values from `DESIGN-TOKENS.md`; the liked Studio layout is frozen unless she approves a change.

---

## 4. Enforcement

The Section 9 verification checklist in `website-build-guide.md` is the pass/fail gate. A change that violates any principle above — a fabricated product photo, a new `blur(`, a dark pattern, an accessibility regression — is **rejected regardless of how it looks**. When wrong, revert first, apologise briefly, and fix.

**Honest handover:** a committed/pushed file is not automatically a rendered website. Only present a GitHub Pages or other hosted preview after verifying the actual URL and its assets. Publishing a preview does not replace the owner's approval or the liked-version workflow.
