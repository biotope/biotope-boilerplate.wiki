## Storage / State Management
* [Redux](https://redux.js.org/) - State Management
* [Ducks Modular Redux](https://github.com/erikras/ducks-modular-redux) - Modular Redux pattern
* [Gordux](https://k94n.com/gordux-js-the-redux-pattern-in-vanilla-js) - Minimalistic Vanilla Redux pattern
* [State Machines](http://blog.cognitect.com/blog/2017/5/22/restate-your-ui-using-state-machines-to-simplify-user-interface-development) - Article about State Machines

## Reusable ES6 UI Components
* [Framework-Independent JavaScript Components](http://elijahmanor.com/talks/plain-js-comps/#/9/5) - POC approach of framework-independent UI components with adapters for jQuery, React ...

## jQuery Replacements
* [Sizzle](https://sizzlejs.com/) - jQuery Selectors (4KB minified / gzipped)
* [Micro-Frameworks Collection](http://microjs.com/) - Search engine for micro frameworks and libraries
* [Plain JavaScript](https://plainjs.com/javascript/) - Vanilla JS utilities for writing powerful web applications without jQuery
* [FetchAPI polyfill](https://github.com/github/fetch) - A window.fetch JavaScript polyfill

## OpenAPI Specification
* [Swagger](https://swagger.io/)
* [Gulp Swagger](https://github.com/gersongoulart/gulp-swagger) - Gulp plugin that parses Swagger specs in JSON or YAML format

## SSR
* [Razzle](https://github.com/jaredpalmer/razzle) - Create server-rendered universal JavaScript applications with no configuration

## Testing
* [Testing Gulp Tasks](https://snugug.com/musings/unit-testing-gulp-tasks/) - Using lazypipes for gulp task testing
* [Testing Gulp Taks - another approach](https://duske.me/simple-functional-tests-for-gulp-tasks/) - Using tasks in CommonJS or ES6 style
* [Gemini](https://github.com/gemini-testing/gemini) - Utility for regression testing of web pages using screenshots
* [BackstopJS](https://github.com/garris/BackstopJS) - Automated visual regression testing
=> First tests revealed that chrome headless renders fonts differently between Mac and Windows. Main target is to use it on our Jenkins (running a Linux Server). Here we have two problems: 1. BackstopJS needs manual approval of reference images;  2. Chrome Headless doesn't work easily on server machines