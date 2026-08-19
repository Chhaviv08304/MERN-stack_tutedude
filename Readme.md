# TD4 — CSS Hero Section: Suds & Co. Laundry

## What's here
- `index.html` — markup for the navbar and hero section
- `style.css` — all styling
- `Readme.md` — this file

## How it meets the task
- **Navbar**: Logo on the left, `Home / Services / About Us / Contact Us` links, username on the right. Built with `display: inline-block` on the nav items (no flexbox) — the logo, link group, and user block are three inline-block columns sized by width %, aligned with `vertical-align: middle`.
- **Hero section**: Two inline-block divs.
  - **Left div**: eyebrow label, heading, description, and a "Book a Service Today" button.
  - **Right div**: a custom hand-built SVG illustration (washing machine + drifting soap bubbles) instead of a stock photo, so there's no external image dependency or licensing question — swap in `<img src="...">` here if a real photo is preferred.
- **Viewport fit**: `html, body { overflow: hidden }` plus `.hero { height: calc(100vh - navbar height) }` and `vw`/`vh`-based sizing throughout, so the whole section fits on one screen with no scrollbar on desktop widths. A `@media (max-width: 860px)` fallback re-enables scrolling and stacks the layout for small screens, since a fully non-scrolling hero isn't usable on mobile.

## Design notes
- Palette: foam white, soap blue, deep navy, coral CTA, teal accent — a "clean/soap" theme rather than a generic template palette.
- Type: Fraunces (display serif) for the heading, Inter for body/nav text.
- Signature element: the bubble-framed washing machine illustration with softly floating bubbles (animation respects `prefers-reduced-motion`).

## To submit per the portal's guidelines
1. Open `index.html` in a browser and confirm it renders correctly.
2. Zip this folder.
3. Rename the zip to `YourName_Task5.zip`.
4. Upload the zip and the deployed link to the submission portal.
