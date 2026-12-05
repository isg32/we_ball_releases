<div align="center">

<img src="docs/wordmark.png" alt="We Ball" width="220">

**3D anime street skating in a cel-shaded, Tokyo-flavoured open world, with 108 pastas hidden in it.**

![Godot](https://img.shields.io/badge/Godot-4.7.2-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android%20%C2%B7%20Linux%20%C2%B7%20Windows-3ddc84?style=flat-square&logo=android&logoColor=white)
![Renderer](https://img.shields.io/badge/renderer-mobile-555555?style=flat-square)
![Status](https://img.shields.io/badge/status-in%20development-e0522b?style=flat-square)

<img src="docs/screenshots/lobby.png" alt="The lobby: a skater in their bedroom beside the menu" width="100%">

</div>

---

## Install

Download `we-ball.apk` from the [latest release](https://github.com/isg32/we_ball_releases/releases/latest) and open it on an arm64 Android phone (Android 9 or newer). Android asks you to allow installs from the app you opened it with.

After that the game updates itself: it checks from the lobby, or use **Settings → Check for updates**. This repository holds releases only; the source code is not published.

## What it is

Skate around two cities, chain tricks into combos, tag walls with your own graffiti, ride the subway between maps and slip into places that shouldn't exist. The look is 2007 cel shading with ink outlines; the sound borrows its attitude from Jet Set Radio.

## Features

- **Skateboard City:** a hillside neon city with two raised wheel plazas joined by truck bridges, a walk-in crew hideout, a fish market, a beach and 24 kinds of building.
- **Metro:** ride the elevated train between stops, or take it to the other city.
- **A bigger Backrooms:** and something in there that follows you once it has seen you.
- **Two maps:** Harbor Deck and Skateboard City, linked by a subway with its own station and ride cutscene.
- **Skating:** ollies, flips, grabs, somersaults, manuals, grinds, vert airs on pipes and a combo multiplier.
- **108 pastas** hidden around the world, tracked in your profile.
- **14 skaters**, each with an intro, a voice and their own proportions.
- **Customisation:** cap, beanie, headphones, shades, backpack and chain, fitted to each head and body; six decks, including one painted with your tag.
- **Graffiti studio:** draw a tag, then spray it on walls.
- **Your own radio:** add songs or a whole music folder. They play in random order through a boombox filter, and nothing is uploaded.
- **Street life:** walking passers-by with chatter.
- **Bedroom lobby:** swipe to look at your skater from the side.
- **Over-the-air updates** from GitHub releases.

## Play on Linux

Download `WeBall-x86_64.AppImage` from the releases, make it executable and run it. It needs Vulkan graphics.

```bash
chmod +x WeBall-x86_64.AppImage && ./WeBall-x86_64.AppImage
```

On a computer there are no on-screen controls: move the mouse to look round (`C` or right click looks ahead), `WASD` or arrows to skate, hold `S` to step back, `B` to brake, `Space` ollie, `J` kickflip, `L` heelflip, `I` grab, `K` manual or shove-it, `Esc` to pause. Prompts show `F` to spray, `E` to climb, `Q` to smoke and `R` to ride the metro. A gamepad works too: A B X Y, left trigger to brake, right stick to look, Start to pause.

## Play on Windows

Download `WeBall-windows-x86_64.exe` from the releases and run it. It isn't code signed yet, so SmartScreen warns the first time: choose **More info → Run anyway**. It needs Vulkan or Direct3D 12 graphics. Controls are the same as on Linux.

## Controls

Left thumb is a floating stick: up pushes, left and right steer, and letting go coasts to a stop. Pull the stick down or hold **BRAKE** to drag a foot to a stop; keep holding the stick down to walk backwards (switch this off in Settings).

The right side has two schemes, chosen in **Settings → Controls**.

**A B X Y (default)**

| Button | On the ground | In the air |
| --- | --- | --- |
| A | Ollie | |
| X | Ollie + Kickflip | Kickflip |
| B | Ollie + Heelflip | Heelflip |
| Y | Ollie | Method Grab |
| X + B together | Manual (when rolling) | Shove-it |
| Y, Y | | Backflip |
| X+B, X+B | | Frontflip |

Drag anywhere else on the right to look around, including from the front. Double tap to look ahead again.

**Swipe (original)**

| Input | On the ground | In the air |
| --- | --- | --- |
| Tap | Ollie | |
| Swipe up | Ollie | Method Grab |
| Swipe left / right | Ollie + Kickflip / Heelflip | Kickflip / Heelflip |
| Swipe down | Manual (when rolling) | Shove-it |
| Swipe up or down twice | | Backflip / Frontflip |

Running into a wall stops you; a glancing touch slides along it.

## Credits and licensing

Model authors and licences are listed in [CREDITS.md](CREDITS.md).

Third-party characters and brands belong to their owners; We Ball is not affiliated with or endorsed by them.
