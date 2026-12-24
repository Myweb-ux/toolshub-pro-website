# ToolsHub Pro — Website Preview

A responsive, client-side online tools website built with HTML, CSS, Bootstrap 5 and vanilla JavaScript.

## Run it
1. Extract the ZIP.
2. Open `index.html` in a modern browser. For best results, use a local web server or your editor's preview feature.
3. Internet access is required to load Bootstrap, icons, fonts and PDF processing libraries from CDNs.

## Included
- Responsive dashboard, category navigation, search, favorites and recent history.
- Light/dark theme.
- 30 listed tools across Image, PDF, Text, Developer and Calculators.
- Working browser-based tools for supported operations.
- Local browser storage for theme, favorites and recent tools.
- Reserved discreet banner-ad placements only; no paid website subscription or ad-removal plan.

## Important limitations in this preview
- This is the website-first frontend prototype. It has no backend.
- AdMob is an Android app advertising SDK, not a website ad solution. The dashboard includes a clearly labelled ad placeholder. A website could use an appropriate web advertising product such as AdSense after approval and policy review.
- For Android, native AdMob and Google Play Billing must be integrated after the website is tested and packaged with Capacitor.
- PDF compression here rewrites the PDF structure and cannot guarantee a smaller file. JavaScript minification is a basic whitespace/comment cleaner, not a production-grade parser.
- PDF export tools use third-party CDN libraries. Some tools therefore require internet access to load their processing libraries.
- The privacy policy is a draft and must be completed before public launch.

## Project structure
- `index.html` — app shell and views
- `css/style.css` — layout, components, responsive design and themes
- `js/app.js` — tool catalogue, navigation, local storage and tool logic
- `privacy-policy.html` — draft privacy policy


## Dedicated tool pages
Every tool now has its own standalone `.html` page (for example, `img-compress.html`, `pdf-merge.html`, and `word-count.html`). Selecting a tool from the homepage opens its own page instead of a modal. Shared styles and tool logic remain in `css/style.css` and `js/app.js`. The website monetization design uses discreet banner-ad placeholders only; there is no subscription or ad-removal page. Replace the placeholders with approved website ad-network code only after the site is approved.
