# TEGEX Government Solutions: Development Specification

Prepared by VF Tech, December 7, 2026. This is the build specification for the first production version of the TEGEX Government Solutions website. It is written to be handed to a designer or build agent (for example Manus) as a complete, self-contained brief.

**Sources of truth, in order of authority:**

1. Travis Grooms' own words: `docs/travis-emails-compiled.md` and his questionnaire answers in `docs/SPECIFICATION.md` (section 4).
2. His brand sheet: `site/assets/brand-collateral.pdf` (exact colors).
3. This document (build decisions made by VF Tech on his behalf).
4. `docs/SPECIFICATION.md` (client brief, design history, modernization rules).

Visual references: Travis's front-runner concepts are in `docs/design-concepts/`. Concept 6 shows the editorial confidence and typographic scale to aim for; concept 3 shows the Defend / Deter / Deliver strip and the red accent. They are mood references, not layouts to copy: use their tone, not their fonts, nav items or copy. Where this document and an earlier build or concept disagree, this document wins. Open questions for Travis are in `docs/QUESTIONS_FOR_TRAVIS.md`.

---

## 1. What we are building

A **single scrolling page** that works as a credible, modern "shingle" for a new government services contractor. It should look like a designer built it: clean, confident, generous spacing, and current. It should not look like a generic government agency, a school district, or a template.

It is intentionally small. There is no backend, no forms, no logins, no analytics. Visitors contact the company by email or phone.

**Tone:** disciplined, credible, quietly confident. Concrete over boastful. No claims we cannot back up.

---

## 2. Company facts

### Publish now

| Item | Value |
| --- | --- |
| Name used on the site | TEGEX Government Solutions |
| Legal name (footer only) | Exsupero, Inc. dba TEGEX Government Solutions |
| Location | Venice, Florida (headquarters) |
| Email | tgrooms@tegexgov.com |
| Phone | 941-390-5146 |
| Hours | Monday to Friday, 8 am to 6 pm Eastern |
| UEI | XDG7RKLY1AR1 |
| Primary NAICS | 561612 (Security Guards and Patrol Services) |
| Secondary NAICS | 541611, 561499, 561110, 561210, 561990 |
| Business size | Small business |
| Ownership | Veteran-owned (plain description, not a certification claim) |
| Founder | Travis Grooms: 20 years in government contracting in operations management and business development; 4 years in the U.S. Army |
| LinkedIn | https://www.linkedin.com/company/tegex-government-solutions |

### Do not publish until confirmed (launch blockers)

| Item | Problem | Action |
| --- | --- | --- |
| CAGE code "277AC9" | CAGE codes are 5 characters; this is 6. Almost certainly a typo. | Leave a placeholder `[CAGE]`. Confirm against his SAM.gov entity record. |
| "VOSB" as a credential | Since Feb 1, 2026, VOSB status requires SBA VetCert certification. Self-identification is not enough. | Use "Veteran-owned small business" in plain text. Show a "VOSB" badge only if he confirms SBA certification. |
| SDVOSB | In progress, not held. | Do not mention anywhere. |
| Field standards (section 6.4) | Operational claims he has not confirmed. | Build the section with the draft wording, mark it clearly in code comments, and do not launch it until he approves. |

### Never on the site

- The name "TAG" or "TAGEX" (dropped). Replace every occurrence, including "Why TAG."
- The email info@taggovsolutions.com or any taggovsolutions domain.
- Agency seals, SAM.gov logos, or any symbol implying government endorsement.
- Any social network other than LinkedIn. No placeholder icons for networks he has not given us.
- Prior employer names (Constellis, First Coast Security, MaxSent, etc.) until he approves them.

---

## 3. Brand

### Logo

- Full lockup: `site/assets/brand-logo.svg` (TEGEX mark, wordmark, "GOVERNMENT SOLUTIONS").
- Mark only: `site/assets/brand-mark.svg` (gold triangle with Capitol). Use for favicon, footer, and small placements.
- Do not redraw, recolor, stretch, or add effects to the logo. Give it clear space equal to the height of the "T" in TEGEX on all sides.
- On navy backgrounds, use the mark on its own navy tile as supplied, or a reversed version only if one is supplied.

### Color palette (exact, from his brand sheet)

