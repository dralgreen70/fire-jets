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
| Fire Jet missiles | Space | Left click | Orange button |
| Mega Bomb | B | Right click | Striped button |
| Pause | P or Esc | Pause button | Pause button |

## Features

- **Four jets:** Falcon (all-rounder), Viper (fastest), Warthog (tank-buster with armor) and Phantom (stealth missile jet).
- **Five levels:** Green Valley, Snowy Peaks, Desert Canyon, Storm Ocean and Thunder Skies.
- **Bosses:** Mega Tank, Thunder Bomber, Sand Fortress, Sky Fortress, and the TITAN Sky Carrier with its giant laser. Bosses get angry at half health and furious at a quarter.
- **Mega Bomb:** wipes out every ground target inside the red circle and blasts nearby aircraft.
- **Saves your run:** progress is saved in the browser at the start and end of each level and after every shop purchase, so **Continue** works even after closing the page.
- **Phone and tablet friendly:** the game resizes to fit portrait and landscape screens, and auto-pauses if you rotate the device mid-run.
- **Hangar shop:** spend cash from kills on gun power, fire rate, missile pods, armor, extra Fire Jets, Mega Bombs and extra lives.
- **Easy mode** (5 lives, slower enemies) and **Ace mode** (3 lives).

## How it's built

Everything is in one file, `index.html`: plain HTML, CSS and JavaScript drawing on a `<canvas>`. All the graphics are drawn by code, and the sound effects are made with the Web Audio API. There are no images, libraries or build step.
