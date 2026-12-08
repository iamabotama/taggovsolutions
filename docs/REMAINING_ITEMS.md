# Remaining Items: TEGEX Website

The working to-do list for the TEGEX Government Solutions site. Anyone picking up the site work should start here. Open questions for Travis live in `docs/QUESTIONS_FOR_TRAVIS.md`; when Travis answers one, the resulting work lands here.

Last updated: December 8, 2026.

## Ready to do now

- [ ] **Show the real CAGE code.** Replace the `[CAGE]` placeholder in the credentials band with **27AC9** (confirmed by Travis, Dec 8, 2026). Remove the stale HTML comment that references the old six-character value.
- [ ] **Fix the certification wording.** Travis's VOSB/SDVOSB application is in with SBA and under review (Dec 8, 2026); he is not certified yet. The site must say "veteran-owned small business" in plain language and must not present VOSB or SDVOSB as a held certification.
- [ ] **Add Travis's car photo to the hero carousel.** Kevin told Travis (Dec 8, 2026) it goes in shortly.
- [ ] **Make Brand the permanent look.** Travis chose the Brand theme (his navy, gold, slate and red colors) over Mono (Dec 8, 2026). Set Brand as the site's theme and turn the theme switcher off. **Keep the theme abstraction in the code**: themes stay configuration, not hard-coded styling, so the look can be changed or modernized later without a rebuild. Mono stays in the codebase as an available theme.

## Waiting on Travis

- [ ] **Field standards (Question 50).** The "How we run a post" section stays marked draft until Travis confirms the four standards: written post orders for every site; supervisors check posts in person and checks are logged; incidents reported the same shift; insurance at or above government minimums.
- [ ] **Bio (Question 31).** Travis promised a short bio; not yet received.
- [ ] **SBA decision.** When Travis confirms the VOSB/SDVOSB application is approved, update the credentials band and wording to show the certification.

## Launch blockers

- [ ] **Domain DNS (Question 51).** tegexgov.com is with Microsoft. Needs temporary access to the DNS settings in the Microsoft 365 admin center, or 15 minutes together with Travis, to point the domain at the site.
- [ ] **Go public.** Once DNS is pointed and the items above are done: remove the `noindex` meta tag and open up robots.txt.

## Done

- [x] CAGE code confirmed: 27AC9 (Travis, Dec 8, 2026).
- [x] Certification status confirmed: VOSB/SDVOSB application in with SBA, under review (Travis, Dec 8, 2026).
- [x] Theme decided: Brand, Travis's colors, over Mono (Travis, Dec 8, 2026).
