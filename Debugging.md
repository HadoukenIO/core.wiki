_Source: https://github.com/openfin/runtime/blob/v8/develop/docs/tutorial/debugging-main-process-node-inspector.md_

**Note: this is a stripped-down version of instructions that works. If you experience problems, refer to the source above**

**Note: works on v6, v7 and v8**

### Setting up:
1. Node _(v6.11.0)_
2. `npm install node-inspector` _(v1.1.1)_

### Running:
1. `"arguments": "--debug=5858"` in app config
2. `set ELECTRON_RUN_AS_NODE=true && "%localappdata%/OpenFin/runtime/8.56.23.9/OpenFin/openfin.exe" node_modules/node-inspector/bin/inspector.js` (Windows) **Change 8.56.23.9 to v8 you have**
3. http://127.0.0.1:8080/debug?ws=127.0.0.1:8080&port=5858 in Chrome