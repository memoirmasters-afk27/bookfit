# BookFit — GitHub Pages starter

A free, static, browser-based proof of concept for adjusting Microsoft Word `.docx` manuscripts to popular book trim sizes.

## Publish on GitHub Pages
1. Create a public GitHub repository called `bookfit`.
2. Upload `index.html` and `.nojekyll` to the repository root (do not upload the ZIP itself).
3. Go to Settings → Pages → Build and deployment → Deploy from a branch.
4. Choose `main` and `/ (root)`, then Save.
5. After GitHub completes deployment, visit `https://YOURUSERNAME.github.io/bookfit/`.

## Features
- Responsive visual concept inspired by a premium editorial design.
- Local-browser DOCX processing using JSZip (loaded from Cloudflare CDN).
- Adjusts Word page dimensions and section margins; offers preset Normal paragraph style changes.
- Four trim sizes, three simple text-style presets.

## Important limitations
- Not a professional typesetting engine. The app does not guarantee print-ready layout, pagination, chapter detection, headers/page numbers, correct verso/recto sequencing, or complex-layout preservation.
- It overwrites page-size and margin settings across existing sections, so documents with intentional mixed orientations need manual review.
- Changes to the Normal style may not affect text with direct formatting or custom styles.
- The document is never sent to BookFit's server, but JSZip is loaded from a third-party CDN and requires an internet connection to load.
- Always use a copy and inspect every page in Word before publishing.
- Repo source is public. Do not put private manuscripts into the repository.
