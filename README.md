# Hongming Shen's homepage

Source for my academic homepage. Plain HTML and CSS, no build step.

- `index.html`: all page content. Each paper is one `<article class="paper">` card; add `highlighted` to the class to feature it. Cards are shown in the order they are written: the featured ones first, then the rest newest first. Each card has an `id`; the tags under each research area (`<a class="tag" href="#id">`) jump to the papers of that area. The filter buttons are built from each card's `data-year` and `data-venue`. The order of the venue buttons is set by `venueOrder` in the script at the bottom of the page. The Research Robots section has one tile per platform (`<article class="robot">`), with a 3:2, 600×400 photo `images/robot_*.jpg`.
- `stylesheet.css`: fonts, colors, and layout.
- `images/`: portrait, favicon, and paper thumbnails (16:9, 480×270). Papers with a demo video use an animated `.webp` cut from it; the others use a `.jpg` of a figure from the paper. Thumbnails of non-featured papers are loaded lazily, since those cards are further down the page.
- `data/`: downloadable files such as the CV.

Preview locally (only reachable from this machine):

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open <http://localhost:8000>.

Based on [Jon Barron's website](https://github.com/jonbarron/jonbarron.github.io).
