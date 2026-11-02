This is a place to add any gotcha's and tips for people combining Tone.js with React or Vue. 

## Basic example in vanilla JS, React, and Vue

A few things to keep in mind no matter which framework you're using:

* Call `Tone.start()` from a user interaction (like a click handler) before playing any sound. See [Autoplay](Autoplay).
* Create Tone.js nodes once, not on every render, and `dispose()` of them when the component unmounts. React's Strict Mode mounts components twice in development, so a missing cleanup will leave a duplicate node connected.

### Vanilla Javascript ([demo](https://codesandbox.io/s/tone-sampler-example-4pm72))
```js
import * as Tone from "tone";

const sampler = new Tone.Sampler(
  {
    A1: "A1.mp3"
  },
  {
    onload: () => {
      document.querySelector("button").removeAttribute("disabled");
    }
  }
).toDestination();

document.querySelector("button").addEventListener("click", async () => {
  await Tone.start();
  sampler.triggerAttackRelease("A1", "4n");
});

```

## The same component in React ([demo](https://codesandbox.io/s/tone-sampler-example-ykd53))
```js
import React from "react";
import { createRoot } from "react-dom/client";
import * as Tone from "tone";
import A1 from "../A1.mp3";

export default class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = { isLoaded: false };
    this.handleClick = this.handleClick.bind(this);
  }

  componentDidMount() {
    this.sampler = new Tone.Sampler(
      { A1 },
      {
        onload: () => {
          this.setState({ isLoaded: true });
        }
      }
    ).toDestination();
  }

  componentWillUnmount() {
    this.sampler.dispose();
  }

  async handleClick() {
    await Tone.start();
    this.sampler.triggerAttackRelease("A1", "4n");
  }

  render() {
    const { isLoaded } = this.state;
    return (
      <div>
        <button disabled={!isLoaded} onClick={this.handleClick}>
          start
        </button>
      </div>
    );
  }
}

createRoot(document.getElementById("app")).render(<App />);
```

## The React component using Hooks ([Demo](https://codesandbox.io/s/tone-sampler-example-sjohx))
```js
import React, { useState, useRef, useEffect } from "react";
import { createRoot } from "react-dom/client";
import * as Tone from "tone";
import A1 from "../A1.mp3";

export const App = () => {
  const [isLoaded, setLoaded] = useState(false);
  const sampler = useRef(null);

  useEffect(() => {
    sampler.current = new Tone.Sampler(
      { A1 },
      {
        onload: () => {
          setLoaded(true);
        }
      }
    ).toDestination();

    // dispose of the sampler when the component unmounts
    return () => {
      sampler.current.dispose();
    };
  }, []);

  const handleClick = async () => {
    await Tone.start();
    sampler.current.triggerAttackRelease("A1", "4n");
  };

  return (
    <div>
      <button disabled={!isLoaded} onClick={handleClick}>
        start
      </button>
    </div>
  );
};

createRoot(document.getElementById("app")).render(<App />);
```

## The Same Example Using Vue Components ([Demo](https://codesandbox.io/s/tonejs-vue-example-wo3qr))
```js
import * as Tone from "tone";
import A1 from "./A1.mp3";
import { createApp } from "vue";

createApp({
  template: `
    <button :disabled="!isLoaded" @click="handleClick">
      start
    </button>`,
  data() {
    return {
      isLoaded: false
    };
  },
  mounted() {
    // not in data() so Vue doesn't make the sampler reactive
    this.sampler = new Tone.Sampler(
      { A1 },
      {
        onload: () => {
          this.isLoaded = true;
        }
      }
    ).toDestination();
  },
  unmounted() {
    this.sampler.dispose();
  },
  methods: {
    async handleClick() {
      await Tone.start();
      this.sampler.triggerAttackRelease("A1", "4n");
    }
  }
}).mount("#app");
```

---

## Managing Tone.js nodes in React

Tone.js nodes are long-lived, imperative objects: once created, a node stays connected in the audio graph (and keeps using CPU) until it's disposed. React components, on the other hand, re-render often and can mount and unmount at any time. Most React + Tone.js bugs come from the mismatch between the two, not from Tone.js itself.

### Don't create nodes during render

It's tempting to write something like this:

```typescript
// 🚫 don't do this
function useOscillator(options: OscillatorOptions) {
  const oscillator = useRef(new Tone.Oscillator(options).toDestination());
  return oscillator.current;
}
```