| Token | Hex | Role |
| --- | --- | --- |
| `--navy` | `#0F2447` | Primary. Header text, dark sections, primary buttons. |
| `--gold` | `#BE9042` | Accent. Rules, small highlights, buttons on navy, the mark. |
| `--slate` | `#525E70` | Body text on white, secondary surfaces. |
| `--gray` | `#A7A9AC` | Dividers, borders, disabled states. Never text on white. |
| `--red` | `#8E1A29` | Sparing accent only: one rule, one highlight per view at most. |
| `--white` | `#FFFFFF` | Page background. |
| `--paper` | `#F5F6F8` | Optional light section background (a tint, not a new brand color). |

Superseded and not to be used: `#C99B42`, `#293F57`, `#F0CF78`, and any gold gradient.

### Contrast rules (WCAG 2.1 AA)

These follow from the palette and are mandatory:

- **Gold on white fails** for normal text (about 2.8:1). Gold text is allowed only on navy, or as decorative rules and shapes.
- **Gray on white fails** for text (about 2.4:1). Gray is for lines and borders only.
- Navy, slate and red on white all pass for body text.
- White and gold text on navy both pass.
- Buttons: navy fill with white text on light backgrounds; gold fill with navy text on navy backgrounds.

### Modernization rules (from Kevin, December 3, 2026)

- Flat color only. No metallic, brushed, or gradient sheen on buttons, frames, bars, or any element.
- Buttons are solid palette colors with modern corner radii (6px) and clear hover and focus states.
- Icons are flat line or solid style. Government symbology (columns, dome, shield, star) is fine if drawn in a contemporary way. No skeuomorphic or clip-art icons. The beveled medallions in `site/assets/reference-icons/` are retired.
- Imagery may be traditional (Capitol, flag, federal architecture); the interface around it stays modern.
- No stock soldiers, tactical gear, or posed "operator" imagery.
- Nothing should look like the 1990s or 2000s: no drop shadows on text, no bevels, no diagonal "swoosh" stripes.

---

## 4. Typography

### Fonts (Google Fonts, free)

- **Headings: Barlow Semi Condensed**, weights 600 and 700. Echoes the condensed weight of the TEGEX wordmark without looking dated.
- **Body and UI: Inter**, weights 400, 500 and 600.
- Load with `font-display: swap`, latin subset only. Preconnect to fonts.gstatic.com.

Alternatives if the first take looks wrong (decision for Kevin, not the builder): Archivo (headings) + Inter, or Manrope throughout.

### Type scale (golden ratio, 1.618)

| Token | Size | Use |
| --- | --- | --- |
| `--text-xs` | 0.656rem (10.5px) | Credential labels, eyebrows (uppercase, letter-spacing 0.12em) |
| `--text-base` | 1.0625rem (17px) | Body text, line-height 1.6 |
| `--text-lg` | 1.72rem (27.5px) | Section subheads, card titles |
| `--text-xl` | 2.78rem (44.5px) | Section headings; hero headline on phones |
| `--text-2xl` | 4.5rem (72px) | Hero headline on desktop |

Use `clamp()` so headings scale smoothly between phone and desktop sizes. Headings: line-height 1.1, letter-spacing -0.01em. Eyebrow labels: Inter 600, uppercase. Maximum line length for body text: 68 characters.

### Spacing scale (Fibonacci)

`8, 13, 21, 34, 55, 89, 144` px, as tokens `--space-1` through `--space-7`. All margins, padding and gaps use these values. Section vertical padding: 89px desktop, 55px phone. Content max-width: 1200px, with 21px side gutters on phones.

---

## 5. Images

Client images (vehicle, headshots, Capitol) plus five licensed Adobe Stock photos in `site/assets/stock/`. Each stock file has a full JPEG and a 1600px WebP; the Adobe Stock ID is in the filename for license tracking.

