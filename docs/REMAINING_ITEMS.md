# Remaining Items: TEGEX Website

The working to-do list for the TEGEX Government Solutions site. Anyone picking up the site work should start here. Open questions for Travis live in `docs/QUESTIONS_FOR_TRAVIS.md`; when Travis answers one, the resulting work lands here.

Last updated: December 9, 2026.

## Ready to do now

- [ ] **Retouch the license plate in the car photo.** Replace `site/assets/photos/tegex-patrol-vehicle-*` (800/1600 WebP and the 1600 JPEG) with the edited version.
- [ ] **Show the real CAGE code.** Replace the `[CAGE]` placeholder in the credentials band with **27AC9** (confirmed by Travis, Dec 8, 2026). Remove the stale HTML comment that references the old six-character value.
- [ ] **Fix the certification wording.** Travis's VOSB/SDVOSB application is in with SBA and under review (Dec 8, 2026); he is not certified yet. The site must say "veteran-owned small business" in plain language and must not present VOSB or SDVOSB as a held certification.

## Waiting on Travis

- [ ] **Field standards (Question 50).** The "How we run a post" section stays marked draft until Travis confirms the four standards: written post orders for every site; supervisors check posts in person and checks are logged; incidents reported the same shift; insurance at or above government minimums.
- [ ] **Bio (Question 31).** Travis promised a short bio; not yet received.
- [ ] **SBA decision.** When Travis confirms the VOSB/SDVOSB application is approved, update the credentials band and wording to show the certification.

## Launch blockers

- [ ] **Domain DNS (Question 51).** tegexgov.com is with Microsoft. Needs temporary access to the DNS settings in the Microsoft 365 admin center, or 15 minutes together with Travis, to point the domain at the site.
- [ ] **Go public.** Once DNS is pointed and the items above are done: remove the `noindex` meta tag and open up robots.txt.

## Done

- [x] Car photo added as the first hero slide; range-training photo added to Careers in full color (Dec 9, 2026). The "@BUINOX" line under the door logo is intentional; the license plate text is garbled and Kevin plans to retouch it.
- [x] Brand is the permanent look: `defaultTheme: "brand"`, `themeSwitcher: false`. Mono remains in the code as a theme (Dec 9, 2026).
- [x] Animated section backgrounds added as removable modules in `site/fx/` (Dec 9, 2026).
- [x] CAGE code confirmed: 27AC9 (Travis, Dec 8, 2026).
- [x] Certification status confirmed: VOSB/SDVOSB application in with SBA, under review (Travis, Dec 8, 2026).
- [x] Theme decided: Brand, Travis's colors, over Mono (Travis, Dec 8, 2026).
