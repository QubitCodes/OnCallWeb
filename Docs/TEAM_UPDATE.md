# Team update — 27 November 2026

Scope: reconcile the About page with the supplied `oncall website for team` folder.

- [x] Fetch origin and check upstream: `admin_revamp` has no incoming or outgoing commits.
- [x] Keep Nisha, Teena, Arun, Bency and Harikrishnan unchanged (including the existing spelling).
- [x] Hide Lancy from the rendered roster; preserve his entry and image for restoration.
- [x] Add Chetan Kumar Diyora, Rahul Raveendranathan and Shilpa Charakunnathu Jose as Care Coordinators.
- [x] Crop new portraits to 800 × 920 WebP; visually inspect faces and framing. Keep source files unchanged.
- [x] Keep the supplied group photo unused: this change only updates member cards.
- [x] Preserve unrelated `src/middleware.ts` work.
- [x] Focused ESLint passed (two pre-existing unused-import warnings); TypeScript check passed; production build exited 0. Build emitted a Tailwind `font-sans` diagnostic and package module-type warning. Generated About HTML contains exactly eight team images and excludes Lancy.
- [ ] Verify rendered desktop/mobile cards: browser access host unavailable in this session. Acceptance: eight visible members, no Lancy, all portraits loaded, readable names and no horizontal overflow.
- [ ] Production deployment and public acceptance (not performed).

## Client photo replacement — 28 November 2026

- [x] Supersedes the earlier photo-preservation instruction: replace the five existing visible members' portraits from the client folder.
- [x] Keep all names, roles, order and Lancy's hidden status unchanged.
- [x] Individually crop Nisha, Teena, Arun, Bency and Harikrishnan to 800 × 920 WebP, matching the existing card ratio; visually inspect framing. Preserve client originals and previous site images.
- [x] Focused lint passed with two existing unused-import warnings; TypeScript passed; production build passed (34 pages). Existing Tailwind/module-type diagnostics remain. A cross-drive dependency junction initially failed; direct C: dependencies resolved the build.
- [ ] Push to main and follow GD deployment to terminal success.
- [ ] Verify healthy current configuration, live eight-member roster and all client portraits on both public hosts; inspect rendered desktop/mobile cards.
