# Edible Landscapes HI

Website for [@ediblehi](https://www.instagram.com/ediblehi/), handcrafted edible gardens on O‘ahu.

Plain static site, no build step. Edit `index.html`; Vercel redeploys on every push to `main`.

Contact details, consultation days/times and the minimum space size live in the `CONFIG` block at the top of the script in `index.html`.

## Homepage prototype (`/prototype`)

An exploratory redesign of the homepage lives in `prototype/index.html`. It reuses the photos and logo in the repo root and doesn't change the live site. On a deploy it's at `/prototype/`.

- **Look:** black, Heritage Olive `#809C38` and warm ivory `#F5F2E9`, with Libre Caslon Display headlines and Hanken Grotesk text. The repeated visual device is a plan-view line drawing (beds as rectangles, trees as canopy circles).
- **Find your garden:** three questions (space, harvest, landscape type) map to one of nine concepts in plain JavaScript (`NAMES`, `STYLE_TEXT`, `HARVEST` in the script). The harvest answer changes the plant list and bed labels. The concept's plan drawing is generated in SVG. "Book a consultation about this concept" carries the concept into the booking form.
- **Booking form:** it doesn't send anything yet. It builds a request summary to copy and send by Instagram DM, the same as the live site.
- **Placeholders:** hatched frames are photos still to shoot, each with a description of the shot. The founder story and two testimonials are tagged placeholders. The only quote used is the client review already on the live site. Process and benefit copy is a draft to confirm.
