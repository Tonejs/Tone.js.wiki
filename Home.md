# Tone.js Wiki

## Working with Tone.js

To get started sequencing and synthesizing notes, take a look at a basic [arpeggiator walkthrough](Arpeggiator). For the full API, see the [documentation](https://tonejs.github.io/docs/), and for working code, the [examples](https://tonejs.github.io/examples/).

### Autoplay

Browsers won't play sound until the user interacts with the page. Call `Tone.start()` from a click handler before playing anything. Read more on the [Autoplay](Autoplay) page.

### Time

Time in Tone.js lets you think in musical timing instead of seconds. Every method which takes time as an argument also accepts [Time](Time). The value of Time is relative to the current tempo of the [Transport](Transport). 

### Signals

Signals play an important role in the library. Understanding [Tone.Signal](Signals) will help you create tightly synchronized and interestingly automated applications. 

## [Contributing](Contributing)

The easiest way to contribute is by opening issues on GitHub. If you already have a good understanding of Tone.js, making tutorials which I can link to from the GitHub page would be very welcome. 

If you'd like to contribute a change or module beyond a basic pull request, please send me an email.
