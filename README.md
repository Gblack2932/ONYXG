# Onyx G vs Space Drones

A **Ghetto Geekz** arcade shooter. Onyx G defends the block server. Cranium sent the drones.

**▶ Play it live: https://gblack2932.github.io/ONYXG/**

No downloads. No sign-up. Works on your phone and your computer — tap/click to start, then play.

## How to play

Survive the block. Protect the **Block Server**, run up your score, and defeat **Cranium**.

- **MOVE** — arrow keys
- **SHOOT** — space
- **DASH** — shift
- **POWER UPS** — grab them when they drop; they turn the tide
- **OBJECTIVE** — protect the Block Server, survive, defeat Cranium

## Modes

- **START GAME** — the arcade run
- **VS MODE** — head-to-head
- **HOW TO PLAY** — the in-game tutorial
- **CREDITS** — who made it

## Music

All music by **Hound Da GOD** — eight cues from the original game, with "Better Pray" as the score's vocal track. Masters and publishing: Ghetto Geekz (one-stop).

## Tech

Converted from the original Python/Pygame desktop game to run in the browser (Pygame → WebAssembly via pygbag). The game code, sprites, and music are the original production — the conversion changed how it loads, not what it is. Deployed with GitHub Pages from this repo.

## Upgrade log

**Dec 27, 2026 — Deployed**
- Onyx G vs Space Drones goes live on GitHub Pages, playable in the browser
- Optimization pass: the game's heaviest art processing is pre-baked, cutting load from minutes to seconds; package ~23 MB

**The original** — a desktop Python/Pygame build by Gary Black (Ghetto Geekz).

**Dec 27, 2026 — Arcade Profile**
- Onyx G now folds every session into the shared recursive Arcade Profile (gg.arcade.v1) shared by all Ghetto Geekz games on this domain — repeat play builds your tier across the whole arcade, exportable later into the Ghetto Geekz game.
*A Ghetto Geekz game. Just Overtown*.
---

Dec 28, 2026 — Bug fixes: the HUD score now counts the kill points the pop-ups award (it stayed at 0), and the credits roll starts immediately and stays clear of the Arcade tier bar.

Dec 30, 2026 — Music fix: the soundtrack no longer clips or distorts. All eight music tracks were re-leveled with headroom (they previously peaked over full scale) and the in-game music volume was balanced down so it sits under the sound effects.

Dec 30, 2026 — Character flicker fix + deeper music cut: animation poses are now latched so the character no longer flickers when hovering or slowing down, animation frames share one anchor so they no longer pop in size, and the music sits lower (volume 0.25, tracks re-leveled to a consistent −22 dB).

Dec 30, 2026 — Audio build DEC30-C: the website conversion had squeezed the soundtrack from stereo into mono, which pushed the bass into distortion on every song. The music is now rebuilt from the clean masters in full stereo at the mixer's own rate, the sound effects are normalized (jetpack, impact, power-up, gun, footsteps), and the audio buffer is larger for smoother browser playback. This build is tagged AUDIO BUILD DEC30-C on the start menu.


Dec 30, 2026 — Flight frames fix: the fly animation frames were being sliced off the sprite sheet on the wrong grid, so flying up or down cycled through partial and double images. The fly frames are now cut to the real sprites and scaled uniformly, so the character stays one clean image in flight. The approved DEC30-C audio build is unchanged.

Dec 31, 2026 — Health hearts fix: the health hearts in the upper left were typed font symbols, and the browser's fallback font doesn't carry that symbol, so the health row was invisible on phones. The hearts are now drawn shapes, identical in place and size, and show in every browser. The approved DEC30-C audio build and the flight frames fix are unchanged.

Dec 31, 2026 — Damage fix: enemy hits now actually reduce health. A bookkeeping bug had been erasing every hit the same frame it landed (kill signal gains were erased the same way and are fixed too). Damage amounts and tuning are unchanged — hits simply count now. Popup and banner text was also cleaned of symbols that some browsers draw as blocks. The approved DEC30-C audio, flight frames, and heart fixes are unchanged.