| Image | File | Use | Status |
| --- | --- | --- | --- |
| TEGEX vehicle | `site/assets/tegex-vehicle.jpg` | Hero image | Prepared locally; must be uploaded to the repo. AI-generated by Travis. |
| U.S. Capitol | `site/assets/capitol-clean.webp` | Subtle background treatment (low-opacity watermark or blurred section backdrop), not the hero | In repo. Superseded by the stock Capitol below where a high-resolution Capitol is needed. |
| Capitol, Senate steps (stock) | `stock/capitol-senate-steps-AdobeStock_230599906` | Strongest image in the set. Use in the rotating hero alongside the vehicle, or as the About or Contact section background (frosted or navy-tinted at 70 to 85 percent). | In repo. |
| Monitoring room (stock) | `stock/monitoring-room-AdobeStock_717094315` | Capabilities, behind or beside "Security services" (site security and monitoring). Reads well blurred. | In repo. |
| Operations center operator (stock) | `stock/operations-center-operator-AdobeStock_306848066` | Secondary Capabilities or Careers image. The screens show scientific data (liquid helium readouts), so use it blurred or tightly cropped on the person, not sharp. | In repo. |
| Emergency lights (stock) | `stock/emergency-lights-AdobeStock_225080882` | Optional dark texture only: heavily blurred, desaturated toward navy, behind a navy band such as the credentials band. Never sharp. | In repo. Red and blue light bars read as police, and TEGEX is not law enforcement. |
| Fiber network rack (stock) | `stock/fiber-network-rack-AdobeStock_2151067571` | Do not use in this version. | In repo. Reads as IT and cybersecurity, which TEGEX does not sell. Kept for a future technology or systems-integration service line. |
| Travis headshot (primary) | `site/assets/travis-grooms-lobby.jpg`, web version `travis-grooms-lobby-1200.webp` | About section | In repo. Bright glass lobby background; matches the white, airy layout. |
| Travis headshot (alternate) | `site/assets/travis-grooms-exterior.jpg`, web version `travis-grooms-exterior-1200.webp` | Swap-in option for About | In repo. Outside a modern office building; cooler, overcast tone. |

Rules:

- Stock images are licensed for use on this website only. Do not redistribute them, use them in other projects, or add them to any other repository.

- Serve WebP (with JPEG fallback) at 1x and 2x sizes. Hero under 250 KB; total page weight under 1.5 MB.
- Every image has meaningful alt text, or empty alt if purely decorative (the Capitol watermark is decorative).
- Lazy-load everything below the hero.
- Image treatments are consistent: same corner radius (8px), no borders or frames, no gold outlines.

### Rotating hero (requested by Travis)

He asked for "a rotating photo function so there is some movement" and plans to supply more photos of branded vehicles and employees.

- Build the hero as a crossfade slideshow that accepts an array of images.
- With one image (launch state), show it static with no controls.
- With two or more: crossfade every 6 seconds, pause on hover and keyboard focus, show small dot indicators that are real buttons, and a visible pause control.
- Respect `prefers-reduced-motion`: no auto-advance, no animation.
- A slow, subtle zoom (Ken Burns, 1.00 to 1.05 over the slide duration) on the active image is optional and also disabled under reduced motion.

---

## 6. Page structure

One page. Fixed header with anchor navigation: **Home, Capabilities, About, Careers, Contact.** The active section is highlighted as the visitor scrolls. On phones, the nav collapses into a menu button that opens a full-width panel.

### 6.1 Header

- Logo left (`brand-logo.svg`, around 44px tall on desktop, 34px on phones).
- Nav right. Last item "Contact" styled as a navy button.
- White background; gains a thin bottom border once the page scrolls.
- No utility bar, no "proof of concept" tag, no login button.

### 6.2 Home (hero)

- Vehicle photo (or the rotating set), full width or large right-side panel.
- Headline (placeholder pending his approval): **"Government solutions. Built around the mission."**
- One-sentence subhead: "Security and facilities services for federal, state and local government, from a veteran-owned small business."
- Primary button: "See our capabilities" (scrolls to Capabilities). Secondary: "Contact us" (scrolls to Contact).

### 6.3 Credentials band (directly below the hero)

A navy band of compact data badges, in this order: UEI, CAGE (placeholder until confirmed), Primary NAICS, Small business, Veteran-owned. Each badge: label in gold eyebrow style, value in white. Secondary NAICS codes in a single line beneath, or in a "More codes" disclosure on phones. Text must be selectable so buyers can copy the codes.

### 6.4 Capabilities

Two service cards (the two lines confirmed in all existing material):

- **Security services:** security personnel and protective services; access control and security operations; facility security support; site security and monitoring.
- **Facilities solutions:** facility operations and maintenance; building and property maintenance; preventive maintenance; grounds and facility support.

Each card: a flat line icon, title, one-sentence description, the bullet list. No "Discuss needs" buttons that open forms; a single "Talk to us about your requirement" link to Contact at the end of the section is enough.

**Field standards** (draft, needs his approval before launch; mark in HTML comments): four short items under the heading "How we run a post":

1. Written post orders for every site.
2. Supervisors check posts in person, and checks are logged.
3. Incidents are reported the same shift.
4. Insurance at or above government minimums.

The "Defend / Deter / Deliver" trio from the reference build may be used as a compact three-word strip between the hero and Capabilities, or omitted. Values lists (Excellence, Integrity, etc.) are cut: they are generic and every competitor has them.

### 6.5 About

