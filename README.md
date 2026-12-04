# Chord Lab

A browser app for building chord progressions: pick a key, see its chords, build a
progression, hear it and export MIDI for your DAW. Built with Vite, vanilla JavaScript,
[Tonal.js](https://github.com/tonaljs/tonal) and [Tone.js](https://tonejs.github.io/).

## Run it

```bash
npm install     # once, downloads the libraries
npm run dev     # starts the app at http://localhost:5173
npm test        # checks the music theory
```

## Status
- [x] Step 1: key and scale picker showing the 7 chords of the key
- [x] Step 2: click a chord (or press 1–7) to hear it on piano
- [ ] Progression timeline, playback, piano view,
      suggestions, presets, MIDI export (see `CLAUDE.md`)

`LEARNING.md` explains how each part works.

## Project layout
```
src/
  main.js          startup, puts the UI on the page
  state.js         the chosen key and scale, in one place
  theory/          scales, chord building and voicing (no UI code)
  ui/              key picker, chord palette
  audio/           sound engine (Tone.js piano sampler + synth fallback)
  midi/            MIDI export (later)
tests/             checks for the theory code
```

## Credits
Piano samples from [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments)
(via the `tonejs-instrument-piano-mp3` npm package), trimmed to 5 seconds.
