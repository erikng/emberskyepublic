# [emberskyegomez.com](https://emberskyegomez.com/)

## Local development

Use the Node version in `.nvmrc` and the npm version listed under `packageManager` in `package.json`.
Run `npm ci` and `npm run dev` to start Astro. To test a production build, run
`npm run build` followed by `npm run preview`.

## Publishing

GitHub Actions builds pull requests against `master`. A push to `master` or a manual run
on that branch publishes `dist/` to GitHub Pages. The domain is in `public/CNAME`.

Check the `css-select` and `css-what` overrides for SVGO when updating Astro.
The fonts and their licenses are in `public/fonts/`.

The page uses only Ember’s first and middle names. Stickers disappear when you reload. Keep the `noindex` directive on both the home page and the 404 page.
