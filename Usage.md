## Contents
1. <a href="default">Default Task</a>
1. <a href="ext">Reverse Proxy</a>
1. <a href="appxdev">Developing Hosted Apps</a>
1. <a href="deploy">Deploying as a Static Site to GitHub Pages</a>

<a name="default" />
## Default Task

To run the default task, just run:
```sh
gulp
``` 
The default tasks contains the following tasks:
### Clean
This task deletes everything in the currently in the `dist` directory. This ensures there is a clean build every time.

### Lint
This task will lint your JavaScript files using [JSHint](http://jshint.com/). Linting helps to detect errors and potential problems in your JavaScript code. You can configure the linting rules by editing `src/.jshintrc`.

### Sass
This task copies your CSS files from `src/css` to the `dist/css` directory. In addition to copying the CSS files, it will also automatically prefix any properties that may require vendor prefixes (e.g. `-ms` or `-webkit`).

If you use want to use [SASS](http://sass-lang.com/), the task will also automatically compile those files to CSS as well.

### Images
This task copies your images from the `src/img` to the `dist/img` directory. Image optimization may be added to this process at a later date.

### JS
This task copies your JavaScript files from the `src/js` folder to the `dist/js` folder.

### Markup
This task copies your html documents from the `src/html` to the `dist` folder.

**Note:** unlike the Images, JS, and SASS tasks, this task copies the files to the root of the `dist` directory. This should be taken into account when linking your CSS and JavaScript files.

### Misc

### Watch/Browser-Sync

### Browserify

