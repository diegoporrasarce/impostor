# 🕵️ El Impostor

**English** · [Español](README.es.md) · **[▶ Play now](https://diegoporrasarce.github.io/impostor/)**

A pass-the-phone party game (in Spanish): everyone gets the same secret word except the impostor, who gets a
different one (or none). Players take turns giving clues and try to find out who the impostor is.

**No ads. No sign-up. Works offline. 3,500+ words in 28 categories.**

<p align="center">
  <img src="docs/screenshots/inicio.png" width="230" alt="Home">
  <img src="docs/screenshots/nueva-partida.png" width="230" alt="New game">
  <img src="docs/screenshots/palabra.png" width="230" alt="Secret word">
</p>

## Features

- Up to 16 players, with their real names, and one or more impostors.
- Optional **hint for the impostor**: a related but not obvious word to help them blend in.
- Category picker, debate timer with sound, random starting player each round and no repeated category in a row.
- **Installable PWA** that works fully offline thanks to a service worker.

## How it's built

- **Vanilla HTML, CSS and JavaScript**: no framework and no build step, deployed on GitHub Pages.
- **Community word suggestions through GitHub**: the in-game "Suggest words" button opens a GitHub issue form.
  A **GitHub Action** (`.github/workflows/palabras.yml` + `tools/add-words.mjs`) validates the words, removes
  duplicates, commits them and bumps the service-worker cache version, once the owner approves the issue.
- **Quality checks**: `tools/validate.mjs` checks the word base for duplicates and totals, and
  `tools/smoke-test.mjs` runs an automated test of the game logic.

## Running locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

```bash
node tools/validate.mjs
node tools/smoke-test.mjs
```

## Project structure

```
index.html              UI and screens
css/styles.css          Styles (dark theme, mobile first)
js/words.js             Word base by category
js/clues.js             Hints per word (impostor hint)
js/app.js               Game logic
manifest.webmanifest    PWA configuration
sw.js                   Service worker (offline support)
tools/                  Word import, validation, smoke test and icon generation
.github/                Issue form and the word-suggestion workflow
```
