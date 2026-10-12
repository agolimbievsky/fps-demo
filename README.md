# Target Range — a first-person shooter built in one afternoon

A small but complete FPS that runs in any web browser. No installs, no app store, no engine download.
One HTML file does everything: the 3D world, the physics, the gun, the targets, the sounds, and the scoreboard.

## How to play

1. Double-click `index.html`. It opens in your browser.
2. Pick **Easy / Normal / Hard**, then click **CLICK TO PLAY**. Your mouse gets "captured" so you can look around.
3. You have **60 seconds**. Shoot as many targets as you can.

| Key | Action |
|---|---|
| **W A S D** | Move |
| **Mouse** | Look around |
| **Left click** | Shoot |
| **R** | Reload (12 shots per magazine) |
| **Shift** | Sprint |
| **Space** | Jump (you can jump onto the crates) |
| **Esc** | Pause / free the mouse |
| **M** | Mute sound |

Hit targets back-to-back to build a **combo** (up to x5 points). Your best score is remembered per difficulty.

### The three target types

| Target | Looks like | How it moves | Points |
|---|---|---|---|
| Drone | red ball | slides side to side | 100 |
| Bobber | orange disc | floats up and down | 150 |
| Runner | teal cube | runs in circles and hops | 250 |

## What's inside (and why it's cool)

Everything that makes this feel like a "real" game is in `index.html`, about 500 lines:

- **3D rendering** with [Three.js](https://threejs.org/) (the engine file lives in `vendor/`, so the game works offline).
- **First-person camera** built from two pivots: one that turns left/right (yaw) and one that looks up/down (pitch).
- **Physics**: gravity, jumping, sprinting, acceleration, and collision with walls and crates. You can stand on crates.
- **Shooting** uses a *raycast*: an invisible laser from the center of the screen. Whatever it touches first is what you hit.
- **Targets** are driven by tiny math formulas (`Math.sin`, `Math.cos`) so they slide, bob, and circle.
- **Particles**: targets shatter into cubes that bounce on the floor. Walls spark when you miss.
- **Sound effects** are synthesized live with the Web Audio API. There are zero audio files.
- **Textures** (floor tiles, bricks, crates) are drawn with code on a hidden canvas. Zero image files.
- **HUD**: crosshair, hit marker, score popups, combo meter, reload bar, countdown, end-of-round stats.

## Make it your own (start here!)

Open `index.html` in any text editor and find the block near the top labelled **TWEAK ME**:

```js
const CFG = {
  roundSeconds: 60,     // make the round longer or shorter
  magSize: 12,          // bullets per magazine
  fireRate: 0.12,       // lower = shoots faster
  walkSpeed: 7,
  sprintSpeed: 11,
  jumpSpeed: 7,         // bigger = higher jumps
  gravity: 22,          // try 5 for moon gravity
  arenaSize: 56,        // bigger arena
  targetCount: 9,       // more targets on screen at once
  ...
};
```

Change a number, save, and refresh the browser. That's the whole workflow.

Ideas to try next, roughly easiest to hardest:

1. Change the sky color (`scene.background`) or the target colors (`TARGET_TYPES`).
2. Add a 4th target type that moves in a new pattern. Copy one entry in `TARGET_TYPES` and change its `move` formula.
3. Give the Runner 2 hit points instead of 1.
4. Add a shotgun: fire 6 raycasts with a little random spread.
5. Make targets shoot back and give the player a health bar.
6. Add a second level: a different crate layout after the first round.

## Running it from a local server (optional)

Double-clicking the file works in Chrome, Safari, Firefox and Edge. If a browser ever refuses to load the engine from a `file://` address, run this in a terminal inside this folder and open http://localhost:8765:

```bash
python3 -m http.server 8765
```
