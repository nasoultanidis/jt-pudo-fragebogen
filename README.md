# PUDO Partner Questionnaire (Demo)

Static demo questionnaire for potential PUDO (pick-up/drop-off) partner shops of a parcel network, styled after J&T Express.

**Demo / draft only.** Not an official J&T Express form. Answers are not submitted or stored; everything runs in the browser.

## Contents

- `index.html`: the whole questionnaire (HTML, CSS and JS inline). Five steps (Shop, Capacity, Experience, Interest, Contact) with progress indicator, required-field validation, a summary page and a "Download answers (JSON)" button.
- `.github/workflows/pages.yml`: deploys the repository root to GitHub Pages via GitHub Actions on push to `main` or manual run.

## Local use

Open `index.html` in a browser. No build step, no server needed.

## GitHub Pages

After pushing to a GitHub repository, set *Settings > Pages > Source* to "GitHub Actions". The page carries `noindex,nofollow`.
