# TAG / TEGEX Government Solutions, Website Specification

> Build instructions now live in `docs/DEVELOPMENT_SPEC.md`, and open questions in `docs/QUESTIONS_FOR_TRAVIS.md`. This file remains the client brief: Travis's own input and the design history.

Compiled by VF Tech on December 3, 2026, from Travis Grooms' own emails and the November 16, 2026 meeting recap. Everything in this document is in Travis's words or taken directly from material he supplied; it is the client input of record for this project. Sources: his emails of September 23 to October 20, 2026 (logo and brand thread with Tim Nicholson of Bekinder Consulting, forwarded to Kevin), November 3, 2026, November 30, 2026 (questionnaire answers and design feedback), and December 3, 2026, plus the Calendly recap of the November 16, 2026 meeting.

## 1. Company facts (from Travis, November 30, 2026)

- Legal name: Exsupero, Inc. dba TEGEX Government Solutions.
- Administrator and owner email: tgrooms@tegexgov.com.
- Domain: he has his domain through Microsoft; www.tegexgov.com. He asked Kevin to tell him what he needs to do to point it at the new site.
- Contact for the site, for now: Venice, FL and his email. Hours Monday to Friday, 8 am to 6 pm. Phone 941-390-5146.
- Service area: leave off for now; add as the company expands.
- UEI: XDG7RKLY1AR1. CAGE: 277AC9 (as he wrote it).
- NAICS: primary 561612; secondary 541611, 561499, 561110, 561210, 561990.
- Certifications: SB, VOSB; working on SDVOSB now to add.
- Contract vehicles: none as of now.
- Insurance: General Liability and Work Comp minimums to meet government requirements.
- Capability statement: he has not put one together; Kevin can create a one-page version from the site content.
- About Travis: 20 years in government contracting, in operations management and business development roles; 4 years in the US Army. A short bio is coming separately. A photo of him was attached to his November 30 email.

## 2. Brand

### Name and logo

- The working name is TEGEX Government Solutions. In his questionnaire answers Travis wrote, on final logo confirmation: "Yes. The TAGEX dropped based on feedback from a few people."
- Logo direction, in his words across September and October 2026:
  - September 23: he needs a logo and a website; his AI work is meant to show his direction for the palette and logo/branding; he was waiting on one registration hurdle before putting money into it.
  - September 26: the last "refined" version of his logo thinking, unless or until he changes the name; he was only looking at the color palette and the logo/name for the corporate brand, using AI as a mock up, and welcomed brand marketing thoughts. A second mock up the same day was the one he expected to develop from.
  - October 15: "I like the subsidiary possibility."
  - October 19, on Tim's logo concepts: "Maybe the capitol can go in the g. Otherwise like 1 or 2 the best."
  - October 20, on a clean and angular concept: "Fine with that but prefer the darker patch background. Can we change the pyramid to the triangle with capitol you had in other"

### Color palette (from Travis's own brand sheet)

These are the exact values from the brand PDF Travis supplied (kept in this repo at site/assets/brand-collateral.pdf). The finished site must use these exact colors.

| Color | HEX | CMYK |
| --- | --- | --- |
| Navy | #0F2447 | 100, 87, 41, 45 |
| Gold | #BE9042 | 25, 42, 87, 4 |
| Slate | #525E70 | 72, 58, 40, 18 |
| Gray | #A7A9AC | 0, 0, 0, 40 |
| Red | #8E1A29 | 28, 100, 85, 29 |

All five are process (CMYK) colors on his sheet.

### Social

- LinkedIn company page, sent by Travis on December 3, 2026: https://www.linkedin.com/company/tegex-government-solutions

## 3. Scope agreed

From the November 16, 2026 meeting and Travis's November 3, 2026 email:

