# Krishna // AI Reels — landing pages

Two static pages for the "Krishna // AI Reels" product:

- `index.html` — free starter guide (lead page)
- `blueprint.html` — paid Full Blueprint offer ($5)
- `assets/style.css` — shared design system (dark + gold, Hi8/VHS look)

## Before this goes live

- **Checkout link**: the buy buttons on `blueprint.html` currently point to `#buy` as placeholders. Wire them to your real checkout (Stripe Payment Link, Gumroad, Lemon Squeezy, etc.) by replacing the `href="#buy"` values.
- **Photos**: the step/spread visuals are CSS-only placeholders (no real photos could be pulled in from the live site while building this). To use your actual Hi8/VHS renders, drop images into `assets/images/` and set them as a `background-image` on the matching `.step-media` / `.spread-page` element in the HTML.
- **Free guide delivery**: if the free guide should also be emailed/downloadable, add a form or download link in `index.html`'s hero.
