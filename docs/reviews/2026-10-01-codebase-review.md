# Pitfall codebase review (2026-10-01)

**Verdict: changes requested.**

Lint, typecheck and all 1334 tests pass. Even so, the shipped game is broken in ways the tests never exercise. `src/main.ts` plays the 45 levels in a fixed order, with no level select and no save. In that build, 8 levels cannot be completed. The first is level 17 (ceiling-walk), so no player gets past level 16. Most of the trap and mechanic vocabulary that the later levels rely on does nothing in the scene:

- Crushers do not kill.
- Shifting walls do not block.
- Moving platforms cannot be ridden, and 6 of 7 strobe 60 px per frame.
- The fake-exit door is cosmetic.
- Jetpack, gravity-zone and control-inversion do nothing.
- Teleporter pairs soft-lock the player.

About 40% of `src/` (audio, save, screens, effects, touch, PWA, analytics and more) is tested library code that the game never imports. The README advertises it as shipped. Every must-fix below was confirmed against the code, and the gameplay ones also with headless probes that drive the real `stepScene` and `validateReachability`.

**Health: 4/10.** The engine core is solid and well tested. Integration, level content and the product claims are not.

**Top risks**

1. **The campaign hard-blocks at level 17.** 8 of 45 levels are unwinnable (17, 18, 25, 29, 34, 35, 36, 45), and the linear sequence has no way to skip one.
2. **The scene never applies trap and mechanic outputs.** Dynamic solids, the moved exit, velocity and input overrides, and teleporter cooldowns are computed and then dropped, so most hazards are toothless or broken.
3. **Green tests give false confidence.** Suites pin helpers in isolation, never scene outcomes. Several pass vacuously, and the solvability validator is unsound (it walks through walls).

Coverage is full: all 13 areas were reviewed, and no worker failed.

## How to read this

- **Severities.** Must-fix means broken gameplay in the shipped build, or a hit on the review's severity floor. Should-fix means a real defect or gap that is worth scheduling. Nit means low impact.
- **"Latent".** Many should-fix items sit in modules that the game does not import yet. They are marked latent: they cause no harm today, but they will bite as soon as the module is wired in.
- **Fix order.** Fix the must-fix items first. They are mostly in `src/game/scene.ts` and `src/mechanics/`. Then add the solvability gate, so the level list cannot regress.

---

## Must-fix

### Level content (MVP, world 2, world 3 JSON levels)

**1. 8 of 45 shipped levels cannot be completed, and the linear campaign has no way past them.**
`src/levels/world2/level-17.json:31` (and levels 18, 25, 29, 34, 35, 36, 45)

- **Problem.** I ran `validateReachability` over every level, and again with only the mechanics the scene actually applies (springs and teleporters).
  - lift-off (25) and world-3-finale (45) are unreachable even with the validator's full model.
  - ceiling-walk (17), gravitas (18), timing (29), ride-the-wave (34), sync-ride (35) and hybrid-hop (36) are reachable only through gravity zones or moving platforms, which do nothing in the game (must-fix 3, 5 and 6).
  - Because `main.ts` plays the sequence in order, with no level select and no save, a player who reaches level 17 is stuck for good.
- **Fix.**
  - Fix must-fix 3, 5 and 6, then re-check these 8 levels.
  - Until then, either reorder the campaign or redesign these levels to use only working mechanics.
  - Add the per-level solvability gate from must-fix 8.

### Mechanics (buzzsaw, teleporter, spring, lever, etc.) and adapters

**2. Teleporter pairs soft-lock the player, and spring and teleporter cooldowns never persist.**
`src/mechanics/adapters.ts:117-192` and `src/game/scene.ts:211-224`

- **Problem.**
  - `checkSpringContact` and `checkTeleporterContact` build a fresh object from params on every call, so `currentCooldown` is always 0. The real instances keep a cooldown that nothing reads.
  - Every shipped pair lands exactly on its partner portal. Examples are glitch (43), portal-maze (44) and world-3-finale (45).
  - Because both portals are checked in the same loop, the player goes A to B to A within one step.
  - Probe: on level 43, a body dropped onto `tp-glitch-a` stays pinned at (80,144) every step, with velocity zeroed. That is a soft-lock until the player restarts.
  - Springs re-fire on every frame of overlap, and `impulseX` adds up each time.
  - The teleporter's `oneWay` flag is stored but never read.
- **Fix.**
  - Move contact handling into the mechanic instances, so state persists across frames. The instance `step()` reads `ctx.body` and returns `bodyOverride`.
  - Apply at most one teleport per step, and start the cooldown on both ends of a pair.
  - Delete the stateless helpers, and remove the type-string special-casing from scene.ts.
  - Add a multi-frame regression test for a portal pair.

**3. The mechanics runtime drops `bodyOverride`, `velocityMod` and `actionsOverride`, so jetpack, control-inversion and gravity-zone do nothing.**
`src/mechanics/runtime.ts:80-122`, `src/game/scene.ts:184`, `src/mechanics/adapters.ts:205-227`

- **Problem.**
  - `stepMechanics` merges only solids, hazards and cosmetic state. The other three fields are documented as merged but are silently discarded.
  - The scene also ignores the return value.
  - The gravity-zone adapter ignores its x/y/width/height rectangle and returns `{}`. `stepControllerWithGravity` is never called.
  - Affected levels: jetpack in 25 and 30, control-inversion in 38 and 45, gravity-zone in 17, 18 and 30.
  - The comments at scene.ts:170-197 claim these effects work.
- **Fix.**
  - Implement the documented merge.
  - Feed `actionsOverride` into `stepController`, and apply `velocityMod` after it.
  - Implement zone-based gravity with mirrored collision, or remove the mechanic and those levels.
  - Delete the misleading comments, and add a scene test for each mechanic.

