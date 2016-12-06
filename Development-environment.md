## Getting Started

[Visual Studio Code](https://code.visualstudio.com) is a recommended code editor for **Glow** development. Repository includes optimal predefined settings for VS Code to simplify debugging and keep up the coding conventions of the project.

## Recommended extensions

When project is opened for the first time in VS Code, editor will suggest to install the following extensions:

* [CoffeeLint](https://marketplace.visualstudio.com/items?itemName=slb235.vscode-coffeelint) to highlight CoffeeScript errors
* [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)
* [Debugger for Firefox](https://marketplace.visualstudio.com/items?itemName=hbenl.vscode-firefox-debug)
* [Debugger for iOS Web](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-ios-web)

Consider installing them for more productive development.

**NOTE:** debugging on iOS 10 devices is temporarily not supported because of the [ios-webkit-debug-proxy issue](https://github.com/Microsoft/vscode-cordova/issues/193).

## Gulp tasks

Gulp tasks can be run directly from Command Palette (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>). Select **Tasks: Run Task** and choose one of available Gulp tasks:

* `build`: build a development version of Glow library, tests and source maps
* `default`: execute `build`, launch server and open tests page in a new browser tab
* `silent`: execute `build`, and launch server silently
* `test`: run tests in command line interface
* `dist`: produce production-ready minified and non-minified versions of Glow
* `clean`: remove build directory

## Debugging

Direct debugging of CoffeeScript files is supported in VS Code through generated source maps. To start debugging, follow these steps:

1. Make sure [recommended extensions](#recommended-extensions) are installed.
2. Launch server by running `gulp silent` in terminal or **Tasks: Run Build Task**
in VS Code (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>).
3. Open *Debug View*, toggle breakpoints in the editor and choose browser to use for debugging. See detailed instructions on [Debugging in Visual Studio Code](https://code.visualstudio.com/docs/editor/debugging) page.

[[/images/glow_debug.gif|alt=Debugger]]