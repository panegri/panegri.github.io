# panegri.github.io

Static bilingual academic/professional website for Pablo Augusto Negri.

## Structure

- `index.html` — English home page (recommended default for international academic visibility)
- `es/index.html` — Spanish version
- `assets/css/styles.css` — shared responsive style sheet
- `assets/img/profile.svg` — temporary PN monogram; replace with a personal photo if desired
- `docs/Pablo_Negri_CV_EN.pdf` — English CV
- `docs/Pablo_Negri_CV_ES.pdf` — Spanish CV
- `robots.txt` and `sitemap.xml` — basic search-engine discovery
- `.nojekyll` — keeps GitHub Pages in simple static-file mode

## Publish on GitHub Pages

For a repository named `panegri.github.io`, upload **the contents of this folder to the repository root** (not the containing folder itself).

1. Open the `panegri.github.io` repository on GitHub.
2. Replace the existing placeholder files with these files/folders.
3. Commit to the default branch (`main` is typical).
4. In **Settings → Pages**, use **Deploy from a branch**, select the default branch and `/ (root)`.
5. After GitHub finishes deployment, visit `https://panegri.github.io`.

## Add a profile photo

The current site uses `assets/img/profile.svg`, an initials placeholder. To use a photo:

1. Add a square image such as `assets/img/profile.jpg` (ideally 800×800 px or larger).
2. In both `index.html` and `es/index.html`, change the image source from `profile.svg` to `profile.jpg`.
3. Keep the same `avatar` CSS class; it will crop the image to a circle automatically.

## Updating content

The site is intentionally framework-free: no build step, package manager or JavaScript is required. Edit the HTML directly and commit.

For publications, keep a short selected list on the home page and use Google Scholar as the complete bibliography. For projects, link to the relevant GSI/LIV/project pages instead of duplicating long descriptions.

When the CV changes, replace the PDFs in `docs/` while keeping the same filenames so the website links remain valid.
