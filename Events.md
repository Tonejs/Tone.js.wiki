Tone.js has a few callback-generating classes which simplify the scheduling of complexly-timed events along the [Transport](Transport). These events can be set to start and stop at specific moments along the Transport, as well as loop and playback at different rates. **Events will not fire unless the Transport is started.**

All of the event callbacks are passed the precise AudioContext `time` of the event as the first argument. Always pass that `time` along to whatever you are triggering (see [Accurate Timing](Accurate-Timing)).

### [Tone.ToneEvent](https://tonejs.github.io/docs/latest/classes/ToneEvent.html)

Tone.ToneEvent is the base-class for musical events. It creates a callback with a value which will be passed in as the second argument to the callback. 

```javascript
// create a note event
const note = new Tone.ToneEvent((time, pitch) => {
	synth.triggerAttackRelease(pitch, "16n", time);
}, "C2");

// set the note to loop every half measure
note.set({
	loop: true,
	loopEnd: "2n",
});

// start the note at the beginning of the Transport timeline
note.start(0);

// stop the note on the 4th measure
note.stop("4m");
```
#### `probability`

Events have a probability parameter which allows you to adjust the probability of the event firing each time it is scheduled to. 

```javascript
// fire 50% of the time
note.probability = 0.5;
```

#### `humanize`

"Humanization" lets you adjust how rigid the callback timing is. If `humanize` is set to `true`, the passed-in `time` parameter will drift back and forth slightly to make the part feel a little more "human". You can also set `humanize` to a Time value, which will make it drift by that amount. 

```javascript
// drift by +/- a 32nd-note
note.humanize = "32n";
```

#### `playbackRate`

You can also adjust the playback-rate of all Event classes. 

```javascript
// loop the event twice as fast. 
note.playbackRate = 2;
```

### [Tone.Loop](https://tonejs.github.io/docs/latest/classes/Loop.html)

Tone.Loop is a simplified Tone.ToneEvent. It has many of the same attributes as Tone.ToneEvent except instead of a `loopEnd` property, the duration of the loop is defined by the `interval` and it is set to loop by default. The constructor takes an `interval` after the callback.

```javascript
// loop the callback every 8th note from the beginning of the Timeline
const loop = new Tone.Loop((time) => {
	synth.triggerAttackRelease("C4", "16n", time);
}, "8n").start(0);
```

### [Tone.Part](https://tonejs.github.io/docs/latest/classes/Part.html)

Tone.Part aggregates any number of Tone.ToneEvents which can be started, stopped and looped as a combined unit. Parts have all of the same methods as Tone.ToneEvents. 

They can be constructed with either an array of `[Time, Value]` pairs, or with an array of objects that contain a `"time"` property. 

```javascript
const part = new Tone.Part((time, pitch) => {
	synth.triggerAttackRelease(pitch, "8n", time);
}, [["0", "C#3"], ["4n", "G3"], ["4n.", "G#3"], ["2n", "C3"]]);

part.start("4m");
```

When using objects, the whole object is passed in as the value:

```javascript
const part = new Tone.Part((time, value) => {
	synth.triggerAttackRelease(value.note, "8n", time, value.velocity);
}, [
	{ time: 0, note: "C3", velocity: 0.9 },
	{ time: "0:2", note: "C4", velocity: 0.5 },
]).start(0);
```

#### `add` and `remove`

Events can be added and removed after the Part is created.

```javascript
part.add("1m", "E3");
part.remove("4n", "G3");
```

#### `at`

`at` lets you get or change the event at a given time. 

```javascript
// get the event at the given time
part.at("4n"); // returns the Tone.ToneEvent with the value "G3"
```

```javascript
// change the first note to a G#
part.at("0", "G#2");
```

### [Tone.Sequence](https://tonejs.github.io/docs/latest/classes/Sequence.html)

Tone.Sequence simplifies the notation of composing sequential events. Pass in an array of evenly-spaced events at a given subdivision like so:

```javascript
// a series of 8th notes
const seq = new Tone.Sequence(callback, ["C3", "Eb3", "F4", "Bb4"], "8n");
```

Nested arrays will subdivide that index by the length of the subarray and `null` is a rest.

```javascript
// a quarter note, then a rest and an 8th note, then an 8th note triplet
const seq = new Tone.Sequence((time, note) => {
	synth.triggerAttackRelease(note, "16n", time);
}, ["C3", [null, "Eb3"], ["F4", "Bb4", "C5"]], "4n");
```

Sequences are set to loop by default at whatever the length of the events array is. 

##### `events`

The events can be read or replaced at any time through the `events` property. 

```javascript
seq.events; // returns ["C3", [null, "Eb3"], ["F4", "Bb4", "C5"]]
seq.events = ["C3", "E3", "G3"];
```

### [Tone.Pattern](https://tonejs.github.io/docs/latest/classes/Pattern.html)

Tone.Pattern facilitates the creation of various arpeggiated note patterns. Its constructor takes a callback, an array of note values, and a string (the name of a supported classic "arpeggiator" pattern: `"up"`, `"down"`, `"upDown"`, `"downUp"`, `"alternateUp"`, `"alternateDown"`, `"random"`, `"randomOnce"`, or `"randomWalk"`).

```javascript
// cycle up and then down the array of values
const arp = new Tone.Pattern(callback, ["C3", "E3", "G3"], "upDown");
// callback order: "C3", "E3", "G3", "E3", ...repeat

arp.pattern = "downUp";
// callback order: "G3", "E3", "C3", "E3", ...repeat
```
