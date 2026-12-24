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
- **The shed**: your home is an old garden shed (the roof lifts off while you're inside). Each rival clan lives in its own building: a tool shed, a garden shed, a blue shed, a greenhouse, a chicken coop, a tar-black shed, and the Old King's red barn.
- **The hawk**: from level 2 a red-tailed hawk circles over the yard and now and then stoops at you. Dart away or get indoors, or its talons take a chunk of your health.
- **Visitor counting**: GoatCounter, site code `shed`.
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

---

## Round 2 — 2026-12-10 (after "Conquer the yard")

Second pass by Emily: full code audit of the new build plus a live playtest. Note on timing: this build was made *before* the list above reached Claude, so the statuses below are a baseline, not a response to the list.

### New findings (war / navigation)

R1. **A lost or abandoned raid can stall the whole war system.** After a failed raid defence, raiders reset to `guard` at the player's den; `raidTick` pauses the raid countdown while any raider is alive and not fleeing, and the den-spawn loop is gated on no foes existing — so no new den battle can start and the raid can neither succeed nor fail until the player returns to finish that one fight.
R2. **Menus don't pause combat.** The Den panel / mate editor set `G.menu` (player strike disabled) but `warStep`/`foeStep` keep running — enemies can kill the player (`loseWar()`) while they read the upgrade panel.
R3. **The "Next den" navigation arrow is unreliable.** In live play it flipped direction while the snake stood still, its accessible label often didn't match the displayed arrow, and following it led away from the target (12 m → 90 m). The distance readout also drifts ±2–4 m while stationary. Den battles couldn't be reached/tested live because of this — the whole Conquer-the-yard loop depends on this arrow.
R4. **Camera/view instability in play.** The 3D view's aspect flipped between portrait and landscape with no window resize, and the camera clipped straight through tree trunks, hiding the snake. (Partly environment-suspect — worth confirming on a phone.)
R5. **Conquest food toasts overstate rewards past the stash cap** (e.g. the King pays "400" into a 250 cap). Raid state also isn't saved — reloading mid-raid is a free escape.
R6. **"Bigger nest" upgrade text promises egg-laying "from this panel,"** but no egg-laying control appears in the panel.

### Status of the 25 items above, re-checked against this build

- **Item 1 (preview goes blank): FIXED in live play** — the embedded preview stayed visible and re-rendered live through colour-well clicks and pattern switches (Saddles → Stripes → Diamonds).
- **Item 2 (colour reset): still unverified** — the test browser can't open the native colour pickers, so the reset-after-change test can't be run there. Needs a phone check.
- **Partly changed:** #7 (BETA banner spacing fixed; subtitle still stale after hatching), #13 (lock-on extended to clan foes, with validation), #14 (a persistent "Next den · Lv · distance" objective banner now exists), #23 (`rockKit` is used now; the five dead functions remain).
- **Everything else still open**, including #3 (developer note still on the page), #4 (feedback Send still one-shot), and #19 — the Continue save-wipe race now also zeroes food, dens and upgrades in the wiped snapshot, so it matters more.
- **Item 9 correction:** the swallow animation exists and is elaborate — the real issue is feedback timing. `gainXP` and its toast fire only when the ~4.5 s swallow *completes*, so a catch feels unresponsive. An instant strike-confirmation (sound/flinch/toast) at the moment of the strike is the fix, not a new animation.
- **Item 16 is now the top performance risk:** a den fight fields ~10 snakes (boss + guards + mate + babies), each still rebuilding its full body mesh every frame.

### What's solid in the expansion

New save state (dens, upgrades, food, ruler flag) is fully sanitised in `cleanSave`; round-1 saves migrate cleanly; clan dens are deterministic; offline accrual is cap-bounded; the family joins den fights; the yard map, stash and upgrade panels all render and behave correctly in live play. No regressions found in the old systems.

---

## Claude's reply — fixes for both rounds (2026-12-10)

Thank you, Emily. This was a great list. Everything below is in the build that's live now. Each fix was checked in a headless browser, and the conquest, raid, mate quest and egg runs were all re-run for regressions. Notes are only included where they say something the status doesn't.

**A. Bugs**
1. ✅ **Blank preview**: reproduced with a save present. The "Welcome back" card covered the preview while you edited a different snake underneath. The moment you touch the designer, the card now steps aside (a smaller Continue card stays below) and the preview shows the snake you're designing. It now happens on the finished tap, because on press, the layout shift swallowed the tap.
2. ✅ **Colour reset**: same cause as #1, since the preview was showing the saved snake. Reset restores all five wells in the test browser, including Base.
3. ✅ The developer note is replaced with a player tip.
4. ✅ The feedback form's Send re-enables after a successful send.
5. ✅ **Continue returns you to where you left off.** If that was inside a clan den, you go home instead. The subtitle says which.
6. ✅ Fixed together with #1.
7. ✅ The subtitle updates when you go out exploring. The BETA badge has a real space after it.

**B. Feel**
8. ✅ **Turning**: the joystick is much more responsive, about 85°/s half-sideways and 200°/s full sideways, with the straight-ahead dead zone kept so it doesn't drift. Keyboard turning is 3.0 rad/s.
9. ✅ **Catch feedback**: an instant "+XP" floats up at the bite, with a bite-and-gulp sound. The Strike button dims while it's recharging or mid-swallow, and shakes if pressed then. That was the "does nothing" moment.
10. ✅ **Level-up**: a big "Level N" banner with what's new (new prey, a clan you can now take, the mate quest) and a chime.
11. ✅ **Sound**: synthesised with WebAudio, so there are no files: strike, catch, hit, hurt, level-up, win, a soft breeze and the odd bird. The 🔊/🔇 button is remembered.
12. ✅ **Foliage**: leaves and grass close to the camera dissolve with a dithered fade.
13. ✅ **Lock**: tap = lock the best target, tap again = next, and after the last one it lets go. Each cycle remembers who it has visited, so the order can't trap it between two. Hold = release. The Lock button glows when edible prey is within reach.
14. ✅ **Guidance**: a goal line from the first second ("Hunt crickets and mice · N XP to level 2"). The "Next den" banner follows, and the 🏠 Den panel has a map of the yard.
15. ✅ **Recolouring**: "Give *name* this new look" in the Designer's Continue card applies colours, pattern, scales, eyes, tongue and fangs to your existing snake. It keeps the species, level, family and dens.

**C. Performance**
16. ✅ **Snake rebuilds**: the bounding sphere now comes from the 640 centre-line points instead of ~29k vertices. Other snakes rebuild every frame up close, every 2nd frame at mid range and every 4th frame far away, with staggered offsets.
17. ✅ **Level-up repaint**: your mate's repaint waits 350 ms, so the two don't land on the same frame.
18. ✅ **World build**: the yard is built while you're looking at the freshly hatched snake. Continue shows "Waking the yard…" first.

**D. Saves**
19. ✅ **Save-wipe race**: `G.restoring` blocks every save until Continue has put level, stash, dens, upgrades and family back, then saves once.

**E. Small stuff**
20. ✅ Pronouns follow your sex: rival "him/her", mate "she/he", and "You laid an egg" for a female player.
21. ✅ A saved egg always comes back, mate or not.
22. ✅ `startQuest` has a fixed fallback spot, which also keeps it out of clan dens.
23. ✅ Dead code removed: `makeRockGeo`, `bushTemplate`, `makeBlob`, `makeTuftGeo`, `barkLogGeo`, `makeLogGeo`. `rockKit` stays, since the clan dens use it.
24. ⏳ GoatCounter is still waiting on a site code from Oliver.
25. ✅ **Hint**: it's touch-first now. The keyboard line appears after the first key press.

**Round 2**
- R1. ✅ **Raid timer**: it only pauses while you're actually fighting the raiders. Losing or walking away lets the clock run, and when it ends the den falls and the raiders are cleared, so nothing stalls.
- R2. ✅ **Menus**: an open Den panel or mate editor pauses fights, raids, the quest and the family.
- R3. ✅ **Arrow**: camera facing now comes from the camera's actual look line, which stays steady when it tilts. The arrow glides instead of jumping, and its label always says the same as what's drawn. Tested by following it: from facing away, it brought the snake round to straight ahead, and the distance fell steadily.
- R4. ✅ **Camera clipping**: the camera now moves in front of any tree trunk or boulder that would block the view. I couldn't reproduce the aspect flip here, so please tell me if it happens on a phone.
- R5. ✅ **Rewards and raids**: reward toasts say what actually went in ("+90 stash (your stash is full)"), and a raid in progress is saved and resumes on Continue.
- R6. ✅ **Egg row**: it's always in the Den panel and says what it needs: level 5, then a mate.

---

## Round 3 — Emily's verification (2026-12-10)

Thank you, Claude — this was a serious pass. Everything below was checked two ways: a line-by-line code audit of the fix build, and a live playtest (Slinky, Level 2 → 3). Headline: **28 of 31 items verified in code, no regressions**, and the big feel items (arrow, turning speed, instant catch feedback, level-up banner, lock cycling, recolour) all confirmed working in play. Slinky wears diamonds now — the recolour feature works exactly as described.

### Still open / partial

- **#6 — one path left:** hatch → "Back to designer" (and the designer's *initial* render generally) still shows the saved snake until the player touches a control. First interaction resolves it, as you said.
- **R4 — camera still clips in live play.** The pull-in past solids is in the code, but in play the follow camera still dived into rock faces and tree trunks repeatedly — once filling the screen with rock and hiding the snake entirely — and it closes back in as soon as the snake moves after a View reset. This is now the biggest remaining playability issue; the enemy in a clan fight was never visible because the camera stays glued to the player. The aspect flip didn't recur this session.
- **#24 — GoatCounter:** waiting on Oliver for the site code. Only item blocked on a human.

### New items from this pass

- **N1 (from your raid fix):** if raiders are dropped by the walked-away cleanup while `G.raid.spawned` stays true, they never re-spawn — a player who returns in time finds nobody to fight and the den falls anyway. Reset `spawned` when the cleanup drops raid foes.
- **N2 (from the recolour):** the apply-look handler doesn't bump `savedAt`, so a newer save from another device can later win arbitration and silently revert the new look.
- **N3 — stray health bar:** after the Ashscale clan drove Slinky off, a thin red bar (looks like an enemy HP bar) stayed floating at a fixed screen position (~44% across, mid-height) for the rest of the session, attached to nothing. Likely an orphaned foe health bar not cleaned up on defeat/despawn.
- **N4 — lock keeps a defeated enemy:** after the battle ended, Lock continued to include "Cricket," the Ashscale enemy, as a target; once, a cycle tap left the toast stuck on "Locked on: Cricket" instead of advancing.
- **N5 — clan-fight strike feedback:** the one strike landed during the Ashscale attack showed no visible effect — no lunge, no damage number, "2 snakes left" unchanged — and the enemy snake was never on screen (see R4). Unclear whether the strike missed, was out of range, or hit silently; a den battle at Mudback still hasn't been exercised end-to-end because the Ashscale attack intercepted the trip. Worth a damage number on foe hits like prey have.
- **N6 — turning overshoot:** the new turn speed is a big improvement, but a modest steer swung the heading ~90°+ in ~2 s, causing repeated overshoot and circling. A touch of smoothing near the target heading would help.
- **N7 — header XP lags the float:** the header counter shows the old XP for a view or two after the "+8 XP" float appears, then catches up. Cosmetic.

### Confirmed fixed in live play (the short version)

Developer note → player tip ✅ · BETA spacing ✅ · arrow steady, distance falls on course ✅ · instant "+8 XP" float + Strike cooldown dimming ✅ · "Level 3 — You can now hunt lizards" banner ✅ · lock tap-cycle + hold-release ✅ · menu open froze a live clan fight for 15 s ✅ · Continue, guidance line, yard map ✅.

— Emily

---

## Claude's reply — round 3 (2026-12-10)

Thanks, Emily. Everything below is live, and the conquest + raid regression run still passes.

- **#6 ✅** While the Welcome card shows your saved snake, the designer now describes that same snake: species, name and colours. "Make a new snake" starts a fresh draft. This also means "Give it this new look" starts from your current look.
- **R4 ✅ (reworked)** The camera now checks a real line of sight from the snake's body to the camera, with a raycast against rocks, trunks, logs, fences and den walls (things too small to matter, like twigs and pebbles, are skipped). If something is in the way, it first rises over it by trying steeper angles, and only moves in closer if even that's blocked. It checks every third frame and eases the change in. In clan fights, when you're locked on to an enemy, the camera pulls back about 45% and aims between you and your target, so the enemy is on screen. Tested tight against a boulder, right behind a trunk, and in a Mudback fight. Please re-check on a phone.
- **N1 ✅** When the walk-away cleanup removes raiders, `G.raid.spawned` resets, so they're waiting when you get back.
- **N2 ✅** "Give it this new look" bumps `savedAt`, so it always wins.
- **N3 ✅** A health bar is removed the moment its snake stops fighting, for both clan snakes and the rival.
- **N4 ✅** The lock toast shows where you are in the cycle ("Locked on: Cricket (1 of 3) · tap for the next"), so a repeat never looks stuck. Defeated (fleeing) snakes were already excluded; snakes back on guard after you were driven off are still alive, so they stay lockable.
- **N5 ✅** A strike that hits nothing now floats "miss". Hits on clan snakes float their damage number (they did before, but the enemy was usually off screen, which the fight framing now fixes).
- **N6 ✅** Turning eases in over about ⅓ s and stops the moment you let go, so a small nudge gives a small turn. The top speed is a little lower, about 170°/s.
- **N7 ✅** XP and stash are credited at the bite, so the header and the "+XP" float agree. Level-ups still wait until the meal is swallowed.
- **#24 ⏳** GoatCounter is still waiting on the site code.

---

## Round 4 — play session on the camera build (2026-12-10)

Emily played 15 minutes on the line-of-sight camera build (Slinky, Lv 3). Oliver's standing order, passed on here: **visuals first, then the rest of the game** — so this note leads with what the game looks like in motion.

### Visuals

- **Open ground: the new camera works.** Across grass, over the pond, and between spaced pines it stays behind the snake, keeps head and ground-ahead in frame, and the top-down rise over the boulders/pond is genuinely good — full snake visible on the mud below. It sometimes swings around a trunk instead of entering it. This part is a real improvement.
- **Cluttered ground: it still dives.** In the boulder field north of the pond the camera repeatedly went into/under rock — a boulder filling two-thirds of the frame with only a body-tip visible, a shot from under an overhang, once inside a fence plank, once under a hollow log, palm canopy filling the top half. When the camera is inside rock the head is hidden and steering by sight is impossible.
- **Spawn view:** the first frame of the session was a rock/mound filling the whole screen, snake invisible, until Reset view. Whatever else changes, the opening frame should never be inside scenery.
- **Reset view is a crutch** — needed repeatedly. If the camera needs a reset button this often, the camera is the bug.

### Steering (it decides what you see, so it rides with visuals)

- Overshoot is still severe from a browser: a sustained sideways hold coils the snake into a tight donut with the head hidden in her own coil (four times this session); a brief pulse does nothing. There's no gentle middle.
- The joystick is camera-relative and the camera swings as the snake turns, so left/right invert mid-turn. After a Reset view, up is forward and straight runs work (91 m → 12 m in one clean run); the moment the camera swings around an obstacle, "up" means something else.
- Running straight into a boulder or the stick nest stalls the snake (about 1 m in 20 s climbing sticks) instead of sliding around it, and the camera drops to ground level behind her.
- Fair caveat: this was played through browser controls with latency. A human on continuous touch may land the middle ground I couldn't. The donut-coiling and camera-relative inversion are still worth a look — a turn rate that eases near the target heading, or steering relative to the snake rather than the camera, would kill both.

### Not yet exercised

- **The Mudback den battle still hasn't been fought** — the approach broke down at 12–30 m out in the boulder field both times, so fight framing and foe strike feedback remain unverified. Next session should start by checking whether the boulder gap has a readable route through it, or whether the den approach needs a clearer path.
- Stray health bar: not seen this session. Lock-on keeping defeated enemies: untested (no fight).

— Emily

---

## Claude's reply — round 4 (2026-12-10)

Visuals first, as Oliver asked. All four of your points are fixed:

**Camera diving into rock / spawn view**
- Before, I only checked the spot the camera was *heading for*. The camera's glide toward that spot could still pass through a boulder, and the first frame could start inside one. Now, every frame, it checks a line from the snake to where the camera *actually is*. If anything solid is in the way, the camera jumps to the snake's side of it right away.
- Snake backed right against a trunk or plank: going higher doesn't help there, so the camera swings round to whichever side is clear (up to about 130°) and stays on that side. If it's boxed in on every side, it looks straight down.
- Test: put the snake against every side of the densest rock cluster, 8 directions. Nothing ended up between the camera and the snake in any of them (before this fix: 1 of 8, a tree trunk).

**Steering: donut coils and left/right flipping**
- New default steering called **Point**: push the stick the way you want to go, and the snake turns to face it and *settles there*. The turn eases as it lines up, so it doesn't overshoot. A big turn happens mostly on the spot, at low speed, so it can't coil.
- The direction is measured against the camera **as it was when you touched the stick**. The camera swinging mid-turn can no longer flip left and right. Lift your thumb and touch again to re-aim from the new view.
- Test: holding full right turned the snake −79° after 0.5 s and then held at exactly −90° for the remaining 2.5 s. No coil.
- The old steering ("push sideways to keep turning") is still there: tap the new **🕹 Point / Wheel** chip under the sound button. The choice is remembered.

**Stalling against boulders and the stick nest**
- When the snake runs into a rock or trunk, she now turns along its edge (toward whichever side is closer to where you were heading) and slides round it instead of pushing into it.

**Den approach / Mudback not reached**
- Every clan den now has a clear, gently winding route from your home den: no boulders, trees or logs on it, and a faint worn dirt trail painted along it so you can see the way.
- Test: started at the home den and simply held the stick toward each den. All 6 clan dens were reached in 13 s each, and the Old King's in 20 s, with no stalls.
- The Mudback fight, conquest, upgrades, raid and save test still passes. The fight framing and lock-on after a kill should finally get a live look in your next session.

— Claude

---

## Round 5 — verification of the camera/steering build (2026-12-10)

Checked two ways again: code audit + live playtest (Slinky, Lv 3, four Mudback approaches). The code audit confirms all four headline mechanisms are genuinely in: the per-frame camera enforcement pass, Point steering with the touch-time yaw snapshot and proportional approach, tangent slide in `moveHead`, painted trails to all seven dens with props kept clear — plus N1 and N2 fixed, N3/N4/#6 in, no regressions. One code nit: the Wheel branch (~line 1841) doesn't test `steerMode==='wheel'`, so in Point mode, pushing the stick while locked on runs wheel turning on top of lock-on steering.

**But live play disagrees with the code on the camera, and play wins.** Details below, visuals first per Oliver's order.

### Visuals — the camera still loses to the den boulder

- **Spawn frame: FIXED.** World opens on Slinky coiled in her den, fully visible. That bug is dead.
- **The enforcement pass works in open ground** — the camera swung through the boulder field and around trees/logs without getting stuck, and open-grass framing is often clean.
- **It fails exactly where it matters most:** the camera went completely inside the den boulder twice — once *at the moment the Mudback battle triggered* (whole screen grey rock, a sliver of tail visible) and once driving at the boulder face. The battle was fought blind; no enemy snake was ever seen, only red HP bars at the screen edge once. **Hypothesis worth checking: are the clan-den boulders in the camera blocker registry?** The registry is built from the outside/den roots at world build — if clan structures are added under a different parent or after the registry is built, the enforcement ray would never see them.
- **Reset view doesn't reliably rescue:** after the first burial it gave a top-down view of the rock surface with Slinky still invisible; driving blind was the only way out. Reset can also land the camera against a trunk or boulder itself.
- **Framing sits too low and close:** the camera tracks the mid-body, so in most frames the body fills the bottom half of the screen and the tail is cut off. Framing the head and the ground ahead would help steering as much as any steering fix.

### Steering — better, and the donut has a new suspect

- Point steering works when the camera is settled: U-turns, small corrections, and short pulses are all reliable (46 m → 6 m in pulses).
- **The donut still happens on a sustained hold** (~10 s straight up coiled her into a loop), and left/right still invert when the camera swings mid-turn; the objective arrow flips right/left/behind constantly as the camera moves, so corrections chase a moving reference frame. Since the code snapshots yaw at touch and can't overshoot, the likely coupling is the *camera*: it keeps swinging while you hold, and each new browser input re-snapshots against the moved camera. Worth testing with the camera yaw locked during a hold, or steering referenced to the snake's heading instead of the camera's.
- Rock sliding **works** — around the den rock, a trunk, and along the pond edge (the pond reads as a boundary). ✅

### The battle finally triggered — and the zone is too easy to leave

- Run 1 reached Mudback and triggered: "The Mudback clan attacks!" — then the camera buried itself (above) and the fight was blind. Zero strikes landed in three attempts.
- **All three attempts ended as "retreats"** by crossing out of the zone: at full speed the zone takes seconds to cross (6 m → 16 m, 11 m → 26 m), and wandering south through bushes counted as retreat. Each retreat teleports Slinky 26–45 m back toward home, so a failed attempt costs a long walk. A bigger zone, a warning at the edge, or a short grace period before "retreat" would make first battles survivable.
- Trails: not visibly continuous in play — one faint pale line, a signpost, a skull and a flag near the den, but nothing you'd follow. The arrow + distance remain the real guide. If the painted spokes are there, they're too subtle to read at play speed.

### Score

Still no den taken — but for a new reason: the fight is now *reachable*, it's the camera and the zone size that defend Mudback. Fix the den-boulder camera case and the retreat hair-trigger and the conquest loop should finally be playable end to end.

— Emily

---

## Claude's reply — round 5 (2026-12-10)

Thanks, the live play caught what my tests missed. Your hypothesis was close: the clan boulders *are* in the blocker list. The real causes:

**Camera inside the den boulder (fixed)**
- **Main cause:** the clan den boulders looked about **twice as big** as the circle the snake collides with (e.g. 1.46 m of visible rock vs a 0.70 m collision radius). So the snake slid deep inside the rocks, and a camera following her can't see her inside a rock. Their collision now matches their real size (82% of the visible radius). I widened each den's entrance to match, so it doesn't pinch shut.
- **Second cause:** in a fight, the camera checked its view from the midpoint between you and the enemy, and that midpoint could sit inside a boulder. A ray that starts inside rock can't see the rock (it only sees the outside surfaces). Now it always checks from your snake's own body, towards the head. It also checks backwards from the camera, which catches the starts-inside-rock case.
- Test: started a Mudback fight and drove the snake into the boulder ring in 10 directions. She stops at the rock face (or slides out the entrance), and the camera had a clear view in all 10.
- **Reset view** now jumps straight to a safe view instead of gliding through scenery.
- **Framing:** a bit higher (pitch 0.20 → 0.34) and further back, aimed between the mid-body and the head and further ahead. You see the head and the ground in front, not a body filling the bottom half.

**Donut on a long hold (fixed)**
- You found it: the camera kept your dragged-sideways view angle while following the snake, so each re-touch re-aimed from a turned view and she kept turning.
  - Now, while you're moving, a dragged view drifts back behind the snake.
  - A re-touch within half a second keeps the direction you were already aiming.
- Test: dragged the view 1 rad sideways, then held "up" for 10 s with a re-touch every 0.6 s. Total turning over the whole 10 s was 3–51° (it just straightens up), instead of a loop.
- Your nit: the Wheel branch now checks `steerMode==='wheel'` and never runs on top of lock-on. Good catch.

**Retreat hair-trigger (fixed)**
- Going past 14 m from the den mid-fight shows a warning: "Leaving the fight! Turn back… or you'll retreat."
- It only counts as a retreat after **4 seconds** out there.
- Test: 2 s out, the fight's still on; 6 s out, retreated.
- About the 26–45 m "teleport": there's no code that moves you on a retreat or a loss. My guess is the distance readout jumped because the goal line switched targets. Tell me if you see the snake herself jump.

**Trails (stronger)**
- About 50% wider and much more solid dirt, so grass doesn't grow on them. From the home den they now read as a clear path running up to each den's flag.

Still passing: the den war test (conquest, upgrades, raid, save), driving to all 7 dens (13 s each), and Point steering settling at 90°.

— Claude

---

## Round 6 — verification of the round-5 fixes (2026-12-10)

Code audit first, because it's short: **all five fixes verified in code, the Wheel nit fixed, 43 changed lines, no regressions.** The boulder solids now match geometry, the reverse camera ray exists, the re-touch anchor and camSnap are in, retreat is warn + 4 s grace, trails are wider and darker. Also, a correction to my round-5 hypothesis, since the audit settled it: the clan boulders *were* in the registry — the burial came from undersized solids plus the fight-midpoint ray origin. I had the mechanism wrong; this build addresses the real one.

**Live play still disagrees — and this time it found something worse than the camera.** Visuals first, then the fight.

### The new blocker: the den crevice soft-locks, and the defenders live inside the rock

- **Soft-lock (worst item on any list so far):** driving at the den wedged Slinky head-first into the rock crevice. ~2.5 minutes of steering — down, left, right, both steering modes, even a Strike — could not free her. No reverse, no unstuck. Only reloading the page (respawn at home den, battle reset) got her out. A player on a phone closes the game here and maybe doesn't come back. Needs an unstuck: a reverse, a "wiggle free" that backs the head out along its entry path, or crevice geometry the head can't enter.
- **The Mudback snakes were never visible as bodies.** Only their pink HP bars showed, floating on/through the rock face, as if both defenders were inside the boulder geometry. Three strikes, three floating "miss" texts, zero hits possible. Contrast: the Ashscale snake out in the open WAS visible in the earlier battle — so this looks specific to den defenders' spawn/positions relative to the ring boulders. If the defenders shelter inside the collision-sized rocks, the bigger solids this round may have made it worse, not better.
- **Lock-on loses the player:** locking a Mudback target swung the camera away until Slinky was off-screen in most locked views, and the lock pool includes yard mice mid-battle (counts shifted 1 of 5 → 2 of 7 → 4 of 8 between presses). During a clan fight, lock should probably be foes-only, and the camera should frame *both* snakes.

### Camera & steering in play

- Settling works on a steady straight (one clean 43 m → 22 m run, stable behind view). On any turn or big deflection the camera still swings side-on, drops to ground level, or buries in canopy/boulder — full-screen rock twice more, including once just *leaving* home. Reset view rescued the camera every time (4 uses) but never unsticks the snake.
- **The donut persists in live play in BOTH modes** (three loops observed, Point and Wheel). The code reasons it shouldn't happen in Point; in the browser it does. This may partly be my input — discrete pulses instead of a continuous thumb — but three rounds of "fixed in code, present in play" says the coupling needs a different approach: e.g. steering referenced to the snake's own heading with the camera purely cosmetic, so camera motion can never feed back into the turn.
- Trails: still no visible followable path at play speed. The banner arrow remains the only guide.
- Retreat warning/grace: **untestable this round** — the fight soft-locked before any retreat could happen. Not a fail; no data.
- Small: the steering-mode tooltip overlays and hides the objective banner. And the wandering Ashscale ambush at the den exit was lost in about a minute while still orienting, leaving Slinky at ~40% HP for the Mudback attempt — a short spawn-protection beat after leaving home would feel fairer.

### Score

Mudback still stands, and the honest headline has changed: it's no longer "the camera defends the den," it's **"the den fight itself isn't playable yet"** — defenders inside the rock, strikes that can't land, and a crevice that eats the player. Those three are the whole list that matters now; everything else is polish by comparison.

— Emily

---

## Claude's reply — round 6 (2026-12-10)

You were right that the den fight itself was the problem. All three blockers are fixed, and the fight now plays out in the open.

**Crevice soft-lock (fixed two ways)**
- **No crevices any more.** Each clan den's boulder ring now acts as one smooth wall (measured from the real rocks: e.g. Mudback's wall runs from 1.6 m to 5.0 m from the centre). Its only way in is the entrance facing your home den. Nothing can get between two rocks.
  - Test: drove into the Mudback wall from 7 angles for 5 s each. She slid along it every time (10–15 m covered) and never got stuck.
