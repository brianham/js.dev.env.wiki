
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