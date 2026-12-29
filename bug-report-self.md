# Bug Report & Self — Incident Log + Binding Checklist

This file backs up `website-build-guide.md` with the live incident log and the rules that are **binding** on every edit. Read both before touching the site.

## Binding rules (don't bend these)
1. **Owner approves every change.** "Maybe" is not a go-ahead. A design she loves is frozen until she says "change it to X".
2. **Small named changes only.** No sweeping rebuilds unasked. Shine/UI passes must leave loved states visibly identical.
3. **"The same" is never guessed.** Ask one short question and wait.
4. **Present the rendered file**, the exact one edited — never code, never a look-alike.
5. **Verify the applied result** (grep the real rule, curl the page, inspect rendered suspects).
6. **Protect loved foundations** — verify the signature-pink fingerprint, zero-blur and static-picture behaviour before/after. The photographic page backdrop was explicitly removed by the owner; do not restore it.
7. **Snapshot before edit, save after she loves it** (`saved-versions/` + `CHECKSUMS.txt`).
8. **When wrong, revert first**, apologise, fix — don't stack changes.
9. **Never show a product the owner hasn't made.** No AI-generated or fabricated blanket/throw/workshop photos presented as her work. Missing photo = empty slot or honest "coming soon", never a fake.

## Protected fingerprint
- **No photographic page backdrop:** no `.page-photo-bg`, no fixed product photo as the body background. Use the CSS ivory/blush gradients and subtle inline stitch pattern instead.
- **All pictures static on hover:** no zoom, tilt, lift, brightness, border or shadow changes on images. No pointer-follow tilt, scroll reveals or cursor glow.
- Signature pink layers: header = filter bar = about = footer (`.sig-pink` class, copied word-for-word).
- Zero `blur(` anywhere on Design 2.
- Gallery = 17 figures; Range = 11 figures. No `filter-count` spans. Enquiry step boxes centred. Logo `mix-blend-mode:multiply`.

## Incident log
| # | Date | Symptom | Root cause | Fix |
|---|------|---------|-----------|-----|
| 00 | 2026-12-29 | Site missing from repo — only README present | Prior build not committed / lost | Reconstructed Design 2 (`option-b.html`) from `website-build-guide.md` and supplied assets; live as `index.html` redirect |
| 01 | 2026-12-29 | 3 gallery photos + workshop still absent | Only 14 of 17 Set-2 photos supplied | FIRST wrongly generated **AI placeholder products**; owner rejected. **FIXED:** removed all 4 fakes, gallery showed 14 real makes, About used real `packaging-still.jpg`, range `Baby & Pram` re-mapped. Added binding rule #9 (never fabricate products). |
| 02 | 2026-12-29 | Gallery at 14, 3 slots empty | Owner supplied 17 real sales images + 2 contact sheets | **FIXED:** integrated all 17 real photos into the gallery (Set 1 ×7 + Set 2 ×10) and range; the background uses `images/sale-set-1/blanket-7-sale.jpg`; placed the 2 contact sheets in Collection as a "full range" preview. Gallery now 17, zero fakes. |
| 03 | 2026-12-29 | Live Design 2 differed from canonical version 03 | The prose rebuild did not reproduce version 03 exactly | Owner chose **merge**: kept the current content and added a controlled CSS layer toward 03's final visual language. Saved `05` as the pre-merge restore point; protected pink, background throw and Studio behaviour were verified unchanged. |
| 04 | 2026-12-29 | Update felt too subtle; photographic backdrop and picture hover effects were disliked | Owner requested a real visual reset | **FIXED:** saved `06` before editing; removed the photographic backdrop and all picture hover/tilt/reveal/cursor-glow behaviour; introduced a static editorial layout with CSS stitch texture and real-photo content frames. Studio content and prices remain unchanged. Preview pending owner review. |

## Open items for the owner
- Confirm domain/CraftStore facts (home-based sole trader; no invented address/phone/ratings).
- Decide whether `index.html` should redirect to `option-b.html` or become the canonical page.
- Review the CSS-only editorial reset and confirm whether the new background/layout is liked; version `06` is the full revert point.
- Confirm the tenth-throw wording: the supplied photo shows grey/black/yellow, while the current HTML alt/caption says blue/white. Product copy was not changed during the design reset.
- Confirm the final two product names: the contact sheet labels them "Dog Blanket", while the site/guide currently use "Minecraft Creeper". Owner confirmation is needed before changing either.