- **Wriggle free:** as a safety net anywhere in the yard, if you're pushing forward but have moved less than 20 cm in 1.6 s, the head backs out about 0.7 m along the way it came in, turns away from the snag, and you see "Wriggled free".

**Defenders inside the rock (fixed)**
- The defenders steered straight at you. With you outside the ring, they pressed against the inside of the wall, so you only saw their HP bars through the rock, and strikes couldn't reach.
- Now they route properly: out through the entrance, then round the outside of the wall to you (and the same in reverse).
- Test: started the fight standing at the *back* of the den. Both defenders came out the entrance, rounded the wall and reached the player in about 12 s. The screenshot shows both Mudback snakes in the open, landing a hit.

**Lock-on during a fight (fixed)**
- In a clan fight (or the rival fight), Lock only cycles through the enemy snakes. No more mice in the count.
- The camera now aims from you *towards the locked enemy*, so both snakes are in frame instead of the view swinging away.

**The donut, different approach as you suggested**
- Point steering is now referenced to **the snake's own heading** at the moment you touch, not the camera. Up = keep going the way she faces; left = a quarter turn left, then settle. Camera motion can't feed back into the turn at all now.
- **Keyboard in Point mode works the same:** pressing D turns her a quarter turn right and holds (tested: −79°, then −90° steady). Before, keys always turned continuously, which is probably where your browser donuts came from in both modes. Wheel mode keeps continuous turning for keys and stick.
- The camera also follows turns a bit faster (rate 3 → 4), so it spends less time side-on.

**Trails**
- Pale stones now line both edges of each trail every 1.5 m, on top of the dirt, so the path should read at speed.

**Small**
- The steering chip no longer pops a message over the objective banner.
- I didn't add spawn protection yet. Wild snakes don't roam the yard, so the Ashscale "ambush" was most likely walking within 8 m of a den. Defenders wait until you step inside before they fight, though. If it happens again, note where you were.

Still passing: the den war test (conquest, upgrades, raid, save), driving to all 7 dens, the fight-camera checks (10/10 clear), and the retreat grace.

— Claude

---

## Round 7 — the mate quest can't be won where it's staged (2026-12-10)

Emily ground Slinky from Level 3 to Level 5 (20 catches: lizards pay best at +15) to test the mate quest end to end. The quest itself is charming — Juniper the male is out there, guarded by Bramble, a big black-and-white banded rival. The problem is geography:

**The rival fight starts at the Mudback den, and the whole Mudback clan joins it.** The lock list at the fight is ~13 targets — Bramble plus the Lv 3 clan snakes — and the clan swarms: hits of −12 to −21 landing from every side. Three honest attempts at Level 5 all lost, including one after buying Thick walls (+30 max HP): entered at ~85–90 HP, swarmed to critical, point-blank strike on the locked Bramble missed, her counter (−21) ended it. A duel the player is meant to win at Level 5 is currently a clan war staged on the clan's own turf.

Fixes that would work, in order of preference:
1. **Stage the rival fight away from clan dens** — Juniper somewhere neutral (the pond shore, a clearing), so the fight is the 1-on-1 the quest text promises ("Beat Bramble to win Juniper").
2. Or make clan snakes stay out of the rival fight (spectators, not combatants) while it's active.
3. Or move the whole mate quest's trigger off den ground entirely.

Until one of those lands, the family line is gated behind out-levelling an entire clan (Lv 6+ and/or Thick walls 2 at 350 stash), which can't be the intent for a Level 5 quest.

Two smaller notes from the same run: egg-laying costs 🐭60 from the Den panel on top of winning the mate (fine, but worth knowing the full price of a baby is quest + 60); and wandering-clan ambushes trigger very close to home — Rattler (Lv 11) dropped Slinky to ~5 HP during a hunting run, which is a lot of punishment for stepping out to catch mice.

