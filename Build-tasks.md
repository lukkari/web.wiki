### `npm run build`

> Runs `npm install` and `npm run gulp prod`


### `npm run gulp prod`

> Builds project for production.


### `npm run gulp jade`

Runs: `npm run gulp jade-{pageName}` for each page name.

> Compile *.jade* files from `app/source/{pageName}/templates/` into *.html* files to `app/source/{pageName}/dist/`


### `npm run gulp templates`

Runs: `npm run gulp templates-{pageName} for each page name.

> Combine all *.html* files into one distributive file in `app/source/{pageName}/templates/index.js` to work with browserify.


### `npm run gulp scripts`

Runs: `npm run gulp scripts-{pageName}` for each page name.

> Launch browserify on `app/source/{pageName}/{pageName}page.js`


### `npm run gulp clean`

> Remove all builds and minified files.


### `npm run gulp-clean-css`

> Remove minified css files.


### `npm run gulp-clean-min-js`

> Remove minified js files.


### `npm run gulp min-js`

> Minify js files.