# Task 4: Units, Box Model, Fonts

## Files
- `index.html` — page structure: a div containing an image and a button.
- `style.css` — styling for the page.

## How requirements are met
- **Structure**: `index.html` has a proper `<!DOCTYPE>`, `<title>`, and links `style.css`.
- **Body content**: a single `.image-box` div holds an `<img>` and a `<button>`.
- **25% left/right spacing**: `.image-box { margin: 10vh 25vw; }` — 25vw on each side.
- **10% top/bottom spacing**: same rule gives 10vh top and bottom.
- **Button styling**: gradient background (yellow → green), white bold text, custom font size using `vh`.
- **Box sizing**: `* { box-sizing: border-box; }` applied globally.
- **No scrolling**: all heights (image 65vh + gap 3vh + button 12vh = 80vh) plus the 10vh top/bottom margins sum to exactly 100vh, so the page never scrolls.
- **Viewport units**: widths/heights/margins/font-size all use `vw`/`vh`.
- **Final constraints respected**: no `flex`, no `overflow: hidden`, and no `position: relative` or `absolute` anywhere in the CSS.

## How to run
Open `index.html` in any browser (or serve the folder with a local server). Make sure `style.css` stays in the same folder.
