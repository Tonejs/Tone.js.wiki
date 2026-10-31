#### [Tone.Oscillator](https://tonejs.github.io/docs/latest/classes/Oscillator.html)

A wrapper around the native OscillatorNode which simplifies starting and stopping and includes additional parameters such as phase rotation.

```javascript
// a square wave at 440hz
const osc = new Tone.Oscillator(440, "square")
	.toDestination() // connected to the speakers
	.start(); // start it right away
```

Tone.Oscillator also includes modifiers on the default oscillator types. Set the type to `"square4"` to hear the first 4 partials of the square wave, or `"triangle9"` for the first 9 partials of the triangle wave. 

#### [Tone.Player](https://tonejs.github.io/docs/latest/classes/Player.html)

Tone.Player plays an audio file. 

```javascript
const player = new Tone.Player("./sound.mp3").toDestination();
```

If you need to keep track of individual buffer loading, use the second argument of the constructor, which is invoked when the file is loaded. 

```javascript
const player = new Tone.Player("./sound.mp3", () => {
	// the player is now ready
	player.start();
}).toDestination();
```

If you don't care about individual load events, `Tone.loaded()` returns a Promise which resolves when all of the buffers are fully loaded for Tone.Player, Tone.Convolver, Tone.Sampler, etc. 

```javascript
await Tone.loaded();
// all buffers are loaded.
```

#### [Tone.PulseOscillator](https://tonejs.github.io/docs/latest/classes/PulseOscillator.html)

A pulse wave is like a square wave, but instead of having a duty-cycle which is 50% up and 50% down, the pulse oscillator lets you set the `width` of the oscillator. A width of 10% (`pulse.width.value = 0.1`) would produce a wave which is up 10% of the time and down 90% of the time. A width of 90% would sound identical to a wave at 10%, but be in the opposite phase. 

#### [Tone.PWMOscillator](https://tonejs.github.io/docs/latest/classes/PWMOscillator.html)

The pulse width modulation oscillator varies the width of the PulseOscillator with another wave. It has an additional control over the `modulationFrequency`, which sets the rate of the width modulation. 

#### [Tone.FMOscillator](https://tonejs.github.io/docs/latest/classes/FMOscillator.html)

Composed of one oscillator modulating the frequency of a second oscillator. This technique can give you many interesting harmonics.

#### [Tone.AMOscillator](https://tonejs.github.io/docs/latest/classes/AMOscillator.html)

Composed of one oscillator modulating the amplitude of a second oscillator. 

#### [Tone.FatOscillator](https://tonejs.github.io/docs/latest/classes/FatOscillator.html)

A fat oscillator is an abstraction around multiple, slightly detuned oscillators. 

#### [Tone.Noise](https://tonejs.github.io/docs/latest/classes/Noise.html)

Noise outputs a looped random buffer with 3 different noise colors: white, pink, and brown. See [this](https://tonejs.github.io/examples/noises.html) example for what those different types of noise sound like. 

#### [Tone.OmniOscillator](https://tonejs.github.io/docs/latest/classes/OmniOscillator.html)

Tone.OmniOscillator encompasses all of the oscillator types above. It can be set to `"sine"`, `"square"`, `"triangle"`, `"sawtooth"`, `"pwm"`, or `"pulse"`, or you can prefix the basic types with `"fm"`, `"am"`, or `"fat"` (e.g. `"fmsine"`, `"fatsawtooth"`) to use the FMOscillator, AMOscillator or FatOscillator. 

The attributes of the underlying oscillator are only available when the oscillator is set to that type. For example, when the type is set to `"pwm"` it has an additional control over the `modulationFrequency`, and when it's set to `"pulse"` it exposes a `width` attribute. When the oscillator is set to a different type, these attributes are `undefined`. 

```javascript
const omniOsc = new Tone.OmniOscillator("C4", "pwm").toDestination().start();
omniOsc.modulationFrequency.value = 0.5;
```
