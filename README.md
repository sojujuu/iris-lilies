# para sa'yo, Iris

Pink lilies for Iris Navarro Ferrer — a standalone interactive bouquet page.

Live (after GitHub Pages is enabled): https://sojujuu.github.io/iris-lilies/

## Wording (locked)

> para sa'yo, Iris
> sana mapangiti ka nito . . .
> — ju

"for you, Iris / hope this makes you smile . . ."

## What it is

- Phone-first 9:16 interactive scene: drag to orbit, pinch to zoom, tap for fireworks.
- Pink lilies built from name material only: `iris`, `iriss`, `irisferrer`, `irisnavarroferrer`.
  Falling names: `iris navarro ferrer`, `iris ferrer`, `iris`, `iriss`.
  The butterfly trail writes `irisnavarroferrer`.
- Wording stays readable over the bouquet with a soft dark feathered backing,
  thick dark-plum stroke, and white-to-light-pink gradient fill.
- Music: soft music-box chorus of Karencici — 愛你但說不出口
  ("love you but I can't say it"), key F#, 120 BPM, synthesized in WebAudio.
  It starts on the first tap/drag (browsers block autoplay). There is no
  on-screen mute/volume UI by design — loudness is the phone's hardware
  volume buttons.
- Helper text, exact: `drag to move · pinch to zoom · tap for fireworks`

## Tech

One self-contained `index.html`: vanilla JavaScript + Canvas, no framework,
no build step, no external assets. The bouquet/butterfly point data is packed
inside the file.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy

GitHub Pages from branch `main`, folder `/ (root)`:
https://sojujuu.github.io/iris-lilies/

## Credit

Bouquet construction adapted from diamondart.dev's published lily bouquet
work, with lilies, colorway, name material, wording, and song changed for
Iris. Credit lives here in the README only, never on the artwork.
