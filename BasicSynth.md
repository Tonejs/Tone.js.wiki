# Basic Synthesis

We can make a basic synthesizer out of an oscillator and an envelope. 

## Oscillator

As our oscillator source, let's use an [OmniOscillator](https://tonejs.github.io/docs/latest/classes/OmniOscillator.html). 

```javascript
const osc = new Tone.OmniOscillator().toDestination();
```

Once we're able to (a) set the oscillator's frequency to a desired note, and (b) specify start and stop times, we have a crude synthesizer... 

```javascript
osc.frequency.value = "C4";
osc.start().stop("+8n");
```

But without further refinement, our synthesizer would have limited flexibility in terms of timbre and dynamics. Also, in its current state, it would emit an unpleasant "click" each time a note is triggered. 

## Envelope

We can get rid of the "click" (an artifact of the discontinuity resulting from instantaneously jumping from an amplitude of zero to full) by smoothing the onset of the sound. To do this we apply an envelope to the oscillator's amplitude using [Tone.AmplitudeEnvelope](https://tonejs.github.io/docs/latest/classes/AmplitudeEnvelope.html).

Below we create the oscillator again, this time connecting it to our newly created envelope, then route the envelope out to the destination (the speakers). 

```javascript
const env = new Tone.AmplitudeEnvelope().toDestination();
const osc = new Tone.OmniOscillator().connect(env);
```

Upon starting the oscillator, no sound will be allowed through until the envelope's attack stage is triggered. (Note that the oscillator's signal is immediately made available to the envelope when `start()`ed, but is suppressed until the attack starts, then again after the release stage completes.)

```javascript
osc.start();
env.triggerAttackRelease("8n");
```

Read more about using envelopes [here](Envelope).

## Tone.Synth

[Tone.Synth](https://tonejs.github.io/docs/latest/classes/Synth.html) combines an OmniOscillator and an AmplitudeEnvelope just like we did above, into a convenient package. 

```javascript
const synth = new Tone.Synth().toDestination();
synth.triggerAttackRelease("C4", "8n");
```

### Portamento

Synth also exposes a `portamento` value. Portamento is the amount of time (in seconds) it takes to slide from one frequency to the next.

```javascript
synth.portamento = 0.1;
```

Play around with all of Synth's attributes [here](https://tonejs.github.io/examples/simpleSynth.html).
