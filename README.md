# The Town

A parallax landing page built with Angular: hero, introduction, three feature
blocks, a photo grid and a footer component, in one page with no routing.

Live: https://omartarek70.github.io/town/

## Stack

- Angular 20, standalone components, `@angular/build`
- Plain CSS per component
- Static output published to GitHub Pages

## What was changed to make it build

Assembled from the two copies in the Drive folder: this is the later one (files
written 02:58-03:10), which carries the app config, `angular.json` and
`package.json`. Its `node_modules` came from a Windows machine, so it was
removed and reinstalled here.

Three edits, all mechanical:

1. `src/app/home/home.css` and `src/app/foother/foother.css` pointed their
   background images at `../imgs/the-town-bg-01.jpg` and `-02.jpg`, which exist
   nowhere in the project and stopped the build. They now use two of his own
   photographs already in the folder: `the town.jpg` for the hero and
   `towmmmm.jpg` for the footer.
2. Templates loaded images as `../../assets/images/...`, which resolves outside
   the app and 404s in `ng serve` and on Pages. They are now `assets/images/...`
   and the images are copied into `public/assets/images` so they ship.
3. Built with `--base-href /town/` for the GitHub Pages path.

Nothing else in his components, styles or copy was touched.

## Known, left as his

- `Foother` is imported in `app.ts` but not used in `app.html`, so the footer
  component does not render. Angular reports it as a warning. His markup.
- The introduction section lays its photo out at the natural 1920px, so the page
  is wider than the screen at every width. His CSS, not changed.
