# Documentation — Iris pink lilies

## Locked version

Locked by the owner on 2027-01-02 ("good enough now lock the latest mock").
The locked mock is `mock-v4.html`; the shipped `index.html` in this package
is byte-for-byte that file. Do not redesign, reword, or change the song
inside this package. Any later change is a named update only.

- Repository: https://github.com/sojujuu/iris-lilies (created empty by the owner)
- Local directory: `/Users/julius/project/christmas/iris-lilies`
- Live URL after Pages: https://sojujuu.github.io/iris-lilies/

## Recipient and material

For Iris Navarro Ferrer. Every word used as bouquet material — petals,
stems, wrap, ribbon, butterfly, falling names, fireworks — is only:

- `iris`
- `iriss`
- `iris ferrer` (packed as `irisferrer`)
- `iris navarro ferrer` (packed as `irisnavarroferrer`, added 2027-01-02)

No other recipient's names, and no words like "lily" or "pink" as material.

## Wording

Chosen option H on 2027-01-02, exact casing/punctuation:

```
para sa'yo, Iris
sana mapangiti ka nito . . .
— ju
```

English: "for you, Iris / hope this makes you smile . . ."

This project is not Christmas: no "Merry Christmas", no Santa wording.
The bottom line stays visible after the intro instead of fading out.
After a screenshot showed the white line washing out over pink/white
bouquet letters, v4 added readability treatment to all wording: soft dark
feathered backing, thick dark-plum stroke, white-to-light-pink gradient
fill, slightly larger bottom line and signature. Gradient alone was not
enough; the stroke/backing is what fixes contrast.

## Song

Owner-chosen reference: https://www.youtube.com/watch?v=vEEpj8fTKwY
Karencici — 愛你但說不出口 ("love you but I can't say it").

Implemented as a soft music-box chorus melody in WebAudio, key F#,
120 BPM, with quiet bass roots under it. Starts on first tap/drag.
No mute button, music icon, or volume slider; the recipient uses the
phone's hardware volume buttons.

## Scene / interaction

Built on the locked Lauren lily bouquet engine, recolored/material-swapped
for Iris, with no behavior regressions intended:

- 9:16 phone-first stage, touch orbit, pinch zoom, tap fireworks
- anatomical morpho butterfly, flight only, blue top / brown underside,
  writing `irisnavarroferrer` as its trail
- falling name-petals and falling names
- replay button resets the intro sequence
- exact helper: `drag to move · pinch to zoom · tap for fireworks`

## Versions

- v1: Iris material (`iris / iriss / irisferrer`), placeholder wording A,
  chorus music-box sketch.
- v2: wording H applied; bottom line kept visible.
- v3: `iris navarro ferrer` added to all material surfaces; butterfly
  trail changed to `irisnavarroferrer`.
- v4 (locked): wording readability — dark backing + stroke + gradient.

## Stack and layout

```
index.html        self-contained page (the locked mock, unchanged)
README.md         what it is, wording, run/deploy, credit
DOCUMENTATION.md  this file
PROMPTS.md        the Kiro handoff prompt used
.gitignore
```

Vanilla JS/Canvas, no build step, no external assets.

## Setup to deployment

1. Owner creates the empty GitHub repo and the local directory.
2. Connect local directory to the repo first (see PROMPTS.md, step 1).
3. Unzip `iris-lilies-locked.zip` into the local directory root.
4. Verify files and audit strings; preview at http://localhost:8000.
5. Commit and push `dev`, merge `dev` into `main`, push `main`.
6. Enable GitHub Pages: Settings → Pages → Deploy from a branch →
   `main` → `/ (root)`.
7. Verify https://sojujuu.github.io/iris-lilies/ shows the exact wording.

## Checklist for a similar bouquet later

- [ ] Recipient name/nicknames = the only material words, every surface
- [ ] Wording chosen by the owner, exact casing/punctuation preserved
- [ ] Song reference transcribed (melody, rhythm, key, tempo), first-tap start
- [ ] No music UI; helper text exact and readable
- [ ] Text contrast checked over the brightest bouquet area (stroke/backing)
- [ ] Butterfly anatomy/flight checked; trail writes the full name
- [ ] Full-size 9:16 interactable mock judged and locked by the owner
- [ ] Owner creates empty repo; zip + one full Kiro prompt handed off
- [ ] Live URL verified after deploy
