# Learning log

One section per build step: what we built, the ideas behind it, and how to explain it.

---

## Step 1: Key and scale picker with the 7 chords of the key

### What we built
A Vite project with the planned folder structure, Tonal.js and Tone.js installed, and a page
where you pick a key on a mini piano and a scale (major, natural minor, harmonic minor, or a mode).
It shows the 7 chords of that key with Roman numerals, chord names and the notes in each chord.
No sound yet.

### How the chords are worked out
Every chord here is a **triad**: a root plus the notes a third and a fifth above it.
"Diatonic" chords only use notes from the scale. So the recipe is:

1. **Get the scale's 7 notes.** `Scale.get("D major").notes` returns
   `D E F# G A B C#`. Tonal knows each scale as a list of intervals from the tonic
   (major = 1P 2M 3M 4P 5P 6M 7M) and moves the tonic up by each one.
2. **Stack thirds inside the scale.** For the chord on scale note *i*, take notes
   *i*, *i+2* and *i+4* (skip one, take one), wrapping round after the 7th note.
   On D that gives D–F#–A, on E it gives E–G–B, on C# it gives C#–E–G.
3. **Measure the gaps to name the chord.** `Interval.distance("E", "G")` returns `"3m"`
   (minor third). The third and the fifth decide the quality:

   | Third | Fifth | Quality | Name | Numeral |
   |---|---|---|---|---|
   | major (3M, 4 semitones) | perfect (5P, 7) | major | D | I |
   | minor (3m, 3) | perfect (5P, 7) | minor | Em | ii |
   | minor (3m, 3) | diminished (5d, 6) | diminished | C#dim | vii° |
   | major (3M, 4) | augmented (5A, 8) | augmented | Caug | III+ |

