# Tiny Planet Rush

Drive a little red car around a tiny planet, dodge falling meteors, and survive as long as you can while the world keeps shrinking.

**Play:** https://kunalsiyag.github.io/tiny-planet-rush/

## Controls

- **A / D** or **Left / Right arrows**: steer
- **Space / Enter** or click: start / retry
- **Mobile:** hold the left or right half of the screen to steer
- **M**: mute music and sound

## How it plays

- The car drives forward on its own; you only steer.
- Meteors fall on random spots and on your path. A red circle marks where each one lands and fills up as it gets close.
- Every impact leaves a crater and destroys the trees around it.
- The planet shrinks over time and the car speeds up, so later laps get tight.
- Your score (10 points per second) floats above the planet and moves in with it as it shrinks. Best score is saved in your browser.

## Tech

One `index.html`: three.js (r170 from jsDelivr) for 3D, a custom particle shader for fire, smoke and dust, and procedurally generated music and sound effects with the Web Audio API. No build step and no external assets.

## Credit

Inspired by Brackeys' ["Making of SHRINKING PLANET - Ludum Dare 38"](https://youtu.be/XldCg9sQYx0) (original game: [Shrinking Planet](https://brackeysgames.itch.io/shrinking-planet)). This is an original remake of the idea: all code, models, music and visuals here are new, and no assets from the original game are used.
