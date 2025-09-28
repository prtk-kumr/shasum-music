# shasum-music 🎵🔗

![Shasum Music Logo](./assets/shasum-music.svg)

**shasum-music** is a unique music generator that creates melodies from any string input using SHA-256 hashes.  
Every input produces a one-of-a-kind track, and the same input always generates the same song.

---

## Features

- Generate melodies from **any text input** (names, sentences, dates, etc.).
- Deterministic output: same input → same song.
- Supports **multiple instruments**.
- Animated music visualizations.
- Fully **client-side** with **Tone.js**.
- Lightweight by default, with option for realistic instrument mode.

---

## How It Works

1. Convert your input text into a SHA-256 hash.
2. Split the hash into segments and map them to musical notes, rhythms, and instruments.
3. Play the resulting melody using Tone.js.
4. Optional features:
   - Repeat tracks
   - Recursive hash-based generation for endless music

---

## Usage

1. Open `index.html` in your browser.
2. Enter any text string.
3. Select instrument (optional).
4. Click **Play** to generate your melody.
5. Toggle **Repeat** or **Recursive Mode** for continuous music.

---

## Tech Stack

- HTML, CSS, JS
- [Tone.js](https://tonejs.github.io/) for sound synthesis
- SHA-256 hashing via browser JS
- Pure client-side implementation (no server required)

---

Feel free to use, modify, and share!
