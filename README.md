# Eigenspire

**An educational musical instrument for Android** (ages 5 and up) — invented by Rory Vining (Australia).

This public repository is the app’s **overview** and **privacy policy**. It is not the source code.

- **Privacy policy (Google Play):** https://roryvining.github.io/eigenspire-privacy/
- **This overview:** https://github.com/RoryVining/eigenspire-privacy
- **Web overview:** https://roryvining.github.io/eigenspire-privacy/overview.html
- **Features:** https://roryvining.github.io/eigenspire-privacy/features.html

Package: `com.octaspire.app`

---

## What it is

Eigenspire is a three-dimensional cone of the chemical elements. Each cube is one element. Hold a cube to play. Every element with a stored frequency sounds using that element’s **resonant frequency**.

Those pitches are **NMR Larmor analogs**: the nuclear precession frequency quoted at 9.4 tesla (where ¹H is 400 MHz) is played as hertz (400 Hz for ¹H), so the chemist’s *ratio* is audible. A phone speaker cannot produce real NMR radio frequencies. This is a hearing aid for the numbers.

The cone takes its **spiral-of-octaves** shape from Walter Russell’s 1926 wavelength-spiral periodic table. The instrument itself — the 3D spire of elemental keys, and using elemental resonant frequencies as playable tones — is Rory Vining’s.

Swipe empty space to orbit (including from above or below). Pinch to zoom. Several fingers play chords. A faint line threads the cubes in periodic-table order. While you play, the bar shows name, atomic number, atomic weight, and the sounding pitch.

Tap **??** in the app for this About text, Help, and a link back here.

---

## Home

The app opens on a home grid, not straight into a tuner.

| Section | Opens |
|---|---|
| **Eigenspire** (hero) | 3D element cone |
| **Keyboard** | Two-octave concert-pitch keyboard |
| **Russell Spiral** | 2D wavelength-spiral chart |
| **Voice Trainer** | Singing lessons and song capture |
| **Library** | Saved pieces, sheet music, WAV |
| **Tuners** | Guitar, bass, ukulele, violin, viola, bass ukulele |
| **Resonance** | Glass, water, sand, candle, NMR isotope tones |

---

## Eigenspire (3D instrument)

- **Hold a cube** to play; release to stop. Several cubes at once = chords.
- **Swipe** left/right to spin; up/down to look from the top or bottom of the cone.
- **Pinch** to zoom.
- **Pure** — sine at the element frequency (default).
- **Phone** — raises very low tones into roughly 220–1800 Hz so a phone speaker can play them.
- **Organic** — optional overtones; the written frequency does not change.
- **Octave +/−** — extra octave shift.
- **Rec** — records the notes you play and mixed audio.
- Bottom instructions can be tapped to collapse or expand.

---

## Keyboard

A two-octave keyboard at concert pitch (**A4 = 440 Hz**).

- Hold keys for notes and chords.
- **Octave +/−** moves the two-octave window.
- Voices: Piano (default), Organ, E-piano, Strings, Clav, 80s synth, or **Sample**.
- **Sample:** tap Sample, sing or play one clear note (~1½ s). Pitch is detected and every key retunes that recording.
- Rec / WAV / Library work the same as Eigenspire.

---

## Russell wavelength spiral

A 2D homage to Walter Russell’s 1926 chart (elements as octaves of wavelength, not a flat grid).

- Pinch to zoom, drag to pan, double-tap empty space to reset.
- Outlined nodes have a stored frequency. Hold to play; several fingers = chords.
- Pure / Phone / Organic / Rec as on the 3D instrument.

---

## Voice Trainer

Practise pitch by singing.

**Voice type:** Bass, Baritone, Tenor, Alto, or Soprano. Every scale is shifted into that range so G major and A minor sit in the same window as C major. Your choice is remembered on the device.

**Lessons:** C major, C major down, G major, A minor, pentatonic, arpeggio, five-finger, chromatic, and Glass voice (a high note in *your* range — the wine-glass neighbourhood for higher voices).

- **Hear note** plays the target.
- Sing into the gold (in-tune) band. An octave up or down still counts.
- **2 seconds** in the gold masters the note; hold up to **6 seconds** for bonus.
- Dropping out before 2 seconds retries the same note.
- Master every note for a **Perfect** lesson. Wipe score clears Voice Trainer stats only.

**Record song:** sing a melody. Notes and pauses are captured from pitch. When you stop, the app transcribes words from the WAV (Android speech recognition) and saves **sheet music** in the Library with lyrics on the notes. You can edit the words before saving.

---

## Library

Pieces you save from Eigenspire, Keyboard, the spiral, or Voice Trainer.

- Notes as **ABC** and **guitar tab**
- **WAV** of the mixed audio when captured
- **Sheet music** PNG (including sung lyrics when present)
- Share uses Android’s share sheet — you choose where the file goes

Everything stays in the app’s private storage on the device unless you share it.

---

## Tuners

Live pitch detection with a cents needle and string buttons:

Guitar, Bass Guitar, Ukulele, Violin, Viola, Bass Ukulele.

Tap a string to play its reference tone; tap again to stop. The closest string lights when you are near it.

---

## Resonance and NMR tones

Scientific modes on the same generator:

- **Glass resonance** (~550 Hz starting point)
- **Water ripples** (low bass; needs a real speaker)
- **Sand patterns** (Chladni-style)
- **Candle flame** (~40 Hz; Bluetooth or a powered speaker — phone speakers click)
- **NMR isotope presets** (audible analogs, not real RF)

Low notes on a phone speaker often click or rattle. That is physics, not a broken generator. Use headphones or a Bluetooth speaker for bass.

---

## Permissions

| Permission | Why |
|---|---|
| **Microphone** | Tuners, resonance capture, Voice Trainer, Keyboard sample, Record song |
| **Internet** | Android speech recognition when transcribing sung lyrics (no Eigenspire server) |
| **Vibrate** | Light haptics in Voice Trainer |

You can refuse the microphone. The 3D instrument, keyboard (except Sample), and tone playback still work.

There is **no account**, **no ads**, and **no analytics SDK**. Rated for **ages 5 and up**. We do not collect personal information from children or anyone else. See the [privacy policy](PRIVACY.md).

---

## Contact

Invented by **Rory Vining**, Australia. Published by **Fastcomm Data Solutions**.

- Privacy and overview: this repository
- GitHub profile: https://github.com/RoryVining
