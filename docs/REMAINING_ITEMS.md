# Remaining Items: TEGEX Website

The working to-do list for the TEGEX Government Solutions site. Anyone picking up the site work should start here. Open questions for Travis live in `docs/QUESTIONS_FOR_TRAVIS.md`; when Travis answers one, the resulting work lands here.

Last updated: December 13, 2026.

## Ready to do now

- [ ] **Retouched photos from Kevin.** Travis's Dec 13 photos are in as received. Kevin is touching up the logos; replace the files in `site/assets/photos/` under the same names (800 and 1600 WebP plus the 1600 JPEG): `tegex-custodial-*` (shirt sub-line and bucket label are garbled), `tegex-surveillance-center-*`, and optionally `tegex-facility-maintenance-*`. `tegex-admin-support-*` is clean.
- [ ] **Share image.** `site/assets/og-image.jpg` still has "Security and facilities services" baked into the picture. Regenerate it with "Security, administrative, and facility services".
- [ ] **Retouch the license plate in the car photo.** Replace `site/assets/photos/tegex-patrol-vehicle-*` (800/1600 WebP and the 1600 JPEG) with the edited version.

## Waiting on Travis

- [ ] **Dec 13 follow-ups.** Confirm what "medical support" covers (administrative or clinical); confirm the reworded field standards ("site" in place of "post"); confirm the photo placement matches what he meant by "show surveillance feeds".
- [ ] **Field standards (Question 50).** The "How we run a post" section stays marked draft until Travis confirms the four standards: written post orders for every site; supervisors check posts in person and checks are logged; incidents reported the same shift; insurance at or above government minimums.
- [ ] **Bio (Question 31).** Travis promised a short bio; not yet received.
- [ ] **SBA decision.** When Travis confirms the VOSB/SDVOSB application is approved, update the credentials band and wording to show the certification.

## Launch blockers

- [ ] **Domain DNS (Question 51).** tegexgov.com is with Microsoft. Needs temporary access to the DNS settings in the Microsoft 365 admin center, or 15 minutes together with Travis, to point the domain at the site.
- [ ] **Go public.** Once DNS is pointed and the items above are done: remove the `noindex` meta tag and open up robots.txt.

## Done

- [x] Slideshow touch fix (Dec 13, 2026): a tap on the hero or Careers photos on a phone used to pause the rotation for good, because touch screens fire "mouseenter" without a "mouseleave". Hover-pause now applies to a real mouse only. `styles.css`, `app.js` and the fx files are now linked with a `?v=` value so phones stop using cached copies; change that value in `index.html` whenever one of those files changes.

- [x] Travis's Dec 13 changes (branch `travis-dec13-changes`): positioning is now "Security, administrative, and facility services" in the hero, page title, descriptions and structured data; Administrative services added as capability card 02 (office management, program support, case management, medical support), Facility services is card 03; the Defend / Deter / Deliver strip is now Analyze / Design / Deliver; his four photos added (hero slides: vehicle, admin, facility maintenance, surveillance, Capitol; the image band uses his camera-feed photo in place of the stock control rooms; Careers rotates admin, range training and custodial photos).
- [x] Section wording rule (Kevin, Dec 13): each section either names all three service lines, stays generic, or names only the line it is about. Applied to Careers, Contact and the field standards ("How we run a site").
- [x] Radar effect removed (`fx-surveillance.js` deleted). New `fx/fx-blueprint.js` draws faint floor plans on the hero and Careers. `fx-ballistics.js` stays in the repo but is not loaded. The cyber effect is still on the field standards section.

- [x] CAGE code 27AC9 shown in the credentials band and footer; stale placeholder comment removed (Dec 9, 2026).
- [x] Certification wording checked: the site says "veteran-owned small business" in plain language only and makes no VOSB/SDVOSB claim (Dec 9, 2026).
- [x] Car photo added as the first hero slide; range-training photo added to Careers in full color (Dec 9, 2026). The "@BUINOX" line under the door logo is intentional; the license plate text is garbled and Kevin plans to retouch it.
- [x] Brand is the permanent look: `defaultTheme: "brand"`, `themeSwitcher: false`. Mono remains in the code as a theme (Dec 9, 2026).
- [x] Animated section backgrounds added as removable modules in `site/fx/` (Dec 9, 2026).
- [x] CAGE code confirmed: 27AC9 (Travis, Dec 8, 2026).
- [x] Certification status confirmed: VOSB/SDVOSB application in with SBA, under review (Travis, Dec 8, 2026).
- [x] Theme decided: Brand, Travis's colors, over Mono (Travis, Dec 8, 2026).
