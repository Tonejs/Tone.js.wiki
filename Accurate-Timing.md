Tone.js uses the Web Audio API for sample-accurate scheduling. If you are experiencing loose timing, double check that you are passing the scheduled time the Transport provides into the event that you are scheduling:


#### INCORRECT:

```js
Tone.getTransport().schedule(() => {
  player.start();
}, 0);
```

#### CORRECT:
```js
Tone.getTransport().schedule((time) => {
  player.start(time);
}, 0);
```

## Event Classes

This is similarly true for all of the event classes like Part, Sequence, Loop, Pattern, etc. 


#### INCORRECT:

```js
new Tone.Part((time, event) => {
  synth.triggerAttackRelease(event.note, event.duration);
}, events);
```

#### CORRECT:
```js
new Tone.Part((time, event) => {
  synth.triggerAttackRelease(event.note, event.duration, time);
}, events);
```
