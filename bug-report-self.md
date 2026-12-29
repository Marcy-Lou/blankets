# Bug Report & Self — Incident Log + Binding Checklist

This file backs up `website-build-guide.md` with the live incident log and the rules that are **binding** on every edit. Read both before touching the site.

## Binding rules (don't bend these)
1. **Owner approves every change.** "Maybe" is not a go-ahead. A design she loves is frozen until she says "change it to X".
2. **Follow the current brief at the smallest coherent scope.** Usually make only the named change. An explicit full-authority refinement request authorises coordinated changes within the named page/loading screen; never add unrelated features or fabricated content.
3. **"The same" is never guessed.** Ask one short question and wait.
4. **Present the rendered file**, the exact one edited — never code, never a look-alike.
5. **Verify the applied result** (grep the real rule, curl the page, inspect rendered suspects).
6. **Protect loved foundations** — verify the exact signature-pink fingerprint, zero-blur, real-photo ethics and refined-motion behaviour before/after. The owner has now explicitly approved a softly faded real blanket-7 backdrop and better hover effects; do not revert them to the earlier static/CSS-only treatment.
7. **Snapshot before edit, save after she loves it** (`saved-versions/` + `CHECKSUMS.txt`).
8. **When wrong, revert first**, apologise, fix — don't stack changes.
9. **Never show a product the owner hasn't made.** No AI-generated or fabricated blanket/throw/workshop photos presented as her work. Missing photo = empty slot or honest "coming soon", never a fake.

## Protected fingerprint (current owner-approved direction)
- **Knitted-pink surface + faded real blanket 7:** `option-b.html` uses `--knit-texture` on the body/inner panels and `images/sale-set-1/blanket-7-sale.jpg` beneath an ivory/blush veil. This replaces the earlier rejected backdrop by explicit owner instruction; no other product photo may become a page backdrop.
- **Refined hover motion:** subtle card lifts, contained gallery/range/hero photo zooms, gentle contact/About/Presentation zooms and polished controls. No pointer-follow tilt, scroll reveals or cursor glow. `prefers-reduced-motion` neutralises animation/transforms; the lightbox photo may remain still for inspection.
- Signature pink layers: header = filter bar = about = footer (`.sig-pink` class, copied word-for-word).
- Zero `blur(` anywhere on Design 2 and the loading screen. Gallery = 17 figures; Range = 11 figures. No `filter-count` spans. Enquiry step boxes centred. Logo `mix-blend-mode:multiply`.
- `index.html` is the branded loading interstitial, with a two-second redirect and manual fallback link.

## Incident log
| # | Date | Symptom | Root cause | Fix |
|---|------|---------|-----------|-----|
| 00 | 2026-12-29 | Site missing from repo — only README present | Prior build not committed / lost | Reconstructed Design 2 (`option-b.html`) from `website-build-guide.md` and supplied assets; live as `index.html` redirect |
| 01 | 2026-12-29 | 3 gallery photos + workshop still absent | Only 14 of 17 Set-2 photos supplied | FIRST wrongly generated **AI placeholder products**; owner rejected. **FIXED:** removed all 4 fakes, gallery showed 14 real makes, About used real `packaging-still.jpg`, range `Baby & Pram` re-mapped. Added binding rule #9 (never fabricate products). |
| 02 | 2026-12-29 | Gallery at 14, 3 slots empty | Owner supplied 17 real sales images + 2 contact sheets | **FIXED:** integrated all 17 real photos into the gallery (Set 1 ×7 + Set 2 ×10) and range; the background uses `images/sale-set-1/blanket-7-sale.jpg`; placed the 2 contact sheets in Collection as a "full range" preview. Gallery now 17, zero fakes. |
| 03 | 2026-12-29 | Live Design 2 differed from canonical version 03 | The prose rebuild did not reproduce version 03 exactly | Owner chose **merge**: kept the current content and added a controlled CSS layer toward 03's final visual language. Saved `05` as the pre-merge restore point; protected pink, background throw and Studio behaviour were verified unchanged. |
| 04 | 2026-12-29 | Update felt too subtle; photographic backdrop and picture hover effects were disliked | Owner requested a real visual reset | **FIXED at that time:** saved `06` before editing; removed the photographic backdrop and all picture hover/tilt/reveal/cursor-glow behaviour; introduced a static editorial layout with CSS stitch texture and real-photo content frames. Studio content and prices remained unchanged. |
| 05 | 2026-12-29 | The static reset removed interaction the owner wanted improved; the loading screen and plain surfaces also felt unfinished | Owner explicitly authorised a premium refinement and requested better hover effects, knitted-pink box backgrounds, a faded real blanket-7 main-page backdrop and a more designed loading page | **IN PROGRESS:** saved `07` restore points before editing; added restrained card/photo hover motion, knit-textured panels, the approved faded blanket-7 backdrop and a branded loading interstitial. Studio layout, behaviour, real-photo counts and prices remain unchanged. Awaiting owner review before saving a liked version. |

## Open items for the owner
- Confirm domain/CraftStore facts (home-based sole trader; no invented address/phone/ratings).
- Review the branded two-second loading interstitial and confirm whether its timing feels right; it already redirects to `option-b.html` with a manual fallback link.
- Review the premium refinement (knitted-pink panels, faded blanket-7 backdrop, refined hover motion and branded loading screen); version `07` is the full pre-refinement revert point. Save a new liked version only after her approval.
- Confirm the tenth-throw wording: the supplied photo shows grey/black/yellow, while the current HTML alt/caption says blue/white. Product copy was not changed during the design reset.
- Confirm the final two product names: the contact sheet labels them "Dog Blanket", while the site/guide currently use "Minecraft Creeper". Owner confirmation is needed before changing either.
