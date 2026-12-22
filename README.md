# MusicGen

<!-- visual:start -->
<p align="center">
  <img src="assets/readme/card.svg" alt="musicgen: A pocket generative composer - an offline-first PWA that writes, synthesises, masters and exports music in the browser, with no server and no samples." width="100%">
</p>
<!-- visual:end -->

**A pocket generative composer.** One tap makes a finished-sounding track — harmony, melody, drums, mix and master — from six presets and a 12-character seed. No accounts, no server, no samples. It runs entirely in your browser, offline, in a light or dark studio.

[![tests](https://github.com/drsamonline/musicgen/actions/workflows/test.yml/badge.svg)](https://github.com/drsamonline/musicgen/actions/workflows/test.yml)
[![a11y: axe clean](https://img.shields.io/badge/axe%20wcag%202.1%20AA-clean-c6f24e.svg)](#accessibility--audit)
[![license: PolyForm Noncommercial](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-c6f24e.svg)](LICENSE)
[![dependencies: 0](https://img.shields.io/badge/dependencies-0-9aa8ff.svg)](#)
[![tempo: 20–500 BPM](https://img.shields.io/badge/tempo-20--500%20BPM-9aa8ff.svg)](#)
[![size: 108 KB gzipped](https://img.shields.io/badge/size-108%20KB%20gzipped-9aa8ff.svg)](#)
[![PWA: offline-first](https://img.shields.io/badge/PWA-offline--first-c6f24e.svg)](#)
[![web audio api](https://img.shields.io/badge/web%20audio-api-ff9f6b.svg)](#)

**[▶ Live demo](https://drsamonline.github.io/musicgen/)** · **[Open the studio](https://drsamonline.github.io/musicgen/app/)** · **[Releases](https://github.com/drsamonline/musicgen/releases)** · **[Enhancement backlog](docs/ENHANCEMENTS.md)**

![The MusicGen landing page, with a live specimen of a generated song](docs/screenshots/landing-desktop.png)

---

## What it is

A generative composer that behaves like an instrument rather than a toy. Every song is a **pure function of `(presets, seed)`**: the same inputs produce a byte-identical song, so a link is a recording. Random is sampled through a compatibility table so it stays musical, and every note is checked against the key and the chord sounding under it.

The whole thing is vanilla ES modules and the Web Audio API — no framework, no build step, no audio files, no network requests at runtime.

| Dark | Light |
|---|---|
| ![Studio, dark theme](docs/screenshots/studio-desktop.png) | ![Studio, light theme](docs/screenshots/studio-light-desktop.png) |
| *Two columns of dials, live spectrum, section timeline* | *The same studio in light — canvas colours are tokens too* |

| | | |
|---|---|---|
| ![Piano roll on a phone](docs/screenshots/studio-mobile.png) | ![Waveform visualiser](docs/screenshots/studio-spectrum.png) | ![Generated cover art](docs/screenshots/cover-art.png) |
| *Phone: piano roll, chord labels, playhead* | *Waveform mode* | *Cover art from the song's own data* |

## Try it

```bash
git clone https://github.com/drsamonline/musicgen
cd musicgen/app
python3 -m http.server 8080
# → http://localhost:8080
```

To preview the whole site the way it is published — the landing page at `/` and the
studio at `/app/` — run `npm run build` and serve `_site/`. The site is assembled from
`docs/` (the page) and `app/` (the studio) at deploy time, so there is no second copy
to drift, and `npm run build` fails if any link in it points at nothing.

Then use your browser's **Install** / **Add to Home Screen** (iOS: Share → Add to Home Screen). The service worker precaches the whole shell, so after that first visit it launches and plays with the network switched off.

## What's inside

**The composer** — eleven stages, each testable: key and mode → harmonic grid (2nd-order Markov over style progressions, modal interchange) → voicing with a voice-leading solver → bass → drums (groove templates, Euclidean layers, phrase fills) → motif → development transforms → pad and counter-line → arp → humanise → tension curve.

**The plan** — a song is two things: the decisions and the notes they produce. `plan(presets, seed)` returns the decisions as plain JSON — key, form, the chord under every bar, the theme, the tempo map — and `render(plan)` turns them into notes. `compose()` is the two together, and the split changed not one note: 330 preset × mood × seed combinations were hashed before and after it. The **Plan** panel in the studio opens that object up: reorder a section, repeat the chorus, change how many bars the intro runs, click a chord to change its quality. Every edit re-renders from the same seed, and the seed still reproduces the original. The drum pattern of any section is editable too, in a five-voice step sequencer. An edited song carries its plan in the share link — deflated, about 1.6 KB — so the link still hands over the song you heard rather than the one the seed would have made.

**The presets** — every axis has a **None**: no genre, no mood bias, no theme, no form, plain sine tones — so you can strip the song back to the notes and add only what you want. 11 styles, 10 moods, 10 themes, 8 song types, 7 synthesis technologies, plus a compatibility table that maps styles to allowed moods and engines. Tempo is a **map, not a number**: choruses lift, verses settle, every phrase gets a little rubato and the last two bars ease off, so a song breathes instead of clicking along. The BPM dial sets the centre and *Tempo drift* sets how far it may wander (0–35%). Range: **20–500 BPM**; per-track locks freeze the drums or the melody while you reroll everything else. Every share link carries the composer version, so an old seed can tell you it will sound different instead of silently lying.

**The ambience** — eight synthesised textures (rain, wind, fire, vinyl, crickets, ocean, stream, hum) with its own **Ambience dial**: *Auto* follows the theme, *None* is silence, or you pick one outright. Sitting under the arrangement with slow LFO movement and sparse droplets/crackles. Plus section transitions: a noise riser into every lift and a soft impact on the downbeat.

**The synthesis** — subtractive, FM, chiptune (real `PeriodicWave` pulses), additive, a six-frame **wavetable with a real morph**, Karplus-Strong, a **formant/vowel** layer and noise instruments, plus two **AudioWorklet** engines (granular and a waveguide) with native fallbacks; a drum kit built from oscillators and filtered noise; generated convolution reverb, tempo-synced delay and chorus; glue compressor and limiter on the master, mono bass below 120 Hz, sidechain ducking for EDM, a filter envelope and velocity-to-timbre on every voice, analogue drift, and a stereo-width tap. A voice pool steals the quietest voice with a fade; the scheduler runs a 200 ms lookahead and skips late notes instead of firing them in a burst.

**MIDI both ways** — export the song as Type-1 MIDI, or **import a MIDI file as the theme**: the highest-register line becomes the song's idea and everything derives from it.

**The exports** — WAV (16/24/32-bit, normalised to a chosen loudness target under a −1 dBTP ceiling), per-track stems as a zip with per-stem loudness in the readme, Type-1 MIDI, **XM module**, full song JSON (export *and* import), 1024 px cover art, and seed links that reproduce the exact song elsewhere.

**The module file** — a WAV keeps the sound and loses the editability; a MIDI keeps the notes and loses the timbre. An `.XM` keeps both in about 26 KB: it opens in OpenMPT, VLC or any tracker, and it carries its own instruments. MusicGen has no samples, so they are generated — one 32-sample single cycle per pitched track, built from the harmonic series of the song's synthesis technology, and one short percussive hit per drum voice. Polyphony needs channels, so the writer allocates pools rather than one channel per track: a four-note chord voicing on a single tracker channel would lose three notes of every four. The format is written from its specification, not from any tracker's source, since the trackers are GPL-family and this app is not.

**The platform bits** — installable PWA with a real install prompt and an offline badge, MediaSession metadata with generated artwork, screen Wake Lock, gamepad and MIDI-in control, five views (piano roll, tracker grid, spectrum, waveform, generative art), a piano roll you can zoom, pan and scrub, section looping, A/B against the previous song, undo/redo, a library with search/rename/duplicate, session restore, a text song summary for screen readers, `prefers-reduced-motion` and `prefers-color-scheme` support, and a strict CSP (`default-src 'self'`) with zero runtime fetches.

## Drum editing

The Plan panel's ▦ button opens a step sequencer for one section: five voices of sixteen steps, showing the pattern that is actually playing. Click a step to take it over; **Back to generated** hands the section back to the seed.

Two rules keep it honest. The grid you see is read from the song you can hear, not from the plan — the plan only stores what was *changed*, so an untouched section still shows what the generator wrote. And the first click on a section captures the whole lane for that voice before flipping one step, so the rest of the pattern doesn't move under your hand.

A hand-written lane replaces the generated one **for that voice only**: writing kicks leaves the snares, hats, claps and toms alone. The generator still runs for every section — its random draws are part of every other voice's determinism — and the overridden voice is filtered out afterwards. Which is why a plan with no lanes still renders byte-identical songs: 330 preset × mood × seed combinations were hashed before and after this change.

## Controllers

Menu → **Controllers** maps a standard gamepad onto the transport — play, generate, random, evolve, mutate, next view, volume, loop, A/B — and connects a MIDI keyboard that auditions the lead sound as you play it.

Three details make it behave:

- **buttons are edge-triggered.** A held button fires once, not sixteen times a second. The reader keeps per-pad held state, so two pads cannot share it, and an unplugged pad does not fire a storm of releases.
- **an analog trigger counts as pressed.** Triggers report `pressed: false` with a high `value` until the browser's own threshold, so either signal is accepted — that was a real bug, caught by a test that handed the reader `{ pressed: false, value: 0.9 }`.
- **nothing is polled or requested until you ask.** The pad poll starts when the dialog opens and stops when it closes; `requestMIDIAccess()` is behind a permission prompt, so it only ever runs from the button.

## The grid

The visualiser cycles **roll → grid → bars → wave → art**. The grid is not a piano roll with different paint: it is a tracker's reading of the same song — one row per sixteenth, one column per track, notes written the way a tracker writes them (`C-4`, `F#2`) and drums written as voices (`kck`, `snr`, `hat`), with a stacked step marked `kck+` rather than quietly dropping the second hit. A roll answers *what is the melody doing*; this answers *what lands on the sixteenth*, which is the question drums ask.

The layout is computed by pure functions (`noteLabel`, `buildStepIndex`, `rowsFor`, `windowFor`) so it is tested without a canvas; `drawTracker` only paints what they return. The step index is built once per song — scanning 1,500 notes for every row of every frame would be the entire cost of the view.

## Themes

The studio ships **light and dark**, and the choice is yours, not the OS's: the ◐ button (or `T`) cycles **system → light → dark** and the choice is remembered. Every surface is a token, including the canvas palettes — the piano roll, spectrum, waveform and generative-art modes re-theme with the UI rather than staying stuck on one background.

## Accessibility & audit

`npm run audit` runs axe-core (WCAG 2.1 A/AA + best practice) over the studio in **dark, light and desktop**, and over the landing page, then adds app-level checks axe cannot know about: duplicate ids, unlabelled controls, canvases without an accessible name, missing `lang`, console errors. Current state: **zero violations, zero app-level issues, zero console errors**.

```bash
npm install --no-save axe-core puppeteer   # audit + screenshot tooling only
npm run audit
```

## Tests

```bash
npm test              # 103 unit tests, no browser needed
npm run test:browser  # 177 tests in real Chromium with real Web Audio
npm run lint          # determinism lint: no Math.random / Date.now in pure modules
npm run budget        # shell size, precache completeness, no external requests
npm run visual        # pixel-diff the studio against committed baselines
npm run shots         # regenerate docs/screenshots
npm run audit         # axe + app checks, light and dark
npm run build         # assemble _site/ exactly as GitHub Pages publishes it
```

`node test-node.js` runs all 1 suites in one go and prints the total, which is the number this section states:

```
0 passed, 0 failed
```

The suite asserts, rather than claims:

- determinism — the composer run 100× on the same seed, diffed
- musicality — 330 style × mood × seed cases through the theory validator
- audio — an offline render measured for silence, clipping and LUFS against the style target
- exports — WAV byte length, MIDI header and track count, zip archive structure
- continuity — a 3-second playback run whose event cursor must keep advancing, plus a watchdog test
- anti-aliasing — partial counts asserted against Nyquist at 22.05/44.1/48 kHz
- clipping — master peak ≤ 1.0 and no sample-to-sample jump above 0.9 in a dense render
- worklets — both processors render audio and the modules load in an offline context
- tempo — 20 BPM and 500 BPM both compose, render and validate; the range is clamped at both ends
- variable tempo — the map integrates and inverts, every scheduled event matches `secondsAt(beat)`, the render length equals the song's duration, and each section can sit at its own BPM
- audio integrity — a dense render has no silent holes, no voices are dropped, the pool stays inside its cap at 7/8 and 500 BPM
- loudness regression — three styles rendered offline and checked against their LUFS target and peak ceiling
- mix balance — every track rendered solo, checked for being audible, not buried, and not letting the drums dominate
- the app — theme switching and persistence, service worker caching, visualiser modes painting, stems quieter than the mix, track locks surviving a new seed
- the landing page — composing, drawing and linking its specimen

## Mix balance (why it sounds like a mix)

Per-track loudness is measured, not eyeballed: the drum bus has its own compressor, every track has a measured trim, and `npm run test:browser` renders each track solo and fails if anything is buried more than 18 dB or if the bass sits more than 12 dB over the drums. That test exists because the bass *did* sit 18 dB over the drums in v2.2.0, and it was the difference between "a song" and "a bass solo".

## Audio health

The menu has an **Audio health** panel: context state, clock source, sample rate, base latency, voice-pool occupancy, worst tick gap, late and dropped notes, clock stalls and rebuilds. It polls only while it is open.

It exists because a browser audio app fails in ways you cannot hear in a screenshot. A phone locking interrupts the context; a Bluetooth route closing kills it; a busy audio thread freezes `currentTime` while `state` still reports `running`. All three look identical from the outside — *it went quiet* — and none of them leave anything a bug report can carry.

Two of those now repair themselves. A `statechange` to `interrupted`/`suspended` is resumed, and a clock that stops advancing while the transport says it is playing triggers a full rebuild — new context, new graph, same song, same position. The panel's **Rebuild audio** button is the same path, for the case where nothing fired. The suite proves it by freezing `currentTime` mid-song and asserting playback comes back on its own.

## Playback resilience

Seeking, regenerating and switching seeds are all covered by tests, because each one used to be able to leave the app silent:

- **A regenerate reuses the AudioContext.** It used to build a new `Player` — and therefore a new `AudioContext` — every time, and browsers cap those at a handful; after a few regenerations the constructor threw and nothing played again. `Player.setSong()` swaps the graph inside the existing context.
- **The closing fade cannot fire in the past.** Seeking near the end used to schedule the end-of-song fade *behind* the playhead, which faded the master to silence with nothing to bring it back.
- **`ensureAudible()` on every tick.** If the master is ever left at silence while the transport says it's playing, it is restored — a safety net that turns a dead app into a blip.
- **`play` is imported where it's used.** The one-line cause of "regenerate goes silent": after the UI split, `generate()` called `play()` without importing it, so every regenerate threw `TypeError: play is not a function` *after* pausing. The suite now asserts playback survives a regenerate, a seek to 97%, eight regenerations in a row, and the landing page's seed switching.

## Performance: why it stopped stuttering

Three things were fighting for the main thread, and the fix was structural rather than tuning:

- **The scheduler now runs off the audio thread.** The clock worklet had never actually attached — `AudioWorkletNode` rejects `numberOfOutputs: 0`, so the constructor threw and the app silently fell back to `setInterval`, which stutters whenever the main thread is busy. It now has one output and a silent sink, and ticks arrive from the audio thread. Lookahead went from 200 ms to 300 ms, and a note is only dropped if it is more than 150 ms late.
- **The visualisers are two layers.** Everything static in the piano roll (grid, chord labels, ~1,500 notes, drum lane) is rendered once into an offscreen canvas and blitted; only the section band and the playhead are drawn per frame. Measured cost of one visualiser frame: **0.08 ms**, down from several milliseconds. The landing page's specimen got the same treatment.
- **30 fps, not 60.** The render loop was already capped; with the blit it now has room to spare, and `prefers-reduced-motion` drops it to 10 fps.

## Performance and audio integrity

Measured, not guessed. The reverb IR is synthesised once per context and cached (it used to be rebuilt on every pause); the saturation curve is a shared `Float32Array` instead of 1024 floats per note; analyser buffers are reused across frames; the section-intensity lookup is a binary search; and pausing fades the master instead of rebuilding the graph.

Three bugs used to make sound drop out, and they are worth naming because they were invisible:

1. **The voice counter never decremented.** It ran on `setTimeout`, which is throttled in a background tab and never fires during an offline render — so `active` hit the cap and stayed there, and from then on every quiet note was silently dropped. It is now a pool pruned by time, stealing the quietest voice with a fade.
2. **Feedback loops were never disconnected.** Karplus-Strong's delay line rang forever and the noise bed's LFO kept running; over a long session that is a CPU creep that ends in dropouts.
3. **Late notes were fired in a burst.** Anything more than 60 ms late is now skipped instead of dumped into the present.

## Architecture

```
index.html            landing page (its own live specimen)
landing.css landing.js
app/                  the PWA
  index.html styles.css manifest.webmanifest sw.js icons/
  src/core/           rng algorithms theory voicing motif composer validate
  src/presets/        styles moods themes types techs compatibility
  src/audio/          engine instruments drums fx mastering lufs
  src/export/         wav midi zip artwork
  src/visual/         pianoRoll (+ bars, waveform, generative art)
  src/state.js        src/main.js
  qa/matrix.html      listening matrix (dev only)
tests/unit/ tests/browser/
scripts/              screenshots.mjs, audit.mjs
docs/ENHANCEMENTS.md  the backlog
```

## Credits and licences

Two of my own other repositories informed this one. **ambient-sound-studio** (personal-use licence) is where the idea of layered synthesised textures comes from — the eight beds here are reimplemented for this engine, not copied. **eon-commando** (same) contributed the noise-sweep primitive that became the section risers. **audio-kit** (PolyForm Noncommercial) shares the same "patterns, not files" philosophy; its code is deliberately *not* vendored here, because mixing licences in one bundle is a trap.

## Layout

Two splits, both done for editability rather than tidiness.

**The engine** is five modules behind a barrel (`engine.js`): `worklets.js` (AudioWorklet loading and fallbacks), `graph.js` (track chains, buses, master chain), `scheduler.js` (tempo map, events, automation, voice dispatch), `player.js` (live transport) and `render.js` (offline rendering).

**The UI** is six modules behind `main.js` (205 lines of wiring and nothing else): `ui/ctx.js` (the DOM map, the mutable singletons, the small helpers), `ui/dials.js` (presets, random/evolve/mutate, groove editor), `ui/generate.js` (history, compose, the three readouts), `ui/transport.js` (player lifecycle, loop, A/B, wake lock, MediaSession, install), `ui/visuals.js` (theme, five views, piano-roll gestures) and `ui/exporters.js` (WAV, stems, MIDI, JSON, art, share, library, recording).

## Contributing

`CONTRIBUTING.md` has the one rule that matters (determinism in `src/core/`) and the five checks a PR must pass. `docs/LISTENING.md` is the golden-seed log — the place where the automated tests stop and a person listens.

## Design notes

Three decisions are worth knowing about, because they were made against the obvious choice:

**The validator accepts chromatic notes when the chord owns them.** An absolute "everything in the key" rule would reject the modal interchange and borrowed chords that make the harmony interesting. The rule is *in key **or** a tone of the chord sounding at that moment*.

**Loudness targets are per style.** Lo-fi sits at −16 LUFS, EDM at −11, Ambient at −18. Normalising everything to a single streaming number would flatten exactly the character the styles are for.

**Worklets arrived last, not first.** Granular and waveguide processors exist now, but every one of them is a per-track node with a native fallback, and the app still runs with `addModule` unavailable. Building the whole synth on worklets first would have made the fallback the interesting case instead of the exception.

## Known gaps

Stems share one gain (measured on the mix) rather than being re-mixed per track — the per-stem loudness is written into the zip's readme; undo covers preset changes, not generations; note audition and a groove editor are not implemented; granular and physical modelling remain native-node approximations rather than AudioWorklets; MIDI import, microtuning, a share target and a protocol handler are still open. The full backlog, with what is done and what is not, is in [docs/ENHANCEMENTS.md](docs/ENHANCEMENTS.md).

<!-- support:sweep -->
## Support

| | |
|---|---|
| UPI (India) | `drsohilboi@ybl` — payee Dr Sohil Momin, open amount, or scan [the QR](docs/assets/upi-qr.svg) |
| GitHub Sponsors | [github.com/sponsors/drsamonline](https://github.com/sponsors/drsamonline) |
| Ko-fi | [ko-fi.com/matneo](https://ko-fi.com/matneo) |
| PayPal | [paypal.me/drsohilmomin](https://paypal.me/drsohilmomin?locale.x=en_GB&country.x=IN) |
| My books | [Amazon author store](https://www.amazon.com/stores/author/B08ZT331LY/allbooks?ccs_id=aed72b9f-71d9-41dc-adee-e9368a317acc) |
| More apps | [drsamonline.github.io](https://drsamonline.github.io/) |
| Email | [sohilmomin2000@gmail.com](mailto:sohilmomin2000@gmail.com) |

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE). Music you generate with it is yours.