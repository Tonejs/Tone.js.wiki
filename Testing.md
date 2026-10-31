Tone.js has an extensive test suite built on [Web Test Runner](https://modern-web.dev/docs/test-runner/overview/), [Mocha](https://mochajs.org/) and [Chai](https://www.chaijs.com/). Tests run in headless Chrome.

Test files live next to the source files they test and end with `.test.ts`. For example, `Tone/source/Noise.ts` is tested by `Tone/source/Noise.test.ts`. Shared test helpers are in the [`test/helper`](https://github.com/Tonejs/Tone.js/tree/dev/test/helper) directory.

## Installing

To install all testing dependencies: 

```bash
npm install
```

## All tests

To compile the TypeScript and run all of the tests:

```bash
npm test
```

## Testing directories

The tests are split into groups which match the directories in [`Tone/`](https://github.com/Tonejs/Tone.js/tree/dev/Tone) (`core`, `component`, `effect`, `event`, `instrument`, `signal`, and `source`). To run a single group:

```bash
npm test --group=core
```

(replace `core` with the name of the group you'd like to run)

## Watching

To recompile and rerun tests whenever a file changes:

```bash
npm run test:watch --group=source
```

## Testing files

Tests run against the compiled output in `build/esm`, so to run a single test file, compile first and then pass the compiled file to Web Test Runner:

```bash
npx tsc
npx web-test-runner --config ./test/web-test-runner.config.js build/esm/Tone/source/Noise.test.js
```

## Other checks

* `npm run test:examples` - typechecks the `@example` snippets in the docs comments (run `npm run docs:json` first)
* `npm run test:html` - typechecks the scripts in the examples
* `npm run test:readme` - typechecks the code snippets in the README
