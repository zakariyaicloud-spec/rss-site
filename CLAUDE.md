# R-S-S website: notes for Claude

This repo is a static copy of r-s-s.com (originally WordPress + Divi), hosted free on GitHub Pages.

## How the site is laid out
- Each page is `<page-name>/index.html`. The homepage is `index.html` at the root.
- Images and PDFs are in `wp-content/uploads/`.
- Styles are in `wp-content/et-cache/` (Divi) and `wp-content/themes/`. Change these only if you have to.
- Fonts are in `fonts/rss-fonts.css`. Body text is Hanken Grotesk. Headings use a free stand-in for FF Utility (Exo 2, adjusted so every character has the original's width). The fonts are embedded in that file, so don't link Adobe/Typekit fonts.
- `.nojekyll` must stay in the root, or GitHub Pages will skip some files.

## Rules when editing
- Keep every link **relative** (e.g. `../about-us/index.html`). Never start a link with `/`, because the site may be served from a sub-folder (`username.github.io/repo-name/`).
- When you change something that appears on every page (menu, footer), change it in **every** `index.html`.
- Check the change on desktop (1280px) and phone (390px) widths before pushing.
- Every push to `main` goes live about a minute later.

## Known gaps (not done yet)
- The forms (Contact, Ecliptica, Careers, Training course) display but don't send. They need a form service (e.g. Formspree) set up with the company's email.
- The blog search box relied on WordPress and doesn't work.
- There's no `sitemap.xml`, `robots.txt` or `404.html` yet.
- The homepage social feed (Elfsight) only works on the domain it's registered to.
- r-s-s.com itself still points at the old agency site. To switch, add a `CNAME` file containing `r-s-s.com`, set the custom domain in the repo's Pages settings, and change only the website (A/CNAME) records at GoDaddy. Keep the email (MX/TXT) records unchanged.