**4. Moving-platform speed is read as px per step, but 6 of 7 platforms author 60.**
`src/mechanics/moving-terrain.ts:30-43`, `src/levels/world3/level-34.json:39`

- **Problem.**
  - `stepMovingPlatform` moves `speed` pixels per step.
  - Levels 29, 34, 35, 36 and 45 (twice) use `speed: 60`, which is clearly meant as px/s. Level 30 uses `speed: 1`.
  - At 60 px per frame the platforms overshoot their distance and strobe across the room.
  - Even at a sane speed, they are not collidable (see must-fix 5).
- **Fix.**
  - Pick one unit. px/s, scaled by DT inside the step, matches the shared contract.
  - Update the level data to match.
  - Add a test that steps each level's platforms and asserts they stay within start to start+distance.

### Game scene, integration and sequencing

**5. Dynamic solids take no part in collision or death: crushers cannot kill, walls do not block, platforms cannot be ridden.**
`src/game/scene.ts:198-251`

- **Problem.**
  - `stepController` receives only the tile grid.
  - Outside `src/traps`, the only code that reads `world.dynamicSolids` and `mechanicsRuntime.publishedSolids` is the renderer (`src/render/model.ts:194`), and `DynamicSolid.lethal` is read only to pick a colour.
  - The crusher sets `lethal = true` (`crusher.ts:137-143`), but the scene checks only `overlapsHazard`.
  - Affected levels: crushers in 13 levels (17 entries), shifting walls in 9 (10 entries), moving platforms in 6 (7 entries). They are drawn and do nothing.
- **Fix.**
  - Resolve solid dynamic solids in the collision pass, either as extra AABBs in `moveAndCollide` or merged into the grid each step.
  - Carry platform motion onto a body standing on one.
  - Kill on overlap with any solid where `lethal === true`.
  - Add scene tests: crusher death, wall blocking, riding a platform.

**6. The exit check uses the static `level.exit`, while the fake-exit trap moves `world.exitPos` and the renderer draws it there.**
`src/game/scene.ts:269`

- **Problem.**
  - `exitAABB(state.level.exit)` never looks at `runtime.world.exitPos`. `integration.ts:139` renders `world.exitPos`.
  - The door visibly slides away, but touching the empty original tile still wins.
  - The hold-right bot clears fake-door (level 6) in 116 steps with 0 deaths.
  - Affected levels: 6, 11, 15, 30, 43 and 45.
- **Fix.**
  - Build the exit AABB from `state.runtime.world.exitPos`.
  - Then re-check that each fake-exit level is still winnable: the flee target must be reachable.
  - Add a scene test for the moved exit.

### Traps system (runtime, registry, implementations)

**7. Repeating emerging spikes corrupt each other's hazard indices, which leaves stale lethal rects.**
`src/traps/implementations/emerging-spikes.ts:129-205`

- **Problem.**
  - Each spike stores `hazardIdx`, an index into the shared `world.hazards` array.
  - When a spike fully retracts, it calls `splice(idx, 1)`, which shifts every later hazard down by one.
  - A later spike then finds its index out of range, pushes a new rect, and leaves its old rect in place as a lethal zone until respawn.
  - Levels 33, 42 and 45 each have two repeating spikes.
- **Fix.**
  - Hold a stable reference to the managed `HazardRect`, or give hazards ids, and remove by identity.
  - Add a test with two repeating spikes that steps through several cycles.

### Reachability and level validation tooling

**8. No solvability gate exists for the shipped levels, and the validator is unsound: it walks through walls.**
`src/validation/reachability.ts:587-616`, `src/validation/reachability.test.ts:22-32`

- **Problem.**
  - Only upward jumps get an obstruction check, and only on the source column. Walks, lateral jumps and drops are never checked against Solid tiles.
  - Probe: a 10x5 room split by a full-height solid wall returns `reachable=true`.
  - The existing "walled-off exit is not reachable" test passes vacuously, because its spawn (0,1) is inside a Solid tile.
  - `validateReachability` runs on only one shipped level (bounce-house).
- **Fix.**
  - Add swept-path obstruction checks for every non-walk edge.
  - Rewrite the walled-off test with a standable spawn.
  - Add a data-driven test over MVP, world 2 and world 3. It asserts each level is reachable using only the mechanics the scene applies, with an explicit allowlist where each entry gives a reason.

### Project config, CI, deployment and docs

**9. The CI concurrency group does not carry `cancel-in-progress: true` (severity floor, condition 4).**
`.github/workflows/ci.yml:8-10`

- **Problem.** `cancel-in-progress: ${{ github.event_name == 'pull_request' }}` evaluates to false on pushes to main. This looks deliberate. Every job does have `timeout-minutes: 10`.
- **Fix.**
  - Set `cancel-in-progress: true`. Each run is stateless, and only the newest commit's result matters.
  - Alternatively, if main runs must never be cancelled, get the floor owner to accept that exception explicitly.

---

## Should-fix

### Repo-wide architecture

**Unwired modules: about 40 files of tested code never run in the product.**
`src/main.ts:1-124`

- **Problem.**
  - A reachability walk from `main.ts` reaches only engine, game, render, scale and the level catalogs.
  - Nothing in production imports these: audio, save, stats, replay, timer, screens (title and level select), effects (shake, hit-stop, particles), gaslit (HUD, denial), touch, pwa, analytics, accessibility, performance, share, presskit, editor, dev, `levels/mutations.ts`.
  - As a result, the game has no sound, title, level select, save or progress, end screen, mobile controls, death feedback, timer or stats.
  - This is the biggest gamer-experience gap. Combined with must-fix 1, it also means there is no escape from a stuck level.