The argument to `useRef` is evaluated on **every** render, so this creates (and connects) a brand new Oscillator each time the component re-renders. Only the first one is kept in the ref; the rest are never disposed and stay connected to the speakers. Nothing ever disposes the first one either.

### Create nodes in an effect and dispose of them in its cleanup

Creating the node inside `useEffect` and disposing of it in the effect's cleanup ties the node's lifetime to the component's. It also behaves correctly under Strict Mode, which runs effects twice in development: the first node is disposed before the second is created. This small hook works for any Tone.js node:

```typescript
// useToneNode.ts
import { useEffect, useState } from "react";

export function useToneNode<T extends { dispose(): unknown }>(
  create: () => T
): T | null {
  const [node, setNode] = useState<T | null>(null);

  useEffect(() => {
    const instance = create();
    setNode(instance);
    return () => {
      instance.dispose();
    };
  }, []);

  return node;
}
```

The node is `null` on the first render (before the effect has run), so the component needs to handle that case. `create` only runs once, when the component mounts. Changes to props after that are applied separately, as shown below.

### Sync props with effects

To respond to prop changes, update the existing node in an effect instead of creating a new one. Signals like `frequency` can be ramped so the change is smooth:

```tsx
import { useEffect } from "react";
import * as Tone from "tone";
import { useToneNode } from "./useToneNode";

type Props = {
  frequency: number;
  type: "sine" | "square" | "triangle" | "sawtooth";
};

export function OscillatorButton({ frequency, type }: Props) {
  const osc = useToneNode(() =>
    new Tone.Oscillator({ frequency, type }).toDestination()
  );

  useEffect(() => {
    osc?.frequency.rampTo(frequency, 0.05);
  }, [osc, frequency]);

  useEffect(() => {
    if (osc) osc.type = type;
  }, [osc, type]);

  const toggle = async () => {
    if (!osc) return;
    await Tone.start();
    if (osc.state === "started") {
      osc.stop();
    } else {
      osc.start();
    }
  };

  return (
    <button disabled={!osc} onClick={toggle}>
      toggle
    </button>
  );
}
```

You can also pass a whole options object to `node.set(options)` in an effect. If you do, memoize the object (or depend on its individual values), since a new object literal on every render will re-run the effect every time.

### Keep shared audio outside of React

Not everything needs to live in a component. The Transport, a master effects chain, or an instrument that several components play are often simpler to create once in a plain module and import where they're needed. React components then just call into that module (`synth.triggerAttackRelease(...)`, `Tone.getTransport().start()`, etc.) and hold UI state like "is playing". This also avoids accidentally tearing down audio when a component unmounts.

```typescript
// audio.ts
import * as Tone from "tone";

export const reverb = new Tone.Reverb(2).toDestination();
export const synth = new Tone.PolySynth(Tone.Synth).connect(reverb);
```

Event callbacks (`Tone.Loop`, `Tone.Sequence`, `Transport.schedule`, ...) are a good fit for this too. If a callback needs to update React state (for example to highlight the current step of a sequencer), schedule the update with [`Tone.getDraw()`](Performance#syncing-visuals) so that it lines up with what's being heard.

## Typing options with TypeScript

When wrapping a Tone.js class, you'll want the type of its constructor options. Some classes export their options type (e.g. `Tone.SynthOptions`, `Tone.PlayerOptions`), but not all of them do. That includes `Tone.Oscillator`, whose options are a union that depends on the oscillator `type`.

`ConstructorParameters` works for every class. Tone.js classes list the options-object overload last, which is the one `ConstructorParameters` uses, so its first element is the options type:

```typescript
type OscillatorOptions = ConstructorParameters<typeof Tone.Oscillator>[0];
type SynthOptions = ConstructorParameters<typeof Tone.Synth>[0];
```

Remember to annotate the parameters of your own hooks and components. An unannotated parameter is always `any`: TypeScript never infers a parameter's type from how it's used inside the function.

```typescript
// options is `any` (or an error with `noImplicitAny`)
function useOscillator(options) { /* ... */ }

// options is typed
function useOscillator(options: OscillatorOptions) { /* ... */ }
```

## References

* [React + TypeScript Cheatsheets](https://github.com/typescript-cheatsheets/react-typescript-cheatsheet)