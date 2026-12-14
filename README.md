# Personal website starter — Evan DeFrancesco

Minimal academic-style static website ready for a **GitHub user site**. No build step, dependencies, or JavaScript necessary.

## Preview locally

From this directory, run `python3 -m http.server 8000` and open http://localhost:8000.

## Publish to GitHub Pages

1. Create a **public** repository named `YOUR-USERNAME.github.io` (replace with your real GitHub username).
2. Upload **the contents of this folder** (not the enclosing folder) to the repository root, including the `.nojekyll` file.
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Visit `https://YOUR-USERNAME.github.io/` once GitHub has published it.

## Edit before publishing

- Replace `YOUR-USERNAME`, `YOUR-LINKEDIN`, and `YOUR-EMAIL@example.com` in **all HTML files**.
- Review biographical descriptions, job dates, and research claims for accuracy.
- Complete the BA institution on `research.html` and `cv.html`.
- Change `© 2026` in the footer as appropriate.
- Add actual publication citations rather than leaving them implied; writing topics are expressly *unpublished ideas*.
- Add CV PDF later as `assets/evan-defrancesco-cv.pdf` and link to it from `cv.html`.
- All pages share styles via `assets/style.css` and have no build tool.

## Notes

The site uses Google Fonts (Libre Baskerville and DM Sans), with system font fallbacks. For fully offline or privacy-oriented hosting, remove the first `@import` line in `assets/style.css`.
