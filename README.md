# automately-lib-linux

- The native part of [`automately`](https://github.com/itw-creative-works/automately) for Linux on x64.
- To automate the mouse, keyboard or screen in an app, install `automately`. It brings this package and has the simpler calls.

## Install

```shell
npm install automately-lib-linux
```

- It needs `libX11` and `libXtst` on the computer, and a display.

## Use

```js
const libnut = require('automately-lib-linux');

console.log(libnut.getScreenSize()); // { width: 1920, height: 1080 }
console.log(libnut.getMousePos()); // { x: 500, y: 500 }
```

- [index.d.ts](index.d.ts) holds the types of its calls.

## Build and test

```shell
npm install
npm test
```

- There is nothing to build: this repo does not hold the source of the program, `build/Release/libnut.node`, which ships in the npm package.
- The test checks that the program is a Linux one. On Linux it also loads it and lists the open windows. It never moves the mouse and never types.
- It skips in a clone without the program.
