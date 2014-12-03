### gulp jade

Compile *.jade* files from `app/source/*/templates/` into *.html* files to `app/source/*/dist/`

### gulp templates

Combine all *.html* files into one distributive file to work with browserify.

### gulp scripts

Launch browserify on `app/source/*/*page.js`

### gulp min-js

Launch uglify(minify js) on `app/public/js/**/*.js`

### gulp min-css

Minify css from `app/public/stylesheets/*.css` to `app/public/stylesheets/min/*.css`

### gulp watch

Watch file changes and runs when file has been edited.

### gulp

Runs `gulp scripts` and watch task `gulp watch` afterwards.