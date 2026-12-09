# Oscar Su — UX220 Assignment 3

Responsive single-page portfolio based on the black, red and grey Lab 7 concept, with four expanded project rows.

## Publish
Upload `index.html`, `styles.css`, `theme.css` and the `assets` folder to the root of a public GitHub repository. Enable GitHub Pages from `main` / `(root)` in Settings > Pages. No build step is necessary. `styles.css` is precompiled Tailwind CSS; `theme.css` is the original AI-assisted Tailwind theme.

## Editing
Edit text and image paths in `index.html`. Each gallery button has `data-src`, `data-alt` and `data-caption` attributes, plus a thumbnail image. Gallery styling and a small JavaScript handler are in `index.html`. To rebuild Tailwind after changing theme or utilities, install `tailwindcss` and `@tailwindcss/cli` and run `npx @tailwindcss/cli -i theme.css -o styles.css`.

## Media
Images come from the student's supplied coursework and screenshots, including the completed NightSafe prototype, research presentation, Makerspace design and original graphic design submissions. The flight-study title slide containing student IDs and email addresses is excluded. The Coachella campaign is a student design concept, not an official festival promotion. Group projects are described as team work.

## Accessibility
Keyboard-operable gallery buttons, descriptive image alternatives, semantic headings, visible focus and automatic light/dark themes are included. Run axe DevTools on the published page and capture the actual results.
