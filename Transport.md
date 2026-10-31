The Transport is the master timekeeper, allowing for application-wide synchronization of sources, signals and events along a shared timeline. Get it with [`Tone.getTransport()`](https://tonejs.github.io/docs/latest/functions/getTransport.html). Callbacks scheduled with the Transport will be invoked just before the scheduled time with the **exact** time of the event passed in as the first parameter to the callback. 

The Transport's callbacks pass `time` into the callback because, without the Web Audio API, Javascript timing can be quite imprecise. For example, `setTimeout(callback, 100)` will be invoked _around_ 100 milliseconds later, but many musical applications require sub-millisecond accuracy. The Web Audio API provides sample-accurate scheduling for methods like `start`, `stop` and `setValueAtTime`, so we have to use the precise `time` parameter passed into the callback to schedule methods within the callback. 

Additionally, by abstracting away the Web Audio clock, the Transport lets you think in terms of musical timing. In the Web Audio API, all time values are in terms of the AudioContext's time, which starts at 0 when the page is loaded and counts upward in seconds. With the Transport, you can schedule events in bars and beats without having to convert everything to seconds. See [TransportTime](TransportTime) for more on how the two clocks relate.


## Basics

```javascript
const transport = Tone.getTransport();

transport.schedule((time) => {
	// time = sample accurate time of the event
}, "1m");
```

The above callback will be invoked each time the Transport reaches the first measure. If the Transport is set to loop, or stopped and restarted, the callback will fire each time it reaches the scheduled position along the timeline. 

The callback won't fire until the Transport is started. 

```javascript
Tone.getTransport().start();
```

The Transport can also be paused (which keeps its current position) and stopped (which returns it to the beginning).

```javascript
Tone.getTransport().pause();
Tone.getTransport().stop();
```

## Scheduling API

There are three basic methods for timing events with the Transport; `schedule`, `scheduleRepeat` and `scheduleOnce`. All three of these methods return a unique ID which can be used to cancel the callback using `clear`. 

#### `schedule(callback, time)`

`schedule` will add a callback event to a specific position along the Transport which will be invoked each time the Transport reaches that position.

```javascript
Tone.getTransport().schedule((time) => {
	// invoked when the Transport starts
}, 0);
```

#### `scheduleRepeat(callback, interval, startTime, duration)`

Schedule an event to be invoked at the given interval, starting at `startTime` and for the specified `duration`. If no `startTime` is passed in, the interval will start at the current tick if the Transport is started, or at 0 if the Transport is stopped. If no `duration` is given, the callback will repeat infinitely. 

```javascript
// play a note every eighth note starting from the first measure
Tone.getTransport().scheduleRepeat((time) => {
	synth.triggerAttackRelease("C4", "16n", time);
}, "8n", "1m");
```

#### `scheduleOnce(callback, time)`

Schedule an event which will only be invoked once. After the event is invoked, it will be removed. 


#### `clear(eventID)`

Each of the scheduling methods returns a unique ID. This ID can be used to cancel the event using `clear`. 

```javascript
const id = Tone.getTransport().scheduleRepeat(callback, "4n");
Tone.getTransport().clear(id);
```

To remove all of the scheduled events after a given time, use `cancel`:

```javascript
// remove all events
Tone.getTransport().cancel();
```

### Attributes

#### `bpm`

Tempo-relative values (like `"1m"`) are evaluated against the Transport's bpm (beats per minute) value, which defaults to 120. `bpm` is a signal, which means that it's capable of smooth tempo-curves and automation. All callbacks scheduled with the Transport will adjust their timing to match the new tempo. 

```javascript
// set the tempo
Tone.getTransport().bpm.value = 90;
// smoothly ramp the tempo to 240 bpm over 4 seconds
Tone.getTransport().bpm.rampTo(240, 4);
```

#### `position` and `seconds`

The current position of the Transport can be read or set as Bars:Beats:Sixteenths with `position`, or in seconds with `seconds`.

```javascript
// jump to the third measure
Tone.getTransport().position = "2:0:0";
```

#### `loop`

When `loop` is set to `true`, the Transport will loop between `loopStart` and `loopEnd`. 

```javascript
Tone.getTransport().loop = true;
Tone.getTransport().loopStart = 0;
Tone.getTransport().loopEnd = "2m";
// or set both at once
Tone.getTransport().setLoopPoints(0, "2m");
```

#### `timeSignature`

The Transport is capable of any time signature, but the value will be reduced to a number over 4. So for example, 4/4 time would be set as just 4, and 6/8 time would be set as 3. 

If an array is given, it will be reduced to just the numerator value over 4 (`[7, 8]` becomes just `3.5`).

#### `swing`

The Transport has a `swing` attribute which is a number between 0-1. It controls how laid back the `swingSubdivision` is. 

#### `swingSubdivision`

The `swingSubdivision` sets which subdivision to apply the swing to. The default value is `"8n"`. The downbeat will never be swung. 

# References

[Chris Wilson's great explanation of Web Audio scheduling.](https://web.dev/articles/audio-scheduling)