- **Fix.** Add a composition root (for example `src/game/app.ts`) and wire the modules in this order:
  1. Title and level select with save and progress. This also gives players a way past a broken level.
  2. Audio and effects on death, landing and exit.
  3. Touch controls and accessibility settings.
  4. Gaslit HUD and denial.
  5. Timer, stats and replay.

  Delete, or clearly mark as experimental, anything that will not be wired soon.

**Docs claim features that do not ship.**
`README.md:16-47`, `SECURITY.md:3-6`, `docs/level-format.md:205-215`, `CONTRIBUTING.md:88-102`

- **Problem.**
  - README lists "12 trap types". The registry has 5.
  - It lists "attempt-keyed mutations". Commit 01dc4bd removed them from every level, and `parseLevel` drops them.
  - It also lists a level editor (a state model only), PWA (no manifest link, no service worker, no icons), analytics, accessibility, replay and a stats screen. None of these is wired.
  - Its "12 mechanics" include buzzsaw, rotating-arm and bomb, which no level uses.
  - The test count is "1235" in two places. The real count is 1334.
  - SECURITY.md says there is no telemetry, while README advertises analytics.
  - level-format.md says there is no mutations section, no editor and no reachability checking.
  - CONTRIBUTING.md says the toolchain "lands via issue #1".
- **Fix.**
  - Rewrite the Features and pitch sections to match what ships, and add a Status/Roadmap section for library-only modules.
  - Remove hard-coded counts.
  - Align SECURITY.md, level-format.md and CONTRIBUTING.md in one pass.

### Traps system

- **On-timer vanishing floors wait twice the authored delay.** (`vanishing-floor.ts:64-116`)
  - `delaySteps` drives both the trigger threshold and the post-fire wait.
  - In level 2 the floor vanishes at step 120, but a runner finishes in about 116. The hold-right bot clears first-lie and second-thoughts with 0 deaths, so the teaching levels teach nothing.
  - Fix: use separate params, or skip the second wait. Better still, use on-land or on-approach. Add a test for the exact vanish step.
- **Returning floors cycle forever and restore the wrong tile.** (`vanishing-floor.ts:103-140`)
  - `applyCountSinceFire` is never reset. With the shipped params (levels 2, 13, 14, 35) the floor is gone for about 30 steps, solid for about 31, and repeats until respawn.
  - The restore always writes `Tile.Solid`:
    - Level 35's one-way platform becomes a solid block.
    - Level 13 targets pit tiles (8,10) and (9,10), which are already empty, and later fills the pit.
    - Level 27 targets hazard tiles.
  - The restore can also embed the player inside a tile.
  - Fix: define the lifecycle, record the original tiles and restore those, and do not restore into the player. Validate that the targeted tiles are Solid, and test several frames past the restore.
- **Trigger params share names with trap params.** (`helpers.ts:36-62`)
  - `distance` and `delaySteps` are read both as trigger config and as trap config. Shifting-wall `distance` is both the approach threshold and the travel distance (level 8).
  - Fix: namespace the trigger params (`params.trigger = {...}`) and migrate the JSON.
- **Unsupported trigger kinds are silently inert.** (`helpers.ts:36-62`, `scene.ts:230-236`)
  - Every `evaluate()` returns false for kinds it does not handle.
  - on-approach without a `distance` never fires.
  - The scene always passes `exitReached=false`, so on-exit-reached cannot fire. on-trap-fired is not implemented.
  - Fix: each factory declares its supported kinds and required params and throws otherwise. Implement or remove the two dead kinds.
- **Numeric params are only checked with `typeof number`.** (`crusher.ts:36-66`, `emerging-spikes.ts:143-165`)
  - A non-positive speed moves forever.
  - An empty `tiles` array gives Infinity bounds.
  - `extendSteps=0` gives NaN, so an instant spike never appears, and zero-size rects get pushed as hazards.
  - Fix: add finite and range helpers, and include the trap id in error messages.

### Mechanics

- **Inert mechanics ship as level content.** (`adapters.ts:610-633`, `lever.ts:26-54`, `runtime.ts:90-119`)
  - The lever (level 22) returns `{}`, and nothing reads its state. A non-contact lever also toggles on jump.
  - camera-troll and fake-ui (level 42) publish `cosmeticEffects`, which nothing reads.
  - Tokens are never drawn or counted.
  - So switchboard (level 22) has no switch puzzle.
  - Fix: wire each mechanic to a visible effect, or remove it from the levels.
- **Buzzsaw, rotating-arm and bomb are registered, used by no level, and buggy.** (`buzzsaw.ts:27-80`, `adapters.ts:585-603`, `rotating-arm.ts:23-45`)
  - Buzzsaw: a loop path teleports from the last waypoint back to the first, overshoot is discarded, a zero-length segment sticks forever, an empty waypoint list crashes at load, and its square hazard is up to 1.41x the radius.
  - Bomb: the blast hazard persists forever, and `destroyTerrain` is unused.
  - Rotating arm: the blade can tunnel past the player.
  - Fix these before any level uses them. Until then, drop them from the README.
- **Mechanic params are validated late and weakly.** (`adapters.ts:22-78, 117-192`)
  - The level validator accepts any mechanic type and any params.
  - `optNumber` returns undefined for a wrong-typed value.
  - The `kind` enums are cast without a check.
  - The contact helpers re-parse params and allocate objects 60 times a second, so a malformed param throws mid-game.
  - Fix: add a per-type schema in `levels/validate.ts`, parse once at load, and throw on wrong types.
- **The adapter layer has two models of the same state.** (`adapters.ts:1-633`)
  - A stateful wrapper sits over parallel functional APIs, and the behaviour is split across both.
  - Other smells: dead `_dt` params, imports in the middle of the file, and barrels with different exports.
  - Fix: collapse to one `MechanicInstance` model, and split the file per mechanic.

