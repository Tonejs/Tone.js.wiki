Tone.js has a number of pre-built synthesizers, including [Synth](https://tonejs.github.io/docs/latest/classes/Synth.html), [MonoSynth](https://tonejs.github.io/docs/latest/classes/MonoSynth.html), [FMSynth](https://tonejs.github.io/docs/latest/classes/FMSynth.html), [AMSynth](https://tonejs.github.io/docs/latest/classes/AMSynth.html), [DuoSynth](https://tonejs.github.io/docs/latest/classes/DuoSynth.html), [MembraneSynth](https://tonejs.github.io/docs/latest/classes/MembraneSynth.html), [MetalSynth](https://tonejs.github.io/docs/latest/classes/MetalSynth.html), [NoiseSynth](https://tonejs.github.io/docs/latest/classes/NoiseSynth.html) and [PluckSynth](https://tonejs.github.io/docs/latest/classes/PluckSynth.html), as well as the sample-based [Sampler](https://tonejs.github.io/docs/latest/classes/Sampler.html).

### Methods

All instruments have the same basic methods for triggering the attack and release of the envelopes. 

#### triggerAttack

`triggerAttack` takes the note value as the first argument. If no time value is passed in for the second argument, the attack will be triggered immediately. The third argument is the velocity of the attack. The velocity is a value between 0 and 1 which will scale the envelope's attack and sustain values. 

```javascript
//trigger the start of a note.
synth.triggerAttack("C4");

//trigger the start of a note at `time`
synth.triggerAttack("C4", time);

//trigger the start of a note at `time` with a velocity of 50%
synth.triggerAttack("C4", time, 0.5);
```

#### triggerRelease

After the attack, the note will stay at the `sustain` level until `triggerRelease` is called. 

```javascript
//trigger the release portion of the envelope immediately
synth.triggerRelease();

//trigger the release at `time`
synth.triggerRelease(time);
```

#### triggerAttackRelease

To schedule an attack and release together, use `triggerAttackRelease`. 

```javascript
// trigger "C4" and then 1 second later trigger the release
synth.triggerAttackRelease("C4", 1);

// trigger "C4" for an 8th note, starting at `time` with a velocity of 50%
synth.triggerAttackRelease("C4", "8n", time, 0.5);
```

### Polyphony with Tone.PolySynth

Most of the synthesizers are monophonic, meaning they can only produce a single note at a time. [Tone.PolySynth](https://tonejs.github.io/docs/latest/classes/PolySynth.html) will turn any of the synthesizers into a polyphonic synthesizer by producing multiple copies of a synth and then handling the triggering of attacks and releases on those synth voices. Tone.PolySynth is not a synth by itself, but just a vessel for constructing multiple voices of any of the other synthesizer types.  

Pass the synth class as the first argument of Tone.PolySynth to turn the monophonic voice into a polyphonic synthesizer. The second argument is an optional options object for the voices. With no arguments, it uses Tone.Synth.

```javascript
// a polyphonic MonoSynth
const synth = new Tone.PolySynth(Tone.MonoSynth).toDestination();
// play a chord
synth.triggerAttackRelease(["C4", "E4", "G4"], "4n");
```

Voices are created as needed, up to `maxPolyphony` (32 by default). Notes triggered beyond that limit are dropped.

```javascript
synth.maxPolyphony = 4;
```

To set attributes of all the voices, use the `set` method. 

```javascript
synth.set({
	envelope: {
		attack: 0.1,
	},
});
```

Unlike the rest of the synthesizers, PolySynth's `triggerRelease` method needs to be called with the note (or notes) you want to release. Use `releaseAll` to release every active voice.

```javascript
synth.triggerAttack(["C4", "E4"]);
synth.triggerRelease("C4", "+1");
synth.releaseAll("+2");
```

Note that [Sampler](https://tonejs.github.io/docs/latest/classes/Sampler.html) is already polyphonic and doesn't need to be wrapped in a PolySynth.