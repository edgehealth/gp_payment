# gp_payment

**How is your GP practice paid?** An interactive calculator built by
[Edge Health](https://www.edgehealth.co.uk) that explains the Carr-Hill formula,
which shares out core (global sum) funding to GP practices in England.

**Live site:** <https://edgehealth.github.io/gp_payment/>

## What the model does

You describe a practice (list size, age mix, recorded illness, unrecorded illness,
new registrations, care home residents, rurality and local staff costs) and the page
shows its weighted list, estimated yearly global sum payment, expected appointments
and funding per appointment, plus which adjustments push the payment up or down.

- Each patient is weighted by age and sex using the published Carr-Hill workload
  index (a man aged 5 to 14 = 1, a woman aged 85+ = 6.72).
- The list is then adjusted for recorded illness and mortality, new registrations
  (1.46 times the work in year one), care home residents (1.43), rurality and local
  staff costs.
- The weighted list is scaled so an average practice's weighted list equals its real
  list, then paid at £123.34 per weighted patient (2025/26).
- Appointments assume around 5.5 a year for an average patient (all staff), rising
  with the same workload weights.

## What it is not

- A simplified toy for understanding the formula, not the official calculation or a
  forecast of any practice's income.
- The illness, rurality and staff cost adjustments are approximations of the real
  indices, and the global sum is only around half of practice income (QOF, enhanced
  services and PCN funding are separate).
- Sources: Carr-Hill workload index (GMS global sum allocation formula); NHS England,
  2025/26 GP contract;
  [Reviewing Primary Care Funding and the Carr-Hill Formula](https://www.york.ac.uk/media/healthsciences/images/research/prepare/reportsandtheircoverimages/Reviewing-Primary-Care-Funding.pdf),
  Universities of Manchester and York, 2026.

## Repository layout

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: HTML, CSS and JavaScript in one file. No build step. |
| `assets/` | Favicon, link-preview image and the self-hosted Be Vietnam Pro font. |
| `.github/workflows/pages.yml` | Deploys the site to GitHub Pages on every push to `main`. |
| `.nojekyll` | Tells GitHub Pages to serve files as they are, without Jekyll. |

Only `index.html`, `.nojekyll` and `assets/` are published. The README, CLAUDE.md
and workflow files are not.

## View it locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Use a local server, not `file://`, so the
fonts and images load the same way they do on the live site.

## Update the page

1. Create a branch from `main` (`git switch -c my-change`).
2. Edit `index.html` (or files in `assets/`) and check the page locally in a
   browser: sliders and buttons work, no errors in the console, light and dark mode
   both look right.
3. If you change the model, update the "How the model works" and "What it is not"
   notes in `index.html` and the matching sections of this README.
4. Push the branch and open a pull request into `main`.
5. When the PR is merged, the **Deploy to GitHub Pages** workflow publishes the site.
   Watch it under the repository's **Actions** tab; the live site updates within a
   minute or two of it finishing.
