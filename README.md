# Chords

A browser tool for getting chords, inversions and their colours under your fingers on ukulele, guitar and bass. Write a progression bar by bar, pick the exact shape you play for every chord, and loop it against a metronome while the whole neck lights up with the chord's notes. It's one HTML file with no build step and no dependencies.

**[▶ Try it live](https://trymoto.github.io/chords/)**

![Chords screenshot](docs/screenshot.jpg)

## Features

- **Instruments**: soprano (high or low G), concert, tenor (high or low G), baritone and bass ukulele; guitar in standard, drop D and DADGAD; 4- and 5-string bass. Soprano ukulele is the default
- **Progressions**: set the number of bars and type a chord into each. Split a bar to fit several chords, down to eighth notes, and drag the line between them to change their lengths. An empty slot keeps the previous chord going
- **Chord names** the way they're usually written: `C`, `Am7`, `F#m7b5`, `Bbmaj9`, `G7#9`, `E7b9`, `Dsus4`, `Cadd9`, `A6/9`, `Cdim7`, `C+`, `Cm(maj7)`, `D7alt`, `G/B`…
- **The neck**: every chord tone along the whole neck in its own colour, labelled with its degree (R, 3, ♭7, 9…) or note name. The shape you play is ringed. Click a dot to play a string there; click again or click the string name to mute it
- **Find chord**: put notes on the neck and see which chords they make (`x32010` → C, `032010` → C/E, `0202` on a uke → Em7 or G6). Hover a name to recolour the neck by its degrees, then click it to drop the chord, with your exact shape, into the selected slot. When you edit a chord you also see what else its shape spells, for example Am7 = C6/A
- **Voicings and inversions**: every chord tone is shown along the whole neck, so you pick the shape yourself and the line under it names the inversion. New chords start close to the previous chord's shape, so the progression leads smoothly. Inversions follow the lowest-pitched note, so they come out right on a high-G ukulele too
- **Scales**: show the chord's own scale (Mixolydian over a 7, Dorian over a m7, Locrian over a m7♭5…) or a key's scale as faint dots behind the chord
- **Colours**: root, 3rd and 5th, plus the colour notes (7th, 6th, 9th, 11th, 13th), each with its own colour. By default they're derived from the theme and change with it; set any of them yourself, or use a preset (Original, Spectrum, Triad focus)
- **Play along**: metronome, count-in and tap tempo. The progression loops while the current chord and the next one show beside it. Optionally hear the chords strummed, strummed on every beat, or arpeggiated in eighths
- **Undo / redo**, copy and paste a chord with its shape, transpose the whole progression
- **Projects** saved in your browser (IndexedDB), with nothing uploaded. Export a project as a `.json` file and import it elsewhere (or drop it onto the page), and export the chart with its chord boxes as a PNG
- 18 colour themes shared with [Jam Looper](https://github.com/trymoto/jam-looper) and [Metro Check](https://github.com/trymoto/metro-check), and the apps menu switches between them. Works on phones, where the chord view docks to the bottom of the screen

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / stop |
| `A`–`G` | Start typing a chord into the selected slot |
| `Enter` | Edit the selected chord |
| `Tab` | While typing: on to the next slot |
| `←` / `→` | Previous / next chord |
| `S` | Split the chord in two |
| `X` | Remove the chord |
| `Delete` | Clear the chord name |
| `H` | Hear the voicing |
| `/` | Find chord: name the notes on the neck |
| `Home` | Go to bar 1 |
| `↑` / `↓` | BPM ±1 (`Shift`: ±5) |
| `M` | Metronome |
| `T` | Tap tempo |
| `Ctrl/⌘+Z`, `Ctrl/⌘+Shift+Z` or `Ctrl/⌘+Y` | Undo / redo |
| `Ctrl/⌘+C` / `Ctrl/⌘+V` | Copy / paste a chord with its voicing |
| `Esc` | Stop typing, close dialogs |

## Running locally

Open `index.html` in a browser, or serve the folder:

```sh
npx serve .
# or
python -m http.server
```

To use the apps menu locally, keep the apps side by side in one folder (`jam-looper/`, `metro-check/`, `chords/`).

## Browser support

This works in any recent version of Chrome, Edge, Firefox or Safari. It needs the Web Audio API and IndexedDB.

## Contributing

Issues and pull requests are welcome. The whole app lives in `index.html`: the styles, markup and script are all inline. The theme block in `<head>` is shared with the other apps in the pack, so keep it identical.

## License

[MIT](LICENSE)