- Heading: "Led by experience."
- Headshot (`travis-grooms-lobby`, cropped to a 4:5 portrait centered on his face) beside a short bio. Until his bio arrives, use only confirmed facts: "TEGEX Government Solutions was founded by Travis Grooms, who brings 20 years of government contracting experience in operations management and business development, and four years of service in the U.S. Army."
- Company line: "TEGEX is a veteran-owned small business headquartered in Venice, Florida."
- Motto, set small: "Excel. Surpass. Overcome." (Exsupero is Latin for "to surpass.")
- Link to LinkedIn.

### 6.6 Careers

- Heading: "Join the team."
- Copy: "We're building a team of dependable security and facilities professionals. Send your resume and tell us a bit about you."
- Button: "Email your resume" as `mailto:tgrooms@tegexgov.com?subject=Career%20inquiry`.
- Structured so a later ADP job-listings link or embed can replace the button without redesign.

### 6.7 Contact

- Heading: "Let's talk about your mission." (placeholder)
- Email (mailto link, largest element), phone (tel link), location (Venice, FL), hours.
- LinkedIn link (text or icon with label).
- No form. No map embed.

### 6.8 Footer

- Mark, "TEGEX Government Solutions", legal line "Exsupero, Inc. dba TEGEX Government Solutions".
- Repeat UEI and CAGE in small text.
- © current year (set by script, with the year in the HTML as fallback).
- Back-to-top link.
- No "Brand collateral" download, no "About this demo".

### Remove from the existing build

Login button and dialog, contact form dialog, demo notices and demo dialog, floating "Contact us" button, utility bar, "Proof of concept" tag, metallic gradients, diagonal stripe decorations, medallion icons, and all "TAG" text.

---

## 7. Technical requirements

- **Stack:** static HTML, CSS and vanilla JavaScript. No frameworks, no build step, no dependencies other than Google Fonts. Files: `site/index.html`, `site/styles.css`, `site/app.js`, `site/assets/`.
- **Paths:** all relative, so the site works on GitHub Pages and the custom domain.
- **Hosting:** GitHub Pages via the existing workflow `.github/workflows/deploy-pages.yml`. Custom domain will be `tegexgov.com` (registered through Microsoft); the `CNAME` file changes from taggovsolutions.io at domain cutover.
- **JavaScript** only for: mobile menu, active-section highlighting, hero rotation, copyright year. The page must be fully readable with JavaScript off.
- **Responsive:** design for 360px phones up to 1440px desktops. Breakpoints around 640px and 1024px. No horizontal scrolling at any width.
- **Accessibility:** WCAG 2.1 AA (Section 508 aligned). Semantic landmarks, one `h1`, logical heading order, skip link, visible focus styles (2px gold outline on navy, 2px navy outline on white), all interactive elements reachable by keyboard, minimum touch target 44px.
- **Performance:** Lighthouse 90+ in all four categories on mobile. Preload the hero image. No layout shift from fonts or images (set width and height).
- **Browsers:** current Chrome, Edge, Safari and Firefox, plus iOS Safari and Android Chrome.

### Search and sharing

- Keep `<meta name="robots" content="noindex, nofollow">` and the disallow-all `robots.txt` until launch blockers are cleared. At launch, remove both and add `sitemap.xml`.
- Title: "TEGEX Government Solutions | Security and Facilities Services"
- Meta description: "Veteran-owned small business providing security and facilities services to federal, state and local government. Venice, Florida."
- Open Graph and LinkedIn share image: 1200 x 627, navy background with the logo and headline.
- Favicon from `brand-mark.svg`, plus a 180px Apple touch icon.
- `theme-color` set to navy.
- Organization structured data (JSON-LD) with name, legal name, logo, email, phone, address locality, and the LinkedIn URL in `sameAs`.

### Not in this version

Contact or email forms, captcha, analytics, cookies, chat, client portal, logins, newsletter, ADP integration, capability statement PDF, social links beyond LinkedIn.

---

## 8. Launch checklist

1. CAGE code confirmed against SAM.gov.
2. VOSB wording decided (certified or plain "veteran-owned").
3. Field standards approved or removed.
4. Hero headline and capabilities copy approved by Travis.
5. Vehicle photo uploaded to the repo (headshots are already in).
6. Domain pointed at GitHub Pages; HTTPS active; `CNAME` updated.
7. `noindex` and disallow-all removed; sitemap added.
8. Every link tested: mailto, tel, LinkedIn, anchors.
9. Keyboard-only and screen-reader pass; Lighthouse mobile 90+.
10. Final scan for "TAG", "TAGEX", "demo", "proof of concept" and "taggovsolutions": zero results.