### Engine core

- **Pause and focus handling is broken.** (`main.ts:56-107`)
  - Holding P or Esc toggles pause on every key-repeat event.
  - `paused` duplicates `loop.paused`, and the `pause` InputAction is never consumed.
  - Losing focus or switching tabs does not pause the game.
  - Edges keep accumulating while paused, so R or Space fires the moment the game resumes.
  - None of this has a test.
  - Fix: extract a tested app-shell module that ignores `event.repeat`, auto-pauses on blur and `visibilitychange`, and calls `input.sample()` on resume.
- **The canvas backing store is reallocated every frame.** (`main.ts:69-84`)
  - Every rAF assigns `canvas.width` and `canvas.height`.
  - Fix: apply the layout only when it changes.
- **Boot failure shows a black screen.** (`main.ts:22-27, 120-124`, `index.html`)
  - `response.ok` is never checked.
  - The catch labels every bootstrap error "Failed to load atlas bitmap".
  - There is no visible message and no `<noscript>`.
  - Fix: check `response.ok`, separate load errors from bootstrap errors, and render a DOM fallback message.
- **Fractional devicePixelRatio misaligns the canvas.** (`scale.ts:36-44`)
  - At ratios like 1.25 or 1.5 the canvas offsets fall on half-pixels, so pixel art shimmers. The test pins 26.667.
  - Fix: snap the offsets to whole device pixels.

### Game scene, integration and sequencing

- **The game freezes after the last level.** (`scene.ts:352-353`)
  - The `complete` phase never renders anything, ignores restart and never shows the death total.
  - Fix: add an end screen with a replay prompt.
- **Interpolation and camera glitches.** (`integration.ts:72-108`, `render/camera.ts:17-30`)
  - On respawn, level advance or teleport, `prevBody` is stale, so the player streaks across the screen for one frame.
  - The camera follows the non-interpolated body while the sprite is interpolated, so the player jitters against the world on displays above 60 Hz.
  - Fix: snap `prevBody` when the body is teleported. Compute the camera from the interpolated centre, then round it.
- **Mechanic hazards and solids are pushed into the shared world arrays, then trimmed back.** (`scene.ts:242-292`)
  - This happens at three exit paths. It is not exception-safe, and the `dynamicSolids` push is dead.
  - Fix: build a local hazard list and pass that to `overlapsHazard`.
- **Levels are parsed late and twice.** (`scene.ts:119-120`, `sequence.ts`)
  - Each level load parses the source twice, and nothing validates levels at boot.
  - Bad data throws inside the fixed-step loop when the player reaches that level.
  - Fix: validate every source once, in `createSequence`.
- **No scene-level tests for traps and mechanics.** (`src/game/scene.test.ts`)
  - Nothing pins crusher death, wall blocking, platform riding, fake-exit, jetpack, control inversion, gravity, on-exit-reached, or multi-frame spring and teleporter behaviour. That is why every must-fix above shipped green.
  - Fix: add one scene-level fixture per trap and mechanic type.
- **(Latent) Level select defects.** (`screens/level-select.ts:33-56`)
  - With 0 levels the selection becomes NaN.
  - There is no confirm action, and no up/down navigation on a 5-column grid.
  - No labels are drawn, and a rect is drawn over the door sprite.

### Rendering and visual effects

- **Pixel art is bilinear-filtered.** (`main.ts:43-51`, `render/camera.ts:27-28`, `render/model.ts:122-123, 266-267`)
  - The backbuffer context keeps `imageSmoothingEnabled` on, and the camera and entity coordinates are fractional.
  - Sprites blur and tile seams shimmer in every level. The 12-row levels scroll vertically, and the player sprite is always fractional.
  - Downgraded from must-fix: this is visual quality, not broken gameplay.
  - Fix: set smoothing to false on the backbuffer, and round the camera and destination coordinates.
- **Dynamic solids draw underneath tiles.** (`batcher.ts:47-87`)
  - Within a layer, all rects are drawn before all sprites, so dynamic solids, lethal ones included, sit under tiles.
  - Fix: use a separate layer or an explicit z-order.
- **The atlas manifest is barely validated.** (`atlas-loader.ts:52-79`)
  - The import is cast with `as unknown as`, and the frame shape and bounds are never checked.
  - Fix: validate each frame and use `Object.hasOwn`.
- **HUD text is blurry.** (`batcher.ts:89-94`)
  - It uses `fillText` with a system '8px monospace', anti-aliased and different on every OS.
  - Fix: blit a bitmap glyph set from the atlas.
- **index.html is not ready for mobile.** (`index.html`)
  - There is no `touch-action: none` or `user-select: none`, no favicon, no theme-color, no manifest link and no aria-label.
- **The batcher's text path and missing-frame skip are untested.** (`batcher.test.ts`)

### Level data format, loading, validation and mutations

- **The mutation system is orphaned and buggy.** (`levels/mutations.ts`, `levels/validate.ts:424-473`)
  - Downgraded from must-fix: no runtime path reaches it today.
  - `parseLevel` drops `mutations`, no level declares any, and the scene never resolves them.
  - Bugs:
    - `validateMutations` drops col and row for move-trap, so it is a no-op.
    - resize-gap loops to an unclamped `toCol` (1e9 hangs the tab).
    - set-tile accepts tile 7 and fractional cols.
    - `resolveMutations` drops `mechanics`.
    - Unknown trapIds are accepted.
  - Fix: either re-introduce the feature (extend the format and validator, resolve per attempt, and gate every variant through reachability) or delete the module and descope the pitch.
