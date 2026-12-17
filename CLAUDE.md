# CLAUDE.md

Guidance for Claude Code sessions in this repo.

## What this is

A single static page, `index.html`: the "How is your GP practice paid?" calculator
(a toy model of the Carr-Hill formula) by Edge Health. It is published to GitHub
Pages at <https://edgehealth.github.io/gp_payment/> by
`.github/workflows/pages.yml` on every push to `main`.

## Rules

- **No build step.** Don't add npm, bundlers, frameworks or generated files.
- **Keep it self-contained.** All HTML, CSS and JS stay inline in `index.html`.
  The only other site files are in `assets/` (favicon, preview image, fonts).
  Don't add CDN scripts, analytics or other third-party requests.
- **Never commit to `main` directly.** Work on a branch and open a pull request.
  Merging to `main` deploys the live site.
- **Keep the Edge Health branding:** the colours in the `:root` CSS variables
  (navy `#242140`, blue `#0E55DE`, pink `#B62A8E` / `#E54F96` / `#F2A7CB`,
  light blue `#38B5FF` / `#9CDAFF`), the Be Vietnam Pro font (self-hosted in
  `assets/fonts/`), and the Edge Health logo SVG symbol (`#logo`).
- **Keep the caveats accurate.** If you change the model (weights, rate, factors),
  update the "How the model works" and "What it is not" notes in `index.html` and
  the matching README sections in the same change. Don't drop or soften the
  "toy model, not the official calculation" caveat.
- If the page's title or description changes, update the `<meta>` description,
  Open Graph and Twitter card tags to match.

## Checking changes

After any change, serve the folder (`python3 -m http.server 8000`) and check the page
in a browser: it loads with no console errors, the sliders and buttons update the
results, and it looks right in both light and dark mode and at mobile width.
