## Installation

Clone the repo and install all dependencies. You'll need [Node.js](https://nodejs.org/).

```bash
git clone https://github.com/Tonejs/Tone.js.git
cd Tone.js
npm install
```

## Building

```bash
npm run build
```

After building, the `build` directory contains:

* `build/esm/` - the compiled ES modules and type definitions (what `import ... from "tone"` resolves to)
* `build/Tone.js` - a single minified UMD bundle which exposes the global `Tone` object

## Watching

For developing, it's helpful to watch for changes and have TypeScript recompile any file when it is saved:

```bash
npm run watch
```

## Scratch file

To try out changes in the browser, create a file called `examples/scratch.ts` and run:

```bash
npm run scratch
```

This bundles your scratch code together with the Tone.js source and serves it at `http://localhost:9000` with hot reloading.

## Examples

To run the [examples](https://tonejs.github.io/examples/) locally with live rebuilding:

```bash
npm run watch -w examples/ui
```

and visit `http://localhost:8000`.

## Linting

```bash
npm run lint
```

Code is formatted with [Prettier](https://prettier.io/) (`npm run pretty`) and linted with [ESLint](https://eslint.org/).