- **Level test suites are vacuous and duplicated.** (`levels/worlds.test.ts:96-112`, `levels/mvp/mvp-levels.test.ts:20-26`)
  - The "mutations (if present)" tests return early on every level.
  - The same 12-test block is copied between two files.
  - `KNOWN_TRAP_TYPES` is hand-copied.
  - Mechanic types and params, and in-bounds coordinates, are never checked.
  - Fix: write one parameterised suite over all 45 levels, derive the types from the registries, and instantiate both runtimes for every level.

### Level content

- **Traps are toothless.**
  - The hold-right bot clears 16 of 45 levels with 0 deaths: 1, 2, 4, 5, 6, 7, 8, 9, 12, 13, 14, 16, 19, 21, 22 and 31.
  - Crushers fall behind the runner, walls never catch the player, and flipside (16) is an empty box.
  - Fix: tune timings so each trap kills a naive runner, and add a greedy-runner test that expects at least one death.
- **Content has little variety.** (`src/levels/mvp/level-02.json`)
  - Ten levels share a byte-identical 20x12 layout, and 38 of 45 spawn at (2,9).
  - Fix: give each level distinct geometry, with one new idea per level.
- **Names and comments promise mechanics that are not there.** (`src/levels/world3/index.ts:1-5`, `world2/index.ts`)
  - "rotating arms", "bombs" and "buzzsaws" appear in no level.
  - spin-cycle, blade-corridor, fuse-box, chain-reaction and detonation are plain spike or crusher rooms.
  - mutation-intro, mutation-shift and mutation-trap have no mutations.

### Reachability and level validation tooling

- **`validateAllVariants` checks the wrong levels.** (`reachability.ts:658-677`)
  - Variants come from `resolveMutations`, which strips `mechanics`, so 10 mechanic levels report as unreachable.
  - The function is not called anywhere else.
  - Fix: carry `mechanics` over, or delete the function.
- **The validator's model disagrees with the runtime.** (`reachability.ts:298-370`)
  - It models gravity zones, which the runtime ignores.
  - It silently skips unknown mechanics, hazards and traps. A boolean result cannot tell "unsolvable" from "not modelled".
  - Fix: return `{reachable, unmodelled}`, and model only what the runtime implements.
- **The movement envelope is hand-copied from the controller.** (`reachability.ts:51-66`)
  - `MAX_FLAT_GAP`, `MAX_RISE` and the gravity constant have no calibration test.
  - Fix: simulate the real controller in a test, or derive the constants from it.
- **Moving-platform standable cells are wrong.** (`reachability.ts:122-148`)
  - The standable cell is the platform's own cell, not the row above it.
  - The platform's width is ignored, and an endpoint inside a Solid tile still counts.
- **A test pins a false negative for airborne teleport destinations.** (`reachability.test.ts:295-322`)
  - Fix: drop the landing to the first standable cell below.

### Save, progress and persistence (all latent: module not wired)

- **(Latent) Replays cannot reproduce a run.** (`replay/recorder.ts:24-39, 77-79`)
  - Only changed input frames are stored, with no step counts.
  - `deserializeReplay` is an unchecked cast, and `finish()` leaks the internal array.
  - Fix: store run-length or `{step, input}` pairs, and validate on load.
- **(Latent) The speedrun timer rounds wrong and loses bests.** (`timer/speedrun.ts:45-61`)
  - Floating-point maths shows the wrong centisecond. Verified: 69 steps shows 0:01.14, and 123 steps shows 0:02.04.
  - Personal bests are never persisted, and `recordBest` accepts 0 or NaN.
  - Fix: use integer maths, add `bestTimes` to `SavePayload`, and validate input.
- **(Latent) Save loading accepts unsafe values.** (`save/repository.ts:249-303`)
  - It accepts Infinity, negative and fractional counts, malformed `deathPositions` and an unbounded array.
  - A `__proto__` key sets the prototype, and the `constructor` id resolves to an inherited function.
  - Fix: tighten `normalizeLevelData`, build with `Object.create(null)`, and look up with `Object.hasOwn`.
- **(Latent) Several paths lose player data.** (`save/repository.ts:43-49, 249-257`)
  - A save from a newer version, or a corrupt save, is silently overwritten with no backup.
  - Two open tabs overwrite each other.
  - `saveSave` swallows every failure.
  - Fix: keep a backup key, return a result, and show a "not saved" indicator.
- **(Latent) Stats are misleading.** (`stats/stats.ts:36-64`)
  - The completion rate counts only the levels that have a save entry.
  - `totalTimeSteps` is a made-up figure: attempts x 60.
- **(Latent) Save and replay tests pin nothing useful.** (`replay/recorder.test.ts`, `save/schema.test.ts`)
  - The schema tests are tautological.
  - There is no per-step replay test, and no tests for malformed saves.

### Audio (all latent: module not wired)

- **(Latent) The sounds are broken.** (`audio/synth.ts:14-134`)
  - Downgraded from must-fix: there is no audible effect today.
  - The jump plays at gain 0.001, about -60 dB, so it is inaudible.
  - The jump and death "sweeps" are constant tones: assigning `frequency.value` twice just keeps the last value.
  - No sound has an envelope, so they click.
  - Nodes are never disconnected.
  - The code was shaped to satisfy the mock.
  - Fix: write a shared `playTone` helper that uses AudioParam automation, an attack and release, and `onended` cleanup.
- **(Latent) The manager is not robust.** (`audio/manager.ts:73-128`)
  - Sounds triggered while the context is suspended fire together as a burst on resume.
  - There is no voice cap.
  - A NaN volume throws.
  - Unmuting does not restart the music.
  - The music is a single 110 Hz drone with no fades and no visibility handling.
  - The saved mute setting cannot be passed in.
