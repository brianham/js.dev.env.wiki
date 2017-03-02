
### To  Run:
1. Clone project: git clone https://github.com/brianham/js.dev.env.git
2. Install Node: https://nodejs.org/en/download/
3. Install package dependencies: npm install
4. Run: npm run start (or npm start)

### JavaScript Editors
* Options: Atom, WebStorm, Brackets, VSCode, Visual Studio (Node Tools), Eclipse, Netbeans
* Selected: VSCode (free, lightweight, built in terminal, good Git support, good Node support, rich plugin ecosystem)
* Installation: https://code.visualstudio.com/

### Automated Consistency
* EditorConfig Plugin
* Major IDEs supported
* How does editor handle common settings (tabs v spaces, indenting, line feed, etc)?
* .editorconfig
* Installation: http://editorconfig.org/#download

### Package Management
* Options: Bower, npm, JSPM, Jam, volo
* Selected: npm
* Installation: https://nodejs.org/en/download/

### Security Scanning
* Objective: Check project dependencies for known vulnerabilities
* Options:  retire.js, Node Security Platform
* Selected: Node Security Platform
* Details:
    * When to run? manually, npm install, prod build, pull request, npm start
    * Will run on npm start
    * npm install -g nsp
    * nsp check

### Development Webserver
* Options: http-server, live-server, Express, budo, webpack, Browsersync, Koa, hapi (walmart labs)
* Selected: Express (powerful, configurable, most popular)

### Automation
* Options: Grunt, Gulp, npm Scripts
* Selected: npm Scripts - use tools directly (no plugin), better docs, simple
* Notes:
    * Support pre and post hooks (prestart, start, poststart)
    * npm start = npm run start
    * Don’t need to install tools globally to run if using npm scripts (all items in node modules .bin added to PATH)
    * Package: npm-run-all : cross platform concurrency
    * Automate security check in parallel with web server on start

### Transpilers
* Options: Babel, TypeScript, Elm
* Selected: Babel (standardized JS, ES6 imports are statically analyzable - good intellisense)
* Details:
    * 2 methods of configuration: .babelrc, package.json
    * Question: transpile build scripts or use ES5? - transpiling build scripts
    * Usage: babel-node start

### Modules
* Module format options: Immediately-Invoked Function Expression(IIFE), Asynchronous Module Definition (AMD), CommonJS (CJS), Universal Module Definition (UMD), ES6 Modules
* Selected Module format: ES6 Modules (ES 2015 modules) - standardized, statically analyzable, improved autocomplete, intelligent refactoring, fails fast, dead code elimination, easy to read (named imports, defaults exports)

### Bundling
* Notes:
    * Take all js files and intelligently package them for target environment
    * npm uses commonJS pattern (great for Node, but browsers don't understand, need to bundle)
    * Improve Node performance (compile require calls)
* Options: Require.js (AMD pattern), Browserfy (CommonJS), Webpack, Ropllup, JSPM
* Selected: Webpack - more than just JS, includes CSS, images, fonts, html
* Webpack details
    * Webpack will bundle all assets into single file that will run in target environment
    * webpack.config.dev.js - configuration file (supports ES6 js)
    * entry: can define multiple entry points
    * multiple target: 'web' (other target, Electron)
    * Note: webpack won't actually generate any physical files for dev build, but will serve build from memory
    * loaders - teach webpack how to handle different file types

### Sourcemaps
* How do I debug transpiled and bundled code? A: Generate Sourcemaps
* Maps code back to original source
* Generate automatically as part of build process
* Only downloaded if you open developer tools
* webpack.config.dev.js - devtool: 'inline-source-map'

### Linting
* Objective: enforce consistency and avoid mistakes, rapid feedback
* Options: JSLint, JSHint, ESLint
* Selected: ESLint
* Configuring ESLint core decisions:
    1. config format?
    2. which build-in rules?
    3. warnings or errors?
    4. which plugins?
    5. use preset instead?
* config via package.json or eslintConfig
* Package: eslint-watch
    * wrapper around eslint that adds file watching capability
* not tied to webpack
* easily lint all files, even if not being bundled, build scripts, etc
* ESLint Recommended  (recommended preset rules)
* Why Lint via automated build process (vs simple editor integration)?
    * one place to check
    * universal configuration
    * part of continuous integration

### Testing
* Focus: automated unit testing (does not cover integration or UI testing)
* Decisions
    1. framework: Mocha
    2. Assertion Library: Chai
    3. Helper libraries: JSDOM
    4. where to run tests: Node
    5. where to place tests: alongside
    6. when to run tests: upon save
* Framework options: Mocha, Jasmine, Tape, QUnit, AVA, Jest
* Helper library: JSDOM, Cheerio
* Where to run tests?:
    * Browser: Karma, Testem
    * Headless Browser: PhantomJS
    * In-memory DOM: JSDOM - selected

### Continuous Integration
* Options: Travis, Appveyor, Jenkins, CircleCI, Semaphore, SnapCI
* Selected: Appveyor (Windows)