_Source: https://github.com/electron/electron/blob/v1.6.11/docs/tutorial/debugging-main-process-node-inspector.md_

**Note: this is a stripped-down version of instructions that works. If you experience problems, refer to the source above**

**Note: works on v6, v7 and v8**

### Setting up:
1. Node _(v6.11.0)_
2. `npm install node-inspector` _(v1.1.1)_ in your HadoukenIO/core directory

### Running:
1. Launch an OpenFin app with `"arguments": "--debug=5858"` in app config
2. Launch the installed node-inspector

`ELECTRON_RUN_AS_NODE=true /Path/To/Built/Runtime/ExeFile/openfin.exe node_modules/node-inspector/bin/inspector.js`

or, if your are running from a vanilla windows terminal

`set ELECTRON_RUN_AS_NODE=true /Path/To/Built/Runtime/ExeFile/openfin.exe node_modules/node-inspector/bin/inspector.js`

3. Console should read: `Visit http://127.0.0.1:8080/?port=5858 to start debugging`