- **(Latent) The audio tests cannot catch these bugs.** (`audio/manager.test.ts`)
  - The mocks discard automation calls.
  - The determinism test compares two identical runs.
  - Documented behaviours are untested.
  - Nothing checks at compile time that `AudioContext` fits `AudioContextLike`.

### Build tools, asset pipeline and editor

- **The editor is dead, unsafe and lossy.** (`src/editor/editor-state.ts:1-159`)
  - Downgraded from must-fix: it has no UI and no importer.
  - `importFromJson` casts unknown input with no validation: missing `tiles` throws, and ragged rows produce NaN or out-of-range tiles.
  - Export drops `mechanics`.
  - No invariants are guarded: bad dimensions, fractional coordinates, spawn inside a solid tile, duplicate trap ids.
  - The tests cover only happy paths, and the files fail Prettier.
  - Fix: build a dev route on top of `parseLevel`, or delete the module. Either way, align README and level-format.md.
- **The atlas pipeline fails silently on bad input.** (`tools/png.ts:123-139`, `tools/atlas-spec.ts:23-66`)
  - A short `indices` array, an index outside the palette, a frame wider than 128 px (it wraps into the next row) or an unknown art character all produce a corrupt or transparent atlas instead of an error.
  - Fix: throw in `buildAtlas` and `encodeIndexedPng`.
- **The Node version floor is wrong for the atlas tool.** (`tools/build-atlas.ts:8-24`, `tsconfig.tools.json`, `package.json`)
  - `engines` says >=20.19, but `build:atlas` needs 22.6+.
  - `erasableSyntaxOnly` is not set.
  - No CI step regenerates the atlas and diffs it.
  - Fix: raise `engines`, add the flag, and add a `git diff --exit-code assets/` step.

### Platform concerns (all latent: modules not wired)

- **(Latent) The touch controls model is wrong.** (`touch/controls.ts:5-52`)
  - The layout is picked by width only: a landscape phone gets the "tablet" layout, and a device 1024 px or wider gets none.
  - Touches are not tracked by pointer id, and there are no press or release edges for the jump buffer or the variable-height jump.
  - There is no pause button.
- **(Latent) Accessibility settings are unsafe and unused.** (`accessibility/accessibility.ts:8-51`)
  - `remapKey` accepts empty or conflicting bindings.
  - Settings are never persisted.
  - The colorblind palette and effects intensity are never consumed.
- **(Latent) The PWA module points at nothing.** (`pwa/manifest.ts:22-71`)
  - Downgraded from must-fix.
  - It references icons and an og-image that do not exist, and there is no `public/` folder.
  - There is no service worker. `SwVersion` is a stub with a malformed cache key and a hard-coded version.
- **(Latent) Share card is a stub.** (`share/share-card.ts:36-73`)
  - Downgraded from must-fix.
  - It draws no text and returns `'data:image/png;base64,placeholder'`.
  - The tests pin the stub.
  - Time shows only as seconds, the level name is never truncated, and the palette is duplicated.
- **(Latent) The press kit is stale and points at missing files.** (`presskit/press-kit.ts:1-40`)
  - It references files that do not exist.
  - Its copy describes mutations, which were removed.
- **(Latent) Analytics leaks memory and has no destination.** (`analytics/analytics.ts:29-56`)
  - The events array grows without bound, and every event costs O(n).
  - The completion rate can exceed 1.
  - There is no sink and no consent flow.
- **(Latent) The performance budget is not a CI gate.** (`performance/budget.ts:9-26`)
  - `checkBudget` is never run.
  - The frame budget of 16 ms fails a normal 16.7 ms vsync frame.

### Project config, CI, deployment and docs

- **No security headers.** (`vercel.json:1-4`)
  - There is no CSP, nosniff, Referrer-Policy or immutable cache header for `/assets/*`.
- **CI supply chain is unguarded.** (`.github/workflows/ci.yml`, `package.json:6-22`)
  - There is no `permissions:` block.
  - Actions are pinned to tags, not SHAs.
  - There is no Dependabot.
  - Verified: `npm audit` reports 4 dev-only vulnerabilities (2 high: brace-expansion and nanoid), fixable with `npm audit fix`.
  - Several devDependencies are behind.
- **No formatting, e2e, coverage or atlas-drift gates.** (`.github/workflows/ci.yml`, `package.json:9-15`)
  - Verified: `prettier --check .` flags 105 files, and there is no `format:check` script.
  - Nothing boots the built `dist/`, so a blank-screen regression ships green.
  - There is no coverage threshold and no atlas-drift step.
  - Fix: add `format:check`, a Playwright smoke test (with `timeout-minutes`), coverage, and an atlas diff step.
- **CLAUDE.md is thin and stale.** (`CLAUDE.md`)
  - It still uses "Batch 1" framing.
  - It has no module map, no `build:atlas` or Node 22.6 note, and no wired/unwired status.
  - Nothing warns that most of `src/` is library-only.

---

## Nits

### Traps system

- **Duplicated trap logic.** `bodyDistance` and the trigger switch are copied across four traps, and `tileAABB` duplicates `helpers.tileToAABB`. Downgraded, but do this cleanup before fixing trigger semantics. (`crusher.ts:28-32`)
- **The `registered` flag is never cleared.** After `clearRegistry()` in tests, `registerAllTrapTypes()` becomes a no-op. Tests only. (`implementations/index.ts:12-22`)
- **Duplicate trap ids are not rejected.** They collide on `${id}-solid`, and factory errors do not name the trap. (`runtime.ts:53`)
- **Dead abstractions.**
  - `TrapEffect` is unused.
  - `armed` is never set to false.
  - The `step`/`_step` params are unused, as are the `register*` exports.
  - `void Tile` appears in `emerging-spikes.ts`.

  (`types.ts:76-85`)
