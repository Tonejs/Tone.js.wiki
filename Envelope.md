Tone has multiple types of envelopes for different purposes. Each of the envelopes implements an [ADSR](https://en.wikipedia.org/wiki/Envelope_(music)#ADSR). The `attack`, `decay` and `release` times accept any [Time](Time) value, so they can be expressed in seconds or in tempo-relative values like `"8n"` (which are evaluated against the Transport's bpm when the envelope is triggered). 

### Envelope Phases

![ADSR](https://upload.wikimedia.org/wikipedia/commons/e/ea/ADSR_parameter.svg)

#### Attack
The `attack` portion of the envelope makes the output signal transition from 0 (min) to 1 (max) over the duration of the attack time.

#### Decay
When the peak value is reached, the envelope will fall to the sustain value over the duration of the decay time. 

#### Sustain
Unlike the other attributes of an ADSR envelope, sustain is not a time, but a percentage of the maximum value of the signal. It is a number between 0 and 1. The envelope will remain at the sustain value, until the release is triggered.

#### Release
The time it takes for the envelope to return from the sustain value back to the minimum value is defined by the `release` time. 

### Example

Play with the parameters of an AmplitudeEnvelope to hear how each of the phases effects the timbre of the input source. 

[example](https://tonejs.github.io/examples/envelope.html)

### Envelope Types

#### [Tone.Envelope](https://tonejs.github.io/docs/latest/classes/Envelope.html)

The basic envelope type just outputs a signal in the range of 0-1. This node has only an output and no input, so it's typically connected to a parameter to control it. 

`triggerAttack` starts the attack/decay portion of the envelope ending at the sustain value. An optional velocity argument will scale the output value at that number. 

```javascript
const env = new Tone.Envelope({
	attack: 0.1,
	decay: 0.2,
	sustain: 0.5,
	release: 0.8,
});
// trigger the attack now with a velocity of 0.8
env.triggerAttack(Tone.now(), 0.8);
// trigger the release one second later
env.triggerRelease("+1");
```

#### [Tone.AmplitudeEnvelope](https://tonejs.github.io/docs/latest/classes/AmplitudeEnvelope.html)

An amplitude envelope is just a Tone.Envelope connected to a GainNode so that audio passed into the input of the envelope will be scaled by the Tone.Envelope.  

```javascript
const ampEnv = new Tone.AmplitudeEnvelope().toDestination();
const osc = new Tone.Oscillator().connect(ampEnv).start();
ampEnv.triggerAttackRelease("8n");
```

#### [Tone.FrequencyEnvelope](https://tonejs.github.io/docs/latest/classes/FrequencyEnvelope.html)

Tone.FrequencyEnvelope ramps from `baseFrequency` up by a number of `octaves` and back. It's useful for sweeping a filter's cutoff frequency, and it's what [Tone.MonoSynth](https://tonejs.github.io/docs/latest/classes/MonoSynth.html) uses for its `filterEnvelope`.

```javascript
const freqEnv = new Tone.FrequencyEnvelope({
	baseFrequency: "C2",
	octaves: 4,
});
freqEnv.connect(filter.frequency);
```

# Curves

The curve of the attack and release can be controlled by `attackCurve` and `releaseCurve`. These either take a string (`"linear"`, `"exponential"`, `"sine"`, `"cosine"`, `"bounce"`, `"ripple"`, or `"step"`), or an array of values to be used as the curve. The `decayCurve` can be either `"linear"` or `"exponential"`. Below are the curve names and their shapes. 

![curves](https://docs.google.com/drawings/d/1Lrz75eaAaLcS0SpgYih7cDS9GDiJlhRfStIxXfx8qj0/pub?w=642&h=1579)