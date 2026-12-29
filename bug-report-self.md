# Bug Report & Self — Incident Log + Binding Checklist

This file backs up `website-build-guide.md` with the live incident log and the rules that are **binding** on every edit. Read both before touching the site.

## Binding rules (don't bend these)
1. **Owner approves every change.** “Maybe” is not a go-ahead. A design she loves is frozen until she explicitly authorises a change; her current full-authority brief authorises the named pastel refinement.
2. **Smallest coherent scope.** Usually make only the named change. An explicit full-authority request may coordinate the named page and loading screen; never add unrelated features or fabricated content.
3. **“The same” is never guessed.** Ask one short question and wait.
4. **Present the rendered file**, the exact one edited — never code, never a look-alike.
5. **Verify the applied result** (inspect the winning CSS, run checks, curl the pages and inspect rendered suspects).
6. **Protect the current foundations** — pastel/open listings, shared toolbars, zero-blur, real-photo ethics, the corrected blanket-7 asset/texture, Studio behaviour and reduced-motion behaviour. Do not revert to the retired dark/static treatment.
7. **Snapshot before edit, save after she loves it** (`saved-versions/` + `CHECKSUMS.txt`). Restore points are not liked versions.
8. **When wrong, revert first**, apologise, fix — don't stack unverified changes.
9. **Never show a product the owner hasn't made.** No AI-generated or fabricated blanket/throw/workshop photos presented as her work. Missing photo = empty slot or honest “coming soon”, never a fake. A texture derived from an owner-supplied real photograph is allowed only as a background texture.
10. **A push is not a preview.** Verify the actual GitHub Pages URL and hosted assets before sending a webpage link. If Pages cannot be administered by the connected integration, ask the owner to reconnect GitHub in Arena; never invent a URL.

## Protected fingerprint (current owner-requested direction)
- **Pastel/open design:** ivory/blush/pastel-pink surfaces, pink borders/controls, no purple round borders, no purple background treatments, no dark rounded product cards and no heavy box around every listing. Header and gallery filter share `.toolbar` with identical responsive styling.
- **Real blanket-7 backdrop and texture:** `images/sale-set-1/blanket-7-sale.jpg` is the supplied styled sofa photograph from the top right of the first contact sheet (SHA-256 `163b35372eb300e026353461be4cfd88df4b3db6e43b96beffa9fb454ac8aeae`). `images/blanket-7-knit-texture.png` is a pink-tinted, 180×180 RGBA knit crop derived from that same real photograph (alpha `107/255`), used beneath the lighter `.48`–`.68` body veil. These existing hero/background/metadata uses remain unchanged, but blanket 7 is absent from Gallery and Range. No other product photo may become a page backdrop.
- **Refined motion:** subtle hero entrance, contained gallery/range/hero/Presentation/About image zoom, lower-opacity moving white/pink photo shine (white `.42`, pink `.22`) and button shine (white `.42`). No pointer-follow tilt, scroll reveals or cursor glow. `prefers-reduced-motion` disables animation, hides shine and neutralises transforms; the lightbox photo may remain still for inspection.
- **Zero `blur(`** anywhere on Design 2 and the loading screen. Gallery = 16 figures; Range = 11 cards, including the Standard **“Photo coming soon”** slot. The contact-sheet preview boxes are removed. No `filter-count` spans. Enquiry step boxes centred. Logo `mix-blend-mode:multiply`.
- `index.html` is the pastel branded loading interstitial, with a two-second redirect and manual fallback link.

