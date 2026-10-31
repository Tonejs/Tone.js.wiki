Tone.js also has a bunch of stereo and mono effects. 

To add an effect to your audio signal, simply connect the effect in between your source and destination. Here is an example which routes a [Tone.Synth](https://tonejs.github.io/docs/latest/classes/Synth.html) through a [Tone.Distortion](https://tonejs.github.io/docs/latest/classes/Distortion.html). 

```javascript
// create an effect and connect it to the destination (the speakers)
const dist = new Tone.Distortion(0.8).toDestination();
// create a synth and connect it to the effect
const synth = new Tone.Synth().connect(dist);
// and play a note to hear the distortion
synth.triggerAttackRelease("C4", "8n");
```

### dry/wet

All effects have a dry/wet control called `wet` which controls how much of the effected ("wet") signal is output compared to the uneffected ("dry") signal. The default value for the effects is 100% wet. 

```javascript
// 50/50 mix
effect.wet.value = 0.5;
// fade to 100% wet over 3 seconds.
effect.wet.rampTo(1, 3);
```

### Effects that need to generate

Some effects ([Tone.Reverb](https://tonejs.github.io/docs/latest/classes/Reverb.html), for example) need to generate an impulse response before they produce sound. `Reverb` exposes a `ready` promise which resolves once it's done:

```javascript
const reverb = new Tone.Reverb(2).toDestination();
await reverb.ready;
```

LFO-based effects (like [Tone.Chorus](https://tonejs.github.io/docs/latest/classes/Chorus.html), [Tone.Tremolo](https://tonejs.github.io/docs/latest/classes/Tremolo.html), and [Tone.AutoFilter](https://tonejs.github.io/docs/latest/classes/AutoFilter.html)) need to be started with `.start()` before you will hear the modulation.
