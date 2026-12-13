# The Town

A one-page parallax site built with Angular: hero, introduction, three feature
blocks, a photo grid and a contact footer.

Live: https://omartarek70.github.io/town/

## Stack

- Angular 20, standalone components, `@angular/build`
- Plain CSS per component, no framework in the build
- Static output published to GitHub Pages

## Changes made to make it build and to fix it

Assembled from the two copies in the Drive folder. This is the later one (files
written 02:58-03:10), which carries the app config, `angular.json` and
`package.json`. Its `node_modules` came from a Windows machine, so it was
removed and reinstalled.

To build:

1. `home.css` and `foother.css` pointed their background images at
   `../imgs/the-town-bg-01.jpg` and `-02.jpg`, which exist nowhere in the
   project and stopped the build. They now use two of his own photographs:
   `the town.jpg` for the hero and `towmmmm.jpg` for the footer.
2. Templates loaded images as `../../assets/images/...`, which resolves outside
   the app and 404s. They are now `assets/images/...`, with the images copied
   into `public/assets/images`.
3. Built with `--base-href /town/` for the GitHub Pages path.

To fix it:

4. The intro photo was laid out at its natural 1920px, which made the page 2028px
   wide at every screen size. The section is now a block and the photo fills its
   column, so the page is exactly the viewport width at 1440, 390 and 360.
5. Phone layout: the nav wraps to two centred rows, the intro stacks its photo
   and text, the three feature blocks stack, the gallery goes one photo per row
   and the footer switches off the fixed background attachment.
6. The footer component was imported but never rendered. It is now in
   `app.html`, with his real links (email, GitHub, portfolio) in place of the
   template's placeholder copy and its subscribe box, which had no handler.
7. Placeholder copy replaced with real copy about the project in the hero, the
   introduction, the three feature blocks and the gallery heading.
8. Dead links: the nav now points at the real sections (`#intro`, `#work`,
   `#contact`), and the "Read More" button, which did nothing, is now a link to
   the repository.
9. `RouterOutlet` was imported and never used; removed, which clears the last
   Angular build warning.

No design, colour, type or photo was changed.
