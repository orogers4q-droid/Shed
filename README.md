# Shed

**Status: beta.** Still being built, so things may change or break.

A browser game where you are a snake. Design your own snake (ball python, corn snake, rattlesnake, king snake or garter snake), watch it hatch, then grow it up in an open world.

**Play:** https://shed.salvoserials.com/

## What's in it

- **Snake creator**: species, colours, patterns, scale type, eyes, tongue, fangs, name.
- **Hatching**: watch your snake break out of its egg in a nest.
- **Open world**: hunt crickets, mice, frogs, lizards, sparrows, rats, rabbits and ducks. Lock on, strike, and swallow (venomous species poison their prey).
- **Levels**: every level unlocks bigger prey, and your snake grows.
- **Level 5 quest**: find a mate guarded by a rival, win the fight, court her, and she lays an egg in your den. It hatches 5 real hours later into a baby that mixes both parents' looks. You can customise your mate.
- **Saving**: progress is kept in your browser.
- **Requests**: the ✉ button lets players send ideas and bug reports. Playing on Claude, they go to the developer's in-game inbox; here they open a GitHub issue.

## How it's built

Everything is in one file, `index.html`: plain JavaScript and [three.js](https://threejs.org/) r128 (loaded from a CDN). There's no build step: open the file in a browser, or serve the folder.

- The snake is one tube swept along a curve. Its skin is painted pixel by pixel onto a canvas, one colour per scale.
- The ground, bark, rocks and clouds are painted in code from noise.
- The step-by-step notes on how each part was made are in Emily's Claude doc.

Made by Oliver and Emily, built with Claude.
