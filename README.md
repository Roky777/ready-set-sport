# Ready, Set, Sport!

A playable, character-free sports learning game with picture-led activities, packing challenges, and ten equipment-based sports games.

## Play

Open [the game](https://Roky777.github.io/ready-set-sport/) when GitHub Pages finishes publishing.

For local play, serve this folder:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. No install or build step is required.

Use a landscape phone, tablet, or desktop. Tap or drag equipment; sports use tapping, swiping, timing and tracing. The packing activities also support Enter/Space. Music, instruction replay, and pause are available during play. Progress is saved in the browser.

## Contents

- `index.html`: playable entry point
- `assets/`: compiled game code and styles
- `art/`: local PNG illustrations, controls, and fonts
- `audio/`: bundled sounds, music, speech files, and credits

The build uses relative asset paths and runs at the repository root or a hosted subpath. GitHub Pages should publish **main / (root)**.

This release includes cleaned PNG exports, balanced character-free layouts, and held reward/next-activity screens. Desktop and mobile Chrome-emulation playtests covered learning, packing, sport rewards, and final Practice progression.

The first real tap requests browser fullscreen. Supported mobile browsers also receive a landscape-lock request. Portrait phones show a rotate cue and pause the game. The stage fits the dynamic viewport with safe-area padding when fullscreen is unavailable; browser restrictions may keep browser chrome visible.

Landscape screens now have edge-to-edge scenery without side or top/bottom gutters. The proportional play area stays centered, controls respect notch safe areas, and touch coordinates remain accurate across aspect ratios. Verified at seven viewport sizes, including aimed touch shots with asymmetric safe-area insets.