4. **Write the Roman numeral.** The number is the scale degree (I to VII). Uppercase
   for major and augmented, lowercase for minor and diminished, plus ° or +.
   If the chord's root sits lower than in the major scale, it gets a ♭ (in A minor,
   C is a minor third above A, so it is ♭III). Higher gets a ♯ (Lydian's ♯iv°).

Why the pattern I ii iii IV V vi vii° appears in every major key: the major scale's
gaps (whole, whole, half, whole, whole, whole, half) are the same in every key, so
stacking thirds always lands on the same mix of 3- and 4-semitone gaps.

### What Tonal.js does, and what we do ourselves
Tonal also has a `Key` module: `Key.majorKey("C").triads` returns
`C Dm Em F G Am Bdim`. Reading its source, it doesn't calculate those chords. It holds
a fixed table (major key = "", m, m, "", "", m, dim) and just sticks the right note name
in front of each entry. That only works for the keys it has tables for (major, and the
three minors).

We build the chords from the scale ourselves, which works for **any** 7-note scale,
including the modes (Dorian, Lydian…). Tonal does the parts that are easy to get wrong:
spelling notes properly (F# not Gb in D major, E# in F# major) and measuring intervals.
The tests in `tests/chords.test.js` check our results against Tonal's tables in all 12
major and minor keys, and they agree.

### Spelling the black keys
The 2nd piano key could be C# or Db. `spellTonic` builds the scale both ways and keeps
the spelling with fewer sharps/flats: Db major (5 flats) beats C# major (7 sharps), but
C# minor (4 sharps) beats Db minor (8 flats). That's why the black-key labels change
when you switch between major and minor.

### Key concepts
- **Scale**: 7 notes defined by a pattern of intervals from the tonic.
- **Interval**: the distance between two notes, named by size and quality (3m, 5P).
  Using names instead of semitone counts keeps the spelling right (E# vs F).
- **Triad**: root + third + fifth.
- **Diatonic chord**: a chord built only from notes of the scale.
- **Roman numeral analysis**: naming chords by scale degree so a progression
  (I–V–vi–IV) works in any key.
- **State**: `state.js` keeps the chosen key and scale in one place. UI parts
  subscribe to it and redraw when it changes, so they never disagree.
- **Vite**: the dev server and build tool. It serves files from `src/`, resolves
  `import ... from 'tonal'` to `node_modules`, and reloads the page when you save.

### Interview answer
"You pick a key and a scale. I ask Tonal.js for the scale's 7 notes, then on each note
I stack two more scale notes a third apart to make a triad. I measure the intervals
from the root: a major third and perfect fifth is a major chord, a minor third and
diminished fifth is diminished, and so on. That decides the chord name and whether the
Roman numeral is upper or lowercase. Because it works from the scale rather than a
lookup table, it works for modes too, and I test it against Tonal's built-in key tables."

### Files to read (in this order)
1. `src/theory/scales.js`: the list of scales and the 12 keys. Plain data.
2. `src/theory/chords.js`: `buildKey` (the main function), then `findQuality`,
   `romanNumeral` and `spellTonic`.
3. `src/state.js`: `getState`, `setState`, `subscribe`.
4. `src/ui/keyPicker.js`: the mini piano and scale buttons; clicking calls `setState`.
5. `src/ui/chordPalette.js`: calls `buildKey` and draws the cards.
6. `src/main.js`: puts it together. `src/style.css` for the look.
7. `tests/chords.test.js`: what "correct" means, in code.

---

## Step 2: Click a chord to hear it

### What we built
Each chord card is now a button. Clicking it (or pressing 1–7) plays the chord with a real
piano sound and makes the card glow. A small badge in the top right shows whether the piano
has loaded; until it has, a simple synth plays instead.

### How a chord name becomes sound
1. **Voicing** (`voiceChord` in `src/theory/voicing.js`). "Am" is just the letters A, C, E.
   A piano needs actual keys, so we choose octaves:
   - the root goes between G3 and F#4 (around middle C), so every chord sits in the same area
     and switching chords doesn't jump up and down the keyboard;
   - each next note goes just above the previous one (A3 → C4 → E4), which is called
     **close position, root position**;
   - the root is doubled an octave lower (A2) as a bass note, which makes it sound fuller.
   Result: `["A2", "A3", "C4", "E4"]`.
2. **Unlock audio** (`Tone.start()`). Browsers don't let a page make sound until you click
   or press a key, so websites can't blast audio at you. Our click handler calls `Tone.start()`
   first, which switches the browser's audio on.
3. **Play** (`triggerAttackRelease`). Tone.js plays the notes now and lets them go after 1.6 s.
   `releaseAll()` first fades out the previous chord so chords don't pile up into mush.

### Where the piano sound comes from
`Tone.Sampler` plays recordings of a real piano (`public/samples/piano/`). We only ship one
recording every 3 semitones (C, D#, F#, A), 17 files in total. When you ask for an E4, the
sampler takes the closest recording (D#4) and plays it slightly faster, which raises the pitch
by one semitone. Shifting by one or two semitones is barely audible, and the download is about
1.4 MB instead of 15 MB. I also trimmed each recording to 5 seconds with a fade, since chords
only ring for 1.6 s.

The files sit in our own project rather than on someone else's server, so the app still works
once it's deployed and doesn't depend on another site staying up. If they fail to load, the
`onerror` callback switches the badge to "Synth", and the PolySynth (a triangle-wave synth
that needs no downloads) keeps the app usable.

### Avoiding clicks and distortion
- **Release time** (1.2 s): notes fade out instead of stopping dead. A sudden stop in the
  waveform is what you hear as a click.
- **Limiter**: four piano notes at once can go above 0 dB and distort. The limiter sits
  before the speakers and turns down only the loud peaks.

### Key concepts
- **Voicing**: which octave each chord note is played in. The same chord can be voiced many
  ways; later steps add inversions for smoother voice leading.
- **Sampler vs synth**: a sampler plays recordings, a synth generates the sound from
  oscillators. Recordings sound realistic but must download; a synth is instant.
- **Envelope (attack, decay, sustain, release)**: how a note's volume changes over time.
- **Autoplay policy**: browsers block sound until the user interacts with the page.
- **Event delegation**: one click listener on the whole palette instead of one per card.
  It keeps working when the cards are redrawn after a key change.
- **MIDI note numbers**: `Note.midi("C4")` is 60. Comparing numbers is how we check that
  each note is higher than the last.

### Interview answer
"Clicking a chord turns its note names into actual piano keys. I put the root near middle C,
stack the other notes upward, and double the root in the bass. Then Tone.js plays them through
a sampler that uses 17 piano recordings and re-pitches the nearest one for the other notes.
That keeps the download small. A synth covers the gap until the samples load, and a limiter
and release envelope keep it free of clicks and distortion."

### Files to read (in this order)
1. `src/theory/voicing.js`: `placeAbove`, then `voiceChord`.
2. `src/audio/engine.js`: `loadPiano`, then `playChord`.
3. `src/ui/chordPalette.js`: `play`, and the click and keydown listeners at the bottom.
4. `src/main.js`: how the loading badge gets updated.
5. `tests/voicing.test.js`: the rules for voicing, written as checks.
