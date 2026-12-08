# TEGEX Government Solutions — website

A dependency-free, responsive single-page marketing site for Exsupero, Inc. dba TEGEX Government Solutions. It is static HTML, CSS, and vanilla JavaScript with no build step. The default design is a monochrome editorial look; a single control switches the whole page to the client's navy-and-gold brand palette. Photography supplies the color in both themes.

## Run locally

```sh
python3 -m http.server 3000 --directory site
```

Open http://localhost:3000. Deploy the contents of `site/` to any static host. All asset paths are relative, so the page works at a repository path or a custom-domain root.

## Structure

`site/index.html` contains the semantic page, the SVG icon sprite, and the two dialogs. `site/styles.css` contains both themes; the mono palette is defined in `:root` and the brand overrides under `html[data-theme="brand"]`. `site/app.js` contains the theme switch, mobile menu, contact sheet, hero carousel, scroll progress, active navigation, and footer year.

`site/assets/` contains the logos, licensed stock photos (Adobe Stock IDs in the filenames), the founder portrait crops, the social card, and the touch icon. `site/manus-routes.json` sets the page title. The project documentation remains in `docs/`, beginning with `docs/DEVELOPMENT_SPEC.md`.

## The Mono / Brand switch

The control lives in the site configuration near the top of `site/index.html`:

```js
window.TEGEX_CONFIG = {
  themeSwitcher: true,
  defaultTheme: "mono",
  showDraftFieldStandards: true
};
```

With `themeSwitcher: true`, a **Mono / Brand** pill appears in the desktop header and in the mobile menu. Clicking it switches the palette, and the visitor's choice is remembered in `localStorage` under `tegex-theme`.

To turn the button off later, change `themeSwitcher` to `false`. Both pills disappear and the site uses `defaultTheme`; any stored visitor preference is ignored. No other code changes are needed.

`defaultTheme` accepts `"mono"` or `"brand"`. It is the look when no stored choice exists, and the forced look when the switch is off.

## Draft content and launch blockers

`showDraftFieldStandards` controls the **How we run a post.** section. It is `true` for review; set it to `false` to hide the section until Travis confirms the four claims. The section is also marked with an HTML comment in `site/index.html`.

The credentials band shows `[CAGE]` because the client-supplied CAGE value, `277AC9`, is six characters rather than the standard five. Confirm the code on SAM.gov and replace the placeholder before launch. The placeholder is marked with an HTML comment.

The hero uses licensed stock photography. Travis's branded vehicle photo was not used because it has not been verified for the site; a confirmed photo can replace the Capitol slide later.

The site is deliberately `noindex, nofollow`, and `site/robots.txt` disallows all crawlers until launch. Remove both at launch. The absolute `og:url`, `og:image`, and JSON-LD URLs point to `taggovsolutions.io`; update them if the launch domain changes.

## Deployment

The source repository is `iamabotama/taggovsolutions`; the Pages repository is `iamabotama/taggovsolutions.io`. The workflow in `.github/workflows/deploy-pages.yml` deploys `site/` when `main` is pushed, or when it is run manually.

This build is on the `mono-brand-theme` branch. Pushing the branch does **not** deploy it. Review it with the compare link, then merge to `main` when approved. No workflow, Pages setting, or DNS change is part of this branch.
