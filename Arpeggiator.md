# A Basic Arpeggiator

In this example, we'll create an arpeggiator which plays the next note in a series on every beat. 

## The Synthesizer

Tone.js has a number of instruments, each with nearly the same interface for triggering attacks and releases. Here we'll use [Tone.Synth](https://tonejs.github.io/docs/latest/classes/Synth.html), but you can easily swap the Synth for any of the other instruments without changing any other code.

```javascript
const synth = new Tone.Synth();
```

We'll also connect our synth to the [Destination](https://tonejs.github.io/docs/latest/functions/getDestination.html) (the speakers) so that we can hear it.

```javascript
synth.toDestination();
```

## Triggering Notes

We can trigger the synth to start the attack portion of the note using `triggerAttack` -- this method takes a note and a time as arguments. To start the release portion of the note, call `triggerRelease`. Read more about using envelopes [here](Envelope).

Let's trigger the note `"C4"` then trigger the release a quarter second later (all values are in seconds):

```javascript
const now = Tone.now();
synth.triggerAttack("C4", now);
synth.triggerRelease(now + 0.25);
```

These two methods are combined into a single call to `triggerAttackRelease` which takes the note as the first argument, the duration as the second, and the start time as the third argument. 

```javascript
synth.triggerAttackRelease("C4", 0.25, now);
```

## The Arpeggio

Next let's pick a set of notes to arpeggiate over, like a C pentatonic scale. [Tone.Pattern](https://tonejs.github.io/docs/latest/classes/Pattern.html) will invoke the callback with the next note from the array on every interval (a quarter note by default).

```javascript
const pattern = new Tone.Pattern((time, note) => {
	synth.triggerAttackRelease(note, 0.25, time);
}, ["C4", "D4", "E4", "G4", "A4"]);
```

Tone.Pattern can arpeggiate over the given array in a number of different ways (`"up"`, `"down"`, `"upDown"`, `"downUp"`, `"random"` and more). By default the pattern will iterate upward and then loop back to the beginning. 

As with all [Event classes](Events), `time` is passed in as the first argument. This is very important because native Javascript timing is pretty loose. Callbacks scheduled with `setInterval` for example, will happen _around_ the given time, but there is no guarantee on precision; that's not good enough for musical events. Always pass `time` along to the instrument (see [Accurate Timing](Accurate-Timing)).

The last thing to do is to start the pattern from the beginning of the Transport timeline. 

```javascript
// begin at the beginning
pattern.start(0);
```

And start the Transport to get the clock going. Because of the browser's [autoplay policy](Autoplay), this needs to happen in response to a user gesture like a button click.

```javascript
document.querySelector("button").addEventListener("click", async () => {
	await Tone.start();
	Tone.getTransport().start();
});
```
