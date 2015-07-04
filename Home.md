[[images/yoappx-480.gif]]

### Contents
1. <a href="#what">What is AppX Generator?</a>
1. <a href="#features">AppX Generator Features</a>
1. <a href="#how">How To Begin</a>

<a name="what" />
## What is AppX Generator?

The Yeoman generator for AppX lets you quickly and easily set up a project for building websites and Windows 10 Hosted Apps.
[![asciicast](https://asciinema.org/a/5ucpi22l0zcro1o2j5qn989c6.png)](https://asciinema.org/a/5ucpi22l0zcro1o2j5qn989c6)

<a name="features" />
## AppX Generator Features

The scaffolded out project includes the following tools, tasks, and workflows:

- [Browserify](http://browserify.org/) (with [browserify-shim](https://github.com/thlorenz/browserify-shim))
- Windows 10 Hosted App Build System
- [Watchify](https://github.com/substack/watchify) (caching version of browserify for super fast rebuilds)
- [SASS](http://sass-lang.com/) (super fast libsass with [source maps](https://github.com/sindresorhus/gulp-ruby-sass#sourcemap), and [autoprefixer](https://github.com/sindresorhus/gulp-autoprefixer))
- [BrowserSync](http://browsersync.io) for live reloading and a static server
- [Image optimization](https://www.npmjs.com/package/gulp-imagemin)
- Error handling in the console [and in Notification Center](https://github.com/mikaelbr/gulp-notify)
- Shimming non common-js vendor code with other dependencies (like a jQuery plugin)
- Multiple bundles with shared dependencies
- Separate compression task for production builds

<a name="how" />
## How to Begin

To begin creating your own websites and Windows 10 Apps using the AppX Generator, please visit the [Getting Started](https://github.com/MicrosoftEdge/generator-appx/wiki/Getting-Started) page in the sidebar.

If you would like to get up and running ASAP and you already have Git, NodeJS and NPM installed, please visit the [Quick Start](https://github.com/MicrosoftEdge/generator-appx/wiki/Quick-Start) page in the sidebar for a condensed version. NOTE: the Quick Start assumes basic familiarity with the command line.