- **World building is duplicated.** `createRuntime` and `resetTraps` copy the same world-building block. (`runtime.ts:38-148`)
- **Unit mismatch.** `DynamicSolid.velocityY` holds px per step, while the rest of the engine uses px/s. (`crusher.ts:99`)
- **Stale comment punctuation.** Comments use `---` as an em-dash stand-in, and the crusher "lethal only if moving" comment contradicts the code. (`runtime.ts:105`)

### Mechanics

- **Spring contact.** A spring fires on any overlap, including side contact, and it is unclear whether the release-cut halves a spring launch. (`spring.ts:46-54`)
- **`applyTokenMutation` is a no-op.** Every branch returns `t.collected`. (`token.ts:62-73`)
- **Fake loading progress.** The "noise" is constant, and the hard-coded 120 must equal `durationSteps`. (`fake-ui.ts:39-46`)
- **Partial registration guard.** The idempotency guard checks only `'spring'`. (`register.ts:20-38`)
- **Inaccurate comments.**
  - Merge semantics are described as implemented when they are not.
  - The scene comments claim jetpack and inversion work.
  - Em dashes appear in `types.ts`, `index.ts` and `levels/types.ts`.

  (`runtime.ts:9-19`, `scene.ts:170-197`)

### Engine core

- **Unconstrained `dt`.** `moveAndCollide` does not constrain `dt`, and it never pushes out a body that is already overlapping a solid. (`physics.ts:60-140`)
- **`levelAdapter` duplication.** It re-declares `TILE_SIZE`, duplicates `aabbOverlap`, and casts tiles without validating them. (`levelAdapter.ts:4, 67-82`)
- **Input bindings.** Duplicate key codes are silently overwritten, and there is no gamepad support. (`input.ts:13-48`)
- **Physics test gaps.** Missing cases: a large `dt`, an overlapping spawn, fractional one-way landing, malformed tiles. (`physics.test.ts`)
- **Stale comment and double casts.** The "45-level" count is hard-coded in a comment, and there are `as unknown as` double casts. (`main.ts:13-14, 34, 51`)

### Game scene

- **Title screen.** Pressing jump on "How to play" is handled twice, there is an empty branch, an unused `dt`, and no labels. (`screens/title.ts:30-46`)
- **Denial seed.** The XOR seed is symmetric, so swapped attempt/death counts give the same message. (`gaslit/denial.ts:37-40`)
- **Render test coverage.** `renderGame` is tested only for not throwing, and the respawn `prevBody` case is not covered. (`integration.test.ts:297-336`)
- **Callbacks live in two places.** There is a WeakMap plus `GameState.callbacks`, and `transferCallbacks` is called at 8 sites. (`integration.ts:28-100`)
- **Test-title typo.** `DEATH_FREEZE_STeps`. (`scene.test.ts:118`)

### Rendering and effects

- **Hit-stop.** A smaller re-trigger shortens an active freeze, and there is no maximum. (`effects/hit-stop.ts:14-18`)
- **(Latent) Screen shake.** It replays the same direction for the same magnitude, decays per step and ignores `dt`, and can yield `-0`. (`effects/screen-shake.ts:25-37`)
- **Duplicated constants.** `TILE_SIZE` and viewport constants duplicate `scale.ts`, and `interpolate` is unused. (`render/model.ts:15-19, 75-84`)
- **Particle colours.** They are raw strings, not `PaletteToken`, and the tuning numbers are unnamed. (`effects/particles.ts`)
- **Atlas frame names can drift.** `EXPECTED_FRAME_NAMES` duplicates the `AtlasFrameName` union, and malformed-frame tests are missing. (`atlas-loader.test.ts`)
- **Camera on small levels.** Levels smaller than the viewport are not centred, and this is untested. (`camera.test.ts`)

### Level data format

- **(Latent) Dev tools.** `attempt-override` reads the prototype chain, and `level-diff` ignores trap params, mechanics and dimension mismatches. (`src/dev/*`)
- **Duplicated validators.** `validateTraps` and `validateMechanics` are near-identical, and `applyDelta` has a dead `_touchExit` param. (`validate.ts:219-424`)
- **Wrong error code.** A non-integer spawn is reported as `missing-spawn`. (`validate.ts:125-155`)
- **Delta typing.** `Delta` should be a discriminated union, and the mutation error codes are missing from `LevelErrorCode`. (`mutation-types.ts`)
- **Validation test gaps.** Several error codes and the multi-error aggregation are untested. (`validate.test.ts`)
- **Diff test gaps.** Missing combined and mismatched-dimension cases. (`level-diff.test.ts`)
- **Unused barrels and orphans.** `src/levels/index.ts` and `src/mechanics/index.ts` have no importers, and `screens/types.ts` is orphaned. (`levels/index.ts`)

### Level content

- **Duplicated slug lists.** Each index lists its slugs twice, as map keys and as the sequence, and the map is typed `Record<string, unknown>`. (`world2/index.ts:19-60`)
- **Inconsistent slugs.** `closingwalls`, `combo-1` and the finale names follow no single scheme. (`mvp/index.ts:28`)

### Reachability

- **Variant loop.** It runs two attempts even without mutations, ignores attempts above 10, and has duplicate `exitReachable` fields. (`reachability.ts:658-669`)
- **Spring direction.** `Math.abs(impulseY)` treats a downward spring as a launch, and spring neighbours replace the normal ones instead of adding to them. (`reachability.ts:223-244`)
- **Drop depth and queue.** Drop depth is a magic 24, and `queue.shift()` is O(n). (`reachability.ts:180-246`)
- **Gap comment is off by one.** `MAX_FLAT_GAP` is described as "4 tiles"; it is 4 columns, which is a 3-tile gap. (`reachability.ts:53-56`)
- **Comment style.** Em dashes and stream-of-consciousness text in comments. (`reachability.ts`, `reachability.test.ts:597-612`)
- **Weak spot check.** The bounce-house test has no negative control. (`bounce-house-springs.test.ts`)

