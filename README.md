# Chords

A browser tool for getting chords, inversions and their colours under your fingers on ukulele, guitar and bass. Write a progression bar by bar, pick the exact shape you play for every chord, and loop it against a metronome while the whole neck lights up with the chord's notes. It's one HTML file with no build step and no dependencies.

**[▶ Try it live](https://trymoto.github.io/chords/)**

![Chords screenshot](docs/screenshot.jpg)

## Features

- **Instruments**: soprano (high or low G), concert, tenor (high or low G), baritone and bass ukulele; guitar in standard, drop D and DADGAD; 4- and 5-string bass. Soprano ukulele is the default
- **Progressions**: set the number of bars and type a chord into each. Every chord gets a card of the same size, and the line above spans a bar. Set a chord’s length in its ⋯ menu, down to an eighth note: the time it frees up is silent and gets a + of its own, for another chord or a pause. Mute a chord to keep its place in silence. − and + scale the cards, and a row takes one more as soon as it fits
- **Rearrange in place**: **+ bar** adds a bar. Drag a chord (long-press on touch) onto another to swap them, onto free time or between two to move it there, shape included. ⋯ sets the length, mutes, duplicates, inserts and removes
- **On a phone** it is a chord reference: no playback, the chart at finger size under the progression, or beside it when the phone is sideways, and a tap-to-pick chord panel instead of the keyboard
- **Chord names** the way they're usually written: `C`, `Am7`, `F#m7b5`, `Bbmaj9`, `G7#9`, `E7b9`, `Dsus4`, `Cadd9`, `A6/9`, `Cdim7`, `C+`, `Cm(maj7)`, `D7alt`, `G/B`…
- **The neck**: every chord tone along the whole neck in its own colour, labelled with its degree (R, 3, ♭7, 9…) or note name. The shape you play is ringed. Click a dot to play a string there; click again or click the string name to mute it
- **Chord picker**: while you type a chord, a piano octave of roots (or steps) and the chord types drop down under the field, narrowed to what you typed. Click them, or press ↑ ↓
- **Steps**: set the tonic (I), major or minor, and every chord shows its step: IV, V7, vi, ♭VII. Enter chords by step as well: type `IV`, `ii7`, `bVII`, `V7/V` or `I/3`, or tap a step on a phone, and it becomes the right chord. Numerals count from the major scale, so A♭ is ♭VI in both C major and C minor
- **Find chord**: put notes on the neck and see which chords they make (`x32010` → C, `032010` → C/E, `0202` on a uke → Em7 or G6). Hover a name to recolour the neck by its degrees, then click it to drop the chord, with your exact shape, into the selected slot. When you edit a chord you also see what else its shape spells, for example Am7 = C6/A
- **What carries the colour**: under the neck, the degrees that make the chord what it is (3rd, 7th, the 9 of a 9 chord, an altered 5th) are large, and the ones to drop first when strings run out (the plain 5th, extensions in between) are small. Dashed means your shape leaves it out
- **Voicings and inversions**: every chord tone is shown along the whole neck, so you pick the shape yourself and the line under it names the inversion. New chords start close to the previous chord's shape, so the progression leads smoothly. Inversions follow the lowest-pitched note, so they come out right on a high-G ukulele too
- **Melody**: a tab under the chords, in sixteenths (on larger screens; phones leave it out). Click a string to place a note, then type its fret or pick it on the string, where the chord’s notes are marked, and choose its length. Drag a note to move it, or its right end to change the length. The bar at the playhead is shaded, and clicking a chord name above the tab moves the playhead there. On the neck the melody over the current chord shows as larger dashed circles, and playback sounds it along with the chords. On another instrument it keeps its pitches where it can
- **Project as text**: the whole project (chords, shapes, melody, tempo) as short editable text, to copy, change and apply in place. Text with mistakes changes nothing and reports the lines. Scripts and browser assistants have [the same from the console](#from-the-browser-console)
- **Scales**: show the chord's own scale (Mixolydian over a 7, Dorian over a m7, Locrian over a m7♭5…) or a key's scale as small dots on the neck and on the progression’s charts
- **Colours**: root, 3rd and 5th, plus the colour notes (7th, 6th, 9th, 11th, 13th), each with its own colour. By default they're derived from the theme and change with it; set any of them yourself, or use a preset (Original, Spectrum, Triad focus)
- **Play along**: metronome, count-in and tap tempo. The progression loops while the current chord and the next one show beside it. Optionally hear the chords strummed, strummed on every beat, or arpeggiated in eighths
- **Undo / redo**, copy and paste a chord with its shape, transpose the whole progression: your shapes slide along the neck with it
- **Projects** saved in your browser (IndexedDB), with nothing uploaded. Fork a project to try an idea in a copy: forks are listed under their original, and stay if you delete it. Export a project as a `.json` file and import it elsewhere (or drop it onto the page), and export the chart as a vertical A4 page (PNG) with the degree written in every dot. A preview shows the page while you set the size of the charts and choose grayscale, for printing, or the theme’s colours
- 18 colour themes shared with [Jam Looper](https://github.com/trymoto/jam-looper) and [Metro Check](https://github.com/trymoto/metro-check), and the apps menu switches between them. Works on phones, where the chord view docks to the bottom of the screen

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / stop |
| `A`–`G` | Start typing a chord into the selected slot |
| `I` / `V` | Start typing a step (once a tonic is set) |
| `Enter` | Edit the selected chord |
| `Tab` | While typing: on to the next slot |
| `↑` / `↓` | While typing: go through the chord types |
| `Tab` | In a melody note: on to the next one, or a new one |
| `←` `→` `↑` `↓` | In a melody note: other notes, fret down or up |
| `←` / `→` | Previous / next chord |
| `S` | Mute the chord; on free time, make it a pause |
| `X` | Remove the chord, or an empty bar |
| `Delete` | Clear the chord name |
| `H` | Hear the voicing |
| `/` | Find chord: name the notes on the neck |
| `Home` | Go to bar 1 |
| `↑` / `↓` | BPM ±1 (`Shift`: ±5) |
| `M` | Metronome |
| `T` | Tap tempo |
| `-` / `+` | Chord card size |
| `Ctrl/⌘+Z`, `Ctrl/⌘+Shift+Z` or `Ctrl/⌘+Y` | Undo / redo |
| `Ctrl/⌘+C` / `Ctrl/⌘+V` | Copy / paste a chord with its voicing |
| `Esc` | Stop typing, close dialogs |

## From the browser console

For scripts and for AI assistants that work in the page. Every edit is checked, saved and a single undo step; one with mistakes throws an error and changes nothing.

| Call | What it does |
| --- | --- |
| `chords.text` | The whole project as text. Set it to replace the project |
| `chords.plain` | The same without the comments |
| `chords.bar(9).chords = "C7 2; F 2"` | Change only the chords of bar 9. Also reads them |
| `chords.bar(9).melody = "1:s1f3:1/8"` | Change only the melody of bar 9. Also reads it |
| `chords.notes`, `chords.bar(9).notes` | Note names and chord degrees, such as `F4 = 11 of C7` |
| `chords.changes()` | What changed by hand since the last `chords.text`, `chords.plain` or `chords.changes()` |
| `chords.now` | Playhead and selection: `{playing, bar, beat, chord, selected}` |
| `chords.undo()`, `chords.redo()` | One step back or forward |
| `await chords.fork("Name")` | Go on in a copy, listed under this project; the original stays saved |
| `await chords.create("Name")` | Go on in a new, empty project |
| `chords.help` | This list |

A new melody note shortens a note from the bar before that still rings on the same string, as it does when you edit by hand.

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
