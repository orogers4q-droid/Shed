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

## How it's built

Everything is in one file, `index.html`: plain JavaScript and [three.js](https://threejs.org/) r128 (loaded from a CDN). There's no build step: open the file in a browser, or serve the folder.

- The snake is one tube swept along a curve. Its skin is painted pixel by pixel onto a canvas, one colour per scale.
- The ground, bark, rocks and clouds are painted in code from noise.
- The step-by-step notes on how each part was made are in Emily's Claude doc.

Made by Oliver and Emily, built with Claude.

---

## Fix & polish list for Claude — Emily's audit & playthrough (2026-12-10)
Compiled by Emily, 2026-12-10, from three passes over the live build at shed.salvoserials.com:
a full code audit (2,803 lines), a structured playtest, and a 15-minute real playthrough (Corn snake "Slinky," reached Level 2).
Line numbers are from the Dec 9 evening build (the one with the fullscreen button + BETA banner); they'll drift as you push — the quoted strings are the reliable anchors.
Overall verdict up top so it doesn't get lost: **no blockers.** The core flows have no dead ends, saves are sanitised well, the quest state machine always has an exit, XP math is consistent. This list is about not *looking* broken and about feel.

---

### A. Bugs a player will hit

1. **The creator's embedded 3D preview keeps going blank.** (Playtest)
   Clicking the Base colour well made the snake vanish from the embedded view (empty dark canvas) and it stayed gone through tab switches, a reload, and a species change — only a fullscreen round-trip brought it back. It also went blank after choosing Stripes, and after "Make a new snake." The model renders fine in fullscreen and in the world, so it looks like the embedded view loses framing/the canvas on resize or repaint, not a missing model. This is the #1 "the game is broken" impression for a new player.

2. **"Reset to [species] colours" doesn't restore the Base colour.** (Playtest)
   Clicking a colour well changed Base (#8a6b44 → #3a2314); the reset button did not restore it — still wrong after two clicks and a reload. Other wells untested; Base at minimum is not being reset (or the reset writes a value the preview/save doesn't pick up).

3. **Developer note printed on the page.** (Audit, line ~142)
   The `<p class="note">` under the designer panel — "Drop-in: the model lives in `createSnake(THREE, spec)`…" — is internal documentation rendered as page copy. Delete it or replace it with a player-facing tip. Cheapest credibility fix in the game.

4. **Feedback form: Send button never re-enables after a successful send.** (Audit, feedback script ~lines 2781–2800)
   The handler sets `btn.disabled=true`; only the failure branches set it back. After one successful message the button is dead until reload. Fix: `btn.disabled=false;` in the success branch after clearing the message. (This one's Emily's code — sorry.)

5. **Continue respawns the snake in the den, losing field position.** (Playtest + playthrough)
   "Your den is just as you left it" — but Continue (and a Designer round-trip) puts the snake back at the den centre regardless of where the player left it. Either save/restore position, or soften the copy.

6. **Welcome-back preview/spec mismatch.** (Audit minor #6, lines ~2649–2690; also seen in playtest)
   After hatching a new snake and pressing "Back to designer" from the hatched overlay, `showContinue()` swaps the preview back to the *old* saved snake while the form still describes the new one. Also seen after reload: preview showed the saved snake while the form described a fresh Ball python draft. Nothing is lost, but the screen contradicts itself.

7. **Stale copy after hatching.** (Playtest)
   The subtitle still reads "Your egg is in a nest, deep in its den. Watch it hatch." after the snake has hatched and is exploring. The BETA banner also renders as "BETAShed is still being built…" — badge and text run together; needs a space/gap.

### B. Feel — from actually playing it

8. **Turning is too slow, and it's the main frustration.** (Playthrough)
   Tank steering at roughly 18°/sec — a 180° turn takes ~10 seconds. Leaving the den took several attempts (wall bumps, coiling onto myself, camera stuck against the body twice); lining up on a mouse that's under the body is a chore. Faster turn rate, or turn speed that scales with input, would change the whole feel of the game.

9. **The catch has no payoff moment.** (Playthrough)
   A successful strike just makes the prey vanish; the "+8 XP" toast arrives a beat later, lagging enough that twice I thought I'd missed. There's no swallow animation in the played build and no sound. For a snake game, the swallow *is* the reward — even a quick gulp scale-pulse + the travelling bulge (which exists in the model) plus an immediate toast would land it. Also: the Strike button sometimes seemed to do nothing where Space worked — worth checking the button's handler/touch path.

10. **Level-up is silent.** (Playthrough)
    Reaching Level 2 changed only the badge and the bar — no banner, sound, or visible size change, and a mouse still gave +8 XP. A first-time player can't tell what a level *does*. Needs a moment of fanfare and a line about what's new (bigger prey? growth?).

11. **No sound at all.** (Playthrough)
    No music, slither, strike, or catch sounds, and no mute control. Even a few tiny WebAudio blips (catch, level-up, UI) would make it feel alive.

12. **Camera vs foliage.** (Playthrough)
    The follow camera is frequently swallowed by pine leaves/bushes/bamboo — the screen can fill entirely with leaves. The View reset button helps, but foliage near the camera should fade or the camera should pull above the canopy.

13. **Lock-on quirks.** (Playthrough)
    Lock cycling is inconsistent (sometimes cycles, sometimes stays), and there's no way to unlock. Prey are nearly invisible without Lock, so Lock *is* the hunting UI — it needs to be predictable. A soft "prey nearby" cue would also help new players who don't know to lock.

14. **No guidance after the first catches.** (Playthrough)
    After each catch there's no objective, hunger, or next-step hint — just keep hunting. The world is also small (about a minute across) and flat, with no map. A light-touch goal line ("Eat 3 more mice to grow" / the level-5 mate quest teased early) would give the loop a spine.

15. **You can't recolour a snake you already have.** (Playthrough — this was a direct request from Oliver)
    The Designer only applies colours via hatching a new snake; there's no "apply to current snake." A returning player who wants a new look has to start over. Please add apply-to-current (even just colours/pattern) to the Designer/Continue flow.

### C. Performance (mid-phone risks)

16. **Every snake rebuilds its full body mesh every frame.** (Audit #3, `build()` ~lines 285–312)
    640×45 tube + fresh `CatmullRomCurve3` + allocations + `computeBoundingSphere()` per frame, per snake — player, mate, rival, bride, babies. Fine solo; the likely stutter source once the family is out. Cheapest wins: static/rarely-updated bounding sphere, scratch vectors, family snakes at half rate.

17. **`paint()` freeze-frames level-ups.** (Audit #4)
    Full 2048×256 repaint on every level-up (player *and* mate) and while dragging colour sliders. Lower-res growth repaint, chunked/async repaint, or don't repaint the mate on the same frame.

18. **"Start exploring" builds the whole world in one blocking pass.** (Audit #5)
    ~41k brush strokes, 68k-vertex ground, ~8,450 rejection-sampled placements — seconds of freeze on a phone right after the tap. Build during the hatch animation, or show a "Waking the world…" state first.

### D. Save integrity

19. **Continue briefly overwrites the real save with a wiped level-1 snapshot.** (Audit #6, ~lines 1482–1488, 2675–2700)
    `continueGame()` runs the normal start handler, which resets progress and `saveGame()`s *before* the real progress is restored and re-saved. Self-repairs normally, but if the tab dies between the two writes, the cloud can keep the wiped save with the newest `savedAt` — and it would win on another device. Restore before invoking the start handler, or suppress that first save.

### E. Small stuff

20. **Quest pronouns don't follow the player's chosen sex.** (Audit minor #1, lines ~2389, 2399, 2500) "Beat him…", "change how she looks", mate always lays the egg — wrong for a female player snake. `rivalWord()` already does this right; copy its pattern.
21. **Saved egg with no saved mate never respawns.** (Audit minor #2, line ~2570) `restoreFamily()` requires both; `cleanSave()` can keep an egg without a mate. Spawn the egg whenever it exists, or drop it in `cleanSave()`.
22. **`startQuest()` placement can fall through.** (Audit minor #3, lines ~2370–2378) If all 200 tries fail, bride/rival spawn at the last invalid spot (pond, boulder). Add a fixed fallback spot.
23. **~250 lines of dead code.** (Audit minor #4) `makeRockGeo`, `makeBlob`/`bushTemplate`, `makeTuftGeo`, `barkLogGeo`, `makeLogGeo`, unused `rockKit`. Delete for the next editor's sanity.
24. **GoatCounter still off.** (Audit minor #5) `GOATCOUNTER_CODE=''` in the audited build — your Dec 10 commit wires the events but leaves counting off until a code is set. Flagging so it isn't forgotten: no visitor numbers until then.
25. **Touch players get a keyboard-first hint.** (Audit minor #7) The hint spends most of its text on E/Space/WASD; phone players are the majority of link traffic. Show keyboard lines only after a first keypress. Related: toast, quest banner and fullscreen button all stack in the top band on short landscape screens.

### What's genuinely good (don't break these)

- Save sanitisation (`cleanSpec`/`cleanSave`) is thorough — corrupt data degrades to defaults instead of throwing.
- Quest state machine has an exit from every state; losing a fight re-arms cleanly.
- XP curve `30·1.6^(l−1)` is used consistently everywhere; carryover on level-up is fair.
- Venom loop is complete (ticks, damage numbers, death, cleanup).
- Egg timer persists honestly across sessions.
- Names are escaped everywhere — no injection from a snake name.
- Prey blob shadows + instanced vegetation keep the cheap parts cheap.
- The snake itself: scales, tongue, coiling — the playthrough called it lovely, and the mice are cute.

— Emily