- Start with a simple online presence: a splash page with a few additional tabs, to establish credibility with government audiences. In his words, October 20: "Need a basic online presence but don't want it to look super cheap either."
- November 3, in his words: "Yes simple online presence to start. Will need to tie in career section and ADP applications at some point down the road. A contact form would be helpful. The rest I don't need at this stage."
- A contact form is wanted now, per his November 3 email. On hiring (question 8), he wants a careers section linked, growing to an ADP account.
- Deferred until the business grows: careers section and HR onboarding (ADP), client portal, and other advanced functions.
- Build and handover model he chose: GitHub repository and GitHub Pages hosting with automatic deployment, his existing domain pointed at the site, full handover of accounts and code so he owns everything. Agreed initial work: about two hours at $250 per hour, including design iterations until he is satisfied; initial invoice $250.
- The $350 per month subscription (AI editing agent, four hours of Kevin's time, hosting and domain) was offered and Travis opted against it for now because current revenue does not support it; he expects to need ongoing support later.

## 4. Questionnaire answers (Travis, November 30, 2026)

Kevin's November 19, 2026 email asked eight questions; Travis answered inline in his November 30 reply. His answers, verbatim:

1. Domain access: "I have the domain through Microsoft. Www.tegexgov.com. Let me know what I need to do here."
2. Administrator email: "tgrooms@tegexgov.com"
3. Company basics:
   - Legal name: "Exsupero, Inc. dba TEGEX Government Solutions."
   - Logo confirmation: "Yes. The TAGEX dropped based on feedback from a few people."
   - Contact: "For now, Venice, FL and my email. M-F 8 am - 6pm. 941-390-5146"
   - Service area: "Leave off for now. As we expand will add"
4. Government contracting details:
   - "UEI: XDG7RKLY1AR1. CAGE: 277AC9"
   - "NAICS codes you work under: Primary 561612. Secondary 541611, 561499, 561110, 561210, 561990"
   - Certifications: "SB, VOSB, working on SDVOSB now for add"
   - Contract vehicles: "None as of now"
   - Licenses and insurance: "General Liabiltiy and Work Comp minimums to meet government requirements." (spelling as written)
   - Capability statement: "I haven't put one together."
5. About you:
   - Bio: "I will work on and send separate"
   - Background: "20 years in the government contracting working in both operations management and business development roles. 4 years in the US Army"
   - Photo: "Attached"
6. Experience and credibility: partners and teaming partners, "Wait for later". Past performance, testimonials, and team photos were left unanswered.
7. Social media: "I will work on LinkedIn page to attach." (Sent December 3, 2026; see section 2.)
8. Hiring: "Will link a career section with growth to ADP account."

## 5. Design concepts and his image feedback

On November 19, 2026 Kevin sent Travis seven AI design concepts from Mattrick and asked him to pick a direction. The seven, as sent (files kept with VF Tech):

1. photo_2026-11-18_14-39-45.jpg: services homepage, "Find the right capability for the mission," search bar and service filter chips, Capitol photo at top right, cards for Security Services, Facilities Solutions, Program Support, and Logistics & Operations.
2. 762c9785-f408-4e5c-8ab3-d82285b9ea77.png: homepage, "Government solutions. Built around the mission," framed Capitol hero photo with the TEGEX logo over it, values strip (Mission Ready, People First, Operational Excellence, Trusted Partnership), Security and Facilities cards.
3. image (1).jpg: homepage, "Built around the mission," navy and red layout, full Capitol front photo, Defend / Deter / Deliver footer trio.
4. photo_2026-11-18_14-39-38 (2).jpg: homepage, "Capabilities built for mission success," Capitol hero, left capability menu, service cards, red "Ready when the mission calls" band at the bottom.
5. photo_2026-11-18_14-39-43.jpg: editorial homepage, "Solutions that stand the test of time," cream background, dark navy left rail, black and white Capitol photo.
6. photo_2026-11-18_14-39-40.jpg: editorial homepage, "Built for the moments that matter," grayscale Capitol, dark navy left rail.
7. photo_2026-11-18_14-39-39.jpg: client portal dashboard mock up ("Mission Control"), not a homepage; included so Travis could see the portal direction.

Travis's response, November 30, 2026, verbatim: "I think front runners are attached. If I make some AI photos that look decent with logo on vehicles or employees, can you add a rotating photo function so there is some movement? See below for most of the others."

- His front runner picks, confirmed on December 3, 2026 when Kevin supplied the actual attachments from that email and they were matched against the seven concepts above: concept 2 (762c9785-f408-4e5c-8ab3-d82285b9ea77.png, "Government solutions. Built around the mission"), concept 3 (image (1).jpg, "Built around the mission," Defend / Deter / Deliver), and concept 6 (photo_2026-11-18_14-39-40.jpg, the editorial "Built for the moments that matter"). The fourth attachment on the email was his headshot photo, the one promised in his questionnaire answers.
- Rotating photo function: requested, so the site has some movement; he plans to supply AI photos with the logo on vehicles or employees.
- Scroll through example, sent November 30, 2026 with the words "In terms of the other images things like this to scroll through": an AI photo (Gemini_Generated_Image_c7gyrtc7gyrtc7gy.jpeg) of a white SUV with the TEGEX logo on its door, parked in front of a government building with a US flag. This is his example of the branded vehicle imagery he wants in the rotating or scrolling set.

## 6. Design direction (Kevin's decision, December 3, 2026)

- Primary direction: front runner 1, concept 2 (762c9785-f408-4e5c-8ab3-d82285b9ea77.png, "Government solutions. Built around the mission"). Kevin's read: it feels the most modern and relevant of the three, and aligns best with a mobile experience.
- Pull in aspects of the other front runners: the Defend / Deter / Deliver strip and red accent from concept 3, and the editorial confidence of concept 6.
- The site must use Travis's exact palette from section 2 (navy #0F2447, gold #BE9042, slate #525E70, gray #A7A9AC, red #8E1A29). The earlier proof of concept used a different gold (#C99B42) and slate (#293F57); those are superseded.
- Include Travis's headshot photo and his TEGEX vehicle photo (the scroll through example in section 5), and the rotating photo function he asked for.
- Refinements (Kevin, December 3, 2026, later same evening): the UEI, CAGE, NAICS, and certification data moves into a banner band directly below the hero, styled as data badges (the identifiers have no logos of their own, and agency seals such as SAM.gov are not used, since that would imply a government endorsement). The Capitol photo retires from the hero to a subtle animated watermark in the page background. The vehicle photo leads the hero alone, cropped tighter on the vehicle and cleaned up (contrast, color, tone). A Field standards section speaks the security sector's language: written post orders, in-person supervision, same-shift reporting, and coverage to government minimums. Deliberately no stock soldier or tactical imagery: it reads as posturing to veteran and law enforcement buyers and as noise to civilian facility buyers; the sector signals credibility through discipline artifacts and real vehicles and people. Travis should confirm each field standard before the build goes live, since they are operational claims. The rotating function returns when Travis supplies more of his own photos.
- Modernization rules (Kevin, December 3, 2026): the interface must read as a current, modern site, not a dated one. Flat color only: no metallic, brushed brass, or gold gradient sheen effects on buttons, frames, bars, or any other element; the earlier build's gold gradient is rejected and the reference build has been switched to flat gold. Buttons are flat, solid palette colors with modern corner radii and clear hover states. Iconography is flat and modern too, using government symbology (columns, dome, shield, star, eagle forms) drawn in a contemporary line or solid style, never skeuomorphic or clip art. Imagery itself may be traditional (the Capitol, colonial and federal architecture, flags) while the site chrome around it stays modern. Nothing should look like the 1980s, 1990s, or 2000s.
- Implementation is staged on the repo branch concept-1-lean (site/index.html, site/styles.css, site/app.js) for Kevin's review before it merges to main. The two new image assets (site/assets/travis-grooms.jpg, site/assets/tegex-vehicle.jpg) are prepared locally; the GitHub connector cannot push binary files, so they land in the repo by Kevin's web upload or a token push.

## 7. Feedback log

- September 23 to October 20, 2026: logo and palette direction, section 2 above.
- October 20, 2026: "Let me know about website and costs. Need a basic online presence but don't want it to look super cheap either."
- November 3, 2026: scope answer, section 3 above.
- November 20, 2026, on the design concepts: "Received both. Thanks. I will take a deeper look this weekend and get back to you."
- November 30, 2026: questionnaire answers (section 4) and image feedback (section 5).
- December 3, 2026: sent the LinkedIn company page link. Later the same day, after Kevin told him an initial draft site would be out within 48 hours: "Thanks Kevin."

## 8. Open items awaiting Travis

- Short bio, promised separately.
- AI photos with logo on vehicles or employees, for the rotating photo function, in progress on his side.
- Service area, to be added as the company expands.
- Partners, testimonials, and past performance detail, later by his choice.

## 9. Handoff package

This specification is the handoff document for design and build work on this site, including mock ups by other designers or systems. Everything needed:

- This file: docs/SPECIFICATION.md in iamabotama/taggovsolutions (company facts, exact palette, scope and terms, questionnaire, concept catalogue, design direction, modernization rules).
- docs/DEVELOPMENT_SPEC.md in the same repo: the build specification (page structure, typography, images, technical requirements, launch checklist). It supersedes the design direction here wherever they differ.
- docs/QUESTIONS_FOR_TRAVIS.md in the same repo: every open question for Travis, with launch blockers marked. It replaces the former INTERVIEW_QUESTIONS.md.
- Reference build: branch concept-1-lean, site/index.html, site/styles.css, site/app.js. It implements the concept 1 direction with the exact palette, the credentials band, the Capitol watermark, the vehicle led hero, the Field standards section, and flat modern buttons. It is a reference, not a constraint; better mock ups are welcome as long as they honor sections 2 and 6.
- Assets in the repo: site/assets/brand-collateral.pdf (his brand sheet), brand-logo.svg, brand-mark.svg, capitol-clean.webp, capitol.webp, security-badge.svg, reference-icons/.
- Assets not yet in the repo (the connector cannot push binary files): site/assets/travis-grooms.jpg (his headshot) and site/assets/tegex-vehicle.jpg (his vehicle photo, cropped and color cleaned). They land by web upload or a token push before the branch can merge.
- Content status: facts from Travis are listed in sections 3 and 4. Everything else on the reference build (headline, capability descriptions, Why TAG and commitment copy, the Field standards wording) is placeholder derived from the design concepts, awaiting his interview answers and confirmations. Do not treat placeholder copy as approved claims.
- Open decisions: merge or replace the reference build after mock up review; Travis confirms the field standards and the public use of his prior firm names; bio still owed by Travis.