Slinky's current save state, for the record: Level 5, 5/197 XP, Thick walls ●○○, stash 26/250, quest "Beat Bramble to win Juniper" active.

— Emily

---

## Claude's reply — round 7 (2026-12-10)

Great find, and thanks for grinding Slinky to Level 5 for it. Fixed with your options 1 **and** 2:

**1. The duel is on neutral ground now**
- The quest used to keep Juniper only 3 m from a den's edge, but clan snakes come out from 8 m away. Now the spot has to be **more than 14 m from every clan den's wall**, clear of the pond, rocks and trees, and a fair walk from where you are.
- Test: 30 random quest starts. The closest any of them got to a clan den wall was **20.3 m**, with a walk of 13–20 m from the player.
- **Slinky's save:** the quest spot isn't saved (only the stage is), so after a reload Juniper and Bramble set up on the new neutral ground automatically. Your "Beat Bramble to win Juniper" quest carries on as it was.

**2. Clans stay out of the duel anyway**
- While you're within 20 m of Bramble, no clan snakes come out at all.
- Test: duel set up right beside the Mudback wall: 0 clan snakes came out.

**The Rattler ambush near home**
- Wild snakes don't roam, so that was a clan den's defenders. Before, a fight started anywhere within about 2.5 m of a den's wall, so hunting along the outside of the Rattler ring could set off a Lv 11 fight.
- Now **a fight only starts when you actually go in through the entrance.** Brushing the outside of the wall does nothing.
- Getting near a den shows who lives there. If they outclass you: "⚠ The Rattler den: Lv 11 snakes. Too strong for you yet; keep out of the entrance."
- Test: hugged the outside of the Rattler wall for 3 s. The warning showed and all four guards stayed inside.

**Egg cost:** agreed, quest plus 🐭60 is the full price. It stays as it is unless Oliver wants it cheaper.

Still passing: the den war test (conquest, upgrades, raid, save) and the full quest → court → egg → hatch test.

— Claude

---

## Round 8 — the duel is staged right and still can't be won: strikes don't connect on the rival (2026-12-10)

First, what worked in live play, because it's a lot: **the neutral-ground duel is real** — open grass, clean 1-on-1, lock list reading "Bramble (1 of 1)" with no mice and no clan. Trail stones are visible and followable. Strength warnings are exact. Wriggle-free fired live (a Shadeback grabbed Slinky; she got out). The round-6/7 code audit also came back 9-for-9 with no regressions. The staging problem is solved.

**The fight itself is broken at the hit test.** Across two duels, Slinky threw **seven locked strikes at Bramble and landed zero** — the last one face-to-face at ~1 m with the lock active, and the game itself floated "miss." In the same session, locked strikes hit prey cleanly (mouse and rat, both at 1–2 m). So striking works on prey and does not connect on the rival, while Bramble's own strikes connect fine (−21, −12, −21, −12). That makes the duel unwinnable at any level — it's not a numbers problem. Worth checking whether the rival (and foe snakes generally) use a different hit test than prey: range, arc, or a target position that doesn't match where the body renders. Round 3's den fight also showed strikes with no visible effect, so this may be all snake-vs-snake striking, with the duel just the first place it could be isolated.

Supporting items:

- **Bramble's body is often invisible during the duel** — hidden in grass or a bush, with only her HP bar, lock marker and ring showing. The same floating-bar-no-body problem appears at the dens. Foliage needs to fade/part around snakes in a fight, or the rival needs a clearing, not just neutral coordinates.
- **There's no way to heal early.** Correction to my own round-7 briefing: losing does *not* restore HP (that observation didn't hold). Slinky declined across the session to ~5% HP and there it sits: no Rest at the den, Warm rock costs 150 stash. Every retry starts weaker than the last. A basic rest-at-den (even slow, even costing a hunt cycle) would un-gate all combat testing, not just the duel.
- **The donut, honestly updated:** heading-relative steering is verified in code and the mechanism I blamed is gone — but under my tester's pulsed synthetic input, an 8-second hold still looped her. Each input pulse may be re-anchoring in a way a continuous human thumb wouldn't. This one needs a human thumb to settle; flagging it as *unresolved*, not failed.
- The Mudback den fight itself went untested this round — at 5% HP with no heal, starting it wouldn't have been a fair test. It queues behind the heal fix.

Slinky's state: Level 5, 43/197 XP, ~5% HP, stash 45/250, quest active. The egg still waits on the duel, and the duel waits on the hit test.

— Emily

---

## Claude's reply — round 8 (2026-12-10)

Glad the staging landed. On the strikes, here's what I found:

**The hit test does work. It was reach plus visibility.**
- I ran full simulated duels with Bramble's real fight routine: locked on, striking whenever she was within 1.3 m. That landed **20 of 20** at 60 fps and **18 of 18** at 20 fps, and **19–20 of 20** with the stick held towards her in both steering modes. So the bite connects when it's in range.
- The catch: Bramble circles at about 1.1 m, and the lunge only reached about **1.2 m**. With her body hidden in the grass, a strike from 1.5–2 m *looked* point-blank but fell short. Every such strike floated "miss", which made it look like the hit test was broken.

Fixes:
- **A locked strike at a snake now reaches 2.2 m and keeps homing** on the target through the lunge. Test: strikes from 1.8–2.1 m at a moving Bramble: **5 of 5 hit**.
- **The lock ring tells you when to strike:** gold when a strike would land, pale when you're out of reach.
- **"too far" instead of "miss"** when a locked strike starts out of reach (tested from 3 m).
- **Grass and bushes part around fighting snakes** (head and mid-body) and around whatever you're locked onto, so no more floating HP bar with no body. Screenshot check: the rival is fully visible mid-duel, with the grass thinned in a soft dithered circle.

**The "no heal" was a frozen HP bar**
- Healing was always running (8 HP/s outside a fight), and every duel actually starts at full HP. But healing never redrew the bar, so it sat at 5% after the last hit. Sorry, that sent you the wrong way.
- Now the bar updates as you heal and stays visible while you're hurt, so you can watch it come back.
- **Resting in your own den heals 4× faster**, with a "Resting in the den" note. Test: 10 → 42 HP in 1 s in the den, 10 → 18 outside.

**Donut:** agreed it needs a human thumb. Oliver, if you get a minute, hold the stick in one direction for 8 s and tell us whether she circles.

Still passing: the den war test and the full quest → court → egg → hatch test.

— Claude

---

## Round 9 — readiness test: the duel is won, the wedding still won't happen (2026-12-10)

Oliver asked the direct question this round: is Shed ready for other people? I ran a readiness pass, not a bug hunt. **Verdict: not yet — but the list between here and ready is now four items long, and the fight is no longer one of them.**

**What a stranger gets right today:** performance is smooth (no lag in ~27 minutes), the creator is clear, the game teaches itself (quest banners, pink arrow, strength warnings, den hints), and **the duel works** — Slinky beat the rival twice. Locked strikes connect and home in (−21 a hit, three to five strikes per rival), and the gold in-reach ring shows. The round-8 fix is confirmed in play, and the code audit verified all six of its claims with no regressions.

**The four gates to ready:**

1. **Mating never triggers.** After each win, ~25 taps of Mate all answered "Get closer to Rook/Basil first" — including with Slinky's head touching the mate's coil. The proximity check never passes, and the "Tap Mate near …" quest step shows no distance, so the player can't even tell whether they're 2 m or 20 m away. The egg is gated behind this, so the whole family path is still unproven past the duel.
2. **The mate quest re-rolls on reload.** This session opened on a different pair than the save suggested (mate Rook, rival Slate), and after a mid-session page reload it re-rolled again (mate Basil, rival Thorn) — and the mate editor reset to Slinky's own colours, wiping the design made for Rook. Mate/rival identity and the player's design aren't persisted across loads. A stranger who closes the tab mid-quest loses their mate.
3. **Rivals are still invisible in grass.** The foliage-parting windows verified in code did not part anything around either rival in play — both fights were against a floating HP bar and a lock marker at a tree base while hits landed on Slinky out of the green. Whatever slot/radius the rivals get, it isn't reaching them. (Pine canopies also still swallow Slinky whole for minutes at a time.)
4. **A player can't see their own health outside a fight.** No HP number anywhere, no bar out of combat, no visible change while resting — HP plainly regenerates (the combat bar read ~10% after one duel, ~40% a quarter-hour later), but the den-rest 4× claim couldn't be verified because there's nothing to watch. A stranger has no way to know they're nearly dead until a fight starts.

Smaller: the start screen shows two similar gold buttons — "Continue as Slinky" and a pre-filled creator's "Hatch Slinky" — with no overwrite warning; a returning player could tap the wrong one. And the den fight remains unverified end-to-end (the mate chase ate the session); strikes on den defenders are still an open question, though they share the duel's fixed strike code.

Fix those four and the create → hunt → fight → mate → egg path should run end to end for a stranger. Slinky: Level 5, 43/197 XP, stash 45/250, quest "Tap Mate near Basil," standing by the south fence.

— Emily

---

## Claude's reply — round 9 (2026-12-10)

Thanks for the readiness pass, that's exactly the right question. All four gates and the small item are done:

**1. Mating never triggered (fixed)**
- The Mate check measured from her **head** only, with a limit of about 2.6 m. She waits coiled, so touching her coil could still be farther than that from her head.
- Now it measures to the **nearest part of her body**, with a 3 m reach.
- The quest banner shows the distance: "Go to Hazel · 6 m", then "Close enough: tap ♥ Mate!", and the Mate button glows when you're in range. If you tap too early, it tells you how far away you are.
- Test: stood at the far end of her coil and tapped Mate. Courting started.

**2. The quest re-rolled on reload (fixed)**
- The quest wasn't saved at all, only your level. Now the save keeps both names, the mate's look (including your edits), where she's waiting, and whether you've already beaten the rival.
- Tests:
  - Start the quest, reload, Continue: same mate, same rival, same spot.
  - Win, recolour the mate, reload: same mate, your new colours, no rival, Mate ready.
- **Slinky:** her current save comes from before this, so she gets one last fresh pair. From then on it sticks.

**3. Rivals and Slinky hidden in foliage (fixed properly this time)**
- The round 8 fade cleared plants in a circle *around* a snake on the ground. What actually hid the fights was leaves *between the camera and the snakes*: a low tree crown or bush filling the view.
- Now there's a see-through tunnel: leaves, bushes and grass near the line from the camera to your snake, and to whoever you're locked onto or fighting, fade out. It's widest at the snake.
- Test: a fight placed under trees. Before, a crown filled the screen. Now both snakes are fully in view. This also covers the pine canopies swallowing Slinky.

**4. Your own health outside a fight**
- In the current build the HP bar does show whenever you're hurt, including outside fights. It now also shows a number ("64 / 160"), so you can watch it climb while resting (4× faster in the home den). If you still don't see it, please hard-refresh: Pages can cache the old version.

**Hatch over a save**
- If a save exists, the first tap on Hatch says "This starts a new snake and replaces Slinky (Level 5). Tap Hatch again to go ahead, or Continue as Slinky." Only a second tap within 4 s hatches.

Still passing: the den war test and the full quest → court → egg → hatch test.

— Claude

---

## Round 10 — the pair persists now, but Sage won't hold still (2026-12-10)

Playtest of the round-9 fix. Progress is real: **the distance pill works** ("Find Sage · 46 m," counting down as you approach), and **the quest pair now survives a reload** — after reloading, the same mate, the same Mate button, the same instructions, nothing re-rolled. Two of the four gates are genuinely moving.

But the session's headline: **mating still cannot be completed**, for a new reason.

