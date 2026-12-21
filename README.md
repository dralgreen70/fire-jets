# Fire Jets

A top-down jet combat game that runs in any web browser. It was designed by three young game designers (ages 5, 12 and 14) and built with Claude.

Fly a fighter jet over five battlefields, shoot down enemy planes and helicopters, wreck tanks, anti-aircraft guns and warships, and beat a boss at the end of every level. The last boss is the giant TITAN Sky Carrier.

## How to play

Open `index.html` in a web browser. There's nothing to install.

To put it online for free, turn on **GitHub Pages** for this repo (Settings → Pages → Deploy from a branch → `main` / root). The game will then be live at `https://dralgreen70.github.io/fire-jets/`.

## Controls

| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Move | Arrow keys or WASD | Move the mouse | Drag a finger |
| Guns | Fire automatically | | |
| Fire Jet missiles | Space | Orange button | Orange button |
| Mega Bomb | B | Right click or striped button | Striped button |
| Pause | P or Esc | Pause button | Pause button |

## Features

- **Four jets:** Falcon (all-rounder), Viper (fastest), Warthog (tank-buster with armor) and Phantom (stealth missile jet).
- **Five levels:** Green Valley, Snowy Peaks, Desert Canyon, Storm Ocean and Thunder Skies.
- **Bosses:** Mega Tank, Thunder Bomber, Sand Fortress, Sky Fortress, and the TITAN Sky Carrier with its giant laser. Bosses get angry at half health and furious at a quarter.
- **Mega Bomb:** wipes out every ground target inside the red circle and blasts nearby aircraft.
- **Saves your run:** progress is saved in the browser (localStorage, one save per pilot) at the start and end of each level, after every shop purchase and when the page is closed, so **Continue** works even after a reload.
- **Phone and tablet friendly:** the game resizes to fit portrait and landscape screens, and auto-pauses if you rotate the device mid-run.
- **Hangar shop:** spend cash from kills on gun power, fire rate, missile pods, armor, extra Fire Jets, Mega Bombs and extra lives.
- **Three difficulties:** **Cadet** (made for young pilots: 8 lives, ~30% slower enemy bullets, 3.5 s of safety after a hit, weaker bosses, more pick-ups), **Easy** (5 lives) and **Ace** (3 lives). Optional **auto missiles** fire free homing missiles by themselves.
- **Three pilot profiles:** each kid keeps their own saved game, unlocked levels and best score on the device. Unlocked levels can be replayed with a head-start cash bonus.
- **2.5D touches:** parallax cloud layers, shadows that shift with altitude, banking tilt, and a slow-motion beat when a boss goes down.
- **Wide screens:** on desktops and landscape tablets, score, cash and the action buttons move into side panels beside the game.

## How it's built

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript drawing on a `<canvas>` (480×720 logical size). All the graphics are drawn by code, and the sound effects are made with the Web Audio API. There are no images, libraries, network requests or build step, so it also works offline.

### Game data

All the game's tuning data lives in one JSON block at the top of `<body>`:

```html
<script type="application/json" id="game-data"> ... </script>
```

It holds `difficulties`, `jets`, `levels`, `bosses` (including the TITAN's part layout), `shop` and `headStartCash`. Coordinates use the 480×720 playfield, speeds are px/s and times are seconds. The game reads it with `JSON.parse`, so a future Three.js or Godot prototype can copy the same block and reuse the numbers.

### Fonts

Black Ops One and Russo One are embedded in the page (from @fontsource), both under the SIL Open Font License 1.1.
