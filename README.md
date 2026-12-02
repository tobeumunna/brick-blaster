# 🧱 BRICK BLASTER

**▶️ [Play it live](https://tobeumunna.github.io/brick-blaster/)**

A neon, retro-style brick-breaker that runs in your browser. The whole game (HTML, CSS and JavaScript) is in one file, `index.html`, with no dependencies, build step or image assets.

## Play

- **Locally:** download `index.html` and open it in any modern browser.
- **Online:** play at [tobeumunna.github.io/brick-blaster](https://tobeumunna.github.io/brick-blaster/).

## Controls

| Action | Keyboard | Mouse / touch |
| --- | --- | --- |
| Move paddle | ← → (or A / D) | Move the mouse or drag a finger |
| Start / launch ball | Space or Enter | Click / tap |
| Pause | P | — |
| Mute | M | — |

## Power-ups

Broken bricks sometimes drop a capsule. Catch it with your paddle:

| Capsule | Effect |
| --- | --- |
| **W** | Wide paddle for about 10 seconds |
| **M** | Multi-ball: splits into three balls |
| **S** | Slows the ball for about 7 seconds |
| **L** | Extra life (up to 6) |

## Scoring

- Each brick is worth 10 points, multiplied by your **combo**: the number of bricks broken since the ball last touched the paddle, up to x8.
- Clearing a level is worth a 100-point bonus.
- Your high score is saved in the browser.

## Levels

There are four brick layouts (full wall, checkerboard, pyramid and diamond) that repeat in a loop. From level 2, the top rows contain silver bricks that take two hits, and the ball gets faster on every level.

## Features

- Low-resolution pixel graphics scaled up, with CRT scanlines, flicker and vignette
- Chiptune sound effects made in the browser with the Web Audio API
- Particle bursts, screen shake and floating score pop-ups
- Fixed 60 fps game loop, so it plays the same speed on any screen

## Tech

Plain HTML5 Canvas and vanilla JavaScript.