## Incident log
| # | Date | Symptom | Root cause | Resolution |
|---|------|---------|------------|------------|
| 00 | 2026-12-29 | Site missing from repo — only README present | Prior build not committed / lost | Reconstructed Design 2 from the supplied guide/assets; live as `index.html` redirect. |
| 01 | 2026-12-29 | 3 gallery photos + workshop still absent | Only 14 of 17 Set-2 photos supplied | Four AI placeholder products were wrongly generated and rejected. Removed all fakes; restored real `packaging-still.jpg` and real range mapping. Added the never-fabricate rule. |
| 02 | 2026-12-29 | Gallery at 14, 3 slots empty | Owner supplied 17 real sales images + 2 contact sheets | Integrated all 17 real photos into Gallery/Range. Contact sheets were later recognised as unnecessary preview boxes and removed in incident 06. |
| 03 | 2026-12-29 | Live Design 2 differed from canonical version 03 | Prose rebuild did not reproduce version 03 exactly | Owner selected a merge; saved `05` before editing. Studio behaviour was preserved. |
| 04 | 2026-12-29 | Update felt too subtle; photographic backdrop and picture hover effects were disliked | Owner requested a visual reset | Saved `06`; at that time removed the backdrop and all picture motion, introducing a static editorial layout. This was later superseded by the owner's explicit requests below. |
| 05 | 2026-12-29 | Static reset removed interaction the owner wanted improved; loading screen and plain surfaces felt unfinished | Owner requested better hover effects, knit-textured panels, a faded blanket-7 backdrop and a designed loading page | Saved `07`; added restrained motion, panels, backdrop and loading screen. Owner then requested a lighter pastel/open-direction refinement. |
| 06 | 2026-12-29 | Dark rounded boxes, too many bounding boxes, inconsistent toolbars, insufficient animation/shine, wrong blanket-7 photo and missing visible photo texture | Previous refinement preserved heavy cards/dark framing and used the older bed image; contact-sheet previews remained | Saved `08` before editing. Replaced only the mismatched blanket-7 asset with the supplied styled sofa image; audited all 17 product images; derived a real-photo knit texture; removed contact-sheet previews; rebuilt the stylesheet around open pastel listings, one shared toolbar, entrance/zoom/moving-shine motion and a pastel loading screen. Studio markup, prices and JavaScript remain unchanged. Awaiting owner review before saving a liked version. |
| 07 | 2026-12-29 | Owner reported the background still lacked a visible transparent pink blanket texture and the shine was too strong | The derived texture read pale grey/white and the pastel veil hid it; shine highlights were too bright | Saved restore point `09` (not a liked version). Replaced the live texture with a pink-tinted 180×180 RGBA crop derived from the supplied blanket-7 photograph, lightened the body veil to `.48`–`.68`, and reduced button/photo shine opacity while preserving motion and reduced-motion behaviour. Studio markup, prices and JavaScript remain unchanged. Awaiting owner review before saving a liked version. |
| 08 | 2026-12-29 | Owner identified the pink-and-lemon throw as the wrong version and asked to take it out of the website | Blanket 7 appeared in the Gallery and the Standard Range card | Saved restore point `10` (not a liked version). At the owner's confirmed scope, removed the Gallery listing and replaced the Range photo with **“Photo coming soon”**; hero, backgrounds and metadata were not changed. Gallery now has 16 photos; pricing and Studio remain unchanged. Awaiting owner review before saving a liked version. |

## Open items for the owner
- Review the current pastel/open listing direction, pink-tinted background texture, subtler moving shine, hero backdrop, loading screen and the Gallery/Range listing removal; version `10` is the revert point immediately before that removal. Save a new liked version only after her approval.
- GitHub Pages enablement is pending the connected integration's Pages/admin permission. Reconnect GitHub in Arena if needed, then configure and verify the project-site URL from `arena/98786e44-blankets`; do not treat the push alone as a live preview.
- Confirm whether the two-second loading redirect feels right; it has a manual fallback link.
- Confirm domain/CraftStore facts (home-based sole trader; no invented address/phone/ratings).
- Confirm the tenth-throw wording: the supplied contact sheet shows grey/black/yellow, while some current HTML alt/caption text says blue/white. Product copy has not been silently changed.
- Confirm the final two product names: the contact sheet labels them “Dog Blanket”, while the site/guide currently uses “Minecraft Creeper”. Owner confirmation is needed before changing either.
