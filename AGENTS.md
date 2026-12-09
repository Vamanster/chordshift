# AGENTS.md — ChordShift

## Overview

A progressive web app (PWA) for transposing guitar chords to other instruments. Vanilla JS, HTML, CSS — no build system, no framework, no dependencies.

## File structure

| File | Purpose |
|---|---|
| `index.html` | Single page layout: header, original chords, capo neck, chord title and piano keyboard, transposed chords, root-note dock, chord picker, settings and saved-progressions sheets |
| `app.js` | All application logic: service worker registration, chord transposition, fretboard rendering, chord data, chord picker, voicing, settings, saved progressions, piano keyboard |
| `styles.css` | All styles. Theme tokens on `:root` (dark "stage" default) with a `[data-theme="light"]` variant; components use only the tokens |
| `manifest.json` | PWA manifest |
| `service-worker.js` | Cache-first service worker |
| `images/` | PWA icons (192x192, 512x512) |

## App logic (`app.js`)

Three `#region` sections:

1. **Transpose** (lines 12–70): `transposeChord(chord, steps)` shifts a chord root by semitone steps using the chromatic scale `['C','C#','D','D#','E','F','F#','G','G#','A','A#','B']`. `updateTranspose()` applies current transpose amount to all chord nodes with a `chord` attribute.

2. **Fretboard** (lines 72–130): 12 frets built dynamically, acting as a capo. Pointer events (touch, mouse, pen): tap a fret to place the capo, drag to slide it, tap the capo fret again to remove it. `setCapo(n)` sets `transposeAmount` and re-transposes. Marker dots at frets 3,5,7,9,12.

3. **Chord Data**: 16 chord dictionaries (`fifths`, `min`, `sevenths`, `aug`, `dim`, `m7`, `maj`, `maj7`, `sus2`, `sus4`, `m6`, `m9`, `m11`, `madd9`, `mMaj7`, `m7b5`) each mapping chord names to note arrays (pitch classes). `chordLists` aggregates them.

4. **Chord Picker**: Bottom-sheet selector (`#chord-sheet` in `index.html`). Tap a root button → sheet with natural/sharp toggle, variation chips grouped by `variationGroups`, note preview, and an Add button that appends to the pre/post-transpose grids. Dismiss by tapping the backdrop or swiping the header down. `getChordNotes(name)` looks up notes across `chordLists`. Tapping a post-transpose chord highlights it on the keyboard. `openSheet(sheet)` / `closeSheet(sheet)` are shared by all `.sheet` panels (backdrop tap and header swipe close any of them). While picking, the keyboard previews the chord transposed by the current capo.

5. **Voicing**: Optional "smart hand position". `getVoicings(name)` enumerates one-hand voicings in C3–B4 within `settings.handSpan` (dropping a perfect 5th when needed), scored by `voicingCost` (span, finger stretch, thumb/pinky on black keys, low-register mud, root in bass, distance from middle C). `voiceProgression(names)` picks the cheapest path through the progression (Viterbi with `transitionCost` for hand movement).

6. **Settings**: Gear button in the header opens `#settings-sheet`. `settings` (`theme`, `smartVoicing`, `handSpan`, and the key check's `theoryScale`, `theoryTonic`, `theoryExceptions`) persists to localStorage under `chordshift-settings` (wrapped in try/catch).

7. **Saved progressions**: Bookmark button in the header opens `#library-sheet`. Saving stores `{ name, chords, capo, savedAt }` (most recent first) in localStorage under `chordshift-progressions`; saving under an existing name (case-insensitive) replaces it. Tapping a saved item calls `setProgression(chords, capo)`, first asking inline (`libraryConfirmName`) when it would replace different current chords; delete asks with a second tap. `currentName` pre-fills the name field so re-saving updates the loaded progression.

8. **Theory (key check)**: `findKey(names)` scores every tonic × scale (Auto tries major, minor and harmonic minor, or uses the chosen scale/tonic) with `scoreKey`. `analyseChord(name, key, allowExceptions, nextName)` returns `fit` (all notes in the scale, with a roman numeral from `diatonicChords`), `exception` (major V in minor, a secondary dominant V/x that resolves to its target or is last, or a chord borrowed from the parallel key) or `clash`. `updateTheory()` runs from `updateTranspose()`: fills the `#key-check` button (its own `.key-panel` below the original chords, two boxes: `#key-name` "Key of: …" and `#key-validity` Valid/Invalid; tapping it opens the sheet; disabled with no chords, and the sheet closes if the last chord is removed), marks clashing original chips `.clash`, and re-renders `#theory-sheet` if open. The sheet lists your chords with numerals (drag a row by its handle to reorder the progression, × removes it via `removeChord(chip)`; tapping an invalid row offers the nearest valid chord lower and higher from `nearestFit()`, applied with `replaceChord(chip, name)`), "Likely next" (from `nextDegrees` by the last chord's degree) and every diatonic triad and seventh; tapping one previews it on the keys and the footer button adds it.

9. **Keyboard**: Piano keyboard built dynamically (one octave, or C3–B4 when smart hand position is on). `showChord(name, progressionIndex, row)` highlights one chord via `markChord()` (voicings with `data-finger` badges when smart hand position is on).

## Progression

Each region (original chords, key check, capo, keys, transposed chords) is a `.panel` with a centred `.section-title`. `#main` is exactly one screen tall: every region keeps its natural height. The keys (`#instrument-2`) have a fixed preferred height like the neck (160px, 132px for the two-octave keyboard) and shrink only on short screens, down to 88px, so all regions stay visible as chords are added (past that `#main` scrolls with the dock pinned). Panel padding and gaps use `--pad` / `--gap`, which scale with screen height (`clamp` on `100vh`); any spare height is spread between panels by `justify-content: space-between`. Two rows of `.chord-chip`s share one order: `#progression` (original chords, top, `chord` attribute) and `#transposed` (below the keyboard, rebuilt by `updateTranspose()`). `getOriginals()` / `getProgression()` return the original / transposed names. Tapping a chip in either row sets `selection` (the original chip plus the row tapped) and `renderSelection()` highlights only that chip and shows only that chord via `showChord()`: originals in blue (`.highlight-original`), transposed in amber (`.highlight`), with finger numbers when smart hand position is on. `#keys-chord` shows the chord name in the row colour. Tapping an original also shows its remove button (`.editing`); dragging an original (pointer events) reorders the progression.

## Conventions

- Mobile-first: pointer events for the fretboard, `touch*` for the sheet swipe, `click` for taps
- Elements identified by `id` and `class`, chord data carried as `chord` attribute
- No module system — everything in global scope
- `//#region` / `// #endregion` markers for code folding

## Known issues

- Service workers require HTTP — won't work with `file://` (fixed paths to `./` so `file://` opens work for HTML/CSS/JS at least)

## Dev server

Any static file server. No build step. For local dev, update asset paths in `index.html` (line 8–9) and `service-worker.js` (lines 3–9) from `/chordshift/` to `./`.
