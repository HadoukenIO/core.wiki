_Source: https://github.com/openfin/runtime/blob/v8/develop/docs/tutorial/debugging-main-process-node-inspector.md_

### Setting up:
1. Tested with Node v6.11.0
2. Install [Python 2.7](https://www.python.org/downloads/)
3. `npm install -g node-gyp` **Try installing locally and mark here if it worked installing it locally**
4. `npm install node-inspector`
5. `npm install node-pre-gyp`
6. `node_modules\\.bin\\node-pre-gyp --target=1.6.11 --runtime=electron --fallback-to-build --directory node_modules\\v8-debug\\ --dist-url=https://atom.io/download/atom-shell reinstall` (Windows)
7. `node_modules\\.bin\\node-pre-gyp --target=1.6.11 --runtime=electron --fallback-to-build --directory node_modules\\v8-profiler\\ --dist-url=https://atom.io/download/atom-shell reinstall` (Windows)

### Running:
1. `"arguments": "--debug=5858"` in app config
2. `set ELECTRON_RUN_AS_NODE=true && "%localappdata%\\OpenFin\\runtime\\8.56.23.9\\OpenFin\\openfin.exe" node_modules\\node-inspector\\bin\\inspector.js` (Windows) **Change 8.56.23.9 to any v8 version you have**
3. http://127.0.0.1:8080/debug?ws=127.0.0.1:8080&port=5858 in Chrome