### Save

- **Repetitive updaters.** The updaters rebuild the whole payload by hand, `timer.completeLevel` clashes with `repository.completeLevel`, and `_dt` is unused. (`save/repository.ts:131-166`)

### Audio

- **Boilerplate.** The six synth functions repeat the same setup. Use a tone-spec table. (`synth.ts`)
- **Duplicated defaults.** Default volumes are set twice, and the gain creation order is shaped around the test mock. (`manager.ts:29-56`)
- **Comments and types.** The functions are called "pure" but have side effects, `type` is a raw string, and the header says "gaslit-game". (`synth.ts`, `types.ts`)
- **No limiter.** There is no compressor on the master bus. (`manager.ts:29-40`)
- **Music cleanup.** `stopMusic` never disconnects the oscillator. (`manager.ts:103-111`)

### Build tools

- **Redundant atlas tests.** The footprint tests duplicate each other, and there is no synthetic wrap test. (`atlas-spec.test.ts`)
- **PNG decode test.** There is no round-trip test that decodes through `inflateSync`. (`png.test.ts`)
- **Atlas artifacts test.** The chunk parser is duplicated, and failures produce huge diffs. (`atlas-artifacts.test.ts`)

### Platform

- **Stale copy.** The manifest copy is repeated 4 times and describes mutations, which were removed. (`pwa/manifest.ts`)
- **Constant check.** `isCookieFree()` always returns true, and the dropoff thresholds are unnamed. (`analytics.ts:65-67`)
- **Analytics test gaps.** Missing boundary and out-of-order event tests. (`analytics.test.ts`)
- **Frame sampling.** `recordFrameTime` allocates every frame and does not check for non-finite samples. (`budget.ts:45-58`)
- **Touch constants.** Layout constants are magic numbers, and only 'left' is tested. (`touch/controls.ts`)

### Project config and docs

- **Repeated CI installs.** All four jobs run their own install, and Node 20 is never tested. (`ci.yml:13-59`)
- **package.json metadata.** `license` points at `docs/licensing.md`, and there is no `preview` script or `repository` field. (`package.json`)
- **Stale Prettier ignores.** `.prettierignore` excludes the docs for a stale batch-era reason. (`.prettierignore:8-14`)
- **Gitignore gaps.** `.gitignore` lacks `.hermes/`, `.vercel`, `.env*`, `coverage/` and `*.log`.
- **Stale typography note.** visual-identity.md says text is "not implemented", but the HUD now renders text. (`docs/design/visual-identity.md:58-64`)
- **Minimal Vite config.** No `build.target` and no coverage settings. (`vite.config.ts`)
- **Test helper location.** `testGrid.ts` is test-only but lives in the engine folder. (`src/engine/testGrid.ts`)
- **Global registries.** Registration happens at scene module load, and the largest files (`adapters.ts`, `reachability.ts`) duplicate engine knowledge. (`scene.ts:35-38`)

---

## Dismissed

| Finding | Why |
| --- | --- |
| `src/__tmp/all.test.ts` is a stray scratch probe (reachability tests and engine testGrid findings) | False: the file does not exist. `git status` shows only `.hermes/` as untracked. |
| loop.ts and engine comments are too long | Subjective style with no defect. |
| png.ts hand-rolled encoder is too big | The worker itself says no change is needed, and byte-identical output is a valid reason. |
| Level params kept by reference, 1024x1024 grid cap (security) | Out of scope: no untrusted level import path is reachable. Levels are bundled, and the editor and URL loading are unwired. |
| Hard-coded 'Level N' and stats strings need localization | Out of scope: the project has no localization requirement. |
| Returning vanishing floors are "solid for one step" | Partly false. With the shipped params (`returnDelaySteps` < `delaySteps`), the floor is gone for about 30 steps and solid for about 31. The finding is kept with the corrected scenario. |
| Repo-architecture advice to keep the conditional `cancel-in-progress` | Overridden by severity floor 4. Merged into must-fix 9. |

Duplicates merged:
- The fake exit was reported by 3 workers.
- Dynamic-solid collision and lethality: 4 workers.
- Unwired modules: 7 areas.
- README drift: 2 workers.
- The CI concurrency issue: 2 workers.
- Pause/main.ts handling: 3 workers.
- Camera interpolation: 2 workers.
- Solvability gate: 2 workers.

## Coverage

- **Areas reviewed:**
  - Traps system (runtime, registry, implementations)
  - Mechanics (buzzsaw, teleporter, spring, lever, etc.) and adapters
  - Engine core (loop, physics, input, controller, prng, level adapter)
  - Game scene, integration and sequencing
  - Rendering and visual effects
  - Level data format, loading, validation and mutations
  - Level content (MVP, world 2, world 3 JSON levels)
  - Reachability and level validation tooling
  - Save, progress and persistence
  - Audio
  - Build tools, asset pipeline and editor
  - Platform concerns (touch, accessibility, PWA, analytics, performance, share, press kit)
  - Project config, CI, deployment and docs
- **Paths not covered:** none.
- **Workers failed:** none.
- **Verification done by the consolidator:**
  - Ran `npm test` (1334 passing), `npm run lint`, `npm run typecheck`, `prettier --check` (105 files) and `npm audit`.
  - Ran a headless probe of all 45 levels: `validateReachability` with the full model and with wired-only mechanics, plus a hold-right bot through `stepScene`.
  - Ran a teleporter-pair probe on level 43, and a sealed-wall probe of the validator.
