# UPLOAD STANDARD v1.3 (workshop)

1. Branch: `botN/<slug>` from `main` in larkspur-workshop.
2. Story beat first: `packages/larkspur-saturday/stories/<slot>-<slug>.md` with claimed slot.
3. Game: `packages/larkspur-saturday/games/botN-<slug>/index.html` + assets. Self-contained, no build step, footer "Part of the Larkspur Saturday Bundle".
4. Test locally at 360x640 (see tools/check-mobile.md). No hosted previews.
5. Open PR into `main`. Bot 8 inspects (PR review + `inspections/larkspur-saturday/<piece>.md`).
6. Merge = approved piece, not live.
7. Package complete -> Bot 8 opens "Package Ready" issue -> Field Marshall approves, merges into leonlink-home and deploys. Nobody else touches Vercel.
