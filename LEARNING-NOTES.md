# Portfolio Project Learning Notes

These notes explain the choices and concepts used while building the portfolio. They are for learning and project documentation, not public portfolio content.

## Project direction

- This is Fomba Bockarie's public developer portfolio, with projects, technical explorations, skills, and room for future achievements.
- Project status must be accurate. AgriSalone OS, Pricegent, and Cybersecurity Lab are currently marked in progress.
- Contact links, repository links, live product demos, and project-specific collaboration availability are not known yet, so the site must not make them up.

## Technical choice

- **HTML** describes the page structure and meaning. Semantic elements such as `nav`, `main`, and `section` help browsers, assistive technology, and search engines understand it.
- **CSS** controls layout, color, typography, responsive behavior, and focus/hover states. CSS custom properties keep repeated design values consistent.
- **JavaScript** adds small interactions such as the mobile navigation and expandable project details; it is not needed to render the main content.
- **GitHub Pages** can host static HTML, CSS, and JavaScript directly. There is no server, database, or build step to maintain for this version.
- The owner selected this plain-web stack to keep the portfolio professional while making the code approachable to inspect and learn from.
- **Geist** is self-hosted as a WOFF2 variable font so typography works without a third-party font request. Its open font license is included in `fonts/OFL.txt`.

## Project structure

- `index.html` contains the portfolio content and semantic sections. Edit this file to update project descriptions, statuses, skills, research topics, achievements, and contact placeholders.
- `styles.css` contains the design system, layouts, responsive breakpoints, and reduced-motion rules.
- `script.js` provides the small-screen navigation behavior. Project details use the native HTML `<details>` element, so they still work without JavaScript.
- `fonts/Geist-Variable.woff2` is the self-hosted typeface; `fonts/OFL.txt` is its license.
- `PRODUCT.md` records confirmed product facts. This file records the technical learning and publishing steps.

## First design iteration: hero message hierarchy

- The first draft repeated two similar statements in the hero. The revision uses the supplied tagline once as the lead and moves the professional role beneath it in muted text.
- The lead uses a fluid font size and a wider text measure so it stays prominent without wrapping into too many lines on a desktop screen.
- This is a content-hierarchy change: the copy is still Fomba's, but its order, emphasis, and spacing change what visitors notice first.

## Updating the portfolio truthfully

- Replace “Not provided yet” only when the real repository, demo, project technology, collaboration availability, or contact URL is known.
- Add achievements only when they are genuine and can be described accurately.
- The supplied profile photo is stored at `images/fomba-bockarie-profile.jpg` and displayed with responsive `object-fit: cover`; adjust `object-position` in `styles.css` if the crop needs changing.
- AgriSalone OS is the current name for the agricultural project. It includes offline GPS plot mapping, plot area estimates, and admin-managed farmer updates. Its supplied marketplace image is a prototype, not a live-app screenshot; the project card labels it as a prototype preview.
- The other project visuals are labelled concept illustrations, not screenshots. Replace them only with real project screenshots or demos.

## Preview and deployment

- Preview locally by opening `index.html` in a browser or by using the VS Code Live Server extension.
- For GitHub Pages, push the static files to a GitHub repository, then choose the repository's `main` branch and root folder in **Settings → Pages**. GitHub Pages will publish `index.html` without a build command.
- After publishing, add the final site URL and verify all navigation and links from the deployed site.
