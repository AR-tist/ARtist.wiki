Tone.js is a Web Audio framework for creating interactive music in the browser. 

Additionally, Tone provides high-performance building blocks to create your own synthesizers, effects, and complex control signals.

## Installation

There are two ways to incorporate Tone.js into a project. First, it can be installed locally into a project using npm:

`npm install tone      // Install the latest stable version`

`npm install tone@next // Or, alternatively, use the 'next' version`

Add Tone.js to a project using the JavaScript import syntax:

`import * as Tone from 'tone';`


## Tone.Sampler
Multiple samples can also be combined into an instrument. If you have audio files organized by note, [Tone.Sampler](https://tonejs.github.io/docs/Sampler) will pitch shift the samples to fill in gaps between notes. So for example, if you only have every 3rd note on a piano sampled, you could turn that into a full piano sample.

Unlike the other synths, Tone.Sampler is polyphonic so doesn’t need to be passed into Tone.PolySynth