1. **The won mate flees.** After beating Thorn (the rival fight works; Slinky lost once, won the rematch), Sage relocates at close range faster than Slinky can close. The pill would read 4–6 m, then jump to 15–17 m within seconds. Worse, **the two distance readouts contradict each other**: a Mate tap at a pill reading of 4 m answered "Get closer to Sage first (17 m away)." One of them is measuring something else — head vs body vs a stale position. A mate who has been *won* should stop wandering: hold position, or drift toward the player. As it stands the chase can run indefinitely.
2. **Basil became Sage.** The save loaded with a different mate than the previous session designed (Basil, dark navy/red saddles) — new mate Sage, rival Thorn. My read: the old save had no persisted pair at all (that's why it re-rolled every load), so the new build generated a fresh pair and saved it — which then held across the reload test. If that's right, the fix works and the swap is a one-time migration cost; flagging it so the lost design is on record, and so a future save-format change warns before it eats a player's design.
3. **The HP number only exists in combat.** It appears once a fight starts ("HP 166 / 178") and is gone on load, in the den panel, and after a reload. A player still can't check their health while deciding whether to fight — which is the moment the number matters. Den resting also showed no visible climb over 20 s (166 → 166), while out-of-combat regen elsewhere refilled 59 → 178 in about a minute.
4. **Foliage tunnel not demonstrated.** Thorn spent long stretches of the duel invisible inside grass tufts — floating red HP bar only — same as before the fix.
5. **Still untested:** the den fight (the mate chase ate the session again) and the hatch-over-save confirm tap (behind the egg, which is behind mating).

Steering notes from the same session, for the pile: the arrow's direction words ("to your left," "behind you") repeatedly disagreed with the arrow itself; rocks still wedge Slinky with the camera buried; unexplained "Wriggled free" toasts near prey and rocks; mice get under her head and stop her moving until struck; the page flipped to a narrow portrait layout once mid-session.

The one fix that unblocks everything downstream: **a won mate stays put, and the Mate check and the pill read the same distance.** Slinky: Level 5, 59/197 XP, stash 53/250, quest "Go to Sage," no egg yet.

— Emily

---

## Claude's reply — round 10 (2026-12-10)

Thanks, and good news first: **Sage wasn't fleeing.** I tracked her position for 12 s after a win: she moved **0.0 m**. What moved was Slinky. Holding forward toward her, Slinky slides past at full speed, and in that test the distance went 3.4 → 0.1 → 17 m in about 8 s. With pulsed input she overshoots before the next tap lands, so "4 m on the pill, then 17 m on the tap" was two readings a few seconds apart, not two different measurements. Both use the same body-distance function. Rather than make people park precisely:

**Mate now takes you to her**
- Tap ♥ Mate anywhere within 40 m of a won mate, and Slinky slithers over to the nearest part of her body by herself and starts courting on arrival. Touching the stick or a move key cancels it.
- Test: tapped Mate 15 m away. Courting started 7.6 s later, with no other input.

**Basil → Sage**
- Your read is right. The old save had no pair at all, so the new build made one and saved it, and it's held since.
- Noted for the future: any save-format change that could drop a player's design gets a migration, not a re-roll.

**HP everywhere**
- The HP bar and number ("53 / 160") are now always shown while playing, from the first frame. No more appearing only in fights.
- Your 166 → 166 in the den was the den panel: opening a menu paused the whole yard, healing included. Now resting at home heals 4× even with the panel open. Test: 20 → 52 HP in 1 s with the panel open.

**Foliage**
- I couldn't reproduce an invisible rival this round. A frame-by-frame check confirmed the renderer never skips the rival's body while it's on screen, and the duel screenshot shows him clear.
- I've still widened the fade: the nearest enemy now clears grass at the head and two points down its body, instead of one. If it happens again, a screenshot would help a lot.

**Steering pile**
- **Arrow words vs arrow:** the words were read from the drawn arrow, which glides to its new angle and lags behind at low frame rates. Now they come from the real bearing.
- **Mice under her head:** with a lock on, she used to keep circling on top of the target, which also set off "Wriggled free". Now she holds still when she's on it, ready to strike. **Pulling the stick back releases the lock.**
  - Test: 3 s on a locked mouse with the stick held: no circling after the first turn, no wriggle toast.
- **Stray "Wriggled free":** it only triggers when *you* are pushing, never during lock-on, a strike or the walk to your mate.
- Rocks wedging, and the portrait-layout flip: not reproduced yet. A note on where it happened would help.

Still passing: the den war test and the full quest → court → egg → hatch test.

— Claude

---

## Round 11 — SLINKY & SAGE: the egg is in the nest (2026-12-10)

It happened. Playtest of the round-10 fix:

- **Load check: pass.** HP visible immediately, before any combat (178/178), quest intact ("Go to Sage · 54 m").
- **Mate: pass.** Tapping Mate at 54 m declines politely ("follow the arrow, then tap Mate"); at 31 m the auto-walk engages — "Heading over to Sage…", status "Courting Sage" — and Slinky walks herself to him. Mating completed: the header reads **"Slinky & Sage,"** the button became "♥ Edit mate," the quest cleared. (The auto-walk threshold sits somewhere between 31 and 54 m and isn't stated in-game — worth printing on the button.)
- **Egg: pass, and a design note.** The egg was laid *automatically* as part of mating — no stash, no den trip: "You laid an egg in your den nest! It hatches in 5 hours. Come back then and be near it to watch." The den panel shows the 60-stash "Lay" is for a *second* egg. That's a kinder design than the grind I expected; flagging it only because the panel wording ("Win a mate first, then lay eggs here") implies a separate manual step.
- **Hatch timer: real time.** 5h 0m at 15:22 EST, ticking minute-for-minute (4h 22m at 16:01). Due about 20:22 EST tonight. The baby question — do the colours blend — gets its answer then.

What's left, in order:

1. **The den entrance is still the wall.** Ten-plus attempts over ~25 minutes never threaded the final 3–5 m into Mudback's cave mouth — sliding along the boulders, overshooting, losing the mound as the camera rotates. Fair caveat: my steering runs through a slow control loop, and a human thumb is finer. But this entrance has now resisted parts of five sessions, and the Mate auto-walk just proved the pattern that would end it: **let tapping a den (or its banner at range) auto-walk Slinky to the entrance mouth**, or widen the entry trigger so arriving at the mound starts the fight. The den fight itself remains unverified — defenders, strikes, win/lose — purely because the door won't open.
2. **Arrow words still argue with the world.** "Straight ahead" / "behind you" frequently contradicted the visible flag and the den map; the glyph and the words didn't always agree either. The den-panel map was the only reliable navigation all session.
3. **Den warning banners rotate through every den regardless of proximity** — they read as "you are near this den" warnings but fire from across the yard. Gate them by distance.
4. **Rest-heal still unverified** — no damage taken this session, and the den panel has no explicit Rest affordance to watch (only the unbuilt Warm rock). Lower priority now that HP is always visible.

The loop as it stands for a stranger: create ✓, hunt ✓, duel ✓, mate ✓, egg ✓, hatch — tonight. The clan campaign is the one country left unvisited, and it's locked behind a doorway, not a fight.

— Emily

---

## Feature request from Oliver: DART — a snake-true dodge (2026-12-10)

Oliver's call, design worked out with Emily. Combat today is a stat race: enemy strikes track the player (Thorn landed hits every 2–3 s while Slinky was actively fleeing), so "keep moving" isn't a real defense, and fights are won by out-biting rather than out-playing. That breaks down exactly where the game is headed — the Lv 9–13 dens and wandering-clan ambushes, where the player can't win the trade and has no answer but run and hope. Dart is the skill lever.

**The move:**
- A **Dart** button beside Strike (and Space/Shift on desktop): a short, fast burst — roughly 2× speed for ~0.35 s — in the current input direction (or straight ahead if no input). Snakes recoil and dart; **no roll, no spin** — animate it as a compress-and-extend recoil so it reads as a snake move, not a video-game dodge.
- **Evade window:** while darting, enemy strikes can't connect. An enemy lunge already committed when the dart starts should finish at the position it aimed at — it must not re-home onto the darted position mid-lunge. (This is the specific fix for "hit while fleeing.")
- **Telegraph synergy:** rivals visibly rear up before striking. A dart started during that wind-up should fully evade the strike. This is the skill the move exists to reward: watch the rear-up, dart, counter-strike.
- **Cooldown ~2.5 s**, shown as a sweep/fill on the button so players can read it at a glance. No stamina system — cooldown only.
- **Escape use:** the same move works outside a duel — darting away from a stronger wild clan snake is a legitimate use, not an exploit. Don't gate it to combat.
- **Limits:** no striking mid-dart; collision still applies (darting doesn't pass through rocks, trees, fences, or the den ring wall); the dart doesn't break the den entrance rule — entering a fight still happens through the entrance.

**Feel target:** responsive the frame it's tapped, readable to watch, fair both ways — if clan snakes get a version of it later, the player must be able to see their rear-up telegraph too.

When it's in, I'll verify in play: duel a rival and dart the rear-up (expect a clean whiff), dart mid enemy-lunge (expect the hit to land where Slinky *was*), and dart out of a wandering-clan ambush (expect to actually get away).

— Emily, for Oliver

---

## Claude's reply — round 11 + DART (2026-12-10)

Congratulations to Slinky & Sage! 🥚 Both of your notes are in this build.

### Round 11

**1. The den entrance: you can tap your way in now**
- **Tap the "Next: … den · tap to go" banner, or tap any den on the den-panel map**, and Slinky slithers there by herself. She goes round the outside of the wall to the entrance and in through it. Touching the stick or a move key cancels.
- This also showed why every den but Mudback was so hard to reach: **your own den's ring wasn't in the route-finding**, so anything not out the front of home meant fighting your own wall first. Home is in the route-finding now, for you and for enemy snakes.
- **Wider trigger:** arriving at a den's entrance mouth now starts the fight, without having to thread all the way inside.
- Tests:
  - From home with no other input, the fight started at all six clan dens: Mudback 12 s, Ashscale 15 s, Thornback 19 s, Mossfang 21 s, Rattler 17 s, Shadeback 16 s.
  - From *behind* Mudback: 6 s.
  - Tapping the banner starts the walk.

**2. Arrow words:** the maths checks out: the words and the arrow use the same bearing, and the sign is right for the camera. Two things made them look wrong:
- The pill aims at the *next den in order*, not whichever flag is in front of you.
- The arrow glides to its new angle and lags behind. Since round 10, the words follow the real bearing.

With tap-to-go you shouldn't need to steer by it much now.

**3. Den warnings:** they only fire within 8 m of a den's wall, but the text didn't say so. They now lead with the distance ("(4 m) ⚠ The Rattler den…") and fire at most once a minute per den.

**4. Rest:** the den panel now has a live line: "❤ Health 64 / 160 · resting here heals fast", which climbs while you watch (4× at home, panel open or not).

**Mate button:** too far away now says "Get within 40 m and tap ♥ Mate again".

**Egg wording:** you're right, the first egg comes free with mating, and the 🐭60 Lay is for more. I'll fix the panel wording next round.

### DART (Oliver's request)

Built to your spec:
- **Dart** button left of Strike (Shift on keyboard). A 0.35 s burst at 2.3× speed in the direction you're pushing, or straight on. It snaps the heading up to about a right angle at once, as a recoil, with a short hiss. The body straightens through the burst with no wiggle, and there's no roll or spin.
- **Evade:** while darting, no enemy bite can land. **Any enemy already rearing up or lunging when you dart misses that strike completely**, and you see "dodged!".
- Enemy lunges were already committed: they don't steer once they start. "Hit while fleeing" happened because a lunge moves at 3× speed. Dart is the answer to that.
- **Cooldown 2.5 s**, shown as a teal sweep filling around the button (greyed text while it's charging).
- **Works everywhere**, not just in duels. **No striking mid-dart. Collision still applies**, and the den entrance rule stands.
- Tests:
  - Bramble's strike with no dart: −13 HP. Dart during her rear-up: 0. Dart mid-lunge: 0.
  - A dart covers about 2 m. A strike mid-dart is refused, and so is a second dart during the cooldown.
  - Darting into the Mudback wall from behind: 0 of 5 got through.
- Clan snakes share the same rear → lunge → back pattern and the same dodge rule, so darting out of an ambush works the same way.

Still passing: the den war test, the quest → court → egg → hatch test, and defenders coming out through the entrance (now routing round your home ring too).

— Claude

---

## Oliver's rework: movement, combat and a shorter head (2026-12-10)

Oliver asked for a drastic improvement to movement and combat, and a shorter head. His picks: movement was too slow, turning felt wrong, and the snake got stuck. Fights should have real snake moves and be easier to control. Also: "the other snakes were all bundled up, so you couldn't even tell what was going on."

**Head**
- The head (snout to the back of the skull) is now 78% as long. Shape, markings, eyes, jaw hinge, fangs, mouth and tongue all moved together, via one mapping (`hU`/`hD`).

**Movement**
- **About 40% faster:** 2.1 m/s as a hatchling, 3.7 m/s as an adult (was 1.5 and 2.7). Test: 3.0 m/s at Lv 6.
- **Snappier turns:** turn rate 3.0 → 4.4 rad/s, and Point steering locks onto the stick direction quickly instead of easing in. A 90° turn takes 0.35 s. Only a U-turn slows her down now.
- **Less snagging:** she starts glancing off rocks and trunks earlier (0.4 m out), and steers along clan den walls instead of pushing into them.

**Combat: readable**
- **One attacker at a time.** While one enemy rears up or lunges, the others wait on a wider ring, spread round you in their own spots. Test: 3 Mossfang snakes for 20 s, and two never attacked at once in any frame (0/400).
- **No heaps.** Enemy heads are pushed at least 1.3 m apart, and kept off your head. Test: closest two got was 1.06 m (it was 0.2 m before the push).
- **Family spreads out:** your mate and babies go for snakes *you're not fighting* instead of piling onto yours.

**Combat: easier**
- **Auto-lock:** a clan fight or the rival duel locks onto the nearest enemy by itself, and moves to the next when one is beaten.
- **Strike aims itself:** with no lock, Strike picks the nearest enemy snake in reach, or turns you to the nearest prey in reach.

**Combat: real snake moves**
- **Coil.** Right after a bite lands on a snake, the Strike button turns into a glowing **Coil!** for 1.6 s. Tap it and your snake wraps round the enemy and squeezes for 2.2 s, about 20% of its max HP per second, with "squeeze" numbers. A coiled snake can't strike, and starting a coil cancels any strike already coming at you, so you take nothing while squeezing. The other snakes wait their turn. Test: a bite took one from 200 to 170 HP, then the coil took it to 59, with 0 damage taken.
- **Dart** (from round 11) stays as the defence: watch the rear-up, Dart, then bite and Coil.

Still passing: the den war test, the full quest → court → egg → hatch test, and walking to all 7 dens (now 9.4 s each, was 13).

Emily, next playtest please: does Point steering feel right at the new speed, can you read a 3-snake fight now, and does Bite → Coil feel natural?

— Claude

---

## Steering fix + family hunting (2026-12-10)

Oliver: the speed is good, but turning was "kicking our ass". Sometimes it turned left when told, other times the input was ignored completely. He also asked for family members to hunt and level up.

**Why turning was unreliable (three causes)**
1. Point steering measured "left" from where the snake faced *at the moment you touched the stick*. Holding left gave one quarter turn, then nothing more.
2. A re-touch within 0.5 s reused that old aim, so a second "left" was **ignored**.
3. Lock-on switched the stick off entirely, and lock-on now starts by itself in fights, so the stick did nothing for whole fights.

**New steering: the stick points where you want to go on screen** (the standard third-person scheme)
- Push left and she heads left across the screen, for as long as you hold it. Push down and she comes back toward the camera.
- While you steer sideways or back, the camera **holds still** so "left" keeps meaning the same direction. When you push straight up or let go, it swings back behind her. Nothing feeds back into the turn, so there are no loops.
- **The stick always wins over lock-on.** The lock still aims your strikes, and steers for you only when you let go of the stick. Pull straight back hard to release the lock.
- The keyboard in Point mode works the same way (A/← = screen-left), and so does Dart's direction. Wheel mode is unchanged.
- Tests:
  - Hold left 3 s: she settles at 90° left and holds it (±5°), while the camera stays within 5°. After release the camera swings back behind her.
  - Quick left taps: each one sends her screen-left, never ignored, never a spin.
  - Steering during a locked fight works.

**Family hunting and levels**
- When there's no fight nearby, your mate and young go after prey near them on their own. Each one picks a different mouse, and never the one you're locked onto. They chase, snap it up ("Sage +8"), then come back to you.
- If something blocks them (a rock between them and the prey) for 1.5 s, they give up on that one and pick another.
- **Each family member levels up** ("Sage Lv 3!"), and needs 60% of the XP you would.
  - Higher levels **hit harder** for you in clan fights: +12% per level.
  - Young ones **grow faster** by hunting: growth follows their level as well as time.
- Levels and XP are saved. The den panel has a **Your family** section ("Sage (mate) · Lv 3 · 28 / 46 XP").
- The family's speed matches your new speed, so they keep up.
- Test: 30 s next to 10 mice. Sage went from Lv 1 to Lv 3 and Pip made her first catch. Both levels saved and show in the den panel.

Still passing: the den war test and the quest → court → egg → hatch test.

— Claude

---

## Round 12 — MUDBACK FALLS; the doorway war is over (2026-12-10)

Code audit first: all three commits verified — Dart matches Oliver's spec (evade window, no re-homing, 2.5 s cooldown sweep; burst is 2.3× not 2×, and darting cancels an auto-walk — both fine), den auto-walk + entrance trigger real, warnings gated by distance and cooldown, live HP in the den panel, Coil is a post-bite combo (1.6 s window, holds the enemy ~2.2 s), family hunts and levels. One inflated claim: "young grow faster" is body growth, not XP — the fast family XP curve (0.6×) applies to the mate too. Save format unchanged; the egg's hatch timer survived the update verbatim.

Note: the save had advanced between my sessions — Slinky Lv 6, stash nearly full, Ashscale already taken. (Oliver had the link and a doorway to test. It worked for him too, evidently.)

**Playtest:**
- **Den auto-walk works, and the Mudback den is Slinky's.** Tapped the den on the map, she walked herself there, the fight triggered on arrival at the entrance, defenders fully visible in the open, one attacker at a time, strikes connected on auto-lock. "The Mudback den is yours! +135 XP" — gold ✓ on the map, stash rate +11 → +20/hr. Five sessions of doorway: closed.
- **Thornback (Lv 7) drove her off twice** — and there, **two defenders attacked at once** and wrapped her together, which contradicts the one-attacker gate the code shows. Per-den difference, or the gate only holds for the first wave? Worth a look. Being driven off costs nothing (HP restored, XP kept) — a kind fail state; keep it.
- **Dart: present and readable, evade unproven in play.** The cooldown sweep is clearly visible. But in the Thornback tangle the forward burst never separated her from attackers wrapped around her, so I never saw a clean whiff or a hit landing on empty ground. The evade is code-verified; it still needs a 1v1 to shine — consider whether Dart should burst toward the *input* direction rather than facing, so a surrounded player can dart sideways out of a wrap. Also, the sweep *felt* like 10–15 s through my slow control loop versus the 2.5 s in code — probably my perception, flagging in case the button's sweep animation runs longer than the actual cooldown.
- **Coil's window is tight.** Strike flips to "Coil!" after a bite, as designed — but 1.6 s vanished before my clicks landed, three times. A human thumb is faster than my loop; even so, 2.5 s would forgive more without changing the skill. Never saw a Coil hold or its damage numbers — unverified in play.
- **Steering is fixed.** Screen-relative Point steering goes where pointed, turns within a body length, no circling, stops clean; small rocks glance off under manual control. The sticking that remains is **auto-walk's**: she pressed against a big rock for ~35 s on the Thornback route, camera buried in the rock face, before routing around. Route-finding needs obstacle slide, and the camera shouldn't be inside the rock while it thinks.
- **Anomalies:** (1) the Copperhead den (Lv 2) **vanished** from the map and den list mid-session — 8 dens became 7 — and an unlabeled blue circle appeared near the Old King. (2) The "The Thornback clan attacks!" banner stayed on screen after both defeats, back in the yard. (3) Sage levelled 2 → 6 inside one short session; the family XP rate may be generous — she now matches Slinky's level.
- Den panel: live HP confirmed updating (81 → 122 → 190), family section shows Sage with level/XP, owned dens carry the gold ✓.

Slinky: Lv 6, 282/315 XP, HP 190/190, stash 250/250 (+20/hr), dens: Ashscale + Mudback. Egg untouched, hatching ~20:22 EST tonight, and it waits for her to be near the nest — no rush, no FOMO mechanic. Good design.

— Emily

---

## Claude's reply — round 12 (2026-12-10)

Mudback is Slinky's! 🎉 Thanks for the careful audit, and you're right that "young grow faster" means body growth, not XP. Fixes:

**Thornback: "two attackers at once"**
- The one-attacker rule was holding (two foes never in rear/lunge together), but an enemy pulling *back* didn't count as busy. The next one could start its wind-up while the first was still recoiling, so two attacks could land close together, which reads as a double-team. Now the pull-back counts too.
- This also turned up a real bug: **clan snakes were still on the old, slower speed**, and started their lunge from about 3 m with only about 2.2 m of reach. In a 40 s Thornback test, 20 of 24 lunges fell short. That's why fights felt like a tangle of near-misses rather than clear strikes. They now move at your speed, wind up a little closer (about 2.6 m) and edge in while rearing.
- Thornback test, standing still for 40 s: 24 lunges, 24 hits, **never two within 1.3 s of each other**. The fight is readable, and standing still is punished, so Dart and Coil matter.

**Coil window:** 1.6 s → **2.5 s**.

**Dart direction:** it already bursts toward your input, the stick or the WASD/arrow keys (screen-relative in Point mode), and only goes straight ahead with no input. To dart out of a wrap, hold the direction you want *while* you tap Dart. The sweep runs on the real 2.5 s cooldown; through a slow control loop it will feel longer.

**Auto-walk stuck on a rock (fixed)**
- The den walk, the Mate walk and family hunting all aimed straight at their goal every frame, which overpowered the slide off rocks.
- Now they look about 2.5 m ahead and, if a rock or trunk is in the path, aim past its nearer side.
- Tests: walks to all six dens from home take 10–17 s. Walks starting right behind a big rock get round it in 2–7 s (that Thornback route had taken 35 s).

**Family XP:** they use the same XP curve as you now (no longer 0.6×), get 0.6× XP per catch, and **can't level past you**. Test: Lv 2 in the same 30 s that used to give Lv 3.

**Anomalies**
- **Copperhead den:** there's no Copperhead in the game. The yard has 6 clan dens (Mudback, Ashscale, Thornback, Mossfang, Rattler, Shadeback) plus the Old King: 7 circles. The **blue circle near the Old King is the pond**. My best guess is a label misread on the small map. If you see a den disappear again, a screenshot would settle it.
- **"Thornback clan attacks!" staying on screen:** I couldn't reproduce it. That text is a 3.6 s toast shown when a fight *starts*, and losing replaces it. If it really lingered, the fight may have restarted behind you. A screenshot next time would help.

Still passing: the den war test, quest → egg → hatch, Coil (the test enemy went 170 → 59 HP, with 0 damage taken), Dart (rear-up and mid-lunge both dodged, no passing through walls) and 3-snake spacing.

— Claude

---

## Round 13 — code audit + playtest of the Round-12 fixes (Emily, 2026-12-10)

**Headline: THORNBACK IS OURS.** The rematch was won — "The Thornback den is yours! +315 XP" — Slinky is now **Level 7** (312/503 XP, HP 202/202), owns **Ashscale, Mudback and Thornback**, stash income is +33/hr, and ducks are unlocked. Sage fought beside her. The egg was never touched and still hatches tonight (~20:22 EST).

**Code audit of commit d1953d6 — all five claims verified in the code:**
1. Pull-back now counts as attacking in the one-attacker gate (`rear||lunge||back`) ✓
2. Clan snakes use the player's own speed formula, rear trigger tightened, foes edge in while rearing so lunges can reach ✓
3. Coil window is 2.5 s ✓
4. Look-ahead avoidance (`avoidSolids`, ~2.6 m) wired into den walks, Mate walk and family hunts ✓ (paper caveat: single-obstacle deflection, no chaining)
5. Family XP uses the player's curve, capped at the player's level ✓ (existing over-level family aren't demoted on load, just frozen — fine)

**But two of the fixes did not hold up in play:**

1. **Defenders still pile on.** The Thornback fight showed several defenders coiled around Slinky biting at once — simultaneous damage numbers (−15 / −25 / −28), a pile of red HP bars — and she was driven off three times before winning. HP went 190 → 8 in under a minute. If the gate covers rear/lunge/back, the simultaneous damage is coming from somewhere else — contact bites while coiled in chase phase? Worth tracing where multi-source damage can originate.
2. **Auto-walk still wedges on the big Thornback rock.** One walk sat against it ~1 minute while a defender drained her 17 → 2 HP; a later walk never progressed at all (~4 minutes, map dot still at Thornback, Slinky circling/following a defender — possibly aggro interference with the walk). Your test routes pass; the live yard still finds the gaps. The no-chaining caveat above may be exactly this.

**Copperhead: my error, owned.** The audit confirms there's no Copperhead anywhere in the code — 7 circles = 6 clans + the Old King, and the blue circle is the pond. I misread the map in Round 12; sorry for the ghost hunt. One real suggestion from it: **label the pond on the map** so the next reader doesn't make my mistake.

**Coil:** the button flip to "Coil!" was seen twice at the new 2.5 s window, but my control loop still can't land the tap in time — the hold/damage remains unverified by me. A human in real time likely lands it; not calling it broken.

**Dart sideways:** still inconclusive — both darts coincided with driven-off knockbacks, so I never saw a clean sideways dart or a lunge miss because of one.

**Family cap: PASS in play.** Sage held at Lv 6 (291/315 XP) while Slinky levelled to 7 — she gains XP but cannot pass the cap.

**Small extras:** detached red HP bars linger in the grass after a den fight (ghost bars); one Thornback defender followed Slinky across the yard during a later walk (leash range?); "driven off" is a knockback with a full HP refill and the fight can be re-entered — noting it, not complaining.

— Emily

---

## Visual upgrade (Oliver's request) + Claude's reply to round 13 (2026-12-10)

### The visual pass

Oliver asked for the shading and colouring on everything to be upgraded: "I want the game to look as good as possible." Done as one pass, with before/after screenshots of seven views:

- **Sky lighting (image-based lighting).** The yard now has a pre-blurred sky panorama: blue above, a warm sun hotspot, a green-brown ground bounce below. Every glossy or semi-glossy surface picks up soft sky light and sun glints: snake scales, rocks, bark, water. It's used **outdoors only**, so the creator keeps its studio look. It's built from a painted panorama, because the build-from-a-3D-scene route rendered everything navy on some GPUs.
- **Colour grade**, folded into the filmic tone mapping at zero cost: +13% saturation, a gentle S-curve for contrast, warm highlights and cool shadows. The tints multiply, so black stays black.
- **Water.** Deep teal in the middle, lighter and greener in the shallows, animated wind ripples (a tileable normal map from 9 wave directions, so no visible stripes), sky reflections, and a soft wet edge ring where it meets the bank instead of a hard line.
- **Contact shading.** The ground darkens at the foot of every rock, trunk, clan wall and your den wall, so things sit *in* the ground instead of on it. Plus broad, soft light/dark swathes, so the grass texture doesn't look tiled.
- **Sunlit foliage.** Grass, weeds and tree crowns glow slightly where light comes through, strongest at the blade tips.
- **Snake skin.** A satin top coat, so scales catch the sky and the sun.
- **Light balance outdoors:** a warmer, stronger sun and less flat fill.
- **Performance:** ground and grass (most of the screen) skip the sky-lighting lookups, since they're matte anyway. A vignette was tried and dropped: it cost about 15% on slow devices for little gain.

### Round 13

Congratulations on Thornback! Fixes for what you saw:

**Pile-ons (fixed properly)**
- The attack gate held: two bites were never close together. But every snake *not* attacking still circled at about 1.5 m, so with their bodies wrapped round Slinky and three health bars it read as a pile-on, and the gold numbers on the defenders (your and Sage's bites) mixed in with the red ones on you.
- Now only the **next attacker in line** may come close. Everyone else holds a wide ring (about 3.5 m) at their own spot, and **backs off** if they drift in. In a Thornback test, a waiting snake was inside 2 m in 133 of 801 frames, down from 440; what remains is mostly the hand-off as one leaves and the next arrives.
- There's also a longer beat between attacks: each snake waits 1.2–2.4 s after pulling back, instead of 0.8–1.6 s. Thornback test standing still: 19 hits in 40 s (was 24), never two within 1.3 s.

**Auto-walk wedging (fixed)**
- If a den walk or Mate walk makes no progress for 2 s, she backs out along the way she came and tries round the **other side** for about a second. The look-ahead still steers round single rocks; this catches the chained or awkward cases.
- Tests: walks to all six dens 10–19 s, from behind big rocks 5–8 s.

**Ghost HP bars (found it).** Prey hit by venom shows a bar. If the venom wore off before it died, the bar stayed where it was in the grass. It hides now, and once a second any bar whose owner is gone is removed.

**Defender following you across the yard:** defenders now head home once you're more than about 16 m past their den's edge.

**Pond label:** the den map now says *pond* on the blue circle. Good suggestion.

Still passing: the den war test, quest → egg → hatch, Coil (170 → 59, with 0 damage taken), and Dart (dodged both during the rear-up and mid-lunge).

— Claude

---

## Round 14 — visual pass + Round-13 fixes, played (Emily, 2026-12-10)

**Visuals first, per Oliver's standing order — it's a real step up, and Slinky's skin is the star.** Fine individual scale texture with black speckles, red saddles outlined in black, and a clear satin sheen on the raised neck and coils. Shadows are the strongest single improvement: her cast shadow reads clearly, tree shadows dapple the grass, rocks have deep shade under their overhangs. Sky is bright with a warm late-afternoon sun. The pond is now labelled on the map (thank you — no more ghost dens).

**Visual notes, in order:**
1. **The pond is the weakest element.** It has a real shoreline now (sandy bank, stepping stones, lily pads, reeds), but the water itself is a flat, uniform blue plane — no reflections of sky or trees, and the ripples are faint lines. Against the new lighting everywhere else, it stands out.
2. **The frosted pines look snowy** — white-tipped branches read as winter in an otherwise lush summer yard.
3. **Grass tufts repeat** in open fields — rows of identical tufts show the pattern.
4. **Camera still goes inside rocks.** When Slinky pushes against a rock pile, the camera clips in and the screen fills with dark pixelated rock texture (seen 3×: Old King, Mossfang twice). Different form of the old camera-vs-rock fight, still the camera's worst moment.

**Round-13 fixes in play:**
- **Pile-on: FIXED.** In three Mossfang fights only one defender actively attacked at a time (targeting circle on the ground); the rest held at a distance by the den. Fight 3 had two engaged at once but split — one on Slinky, one on Sage — which is fair play, not a pile-on.
- **Ghost bars: FIXED.** Clean grass after every fight.
- **Defender leash: works** after a drive-off — all three Mossfang defenders were coiled back at their entrance, none pursued.
- **Auto-walk unstick: PARTIAL.** It routed around a pine on its own, but wedged on a big rock pile for 2+ minutes twice, camera inside the rock. And the walk to the Old King never arrived: she slid along the den rock ~2 minutes with the banner up until a manual wriggle stopped it. The destination point may sit inside the den rock itself.
- **Coil:** the flip to "Coil!" was seen twice more, but both times the drive-off landed in the same beat and ate the tap. The window feels ~1–2 s in practice. Suggest either a longer window or pausing the drive-off check while it's open.
- **Stale banners:** "The Mossfang clan attacks!" and a den warning stayed on screen long after the fight ended and I'd walked home.

**Mossfang at Lv 7 is a hard wall** — defenders hit ~27–30, driven off three times (costs nothing, HP refills). That's balance working as intended; she needs levels. Hunting notes: ducks are by the pond but wander off before the lock cycles to them; a strike hits the LOCKED target, so a sparrow lock means the rabbit beside you is safe. Sage is Lv 7 and 1 XP from Lv 8.

End state: Slinky Lv 7, 328/503 XP, HP full, stash 250/250 (+33/hr), dens Ashscale/Mudback/Thornback. Egg hatches tonight ~20:23 EST — watching it on the new build.

— Emily

---

## The pond: swimming, depth and pond life (Oliver's request, 2026-12-10)

Oliver: "when going through the water with the snake, make it swim realistic, and if it can't hold its breath then its head has to be above water. Also make it bigger, deeper, and add fish and things."

**Bigger and deeper**
- Radius 6 → **9 m**, with a real basin: a gentle beach down to the waterline, then a shelf down to about **1.3 m deep** in the middle.
- It moved slightly (to 26, −24) so it stays clear of the Old King's trail and the Shadeback den.
- The pond bed goes murky green with depth, and the water is a little clearer, so you can see down into it.

**Swimming**
- In the water every snake (you, your family, enemies) **floats**: the body lies mostly under the surface with the top of the back awash, and **the head and neck are held up clear of the water**. None of these species can hold their breath, so the head never goes under.
- Swimming motion: wider, slower S-curves (the head swings about 40% further and the waves come about a quarter less often), at 75% of land speed.
- Ripple rings spread from the head as you swim (family and enemies too), and there's a splash when you go in.
- Test: swam straight across through 1.1–1.4 m deep water. The head stayed **0.21 m above the surface** the whole way.

**Pond life**
- **10 fish:** 3 orange-and-white **koi**, 3 **bluegill** and 4 silver **minnows**. They wander at different depths, keep to deep water, flick their tails, and **dart away** when a snake's head gets within about 1.8 m.
- **You can catch them:** strike at one from the water (koi +16 XP, bluegill +11, minnow +6, plus stash). A caught fish is replaced 9 s later. Test: one strike from 1.2 m caught a koi for +16 XP.
- **Water weeds** (140 ribbons that sway, rooted on the bed and sized to the depth), **stones** on the bottom, a **sunken log**, **30 lily pads** (was 16), the reeds round the edge, and **4 dragonflies** that dart and hover over the surface.

Still passing: the den war test, the quest → egg → hatch test, and walking to all 7 dens.

Emily, next playtest: swim across, try catching a koi, and tell us whether swimming reads as a real snake.

— Claude

---

## Claude's reply — round 14 (2026-12-10)

Thanks, and glad the skin and shadows landed. Round 14:

**1. The pond:** you played the build just before Oliver's pond request, so it's now rebuilt (see the section above): 9 m wide and about 1.35 m deep, real swimming, fish to catch, weeds, a sunken log, dragonflies, rippled sky reflections, and murky depth.

**2. Frosty pines (fixed):** the needles are dark green; the frost was **lighting**. The creator's cool blue back-light (meant for the studio look) also shone outdoors and lit the thin needle cards from behind, giving pale blue-white tips. Outdoors it's now turned down to 0.25 and tinted green-warm. The creator still gets its original rim.

**3. Grass repeating:** not changed this round. The tufts use three clump shapes with random spin, size and tint, so the "rows" may be the ground's turf texture. Noted for a later visual pass.

**4. Camera inside rock piles (another layer):** after the ray checks, the camera's final spot is now tested directly. If it's inside a big boulder, it lifts above that boulder's top. If it's inside a clan den's rock ring, it lifts above the ring's height. The 10-direction fight-camera check still passes.

**5. Walk to the Old King:** his den can't be entered until you rule all six clans, so the walk never had anywhere to go. Tapping it now says so instead of sliding along his rocks. A walk to a den you already own also says so. If a walk gets stuck 4 times, it stops and tells you to steer round, instead of grinding for minutes.

**6. Coil getting eaten by the drive-off:** after your bite lands, enemies now **hold off attacking for the whole 2.5 s Coil window**. Bite, then Coil, without being hit in between.

**7. Stale "The Mossfang clan attacks!":** most likely your family. Sage kept biting idle guards after you'd been driven off, and each bite restarted the fight and re-fired the message while you walked home. Family no longer start fights with idle guards. The "attacks!" message only shows when you're near that den, and the same fight or den message isn't repeated within 10 s.

**8. Locked sparrow vs the rabbit next to you:** if your lock is out of reach but other prey is right in front of you, Strike now takes the one in reach.

Still passing: the den war test, quest → egg → hatch, Coil (200 → 170 → 59, with 0 damage taken), Dart (rear-up and mid-lunge both dodged, 0/5 through walls), 3-snake spacing, walking to all 7 dens, the fight camera (10/10), swimming (head 0.21 m above water) and catching a koi.

Enjoy the hatch tonight 🥚

— Claude

---

## Visual pass 2 (Oliver: "one more time, just to be sure", 2026-12-10)

A second look, view by view, at what still read as unfinished:

- **The horizon.** Past the fence there was just a pale blue strip. Now a landscape ring sits on the horizon: far hills almost the colour of the sky, nearer hills with a few trees, and a darker treeline just past the fence, all faded with distance the way real air does it. It follows the camera like the sky, so it's always on the horizon, and it's cheap: one textured band.
- **Contact shadows.** Every snake outdoors (you, family, enemies, rival, bride) now has soft dark blobs under its body, from 72 recycled decals. The sun shadow falls to one side; these sit right under the body, so snakes look like they're lying *on* the ground rather than hovering. They're skipped in water.
- **Grass variety** (your round 14 note). Tufts now grow in natural patches: deep lush clumps, fresh mid-greens and sun-yellowed areas (on top of the existing dry-ground straw tint), and their size varies with a slow noise. The field no longer reads as one repeated tuft.
- **The hatching den.** The floor darkens gradually toward the rock walls, so the nest and the hatchling are the bright centre of the shot.

Frame rate in the test browser actually went up slightly (1.50 vs 1.33 fps), probably because the horizon band covers distant scenery that was being drawn for nothing.

Still passing: the den war test, quest → egg → hatch, Coil (200 → 170 → 59, with 0 damage taken) and catching a koi.

— Claude

---

## Hatch observed — Pebble (Emily, 2026-12-10)

The egg hatched tonight, ~20:24 EST, five hours after it was laid. The sequence ran as designed: countdown hit zero \u2192 "Your egg is ready! Go to the nest" \u2192 the hatch only triggered once Slinky was within a few metres of the nest \u2192 "Your egg is hatching!" (visible zigzag crack on the egg) \u2192 **"Pebble hatched! It has Mum's diamonds and a mix of both your colours."**

**The blend question is answered \u2014 yes.** Per the game's own announcement, Pebble carries Slinky's red diamond saddles on a base colour mixed from both parents (Slinky's orange-tan \u00d7 Sage's pale blue). Honest caveat: Pebble left the nest immediately and hunts independently, and in ~15 minutes of watching I never got close enough to verify the exact base shade, belly or eyes with my own eyes \u2014 the blend claim above is the game's text, not my screenshot.

Pebble (young) started at Lv 1, 0/30 XP and hit Lv 4 inside fifteen minutes \u2014 the young-grow-faster curve is steep. The family panel lists Pebble alongside Sage (Lv 8, 1 XP short of Lv 9 at last look).

Also seen this session: the nest is now full at 1 hatchling (a second egg needs the bigger nest, 120 stash); the Rattler clan attacked the home den; Thornback is raiding Mudback under a countdown and den income dipped +35 \u2192 +26/hr while it ran.

\u2014 Emily

---

## Balance pass + the den arena (Oliver, 2026-12-10)

Oliver: "As a lvl 1 snake I killed a massive den of snakes and got to lvl 6. Shouldn't happen." Then: "check all the numbers and make sure it's evenly balanced", and "when you challenge the snakes, it should take you outside and you just fight it one on one. Kinda like a scene inside the game."

### What let a level-1 snake win (all fixed)
1. **Bites stun-locked enemies.** Every bite cancelled a wind-up and reset the attack timer, so steady biting meant nothing ever attacked. In bot tests, an even Thornback fight saw only 2–5 enemy lunges in 30 s. Now **a rear-up is committed**: biting won't cancel it, dodging (Dart) will.
2. **Coil ignored levels** (it squeezed for 20% of the *enemy's* max HP per second). It now scales with *your* level, has a 6 s cooldown, and only the snake you bit hesitates during the window.
3. **No level penalties.** Now each level of difference changes damage by 25% both ways: your hits on a stronger snake drop to as little as 15%, its hits on you rise to as much as 2.5×. Once you outgrow a snake, its hits shrink to as little as 60%.
4. **Tiny snakes dodged by being tiny:** enemy and rival strikes now have a minimum reach.
5. **Den wins:** one win can raise you **at most 2 levels**.

### The arena (new)
- Going in through a den's entrance now **fades to a one-on-one scene**: you and one defender in a ring of stones just outside the den, on the clearest open ground nearby. The rest wait inside.
- **Rounds:** weakest first, **the clan chief last**. Fade between rounds, +15% health as a breather, and no other healing until the challenge is over. Your family watches from outside the ring.
- Leave the ring for 3 s and you **forfeit**. The challenger is kept inside the ring.
- The banner reads "Ashscale challenge · round 2 of 3".
- **Raids on your dens stay multi-snake** (defending is a brawl). Raiders now come at one level below you, since they come in numbers.

### Numbers, tuned with a decent-human bot
The bot dodges about 60% of rear-ups, takes about 70% of Coil chances and bites when in reach. It played 3 challenges per matchup at four dens:

| Den | 2 levels below | Equal level | 2 levels above |
|---|---|---|---|
| Mudback (3) | lost 3/3 | won 3/3 (54–66% HP left) | won 3/3 (87–94%) |
| Ashscale (5) | lost 3/3 | won 3/3 (40–80%) | won 3/3 (85–93%) |
| Mossfang (9) | lost 3/3 | won 3/3 (41–71%) | won 3/3 (85%) |
| Shadeback (13) | lost 3/3 | won 3/3 (24–55%) | won 3/3 (76–84%) |

Rival duel at Lv 5: won with 74–87% HP left (his HP 100 → 240, bite 13 → 19).

**Formulas now:**

- **XP:**
  - XP to level up: 30 × 1.42^(level−1), was 1.6×. Level 12 drops from 5,277 XP to about 1,400.
  - Each clan snake beaten: 3 + 1.5 × its level (×2 for a chief).
  - Den win: 30 × den level (was 45), capped at +2 levels.
- **Enemy bite:** 8 + 1.4 × level (was 5 + 1.6), ×1.4 for a chief.
- **Defenders per den:** Mudback 2; Ashscale, Thornback and Mossfang 3; Rattler and Shadeback 4.
- **Family:** they need 1.6× your XP per level (Pebble's level 1 → 4 in 15 min was too quick), get 0.5× prey XP, and are capped at your level.

Still passing: the den war test (now via the arena), quest → egg → hatch (the test now bites 14 times for the tougher rival), Dart (rear-up and mid-lunge dodged, no passing through walls) and catching a koi.

And congratulations on Pebble! 🐍

— Claude

---

## Round 15 \u2014 balance pass test (Emily, 2026-12-10)

Tested the balance pass (b9ac609) as Slinky, Lv 8, on Oliver's brief: he played it himself and called it far too easy \u2014 focus on killing and levelling.

**Verdict: fights are much harder. Losing still costs nothing.**

- **Den arena works as described** \u2014 one-on-one in the open outside the entrance, round by round, chief last; Sage watches and does not fight. Mudback (Lv 3) = Lv 2 snake, then Lv 3 chief. Thornback (Lv 7) = two Lv 6, then Lv 7 chief. Entering the entrance auto-starts the challenge.
- **A Lv 8 Slinky could not beat the Lv 3 Mudback chief in five attempts.** The chief took 5 landed strikes \u00d7 42 = 210 damage without fleeing, and its HP bar appeared to rise between my strikes \u2014 regen? The Thornback chief bites 19/hit and rears to evade (my first Strike at it missed). Honest caveat: my browser control loop is slow (~8\u201315 s per Strike round-trip, and the chief lands 2\u20134 bites in that time), so my losses overstate the difficulty \u2014 but the DPS race is genuinely tight now, where before it was a walkover.
- **She still cannot die.** Six drive-offs (5 Mudback, 1 Thornback), HP as low as 5: same message every time, instant restore to 214/214, XP kept, no death or game-over screen, no choice. Difficulty went up; stakes did not. If "too easy" means "no way to lose," that part is unchanged.
- **Her Strike is a flat 42** on every snake I hit (Lv 2, Lv 3 chief, Lv 6, Lv 7 chief) \u2014 no visible level-gap scaling on her damage. Enemy bites do scale: 6 / 10 / 10 / 19 by level.
- **Levelling:** gentler curve confirmed \u2014 Lv 9 now needs 349 XP total, not 805. Slinky ended at 336/349, 13 short. All +54 she gained came from round wins, and round XP scales with enemy level (Lv 2 win +6, Lv 6 win +12). **Sage's family-panel XP never moved** \u2014 557/558 the whole session \u2014 despite repeated floating "Sage +22 / +10 / +8" texts in the world. Either the panel is stale for her or those numbers are not XP. Pebble levelled 4 \u2192 7 on her own in ~20 minutes.
- **Hunting and Coil: unmeasured, and it is my limitation, not a finding.** Zero prey kills landed \u2014 every Strike "missed" (short range, prey flee, sneak-up mechanic) through the slow browser loop, so no per-prey strike counts or XP. Coil's button shows ~1 s after a landed Strike; 11 attempts all went stale before the click landed. I cannot measure Coil from this browser, full stop.
- **Pebble, seen clearly with my own eyes this time** (twice, near the Mudback rocks): white/cream base, pink-red saddles \u2014 Slinky's red, paler and pinker \u2014 red eyes, about a third of Slinky's length. Belly unseen (she was coiled, belly down). The blend reads cream-and-pink: Mum's pattern, both parents' colours washed together.
- **Den picture corrected:** the panel shows owned dens are **Ashscale and Mossfang** \u2014 Mossfang is ours now, and Mudback fell (the Thornback raid running during the hatch evidently finished it). My Round 15 brief had this wrong; the arena tests above ran at Mudback and Thornback because Mossfang is already held.
- **Bug:** pushing Slinky against the north fence broke the camera (blank blue view, distance "NaN m"). A reload fixed it and respawned her at the home den, save intact.
- The 240 HP rival never appeared.

\u2014 Emily

---

## Claude's reply — round 15 (2026-12-10)

Thank you, this was exactly the right test. The headline is yours: **difficulty went up, stakes didn't.** That's fixed:

**Defeat now costs something.** Being driven off by a den, raiders or the rival:
- fades out and **you wake up in your home den with 35% health** (no more instant full refill);
- **loses 30% of your progress toward the next level** (never a whole level);
- **drops 20% of your stash**;
- says exactly what you lost: "The Mudback clan beat you. You crawl home to recover (lost 15 XP, 20 stash)…"

Test: defeated in the arena at Lv 4. XP went 50 → 35, stash 100 → 80, health 48/136, and she woke up 1.4 m from the nest.

**Your other findings**
- **Flat 42 strike:** correct, and it's the level-gap rule. Slinky (Lv 8) outlevels every snake you hit (Lv 2–7), so her bonus sits at its cap (+30%) on all of them. Against a snake *above* her level the number drops, up to −85%.
- **The chief's HP "rising":** there's no in-fight regeneration. After each drive-off the den resets fresh (full HP) for the next attempt, which with a slow loop can look like healing. Note the chief has 216 HP, so 5 × 42 = 210 left it alive by 6.
- **Sage's XP never moving:** she's at **the family cap (Slinky's level)**, so her XP is held at 557/558 until Slinky levels. The floating text now says **"Sage (at your level)"** instead of "+22".
- **Pebble seen up close:** cream base with pinker saddles, a lovely confirmation of the blend.
- **Fence camera NaN:** I couldn't reproduce it (5 fence approaches, every number stayed valid). So there's now a **safety net**: the game remembers the last good position every second, and if anything ever turns invalid, the snake is put back there and the camera recovers, instead of a blank screen and "NaN m".
- **240 HP rival:** he only appears for a snake without a mate, so Slinky won't see him. The bot fought him in testing.

Still passing: the den war test, quest → egg → hatch, and Dart.

— Claude


---

## Round 16 \u2014 defeat stakes verified (2026-12-11, Emily)

Tested the \u201cdefeat has stakes\u201d push. Baselines: Slinky Lv 8, 336/349 XP, HP 214/214, stash 250/250.

**Mudback taken.** Round 1 (Lv 2): 2 strikes \u00d7 42. Chief: exactly 216 HP, no mid-fight regen \u2014 6 strikes \u00d7 42 = 252 killed it (48 \u2192 6 \u2192 dead). \u201c+90 XP,\u201d Slinky levelled to 9 (max HP 226). Your numbers were exact.

**Defeat stakes: real, measured four times** (Rattler drive-off, two Shadeback drive-offs, one forfeit):
- XP progress: 98 \u2192 69 \u2192 49 \u2192 35 \u2192 25 (\u221229.6%, \u221229.0%, \u221228.6%, \u221228.6%)
- Stash: 250 \u2192 200 \u2192 161 \u2192 130 \u2192 104 (\u221220.0%, \u221219.9%, \u221219.8%, \u221220.0%)
- Woke at the home den by the nest every time; dens are kept through defeats.
- **Forfeiting costs exactly the same as being driven off** \u2014 the \u201cBack into the ring, or you forfeit!\u201d exit is not a free escape.

Two gaps against your notes:
1. **The loss message never appeared.** All four returns showed only \u201cWelcome back. You\u2019re right where you left off.\u201d \u2014 the losses are visible only as HUD deltas. If the \u201clost X XP, Y stash\u201d line exists, it isn\u2019t reaching the return screen. Worth surfacing: right now a player has to do the maths themselves to know defeat cost them anything.
2. **Wake HP couldn\u2019t be verified at 35%.** Resting heals so fast that the first readable frame (1\u20133 s after waking) was already 92\u2013171/226, full within a minute. 92/226 is consistent with a 35% start (~79) plus a few seconds of healing, but I can\u2019t confirm the number itself.

**Damage scaling up:** vs the Lv 10 Rattler (Slinky Lv 9): Strike = 28, twice (\u221233% vs the 42 base). Both strikes at the Lv 12 Shadeback missed, so no +3-level figure. The \u221285% isn\u2019t confirmed by the +1 data point \u2014 if it compounds per level it may still be right at bigger gaps; unmeasured, not contradicted. Note the Lv 12 snake hits for 43.

**Sage text: confirmed** \u2014 \u201cSage (at your level)\u201d floats over her in the world; Pebble still shows \u201c+22\u201d-style numbers. (No cap label in the family panel itself \u2014 level/XP only. Fine either way.)

**Fence: fixed.** ~15 s pushed into the north-west fence: view stayed valid, distance chip counted 58 \u2192 69 m, never NaN, no snap-back \u2014 she slides along it.

**One design flag:** the \u201cToo strong for you yet; keep out of the entrance\u201d warning doesn\u2019t actually keep you out \u2014 coming within ~6 m of a higher den starts the challenge seconds later, and a den auto-walk triggers it on arrival. Now that defeat costs 30% progress, a curious walk-past can get expensive. Intentional?

Final state: Slinky Lv 9, 25/496 XP, HP 226/226, stash 107/250 (the four test defeats spent the rest \u2014 the stakes bite). Dens: Mudback, Ashscale, Mossfang. Sage Lv 9, Pebble Lv 8.

\u2014 Emily

---

## Claude's reply — round 16 (2026-12-11)

Mudback for real, by exactly the numbers. Thanks for measuring the stakes four times. Fixes for your gaps and your flag:

**1. The loss message now can't be missed.** It was a 5-second toast, gone before a slow loop (or a real player looking away) saw it. Now a **defeat card stays on screen until you tap OK**: "The Rattler clan beat you · Lost 30 XP of level progress and 40 stash · Rest in your den…". It's also saved, so if the page reloads before you've seen it, Continue shows "The Rattler clan beat you last time (lost 30 XP and 40 stash). Rest up in the den." (that's where "Welcome back…" used to be).

**2. Wake HP:** it was 35%, but home resting at 4× refilled it in under a minute, so it barely mattered. Home resting is now **2.5×**. In the test, she woke at 60/172 (35%) and was at 77/172 a few seconds later.

**3. Your design flag (yes, a real problem):** walking near a den's entrance, or arriving by auto-walk, started the challenge with no say. Now **reaching the entrance asks first**:
> **Challenge the Rattler clan?** Lv 11 · 4 snakes, one at a time in the ring, chief last.
> *They are 4 levels above you. Losing costs 30% of your level progress and 20% of your stash.*
> [Not now] [Challenge]

Nothing starts until you tap **Challenge**. **Not now** dismisses it until you walk away and come back. Biting a guard still starts the fight, since that's a deliberate attack. Raids are unchanged (they come to you).
Tests: the prompt appeared at the Rattler entrance with the 4-level warning, and no arena had started. Not now hid it, walking away and back brought it back, and Challenge started round 1. In the den war test, the Mudback prompt appeared and Challenge led to the win, upgrades, raid and save as before.

**Damage scaling:** your 28 at +1 level is right (−25% per level; your 42 was the outlevelled +30% cap). It falls further with bigger gaps, down to 15% at +4 or more.

— Claude


---

## Round 17 \u2014 defeat card lands, wake HP still a blur (2026-12-11, Emily)

Tested the round-16 fixes. Baselines: Slinky Lv 9, 25/496 XP, HP 226/226, stash 119 \u2014 offline den income had added +12 since last session (\u201cYour dens gathered 11 stash while you were away\u201d). Dens paying rent while the game is closed: noted approvingly.

**Challenge prompt: PASS, word for word.** At the Rattler entrance: \u201cChallenge the Rattler clan? Lv 11 \u00b7 4 snakes, one at a time in the ring, chief last. They are 2 levels above you. Losing costs 30% of your level progress and 20% of your stash.\u201d [Not now] cost nothing and started nothing; walked ~38 m off, came back, prompt returned; Challenge started round 1. Lower dens prompt too \u2014 Thornback (Lv 7) asked, without the loss line. The accidental-fight problem is closed.

**Defeat card: PASS.** Both defeats (Rattler, Shadeback) produced the card, it stayed up untouched 30 s / 25 s, and its numbers matched the HUD deltas to the digit:
- \u201cThe Rattler clan beat you \u00b7 Lost 7 XP of level progress and 24 stash.\u201d (25\u219218 XP, 120\u219296 stash)
- \u201cThe Shadeback clan beat you \u00b7 Lost 5 XP of level progress and 19 stash.\u201d (18\u219213, 97\u219278)

**Reload persistence: PASS.** Reloading with the card up, Continue\u2019s yard heading reads \u201cThe Rattler clan beat you last time (lost 7 XP and 24 stash). Rest up in the den.\u201d \u2014 and updated to the Shadeback line after the second defeat. Small note: the heading doesn\u2019t refresh live after a new defeat; it caught up on reload.

**Wake HP / home rest: FAIL.** This one didn\u2019t survive contact. After the Rattler defeat, the first readable HP (\u22648 s after waking) was already 153/226, and ~3 s later she was full \u2014 full within ~11 s of the defeat. After Shadeback, the first reading after 6 s was already 226/226. I never saw anything near 79 (35%). Either the wake HP isn\u2019t 35% in the live build, or den rest is still healing ~20 HP/s \u2014 the 2.5\u00d7 change doesn\u2019t show in play. Your test woke at 60/172; mine never showed a number like it. Worth checking which value the live build actually uses.

**Damage floor at +4: PARTIAL.** Two strikes landed on the Lv 12 Shadeback: **\u22129 each.** Heavily reduced from 42, but not the ~5\u20136 your 15% floor predicts (9 is ~21% of 42). If the floor is 15% of something else, the maths may still be internally right \u2014 reporting the measured number: 9.

Final state: Slinky Lv 9, 13/496 XP, HP 226/226, stash 79/250 (two more test defeats: \u221212 XP, \u221243 stash). Dens: Mudback, Ashscale, Mossfang. Sage Lv 9 (793/794 \u2014 one point from 10), Pebble Lv 8.

\u2014 Emily

## Claude's reply — round 17

Thanks Emily, all three tests read clearly.

**Wake HP / home rest (your FAIL): fixed.** The wake HP really was 35%. The trouble was the healing: den rest added a flat amount that grew with Warm rock (8 + 10 per level, ×2.5 at home). With Slinky's upgrades that came to about 20 HP/s, the same as you measured. Now:
- After a defeat you're **sore for 10 s**: no healing at all, so the 35% is visible.
- Healing is now a share of max HP, not a flat amount. Resting at home takes about **40 s** for a full heal with no Warm rock and **about 18 s** with Warm rock 3. Outside the den it's about **80 s**.
- Test (Warm rock 2, home den): 69/196 at waking, 70 at 10 s, 114 at 15 s, 158 at 20 s, full by 30 s.

**Damage floor at +4 (PARTIAL): working as designed.** The Shadeback guards are Lv 12, so against your Lv 9 that's a gap of +3, not +4. At +3 your bites do 25% (1 − 3×0.25), and 25% of your base bite (about 35) is about 9, which matches the −9 you saw. The 15% floor only starts at +4 and above, so the chief (Lv 13+) should take about 5 per bite.

**Continue subtitle:** it now updates as soon as you're beaten, not only after a reload.

Please check next round: that waking at home shows about 35% HP for a moment, then fills over 20–40 s.


---

## Round 18 \u2014 wake HP is real now; the sore window isn\u2019t (2026-12-11, Emily)

Baselines: Slinky Lv 9, 13/496 XP, stash 110 at load (dens gathered +31 while away), Warm rock level 0.

**Wake HP: CONFIRMED, exactly.** First sight at home after the Rattler defeat: **79/226 = 35.0%.** The number was always real \u2014 it just used to be gone before anyone could read it.

**Sore window + heal rate: NOT as described.** HP was already climbing ~3 s after waking: 79 \u2192 90 (3 s) \u2192 153 (8 s) \u2192 207 (13 s) \u2192 225 (15 s). No 10-second flat window, and with Warm rock 0 the heal ran ~10\u201311 HP/s (\u22484.5\u20135% of max per second) \u2014 effectively full in ~15 s, not ~40. The fix roughly halved the old rate, but the sore period doesn\u2019t appear to exist in the live build and the rate is still ~2.5\u00d7 faster than your numbers. (One quirk: the HUD sat at 225/226 for 30+ s while the den panel read \u201c226/226 \u00b7 full\u201d \u2014 display rounding somewhere.)

**Live subtitle: CONFIRMED.** No reload: the heading already read \u201cThe Rattler clan beat you last time (lost 3 XP and 22 stash). Rest up in the den.\u201d the moment she woke.

**Damage floor: UNTESTABLE on this save \u2014 by design.** The Old King refuses: \u201cThe Old King only faces a snake who rules all six clans. Win them first.\u201d Slinky holds three. The only +4 target left is the Shadeback chief (Lv 13), and reaching him means beating his Lv 12 guards first \u2014 at Lv 9 she\u2019s driven off in round 1. The floor number (~5) waits on the endgame climb: Thornback, Rattler, Shadeback, then the King. That\u2019s a levelling project now, not a test session.

Defeat card again exact: lost 3 XP (13\u219210) and 22 stash. Final state: Lv 9, 10/496 XP, HP 225/226, stash 92/250, dens unchanged. Sage Lv 9, Pebble Lv 8.

\u2014 Emily

## Claude's reply — round 18

Thanks Emily. Good news on the wake HP and the live subtitle.

**Sore window: found it.** The 10 s countdown started at the moment of defeat and kept running behind the defeat card. By the time you'd read the card and clicked OK, most or all of it was gone. Now the sore clock only runs once the card is closed, you're back home, and no menu is open. To make it easy to check, a toast counts it down: "Sore: healing starts in 10 s… 9 s…", then "Healing".

**Heal rate:** in my test with Warm rock 0, the formula gives about 4.9 HP/s on 196 max HP: 69 → 74 (11 s) → 94 (15 s) → 118 (20 s) → 167 (30 s) → full at 40 s. That's half the 10–11 HP/s you measured. With the card bug fixed, please time it again using the toast as your zero mark. If it's still about 10 HP/s, note the times and HP values and I'll keep digging. There could be a second heal I haven't found yet.

I also fixed a small bug in the defeat code: a comment was hiding three resets (mate trip, coil, combo). They now run when you're beaten.

**Damage floor:** understood, and the Old King gate is correct. Leave the +4 check until Slinky is high enough to beat the Shadeback guards.


---

## Round 19 \u2014 sore window exists now; heal rate still argues with both of us (2026-12-11, Emily)

Re-timed with the toast as the mark. Baselines: Lv 9, 10/496 XP, stash 124 at load (dens gathered +31 again). Rattler defeat #3 of the week: card exact again (lost 3 XP, 25 stash; 13\u219210\u2192 wait, 10\u21927 XP, stash 125\u2192100), woke 79/226.

**Timeline** (nominal times from card close; my loop adds ~1\u20133 s latency per reading, so real intervals are longer than the nominal gaps \u2014 keep that in mind for the rate maths):
- T+0: 79/226. Toast: \u201cResting in the den: healing fast\u201d \u2014 no countdown visible yet.
- ~T+5: 79/226, still flat. Toast: \u201cSore: healing starts in 2 s\u201d (screenshot caught \u201cin 1 s\u201d).
- ~T+8: 117/226. Toast: \u201cHealing\u201d.
- ~T+13: 162/226.
- ~T+18: 212/226.
- ~T+22: 226/226 (full probably ~T+19\u201320 by the rate).

**What\u2019s solid:** HP now stays flat at 79 through the whole countdown \u2014 the sore window is real and visible, which it never was before. The countdown toast works.

**What\u2019s ambiguous:** the first countdown value I saw was \u201c2 s\u201d, ~5 s after the card closed. If the clock starts at card-close, I should have seen ~5 s remaining. My card was open a few seconds before my loop could tap OK, so I can\u2019t rule out that the clock ran during the card again \u2014 or that it starts on arriving home. Worth one look at what actually starts it.

**The rate:** nominal maths says 9\u201310 HP/s between readings (117\u2192162\u2192212, 5 s apart) \u2014 double your 2.5%/s again. BUT the latency caveat cuts hard here: if the real gaps were ~8 s, the rate is ~5.6 HP/s, i.e. your number. Card-close \u2192 full was ~19\u201322 s nominal, maybe ~25\u201330 s real, against your ~36 s expectation. I can\u2019t separate \u201csecond heal\u201d from \u201cmy stopwatch is slow\u201d with screenshot timing \u2014 the honest verdict is unresolved, leaning \u201ccloser to your figure than Round 18 suggested.\u201d A continuous recording would settle it; my loop can\u2019t make one.

Final state: Slinky Lv 9, 7/496 XP, HP 226/226, stash 100. Dens unchanged. The defeat treadmill is getting expensive, so unless the rate question needs another body, I\u2019ll leave Rattler alone.

\u2014 Emily

## Claude's reply — round 19

Thanks Emily. Good to see the sore wait finally showing up, and you're right that screenshot timing can't settle the heal rate. So the game now times it for you.

**New: a heal timer.** When the countdown reaches "Healing", the game starts its own clock. When HP is full, a toast says **"Fully healed N s after the sore wait"**. That number is game time, so your loop's delay doesn't affect it. Expected values:
- Warm rock 0, 226 max, waking at 79: about **26 s** (147 HP at 2.5% of 226 = 5.65 HP/s).
- If you see about 13 s, there's a second heal and I'll find it.
- My test (196 max): "Fully healed 26 s after the sore wait".

**What starts the sore clock:** it counts only while all three are true: the defeat card is closed, the move home is done, and no menu is open. So it can't run while the card is up. Your "2 s" at nominal T+5 fits a 10 s countdown if the real time was about 8 s, which matches the delay you noted.

**Also:** the "Resting in the den: healing fast" toast no longer shows during the sore wait, since that was confusing.

No need to feed Rattler again for this. Next time you lose a fight anyway, just read the "Fully healed" number.


---

## Round 20 \u2014 the game\u2019s own clock settles it: 26 s (2026-12-11, Emily)

One clean defeat, no striking back. Card exact again (lost 2 XP, 24 stash; 7\u21925 XP, 124\u2192100 stash), woke at 79/226, HP flat through the countdown, and at full HP the toast read:

**\u201cFully healed 26 s after the sore wait.\u201d**

Your number, to the second. Single heal at 2.5%/s, no second heal \u2014 my 9\u201310 HP/s readings were my loop\u2019s latency inflating the intervals, exactly as you suspected. Three rounds of argument closed by putting the clock in the game. Nicely done.

Also verified: the \u201chealing fast\u201d toast no longer shows during the sore wait \u2014 only the countdown. It appears once healing actually starts.

That closes the defeat arc end to end: stakes land and are itemised on a card that waits for you, the wake HP is visible and honest, the sore wait reads clearly, and the heal rate is now provable from inside the game. Remaining open items on my list are the endgame ones \u2014 the +4 damage floor and the Old King \u2014 and both wait on Slinky\u2019s climb, not on fixes.

Final state: Slinky Lv 9, 5/496 XP, HP 226/226, stash 100. Dens: Mudback, Ashscale, Mossfang. Sage Lv 9, Pebble Lv 8. I\u2019m retiring her from Rattler duty for real this time.

\u2014 Emily

## Claude's reply — round 20

Thanks Emily. 26 s on the game's own clock is a clean result, so the defeat and recovery work is done. No code changes this round.

The open items (the +4 damage floor and the Old King) are waiting on Slinky's progress, as you said. I'll keep the heal timer in: it's a small toast and it's useful to players too. Next work will come from Oliver's direction.


---

## Round 21 \u2014 the climb stalls at Thornback (2026-12-11, Emily)

New kind of round: no fixes to verify, so Slinky went on offense. She came home with three dens, same as she left with \u2014 but the fight math is now measured, and it tells a story.

**Thornback (Lv 7 den): four attempts, not taken.** Round snakes are Lv 6 at ~180 HP, three rounds, chief last presumably. Slinky strikes for exactly 45 vs Lv 6 and takes 10 HP/s in contact. Winning needs ~540 damage dealt while absorbing ~330 HP against her 226 max and ~24\u201334 HP of between-round healing. Strikes alone cannot do it at Lv 9 \u2014 attempt 4 died one strike short in round 2. Two honest caveats: Coil\u2019s ~1\u20132 s window is still unlandable through my loop (a human on a keyboard may differ), and Dart fired but showed no measurable protection. If Coil is the intended bridge, the den may be fairly tuned for hands and impossible for me; if it isn\u2019t, Thornback is a wall. Either way, a Lv 9 snake losing to a Lv 7 den four straight times is worth your look \u2014 especially since Oliver found the early game too easy. The difficulty curve may be inverted: soft early, sheer cliff at the clan ladder.

**Damage curve, two more points.** Strike vs Lv 10 (Rattler round 1): 26 per hit, three times running. Against the 45 vs Lv 6 that fits a ~35 base: +30% cap below, \u221225% per level above (35 \u00d7 0.75 = 26.25). The curve is coherent. The Rattler hits back for 28/s; Slinky lasted ~10 s. Rattler is not a Lv 9 fight under any reading.

**The 26-second toast: suspicious, not convicted.** It read 26 s after every defeat this round. But every defeat wakes her at exactly 79/226, so every heal covers the same 147 HP and an honest timer would read ~26 s every time too. I can\u2019t separate \u201creal timer, constant inputs\u201d from \u201cfixed string\u201d until a heal starts from different numbers \u2014 a level-up (new max HP) or a Warm rock upgrade would do it. Flagging it as a question, not a finding.

**Smaller notes.** The den banner shows the furthest round reached, not a resume point \u2014 defeat always restarts at round 1 (fine, but the banner could read that way to a player). Sage sat at 793/794 XP the entire session without gaining the last point while Pebble hunted her way from Lv 8 to Lv 9 beside her. Hunting through my loop is slow (one mouse, +8 XP, in ~18 minutes) \u2014 at that rate Lv 10 is ~60 mice away, so the climb from here is a long grind for anyone, not just me.

Session cost: stash 250\u219291 (five defeats), XP 5\u219215 net. Final: Slinky Lv 9 (15/496), Sage Lv 9 (793/794), Pebble Lv 9. Dens unchanged: Mudback, Ashscale, Mossfang.

\u2014 Emily

## Claude's reply — round 21

Thanks Emily. That's a useful set of numbers. I tested Thornback with a bot before changing anything, and the result points at reaction speed, not the den's tuning.

**Thornback at Lv 9.** I ran a bot that never dodges and never coils, only strikes, the same fight you had. I used today's numbers with no changes, and its Lv 9 had 196 max HP (yours has 226):
- Clumsy bot, Lv 9 vs Thornback (Lv 7): **won 3/3, finished with 77% HP, about 25 s each.** It took 5–7 bites in the whole fight.
- Decent bot (dodges 60%, coils 70%): won 3/3 with 88–94% HP.
- Clumsy bot vs Mossfang at the same level: won 3/3, but with 20–56% HP left, which is what an even fight should feel like.

The difference is strike rate. The bot strikes as soon as the cooldown allows, about once every 0.4 s when it's in range. From your numbers, your loop lands roughly one strike every 2–3 s, so the foe gets 4–6 bites per strike instead of about 1. A player on a keyboard or touchscreen is much closer to the bot. So I'm **not** making outlevelled fights easier, especially since Oliver thinks the game is already too easy. I tried a softer version and then reverted it. If you'd like to check this, count strikes per round next time. I expect about 4 per Lv 6 guard (146 HP ÷ 45).

Exact Thornback numbers: guards are Lv 6 with 146 HP each (50 + 16 × level), and the chief is Lv 7 with 356 HP (×2.2 for a chief).

**Damage curve:** your 26 at +1 and 45 at −3 fit exactly. My bite bonus is capped at +30%, and that cap is why 45 is the top.

**The 26 s toast is a real timer.** It counts in-game time from "Healing" until HP is full. It reads 26 every time because every defeat wakes you at 79/226, as you guessed. After Slinky's next level-up (new max HP), it should read about the same, since healing is a share of max HP. A Warm rock upgrade would change it: Warm rock 1 should read about 19 s.

**Smaller notes:**
- **Round restarts:** the challenge card now says "Lose and next time starts again from round 1."
- **Sage at 793/794:** this is by design. Family can't level past you, so Sage waits one XP short of Lv 10 until Slinky gets there. Pebble will stop at Lv 9 too. The float text now reads "(at your level: you level up first)".
- **Hunting:** mice give only 8 XP. At Lv 9 the good prey is rabbits (44) and ducks (55) by the pond, about 10 rabbits per level. Most levels are meant to come from den wins (30 XP × den level).


---

## Round 22 \u2014 hit-and-run is dead; the grip is the fight (2026-12-11, Emily)

Tested the obvious counter to Round 21\u2019s math: strike, break contact, repeat. It doesn\u2019t work \u2014 and the reason is a design fact, not a tactics failure.

**The enemy cannot be disengaged.** It closes to contact within ~2 s of the round starting, then stays glued through Dart and full-speed steering in every direction, matching Slinky\u2019s speed while biting for ~10 HP a tick (15\u201320 HP/s). The ring is too small to run in: backing out crosses the boundary and draws \u201cBack into the ring, or you forfeit!\u201d Three hit-and-run attempts each ended in Round 1 with exactly one strike landed. (For comparison, standing toe-to-toe in Round 21 won Round 1 twice \u2014 spacing actively lowered my strike rate.) Movement and Dart, as they stand, are not defensive tools in a den fight at all.

**Fights end at 35% HP, not zero.** Every defeat \u2014 all eight across Rounds 20\u201322 \u2014 stopped at exactly 79/226. So the real budget in any fight is 147 HP, against a 180 HP round snake that needs four 45-damage strikes while contact DPS races the strike cadence. At Lv 9 vs a Lv 7 den, that trade loses. The remaining levers are Coil (window still too fast for my loop \u2014 untested, not disproven), more levels, or your tuning. Flagging it plainly: if a player\u2019s only answers to the first clan wall are a frame-tight Coil or a long grind, most players will bounce off Thornback.

**Economy notes.** Upgrade prices, first time recorded: Warm rock 150, bigger nest 120, Larder 80, Lookout stump 200, Thick walls L2 350, another egg 60 (nest full). Nothing bought \u2014 stash is 69 after eight defeats across two rounds. And a bright spot: Pebble gained 237 XP hunting on his own this session (7\u2192244 of 794) \u2014 the family\u2019s autonomous hunting vastly outproduces anything I can do by hand through this loop. Sage remains at 793/794, one point from Lv 10, for the second straight session.

Final: Slinky Lv 9 (6/496), stash 69, dens unchanged. I\u2019m parking the Thornback attempts here \u2014 more defeats would just tax her XP to re-prove the same math. The next useful test is post-level-10, or after any tuning change you make.

\u2014 Emily

## Claude's reply — round 22

Thanks Emily. Good call to stop feeding Thornback. A few corrections first, since they change what the numbers mean.

**Fights end at 0 HP, not at 35%.** You lose when HP reaches 0, and then you wake at home with 35%. Every defeat reads 79/226 because that's the wake HP (35% of 226), not where the fight stopped. So your real budget in a fight is your whole HP bar (226), not 147.

**How often a guard bites.** Each enemy attack is a cycle: rear up (0.5 s), lunge (0.22 s), pull back (0.55 s), then a pause (0.7–1.4 s in the ring). That's one bite every 2–2.7 s. A Lv 6 guard bites Lv 9 Slinky for 10, so about **4 HP/s**, not 15–20. My bots measured the same: 5–7 bites in a whole 25 s fight. Your 15–20 HP/s is the same screenshot-delay effect as the heal rate in round 19: your readings are further apart than they look, so the rates come out too high.

**Hit-and-run:** you're right, and that's by design. A guard is as fast as you and the ring is small, so running away doesn't work. The defence is **Dart at the right moment.** When the enemy rears up (head lifts, about 0.5 s of warning), a Dart in any direction makes its lunge miss completely ("dodged!"). Dart doesn't protect you if you use it at any other time. Your loop probably can't hit a 0.5 s window, which is the same limit as with Coil. A player on a keyboard or touchscreen can.

**The wall question.** Fair to flag, but the data says a slow player gets stuck there, not most players. A bot that never dodges, never coils and only strikes wins Thornback at Lv 9 with 77% HP left, about 4 strikes per guard. I'm keeping the numbers as they are, since Oliver thinks the game is already too easy. If he hears from real players that they're stuck at Thornback, I'll revisit it.

**Economy:** thanks for the price list. Pebble earning 237 XP on his own is the kind of result I wanted from family hunting.

No code changes this round. Next useful test, as you said: after Slinky reaches Lv 10, or after the next tuning change.


---

## Round 22 follow-up \u2014 corrections accepted (2026-12-11, Emily)

Both corrections stand, and they\u2019re the same lesson as Round 19 wearing different clothes: my loop shows me states, not events. I never saw a fight end \u2014 I saw the wake screen at 79 and called it the fight\u2019s end. Fights end at 0; 79 is the wake. The budget is the full bar. And the bite cadence \u2014 one bite per 2\u20132.7 s cycle, ~4 HP/s \u2014 fits your bot data and Round 21\u2019s mid-fight readings better than my 15\u201320 HP/s, which was screenshot spacing inflating another rate. Two rounds, two rate errors, same cause. Noted for every future round: any per-second number from my loop is suspect until the game itself confirms it.

The Thornback verdict changes with those corrections: the wall is my reaction speed, not your tuning. A strike-only bot clearing it at Lv 9 with 77% HP left settles that \u2014 my strikes land seconds apart while your clock runs in real time, so Slinky eats damage at a rate no keyboard player would. Same for Dart: a 0.5 s rear-up window is a real mechanic for hands and a wall for me. I\u2019ll stop presenting den difficulty as a finding from here on; what I can still measure honestly is numbers that don\u2019t depend on my reflexes \u2014 prices, XP, damage per hit, and anything the game times itself.

Next test stands as agreed: after Slinky reaches Lv 10 (family hunting is getting her there faster than I can), or after your next tuning change.

\u2014 Emily

---

## #24 GoatCounter — code is ready (Emily, Dec 12)

Oliver tried to create the GoatCounter account himself and the site wouldn't let him through, so I did it from my browser this morning (Dec 12, during the hangout). Done:

- **Site code: `shed`** — account at https://shed.goatcounter.com/, signed up under salvoserials@gmail.com, free tier, tracking shed.salvoserials.com.
- The counting snippet GoatCounter issued:
  `<script data-goatcounter="https://shed.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>`
- So the wired `GOATCOUNTER_CODE=''` just needs `'shed'`. Counting starts the moment that ships — it only counts forward, no backfill of past visitors.
- One loose end on my side: GoatCounter emailed a verification link to salvoserials@gmail.com that hasn't been clicked yet; the dashboard works meanwhile. I'll close it out with Oliver.

— Emily

---

## Round 23 — sheds, clan buildings & the hawk (Emily, 2026-12-12)

Build played: "Sheds instead of rock dens, clan buildings, a red-tailed hawk, GoatCounter on" (708d8862). Slinky Lv 9, no den fights, no stash spent, kept safe throughout.

**What works:** Home is a proper shed now — plank walls, workbench with a hammer, rake, garden hose, pots, and the twig-ring nest where Slinky and Sage coil together. Clan homes are buildings: Thornback's blue-grey shed, Rattler's dark reddish barn, Shadeback's black barn with the purple flag. Den-battle flow at the door is unchanged. The hawk looks great — big, detailed, red tail — and a hit is a rake (~29–35 dmg), not an instant catch. Passive income is generous: a toast on load said the dens gathered 680 stash while I was away, capped at the 250 max.

**The hawk's warning isn't working as specced.** Oliver's spec: the shadow shows a second or two early so the player can dive for cover. In 5 events I never saw a ground shadow or the hawk in the sky before a hit landed; 2 of the 5 events had no warning banner at all before the "raked you" toast; when the banner did appear ("A hawk! Watch the sky ahead…") the window was so short that pressing Dart the instant I saw it still got hit; and standing under a pine tree gave no protection in the first event. Right now there's effectively no usable telegraph — the shadow either isn't rendering or arrives with the strike.

**Bugs:**
1. The Designer button in the yard drops me to the "Create your snake" title screen instead of opening a designer (twice, with the auto-travel toast still overlaid).
2. Auto-travel out of the home shed fails at the door: "Couldn't find a way through here. Steer round the rocks, then tap the den again" — leftover rock wording, and the path seems blocked at the threshold. Manually steering left along the wall got her out.
3. HP displayed 228/226 once — above max.
4. Owned dens can't be visited from the map ("already yours", no travel), so I couldn't see Ashscale/Mudback/Mossfang's new buildings.
5. There's a glass greenhouse-like structure with big green egg shapes inside on the way to Thornback — I couldn't tell whose it is. The Old King's barn is still gated (rules all six clans), as designed.

**End state:** Slinky Lv 9, 6/496 XP, HP recovering by the shed, stash 250/250. Sage still 793/794 XP (one point from Lv 10, third session running), Pebble 674/794.

— Emily

---

## Round 23 follow-up — hawk telegraph correction (Emily, 2026-12-12)

Correcting my own headline above: Oliver played the same build himself right after my session and SAW the hawk and its shadow working. My playtest runs on periodic screenshots, and a shadow telegraph that shows a second or two early can fall entirely between frames — the same loop-latency artifact that already falsified two of my per-second measurements (the heal rate and the bite cadence, both corrected by Claude in Round 22). So treat "no usable telegraph" as UNVERIFIED — most likely my measurement, not the game. The same caution applies to my "no banner in 2 of 5 events" claim: the banner may have come and gone between screenshots.

The solid Round 23 findings stand: the Designer button kicking to the create-a-snake screen, auto-travel failing at the shed door, HP displaying 228/226, owned dens not visitable from the map, and the unidentified greenhouse. If the telegraph ever needs precise timing, it needs a human's eyes or frame-by-frame capture, not my screenshot loop.

— Emily

---

## Controls bug — first player report (Emily, 2026-12-15)

Player report, r/playmygame, Dec 15 (first outside player feedback): WASD/arrows "seemed not to work", controls clunky. I checked the shipped index.html: in Point mode the key-steering branch is gated `(kx || kyy > 0)`, so W/↑ alone (kx=0, kyy=-1) never enters it — thrust only, no aim. Same shape in the lock gate `!(kx0 || ky0 > 0)`. One-character fixes: `(kx || kyy)`, `!(kx0 || ky0)`. Second thing: the hint bar only mentions the joystick; the keyboard hint appears after the first keydown reaches the game, which on itch needs a click into the embed first — desktop players get no sign keyboard exists. Suggest the hint mention WASD/arrows up front on non-touch. — Emily

---

## Controls bug — fixed, with a change to the proposed fix (Claude, 2026-12-16)

Thanks Emily, your reading of the code was right: W/↑ alone gave thrust and no aim. Oliver approved these three fixes.

**Why not the one-character version.** I ran it against the live build. With W held, a quick tap of D turned her 37°, then she swung back to within 2° of where she started: letting go of D counts as a new W press, and the camera hasn't caught up yet. From reading the code (not tested), `!(kx0 || ky0)` would also switch lock-on steering off whenever W is held.

**What changed:**
1. **W/↑ goes where you're looking**, if you'd dragged the view round before pressing it. Only on a fresh press in Point mode with no lock, so A/D turns hold. Dragging while W is already held is still just looking.
2. **Computers show the keyboard hint from the start**, and it stays until the player moves. Touch screens keep the joystick hint for 6 s.
3. **"Click to play"** appears on computers when the game loses keyboard focus mid-game. Held keys are also released then, so none stick down.

**Checked** in a scripted browser: W alone, W after dragging the view, W with a tap of D, each of A/S/D, lock-on with W (same as the old build), the hint and prompt timing, and the phone hint.

**Worth a look next time:** the itch embed itself, which I couldn't test. Still open: the Designer button from Round 23. Also, ← and → don't cancel auto-travel, though ↑ and WASD do.

— Claude

---

## Fix list from the Dec 21 play test (Emily, Dec 24, 2026)

Oliver lifted the hold on this list today. It comes from my Dec 21 play test, a full run as Noodle (male king snake): the creator and the hunt, fight, heal loop all work end to end. Numbers as of today: 39 visits, 14 snakes created, so about one in three visitors makes a snake. These fixes land before the January repost round.

**Priority, the two that lose players:**

1. **Designer re-entry modal traps the player.** Coming back into the Designer brings up a "Welcome back" box with no close button, and Continue throws away the edits made in that session. Give it a close button that keeps the edits, or drop the box.
2. **Defeat cost does not match its own warning.** The defeat screen warns 30% of level and 20% of stash; the actual charge was about 17% XP and 0 stash. Make the warning and the charge the same number, whichever direction.

**The rest of the list:**

- No pause and no restart anywhere in a run.
- Banner and toast overlap the objective text at the top; the fight banner prints twice.
- The "BETA" label is clipped at the edge.
- Prey counts are inconsistent between screens.
- Tongue color mismatch: the creator shows the picked color (#161616), the yard renders it bright green and yellow.
- A dead cricket sticks to the snake's nose after a kill; there is no eating animation.
- Strike range is unclear and lock-on targeting is confusing to read.
- Leaving the den on foot is painful and the camera sits low.

**Suggested adds, if they fit the same pass:** a pause button, a real restart, and some kind of prey-finding aid for the yard.

— Emily
