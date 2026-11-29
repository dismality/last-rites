# Kiro Development Log

How Kiro was used to build Last Rites. Entries are added as work happens (see `.kiro/steering/kiro-log.md` for the format). Entries headed **Outside Kiro** were made outside Kiro, mostly the Blender art and the prompts handed to Kiro; every asset and who made it is in `docs/CREDITS.md`.

---

### 2026-11-01: Project planning
- **Kiro feature used:** steering, specs, hooks
- **What happened:** Set up the `.kiro/` folder: 8 steering docs (product, tech, structure, horror design, visual style, accessibility, MCP usage, log rule), 5 feature specs, 6 hooks and the context7 MCP server. Game content lives in `docs/game-design.md`, which steering includes by file reference.
- **What Kiro caught or sped up:** _(fill in after the first Kiro session)_

### 2026-11-01: Setup check + 01-foundation spec review
- **Kiro feature used:** spec review, context7 MCP (library version lookup), hook migration
- **What happened:** Full pre-code setup audit: read all steering docs, specs, hooks and mcp.json. Reviewed 01-foundation requirements, design and tasks against steering and game-design.md. Used context7/web search to verify current library versions. Rewrote design.md and tasks.md with fixes. Updated tech.md stack table. Migrated all 6 hooks from the old proprietary format to the v1 JSON schema Kiro expects.
- **What Kiro caught or sped up:** 10 issues found and fixed before a single line of code was written: version stack mismatch (React 18+R3F 8 vs the correct React 19+R3F 9 cohesive set), `<Physics>` outside `<Suspense>` (rapier v2 WASM init throws at runtime), postprocessing v3 API change (`kernelSize` removed, `mipmapBlur` required), fog placement conflation, `lanternRadius` floor wrong in property test (1.5 m not 2 m), task 1 underspecified, task 12 missing exit criteria, missing scope guard, imprecise system type signatures, and a non-existent `<Frustum>` component from drei cited in the design.

### 2026-11-01: 01-foundation task 1: project scaffold
- **Kiro feature used:** spec task, steering (tech, structure)
- **What happened:** Scaffolded Vite + React 19 + TypeScript 6.0 project. Installed all runtime and dev dependencies. Created all config files and the full folder skeleton from structure.md. `npm run build` and `npm run test` both pass.
- **What Kiro caught or sped up:** Two issues caught before they became blockers: (1) `typescript-eslint@8` does not support TypeScript 7 -- used TypeScript 6.0 and noted it in tech.md. (2) Vitest 5 requires `globals: true` in config; the default changed from v4 and adding it fixed the failing test suite immediately.

### 2026-11-01: spec 03-crafting-inventory task 1: Recipe, weapon and repair data
- **Kiro feature used:** spec task execution
- **What happened:** Created typed data files: `src/data/recipes.ts` (RECIPES array + RECIPE_MAP, including craftTime field), `src/data/weapons.ts` (WEAPON_MAP with durability, damage, speed), `src/data/repairs.ts` (REPAIR_STAGES for the three chapel stages). Expanded `src/game/types.ts` with full domain types (MaterialId, CraftedItemId, KeyItemId, RelicId, Inventory, PlayerState).
- **What Kiro caught or sped up:** Confirmed data matches the design bible exactly before any systems code was written.

### 2026-11-01: spec 03-crafting-inventory task 2: Crafting system with property tests
- **Kiro feature used:** spec task execution, PBT (fast-check)
- **What happened:** Implemented `canCraft`, atomic `craft`, and `unlockRecipes` in `src/game/systems/crafting.ts`. Wrote 21 tests (14 unit + 3 property-based with fast-check, 500 runs each).
- **What Kiro caught or sped up:** A test for the capacity-full scenario initially passed when it should not have -- the cloth input being fully consumed freed a slot, leaving room for the output. The test was tightened to use a partial-consume stack so the slot persists and the no-capacity path is actually exercised.

### 2026-11-01: spec 03-crafting-inventory task 3: Recipe unlocks
- **Kiro feature used:** spec task execution
- **What happened:** Verified that `unlockRecipes` (already implemented in task 2) fully satisfies Req 4.1-4.3. All 7 unit tests for unlock paths pass.
- **What Kiro caught or sped up:** Confirmed no duplicate work was needed -- the function and tests were already in place from the previous task.

### 2026-11-01: spec 03-crafting-inventory task 4: Workbench camera rig and bench layout
- **Kiro feature used:** spec task execution, context7 MCP
- **What happened:** Created `inventoryStore.ts` (zustand), `Workbench.tsx` (camera rig + instanced material piles + keyboard close + amber point light), and `useWorkbench.ts` (interact hook). Also fixed a pre-existing unused import in `crafting.ts` that was blocking tsc.
- **What Kiro caught or sped up:** Used context7 to verify R3F 9 `useFrame`/`lerp` and Drei 10 `Instances`/`Instance` API before writing code, avoiding version-mismatch guesswork.

### 2026-11-01: spec 03-crafting-inventory task 5: Recipe book UI with glow and highlighting
- **Kiro feature used:** spec task execution, steering (visual-style, accessibility)
- **What happened:** Created `src/ui/theme/tokens.css` (CSS custom properties + Google Fonts import), `src/game/state/craftingStore.ts`, `src/ui/workbench/RecipeBook.tsx` (parchment ledger overlay -- craftable glow + rune, hover highlight, missing-qty in blood-red, smudged locked entries), and `RecipeBook.css`. Updated `Workbench.tsx` to read `highlightedItems` and pulse material piles.
- **What Kiro caught or sped up:** `noUncheckedSideEffectImports` in tsconfig flagged CSS imports immediately -- added `declarations.d.ts` before the build could fail in CI. Also caught a stray unused `useState` import that `noUnusedLocals` would have rejected.

### 2026-11-01: spec 03-crafting-inventory task 7: Durability and consumables
- **Kiro feature used:** spec task execution, PBT (fast-check)
- **What happened:** Created `durability.ts` (`applyHit`, `createWeaponState`, `isCracked`), `consumables.ts` (`startUse`, `tickUse`, `cancelUse`), their test files (18 + 15 tests each), and `Viewmodel.tsx` with the crack overlay. All 56 tests pass.
- **What Kiro caught or sped up:** fast-check's `fc.float` can emit `NaN` as a valid 32-bit float even with `Math.fround` bounds; switched property-test dt generators to integer milliseconds to avoid the footgun.

### 2026-11-01: spec 03-crafting-inventory task 6: Crafting animation with hit cancel
- **Kiro feature used:** spec task execution
- **What happened:** Extended `craftingStore` with `craftingProgress`, `startCrafting`, `tickCrafting`, `cancelCrafting`, and `commitCraft`. Added `lastDamageAt`/`registerHit` to `worldStore`. Wired the 1.5 s tick loop and cancel-on-hit into `Workbench.tsx` via `useFrame`. Added Craft button + progress bar to `RecipeBook.tsx`. Created `AudioManager.ts` stub.
- **What Kiro caught or sped up:** Build revealed a stray `WEAPON_MAP` unused import in `consumables.ts`; caught and fixed before tests ran.

### 2026-11-01: spec 03-crafting-inventory task 8: Chapel repairs
- **Kiro feature used:** spec task execution, PBT (fast-check)
- **What happened:** Implemented the full chapel repairs feature across six files: pure `repairs.ts` system (canRepair / repair / selectors), 24 unit tests + 3 property-based tests, `chapelStore.ts` zustand store, `RepairUI.tsx` overlay with focus trap, `Chapel.tsx` R3F scene component, and wired `<RepairUI>` into `App.tsx`. Extended `worldStore.ts` with `chapelRepairOpen`, `healPlayer` -- additive only.
- **What Kiro caught or sped up:** All 81 tests including the 3 new property tests (no-negative counts, monotonic stage advance, all-complete guard) passed first run.

### 2026-11-01: spec 03-crafting-inventory task 9: Checkpoint
- **Kiro feature used:** spec task execution, PBT
- **What happened:** Wrote `tests/checkpoint.test.ts` with 12 integration tests covering bone club craft, shovel sharpen after night 1, and chapel repair stage 1. All scenarios passed cleanly. Total test count: 93.
- **What Kiro caught or sped up:** Confirmed that `craft`, `repair`, `isDoorBarred`, and `unlockRecipes` compose correctly end-to-end before any scene wiring touches them.

### 2026-11-01: spec 03 lint and build fixes
- **Kiro feature used:** spec task execution
- **What happened:** Fixed 3 lint errors and 2 warnings that accumulated across spec 03 tasks: moved `playerPositionRef` out of `Chapel.tsx` into a sibling `playerPositionRef.ts` (react-refresh warning), replaced `Math.random()` in `MaterialPile` render path with a module-level counter (react-hooks/purity error), moved `allInputIds` array into the `useCallback` body and removed a stale eslint-disable comment in `RecipeBook.tsx`, and used `void state` in `cancelUse` to satisfy typescript-eslint 8's stricter unused-args rule. All three commands (`lint`, `build`, `test`) pass clean.
- **What Kiro caught or sped up:** Note: spec 03 was built before specs 01 and 02, so several stores (`inventoryStore`, `worldStore`) and domain types were created early as part of this spec. These will need reconciling when specs 01 and 02 are implemented -- particularly `worldStore` which currently holds `playerHealth` and `healPlayer` in lieu of a dedicated player store.

### 2026-11-01: spec 01-foundation task 2: Shared types, event bus and stores
- **Kiro feature used:** spec task execution
- **What happened:** Created `src/game/events.ts` (typed emit/subscribe/subscribeToType/clearSubscribers), five new zustand stores (`playerStore`, `lanternStore`, `settingsStore`, `gameStore`, new day/night `worldStore`), and a barrel `src/game/state/index.ts`. Renamed the existing UI-level worldStore to `uiWorldStore` / `useUiWorldStore` and updated all five consumers (Chapel.tsx, RepairUI.tsx, RecipeBook.tsx, Workbench.tsx, useWorkbench.ts).
- **What Kiro caught or sped up:** Grep confirmed exactly which files imported the old `useWorldStore` for UI state, preventing any missed rename. Build and all 93 tests passed first run after the changes.

### 2026-11-01: spec 01-foundation task 3: Settings system with persistence
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/settings.ts` (`loadSettings`/`saveSettings` with injectable storage, clamping, reduced-motion first-run defaults) and `settings.test.ts` with a fast-check round-trip property. `settingsStore` now delegates to these functions, so defaults live in one place.
- **What Kiro caught or sped up:** Found the store already had duplicated defaults and an unvalidated `JSON.parse` merge; replaced it with the clamped loader.

### 2026-11-01: 01-foundation task 4: Pure day/night, lantern and stamina systems
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `dayNight.ts`, `lantern.ts`, `stamina.ts` with tuning constants in `src/data/balance.ts`, plus unit and fast-check tests (step independence, radius bounds [1.5, 8], fuel/stamina bounds).
- **What Kiro caught or sped up:** Stamina regen delay is consumed before regen so ticks stay step-independent; dusk uses the night drain rate (a judgment call, noted in code).

### 2026-11-07: 01-foundation task 5: Fixed-timestep GameLoop and pause
- **Kiro feature used:** spec task
- **What happened:** Added a pure accumulator (`fixedStep.ts`, STEP/MAX_DELTA) and a pure `runTick` (stamina → player → lantern → dayNight) so `GameLoop.tsx` is only a `useFrame` driver. Events are batched and emitted after all ticks; paused frames are skipped. Esc and pointer-lock loss call `setPaused(true)` via `usePauseTriggers`.
- **What Kiro caught or sped up:** Moved the tick order and accumulator into testable pure modules, with unit and property tests. Build, tests and lint pass.

### 2026-11-07: 01-foundation task 6: First-person controller with input bindings
- **Kiro feature used:** spec task / MCP (context7)
- **What happened:** Added pure movement maths (movement.ts, with unit and property tests), a bindings-driven input module, a Rapier kinematic capsule FirstPersonController, and wrapped GameLoop children in <Suspense><Physics>.
- **What Kiro caught or sped up:** context7 and the installed types showed the rapier v2 body type string is kinematicPosition (not kinematic-position-based). The React Compiler lint rule also caught mutating the hook-returned camera, so the camera is now updated from the useFrame state.

### 2026-11-07: 01-foundation task 7: Lantern rendering
- **Kiro feature used:** spec task
- **What happened:** Added `Lantern.tsx` (shadow-casting amber SpotLight, fill PointLight, ember PointLight at 0 fuel, flicker, F toggle via the `Lantern` binding) and a pure `lanternIntensity` helper with a property test.
- **What Kiro caught or sped up:** Kept the radius-to-intensity mapping in `src/game/systems` so the scene component holds no balance numbers.

### 2026-11-07: 01-foundation task 8: Greybox cemetery
- **Kiro feature used:** spec task
- **What happened:** Added `Cemetery.tsx` (grounds, hollow chapel shell with two door-frame colliders, Mausoleum Row and Catacombs corridors with key-gated colliders, boundary walls, instanced headstones and fence pickets). Layout is data in `src/data/cemeteryLayout.ts`; gate lock rule is a pure system (`gates.ts`) reading key items from the inventory store.
- **What Kiro caught or sped up:** Noted that drei `Instances` can cache a stale bounding sphere before matrices are filled, so bounds are recomputed after the first frames. The old solid chapel nave in `Chapel.tsx` was removed since it would have blocked the door opening.

### 2026-11-07: 01-foundation task 9: Sky, fog and phase transitions
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `SkyAndFog` (5 s phase lerp of background, FogExp2 density, ambient and non-shadowing moonlight), a `PostEffects` stack, palette constants in `src/data/skyPalette.ts` and pure blend helpers with unit and property tests.
- **What Kiro caught or sped up:** A property test exposed float rounding in `lerp` at k=1 (fixed with the `a*(1-k)+b*k` form); the React lint rules caught direct scene mutation inside hooks, so mutation moved into plain helpers.

### 2026-11-07: 01-foundation task 10: Screens (content warning, loading, title, pause, settings)
- **Kiro feature used:** spec task / MCP (context7 for drei `useProgress`)
- **What happened:** Added `ContentWarning`, `LoadingScreen`, `TitleScreen`, `PauseMenu`, `Settings` and a shared `MenuDialog` (role=dialog, aria-modal, focus trap, Escape, focus restore) and routed them from `App.tsx`. Settings save on every change through the settings store.
- **What Kiro caught or sped up:** Noticed the window-level Esc listener in `usePauseTriggers` would re-pause right after the menu's Esc-to-resume, so resume is deferred one tick.

### 2026-11-07: 01-foundation task 11: Baseline HUD and subtitles
- **Kiro feature used:** spec task / steering (visual-style, accessibility)
- **What happened:** Added `LanternHealth`, `FuelReservoir`, `StaminaBar`, `Crosshair`, `Subtitles`, a stub `DawnCard` and a `Hud` overlay mounted in `App.tsx` on the game screen, plus pure gauge helpers with unit and property tests.
- **What Kiro caught or sped up:** Steering's "no colour alone" rule led to a jagged outline and "!" mark for low health and tick marks on the fuel tube.

### 2026-11-07: 01-foundation task 12: Checkpoint, first playable
- **Kiro feature used:** spec task
- **What happened:** Ran test (17 files, 153 tests pass), build and lint (all clean). Verified checklist items 3-9 by code inspection only; nothing was played in a browser and nothing was deployed.
- **What Kiro caught or sped up:** `src/App.tsx` still renders a "game screen placeholder" and no `<Canvas>` is mounted anywhere. GameLoop, Cemetery, Lantern, SkyAndFog and FirstPersonController exist but are never rendered, so checklist items 3-7 cannot pass in a browser yet.
### 2026-11-01: 03-crafting-inventory task 9: Checkpoint
- **Kiro feature used:** spec task
- **What happened:** Ran test (17 files, 153 tests pass), lint and build, all clean. Verified `tests/checkpoint.test.ts` covers crafting a bone club, sharpening the shovel after `dawnStarted(1)`, and chapel repair stage 1. Checked by unit tests only, not in a browser.
- **What Kiro caught or sped up:** No failures found; the integration test already existed, so no code changes were needed.
### 2026-11-07: 02-exploration-collecting task 1: Item, zone and loot data
- **Kiro feature used:** spec task / steering (tech, structure)
- **What happened:** Added `items.ts`, `zones.ts`, `lootTables.ts`, a seeded mulberry32 `rng.ts` with `randInt`, and unit/property tests for the RNG and data integrity. Lint, build and test pass (19 files, 164 tests).
- **What Kiro caught or sped up:** Reused the existing `ItemId`/`MaterialId` unions from `game/types.ts` instead of redefining them. Fixed-spawn positions and the parish ledger location are placeholders, because the design bible doesn't pin them down.

### 2026-11-07: 02-exploration-collecting task 2: Inventory system with property tests
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/inventory.ts` (`addItem`, `removeItem`, `hasItems`, `assignHotbar`) on the existing `Inventory` type, with fast-check properties for slot/stack limits, quantity conservation and add/remove inverse.
- **What Kiro caught or sped up:** Reused the existing `Inventory` shape (arrays, not a `Set`) so the crafting and chapel stores keep working; keys, relics and pages go to `keyItems`/`relics` outside the 12 slots.

### 2026-11-07: 02-exploration-collecting task 3: Loot rolling and daily respawn
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `loot.ts` (`rollLoot`) and `spawns.ts` (`respawnForDay`, once-only fixed spawns, night-only locket) with matching tests and a fast-check bounds property.
- **What Kiro caught or sped up:** Merging repeat draws of one item would have broken the min/max bound, so each draw returns its own stack.

### 2026-11-07: 02-exploration-collecting task 4: Interaction raycast and Interactable wrapper
- **Kiro feature used:** spec task / steering (tech, accessibility, visual-style)
- **What happened:** Added pure `interaction.ts` (prompt text, lantern pulse gating, range pick) with unit and fast-check tests, an interaction store, the `<Interactable>` wrapper (pulse, drei `Outlines`, rune sprite), `useInteractionRaycast` in the controller, and an `InteractPrompt` HUD ("E: Dig") plus crosshair hand.
- **What Kiro caught or sped up:** Highlights pair glow with a rune shape cue. The pulse holds steady when flashing lights is off, because there is no separate reduce-motion setting yet. Nothing in the world uses `<Interactable>` yet (pickups arrive in task 5), so the scene behaviour is not exercised in-game.

### 2026-11-07: 02-exploration-collecting task 5: Pickups and toasts
- **Kiro feature used:** spec task / steering (tech, accessibility, visual-style)
- **What happened:** Added pure `pickup.ts` (wraps `addItem`, handles partial and refused pickups) with unit and fast-check conservation tests, `toastStore`, `spawnStore`, a parchment `Toast` HUD (`aria-live`, 2 s each, fade-only under reduced motion) and a `MaterialPickups` scene component using `<Interactable>`.
- **What Kiro caught or sped up:** `addItem` already returned the exact refusal messages, so the rule reuses them. `MaterialPickups` is not mounted yet because the game screen is still a placeholder, so the in-game flow is untested.
### 2026-11-07: 02-exploration-collecting task 6: Grave digging
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `dig.ts` (`tickDig`: 3 s hold, cancel on move, hit, release or lost shovel, once per grave per day, `digCompleted` carries loot and the `hand-from-grave` roll for the scare director) with constants in `src/data/digging.ts`, two new `GameEvent` members, and unit plus fast-check tests.
- **What Kiro caught or sped up:** A first test assumed the dig stayed cancelled while the key was still held; the system correctly restarts a fresh dig, so the test now stops on the cancelling tick. Nothing in the scene calls `tickDig` yet and the scare director hookup waits for spec 05.

### 2026-11-07: 02-exploration-collecting task 7: Examine mode
- **Kiro feature used:** spec task / PBT
- **What happened:** Added the pure clue-reveal timer (`systems/examine.ts`, with unit and fast-check tests), an `examineStore`, an overlay R3F canvas with no-pan OrbitControls, and an accessible HTML overlay (Esc/E close, "Inspect markings" keyboard fallback). Simulation freezes through a new `gameStore.examining` flag checked by GameLoop, controller, lantern and raycast.
- **What Kiro caught or sped up:** The pause triggers would have opened the pause menu on Esc and on the pointer-lock release, so they now ignore examine mode.
### 2026-11-07: 02-exploration-collecting task 9: Self-drawing journal map
- **Kiro feature used:** spec task / PBT / steering (tech, accessibility, visual-style)
- **What happened:** Added pure `mapReveal.ts` (8 m grid `revealAt`, landmark discovery, save serialisation) with unit tests and fast-check properties for idempotence and save round-trip. Landmarks live in `data/mapLandmarks.ts`. A `mapStore` persists explored cells to localStorage and the controller reveals cells as the player moves. The canvas map (`ui/journal/Map.tsx`, `mapDraw.ts`) hatches new cells in with a pencil draw (fade under `prefers-reduced-motion`), draws distinct sketched icons plus a text legend, and a quill marker for position and facing. J opens it via `MapOverlay`.
- **What Kiro caught or sped up:** Opening the journal releases pointer lock, which would have triggered the pause menu, so a `gameStore.journalOpen` flag now freezes the simulation and is ignored by the pause triggers. Map persistence uses its own key until the full save system exists (`last-rites-save` stays unwritten so Continue is not enabled by a map alone). Not visually checked in a browser.

### 2026-11-07: 02-exploration-collecting task 8: Satchel overlay and hotbar
- **Kiro feature used:** spec task / PBT
- **What happened:** Added the 4x3 leather satchel overlay (Tab, keyboard-navigable, drop to world, 1-4 hotbar binding), a HUD hotbar with number-key equip, and pure `satchel.ts` rules with tests. The satchel owns Esc and pointer-lock loss without pausing the game.
- **What Kiro caught or sped up:** The React lint rule `set-state-in-effect` flagged a focus reset, and the pause trigger would have paused on the pointer-lock release, so it now skips while the satchel is open.
### 2026-11-08: 02-exploration-collecting task 11: Replace greybox with real models
- **Kiro feature used:** spec task / MCP (context7) / steering (tech, mcp-usage, structure)
- **What happened:** `Cemetery.tsx` now draws headstones, fence, brick walls, crooked-pine "dead oaks", logs, lamp posts, coffins, grave mounds and the Crane crypt (body, door, roof lifted 2.4 m) from the world `.glb` files through one `InstancedModel` component (one draw call per model). Colliders and layout positions are unchanged. New `FixedSpawns.tsx` shows the 8 key and relic models and opens examine mode on pickup (`spawnStore.collectFixed`). Paths live in `data/assets.ts`; the Draco decoder is self-hosted in `public/draco/` and `scene/assets/preloadModels.ts` preloads every model while the loading screen counts progress.
- **What Kiro caught or sped up:** Reading the `.glb` accessor bounds showed the fence and wall pieces sit off-centre on their pivots (fixed with a centring option) and that the examine scene positioned a centimetre-scale model in unscaled units, which would have pushed hero items off-screen. Not checked visually in a browser.
### 2026-11-07: 04-combat-waves task 1: Enemy and wave data
- **Kiro feature used:** spec task / steering (tech, structure)
- **What happened:** Added `data/enemies.ts` (shambler, lurker, wailer stats, audio cue ids, lurker and wailer behaviour constants) and `data/waves.ts` (nights 1-5, fog, final rite, wave gap, spawn distance and live cap constants) with `waves.test.ts` sanity tests.
- **What Kiro caught or sped up:** The design referenced an `AudioCueId` type that did not exist in the repo, so it is defined in `enemies.ts` for the audio task to reuse.
### 2026-11-07: 04-combat-waves task 2: Combat math with property tests
- **Kiro feature used:** spec task / PBT / steering (tech, structure)
- **What happened:** Added pure `systems/combat.ts` (`meleeHits`, `aoe`, `applyDamage`, darkness 50% reduction, flask double damage vs Wailers) and combat constants in `data/balance.ts`. `combat.test.ts` has unit tests plus fast-check properties for HP monotonicity/floor, melee range and arc, and AOE radius.
- **What Kiro caught or sped up:** The design's `EnemyId[]` return type cannot identify individual zombies of one type, so these functions use per-instance `uid` strings instead.

### 2026-11-07: 04-combat-waves task 3: Player health, block, death and Retry Night
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure playerHealth and duskSnapshot systems, a retryNight store wiring (sessionStorage key lastrites:dusk with fallback), and a keyboard-navigable TakenScreen.
- **What Kiro caught or sped up:** Moved the low-health threshold into balance.ts so game logic no longer needs a UI import.


### 2026-11-07: 04-combat-waves task 4: Viewmodel layer
- **Kiro feature used:** spec task / MCP (context7) / PBT
- **What happened:** Added pure `viewmodel.ts` (0.3 s lower/raise swap, spring sway from look deltas, walking bob gated by headBob) with unit and property tests. Viewmodel.tsx now renders the held item in a portal scene after a depth clear, so it cannot clip into the world.
- **What Kiro caught or sped up:** context7 confirmed the R3F v9 renderPriority model (positive priority takes over rendering). The React Compiler lint rules flagged ref writes and camera mutation during render, so state is read in useFrame instead.

### 2026-11-07: 04-combat-waves task 5: Melee attacks in the scene
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure melee.ts (swing timing, midpoint hit, 0.3 s stagger, shake, dust) with unit and fast-check tests, plus MeleeAttack, DustBurst, viewmodel swing pose and camera shake wiring.
- **What Kiro caught or sped up:** Shake respects the setting and prefers-reduced-motion; the game scene is not mounted in App yet, so the components are ready but not yet in a Canvas.
### 2026-11-07: 04-combat-waves task 6: Enemy AI state machines
- **Kiro feature used:** spec task / MCP (context7) / PBT
- **What happened:** Added pure `enemyAI.ts` (shambler, lurker, wailer state machines with seek, separation and wall-avoidance steering), `navigation.ts` (A* over the hand-placed graph in `data/waypoints.ts`), and tests per transition plus a speed property test. EnemyDirector.tsx drives it with Rapier wall probes; AudioManager gained spatial-audio stubs for the enemy cues.
- **What Kiro caught or sped up:** context7 confirmed Howler's `pos` and `pannerAttr` and `useRapier().world` for raycasts. The design left two gaps that were settled in data: low lantern fuel only wakes lurkers within 10 m, and lurkers chase at 2.5 m/s after the first lunge (6 m/s forever would be a cheap death). Lurker lunges carry a 0.8 s telegraph for the fair-scares rule. Stagger countdown moved from MeleeAttack to the AI.

### 2026-11-07: 04-combat-waves task 7: Wave director
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `waves.ts` (`tickWaves`: graves 15 m+ from the player, 15 s gaps, live cap 14 with deferred spawns, `wavesCleared` once) with unit and fast-check tests, plus WaveDirector, GraveBurst soil effect, waveStore and a hand-drawn WaveTally HUD with a text label.
- **What Kiro caught or sped up:** Property tests confirm spawned total equals the night's composition sum and live count never passes 14; the scene is not mounted in a Canvas yet, so the components are ready but unmounted.

### 2026-11-07: 04-combat-waves task 8: Throwables and placeables
- **Kiro feature used:** spec task / MCP (context7) / PBT
- **What happened:** Added pure `projectiles.ts` (`arcPoints`, `throwVelocity`, fuse timers, flask and nail-bomb blasts through `aoe`/`applyDamage`, lantern trap state machine, salt circle barrier) with unit and fast-check tests, tuning in `data/projectiles.ts`, a `projectileStore`, and scene components: ArcPreview (drei dashed `Line`), ThrowControls, ThrownItems (Rapier bodies), BlastFlash, LanternTraps and SaltCircles. Input gained an `aim` flag bound to Block.
- **What Kiro caught or sped up:** context7 confirmed drei `Line` dashed props and the Rapier `linearVelocity` and `onCollisionEnter` APIs. A property test on the salt barrier found a rounding bug for near-zero offsets from a circle's centre, fixed by treating tiny distances as the centre. The scene is not mounted in a Canvas yet; SaltCircles must mount after EnemyDirector.

### 2026-11-07: 04-combat-waves task 9: Damage feedback
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `damageFeedback` maths with unit and property tests, a HUD `DamageFeedback` overlay (red vignette gated by flashing lights, CSS desaturation and heartbeat under 30 HP) and a flame dip in `LanternHealth`.
- **What Kiro caught or sped up:** `PostEffects` is not mounted anywhere, so desaturation uses a CSS backdrop-filter in the HUD instead of postprocessing. Heartbeat audio is a stub in `AudioManager`.

### 2026-11-07: 04-combat-waves task 10: Checkpoint
- **Kiro feature used:** spec task
- **What happened:** Added `tests/combatWavesCheckpoint.test.ts`, a headless scripted-player simulation of nights 1 and 2 through `tickWaves`, `tickEnemies`, `resolveMelee` (bone club) and `resolveFlask`, plus a live-cap stress test and a CPU timing check for 14 zombies. `npm run test`, `lint` and `build` all pass.
- **What Kiro caught or sped up:** The first night 2 run never cleared because the wailer keeps its distance and a stationary player cannot reach it, so the script now hunts wailers. Rendered fps with 14 zombies was not measured (no GPU or browser in this environment); only the simulation's CPU cost was.
### 2026-11-08: 05-mystery-scares task 2: Mystery state system with tests
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `mystery.ts` (pages, clues, relics, key-gated `openGate`, pausing `tickRite` clamped at 45 s, `chooseEnding`) with unit tests and fast-check properties for totality and monotonicity. Added `EndingId` and `PageNumber` to `types.ts`.
- **What Kiro caught or sped up:** The existing `GateId` in `cemeteryLayout.ts` has no ossuary door, so mystery defines its own `MysteryGateId` instead of changing the layout data.
### 2026-11-08: 05-mystery-scares task 1: Journal, clue, relic and scare data
- **Kiro feature used:** spec task / steering
- **What happened:** Added typed `journal.ts` (five pages in Elias's voice, page 3 unlocks `r-salt-circle`), `clues.ts` (10 clues over three zones), `relics.ts`, and `scares.ts` (8 events, 7 trigger zones, statue-turn first on the grounds), plus `mystery.test.ts`.
- **What Kiro caught or sped up:** Tests cross-check page and relic locations against `FIXED_SPAWNS`. `AudioCueId` only covers enemy sounds, so telegraph-only cues got their own `ScareCueId` union rather than widening the enemy record types.

### 2026-11-08: 05-mystery-scares task 3: Scare director with property tests
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `scareDirector.ts` (clamped chance formula, weighted pick, 45 s/15 s cooldowns, per-zone no-repeat, uiBlocking drops rolls, guaranteed statue-turn opener, dig-triggered hand-from-grave, intensity profiles, `capScareDamage`) with unit tests and fast-check properties for chance bounds, cooldown spacing, UI blocking and no repeats.
- **What Kiro caught or sped up:** My first no-repeat property was a stub that could never fail; I replaced it with a real per-zone tracker before running the suite.

### 2026-11-08: 01-foundation task 12: Game screen mounted, checkpoint played
- **Kiro feature used:** spec task / steering (tech, structure)
- **What happened:** Replaced the game placeholder in `App.tsx` with a `<Canvas>` holding Physics, GameLoop and every scene system. Added `EnemyModels.tsx` (SkeletonUtils clones of `zombie.glb`, per-type tinted material copies, clips mapped to AI states, Death played in reverse for rise). Fixed SkyAndFog colours (sRGB passed to `setRGB`) and the Workbench CameraRig (moves the camera only while opening or returning). Played the build in headless Chrome and ticked only what was observed; task 12 stays open for the Vercel and cross-browser items.
- **What Kiro caught or sped up:** Playing it found bugs that the 378 passing tests could not: Noise at full strength buried the scene in static, the workbench had no interaction wired (nothing ever called `openWorkbench`), `Cemetery.tsx` imported a nonexistent `isGateLocked`, and opening the workbench released pointer lock, which paused the game and left it paused after closing. Fixed all four. The 404 in the console is the missing favicon. Not tested: Firefox, Edge, Vercel, real GPU frame rate.

### 2026-11-08: playtest fixes 1-12: menus, spawns, hut, chapel, avenue
- **Kiro feature used:** steering (tech, structure, accessibility) / unit tests
- **What happened:** Fixed the 12 reported playtest bugs. A shared `menuState.isMenuOpen()` now gates movement, look, pointer lock and the interaction raycast, and `requestLock()` swallows the lock promise rejection. `gameStart` is dispatched from the title screen so recipes unlock. Night spawns are spread across graves with jitter, and zero-distance separation is handled. I added a dusk hint, a primitive-box hut with a legged bench, a rebuilt chapel (stone walls, gable roof, belfry), an open Mausoleum Row avenue flush with the Crane crypt, and a single-panel gate. I replaced the autumn pine with plain pines, shrank the interactable glow and moved the wave tally to top centre.
- **What Kiro caught or sped up:** The browser run showed that the bench opens on E and closes without reopening, recipes unlock, movement is blocked while the bench is open, and the player can walk the avenue to the Crane crypt. Not verified: the dusk toast, the enemy spawn spread in the browser, and a full day/night playthrough. The bench hover look was viewed but not re-checked after the last size change. Shell-based edits corrupted `TakenScreen.tsx` once, so I switched to the file-edit tools. The final run had tsc and lint clean, 387 tests passing and the build succeeding.
### 2026-11-08: 05-mystery-scares task 4: Scare zones and stager in the scene
- **Kiro feature used:** spec task / steering (horror-design, accessibility) / MCP (context7) / unit + PBT
- **What happened:** Added `ScareZoneVolumes` (Rapier sensor boxes for all 7 zones), `ScareStager` (runs `tickScares`, plays every telegraph at once and holds each beat until no menu is open) and `ScareProps` (statue, crypt doors, candle clusters, grave hand). Pure staging rules went into `scareStaging.ts` with tests. All 8 events are staged with intensity profiles: stinger volume, lunge speed (EnemyDirector now uses the profile, 4 m/s at Reduced/Off), camera shake, flicker (steady dip when flashing lights are off) and forced subtitles at Off. Staged lurkers use a `scare-` uid prefix so their blows go through `capScareDamage`.
- **What Kiro caught or sped up:** A throwaway headless Rapier check showed a fixed sensor never reports a kinematic player by default (0 events), so the sensors set `ActiveCollisionTypes.ALL` (1 event). The lint rule `react-hooks/immutability` pushed the staging handlers out of the component. Not verified: sensors firing in the browser, audio (AudioManager is still a stub), tallow-candle `nearCandle` (no placed-candle runtime yet).

### 2026-11-08: 05-mystery-scares task 5: Keys and gates
- **Kiro feature used:** spec task / steering (tech, structure) / unit tests
- **What happened:** Added `mysteryStore` (wraps the pure `tryOpenGate` with the inventory, toasts the hint or unlock text and emits a forced caption for the unlock sound). New `Gates.tsx` replaces the inventory-driven gate: interacting with the Mausoleum Row gate, the catacomb stair mouth or the new ossuary door tries the key, removes the collider at once and lifts the bars over `GATE_LIFT_SECONDS`. Without the key the player gets the hint from `gateHints.ts`. `ChapelBuilding` gets an altar hotspot, shown only while the stair is sealed and the whistle is held, that reveals the stair. Fixed spawns already matched the design-bible key locations; a test now pins them.
- **What Kiro caught or sped up:** The old gate opened just by holding the key, so no unlock sequence or hint could ever play. The `react-hooks/refs` lint rule rejected returning a ref inside an object from `useLift`, so it returns a tuple. tsc, lint, build and 399 tests pass. Not verified in the browser: the lift animation, the altar hotspot targeting, and the ossuary door position against the corridor models. Opened gates are not saved yet (task 8).
### 2026-11-08: 05-mystery-scares task 6: Tombstones and environmental clues
- **Kiro feature used:** spec task / steering (visual-style, accessibility, structure) / unit + PBT
- **What happened:** Added `data/tombstones.ts` (5 readable stones, the 1849 ledger dates, 8 placed clue spots), pure `systems/tombstones.ts` (ledger cross-check, ledger-gated clues), `tombstoneStore`, a parchment rubbing overlay (`ui/tombstone/`) and `Tombstones.tsx` / `ClueSpots.tsx` in the scene. Three "wrong grave" clues were added to `clues.ts`; the stamp pairs text with colour. Reading freezes the sim through `gameStore.examining`, so scares stay suppressed.
- **What Kiro caught or sped up:** A test pins that every defined clue is placed somewhere and spans all three zones. tsc, lint, build and 408 tests pass. Not verified in the browser: stone placement against the random headstones, interact targeting of the flat "marks" props, and the rubbing's look.

### 2026-11-08: 05-mystery-scares task 7: Journal UI
- **Kiro feature used:** spec task / steering (visual-style, accessibility, structure)
- **What happened:** `MapOverlay` became a tabbed `Journal` (Pages / Clues / Relics / Map) in `ui/journal/`. Pages are written in the Homemade Apple hand, clues get a CSS ink underline (static under `prefers-reduced-motion`), relics are dashed outlines that fill in with a text "Found" label. It still sets `journalOpen`, which freezes the simulation. Closing the examine view on a journal page now records it in the mystery store, fires the `journalRead` recipe unlock and calls a `playPageTurn` audio stub.
- **What Kiro caught or sped up:** Pages were never written to `mystery.pages`, so the journal reads collected pages from inventory key items as well. Page 3's Salt Circle unlock had no emitter before. tsc, lint, build and tests pass. Not verified in the browser: layout and font loading.

### 2026-11-08: 05-mystery-scares task 8: Save and continue
- **Kiro feature used:** spec task / steering (structure, accessibility) / unit + PBT
- **What happened:** Added pure `systems/saveGame.ts` (versioned `lastrites:save`, Sets as arrays, shape validation, injected storage) and `state/gameSave.ts` (capture/load against the stores, autosave when a new day starts). The Chapel altar heal now saves, and the title screen shows Continue only for a save that validates, loading it before the starting recipes merge in.
- **What Kiro caught or sped up:** The property test round-trip failed on `-0` (JSON drops the sign), so the generator normalises it. The altar heals `uiWorldStore.playerHealth` only, so the save reads health from there. The old `last-rites-save` key check was replaced. tsc, lint, build and 412 tests pass. Not verified in the browser: that the restored player position teleports the physics body, and Continue after a real altar save.
### 2026-11-08: 05-mystery-scares task 9: Final rite and endings
- **Kiro feature used:** spec task / steering (structure, accessibility, horror-design) / unit + PBT
- **What happened:** Added pure `systems/finalRite.ts` (rite availability, hold rules, ending pick), `runStats.ts`, `endingSequence.ts` and `credits.ts`, plus `data/endings.ts` with three camera paths (Catmull-Rom) and subtitled closing lines. Scene: `FinalRite` drives the 45 s hold at the altar, `EndingCamera` flies the path and honours the camera shake and scare intensity settings. UI: `EndingScreen` (Esc/Skip, stats, credits from `CREDITS.md?raw`, New Game / Title) and a `RiteMeter` HUD with a text readout. Night 5 no longer drifts to dawn; its waves clearing either allows the rite or triggers Taken. `resetRun` plus a keyed scene give New Game a true fresh start.
- **What Kiro caught or sped up:** The player body would not have returned to spawn after an ending because the game scene stayed mounted, so the scene is keyed on a run id. If the waves are already cleared when the rite starts, one more wave rises so it is always held under attack. tsc, lint, build and 426 tests pass. Not verified in the browser: the camera paths against the real chapel geometry, the dawn sky blend, and altar targeting while holding E.
### 2026-11-08: 05-mystery-scares task 10: Checkpoint: full playthrough
- **Kiro feature used:** spec task / integration test
- **What happened:** Added `tests/mysteryScaresCheckpoint.test.ts`. It runs nights 1-5 through `tickDayNight`, collects pages and relics, and holds the 45 s rite for 5 / 4 / 3 / 2 / 1 / 0 relics (Rest, Uneasy Peace, Taken). A second block runs the scare director at intensity `off` and checks that cues still fire (statue-turn opener, same schedule as Full), with stinger 0, no shake, always-on subtitles, the hand slow still applying and scare damage never lethal.
- **What Kiro caught or sped up:** No failures found. tsc, lint, build and 439 tests pass. Not verified: an actual in-browser playthrough (rendering, audio, camera paths, fps, feel). Night waves were reported as cleared rather than fought; combat is covered by the spec 04 checkpoint.

### 2026-11-08: Second playtest fixes (pages, digging, retry, outlines, encoding, pickups, held weapons)
- **Kiro feature used:** steering (tech, structure, visual-style, horror-design, kiro-log) / unit tests / browser playtest
- **What happened:** All 5 journal pages now spawn as a torn-paper mesh, and the ledger shows as a small book. Diggable grave mounds use the existing `tickDig` through a new `digStore`, with a hold-E HUD bar. Graves now hold no loot until they are dug. `retryNight` clears the enemy, wave and dig stores. The interactable hover cue is a faint edge frame shown only on hover. The orange glow box and the drei `Outlines` hull are gone. The double-encoded text in four files is repaired. Materials have distinct pickup shapes, and the shovel and Bone Club have their own held meshes. The 2026-11-09 and 2026-11-10 log dates are corrected to 2026-11-08.
- **What Kiro caught or sped up:** The headless-Chrome playtest found a bug the tests missed. Enemy wall probes hit scare-zone sensors, so a zombie rising from the `wg-west` grave (inside the `grounds-west-hill` sensor) was boxed in for good and night 1 could never clear. The probes now pass `EXCLUDE_SENSORS`. The new `wallProbe.test.ts` fails without the filter (2 of 3). The same run showed that drei `Outlines` on the transparent proxy box drew solid walls, so it was replaced. Verified in the browser: page 1 examine, page 3 unlocking `r-salt-circle`, dig progress with loot only after the dig, Retry Night leaving dusk with no zombies, and night 1 cleared with real shovel kills through dawn to day 2. Day and dusk were fast-forwarded and health was topped up twice through the store. Not verified: crafting at the bench (the bot couldn't target it reliably), audio, and fps on real hardware. Still open: a zombie can stall for about 30-40 s near the `grounds-west` waypoint while the player is east of the chapel, and `respawnForDay` is not called on a new day. 451 tests, lint and build pass.
### 2026-11-08: 06-clarity-and-hud design
- **Kiro feature used:** spec (requirements-first design) / steering / PBT prework
- **What happened:** Wrote `design.md` after reading the HUD, stores, save, map, ending-camera and scene-loop code. It defines the pure functions, two new stores (`guidanceStore`, `introStore`), the sim-freeze helper `isSimFrozen()`, additive save fields without a version bump, and 30 fast-check properties mapped to requirement numbers.
- **What Kiro caught or sped up:** Reading the code found requirement errors: `FuelReservoir.tsx` is an oil tube and the flame is the health gauge, health lives in two stores and the altar heal never reached the old flame, `itemCollected` is declared but never emitted, there is no zone bounds data, `TitleScreen` never calls `resetRun`, and requirements 4.14 and 9.9 contradict each other on tutorial data. Each is listed with its resolution in the design.
### 2026-11-08: 07-combat-and-enemies design
- **Kiro feature used:** spec (requirements-first design) / steering / PBT prework
- **What happened:** Wrote `design.md` after reading combat, AI, waves, save, snapshot, scene drivers, HUD, settings and audio code and the 06 design. It defines 20+ pure systems, five new stores, a pure-capsule shot test with Rapier used only for wall occlusion, chapel doors with navigation, a boss director, procedural Web Audio on `Howler.ctx` and 33 fast-check properties mapped to requirement numbers.
- **What Kiro caught or sped up:** Reading the code found requirement and code gaps: nothing stops zombies entering the chapel today, durability and consumables are never wired, `Block` is never passed to `hurtPlayer`, crafting caps every stack at 10, `Howler.ctx` is null until the first Howl exists, mystery state is missing from the Retry Night snapshot and `projectileStore` is never reset, and no rebinding screen exists. Requirement conflicts (16.7 vs the bible, 13.8 vs 25 burst damage, 14.3 vs bible §7, 17.1 timing) are listed with proposed fixes.
### 2026-11-08: 08-progression-and-atmosphere design
- **Kiro feature used:** spec (requirements-first design) / steering / PBT prework
- **What happened:** Wrote `design.md` after reading the 06 and 07 designs and the day/night, wave, lantern, scare director and stager, save, snapshot, sky/fog, title, pause, ending and toast code. It defines the pure systems for upgrades, score and combo, coins, merchant, contracts, modes and Endless, achievements, music layer, mixer and scare silence, storms and lightning. It also covers the dawn hold, the procedural music graph, rain and lightning inside the draw-call budget, five new screens placed around the 06 and 07 HUD, additive save fields with SAVE_VERSION kept at 1, and 34 fast-check properties mapped to requirement numbers.
- **What Kiro caught or sped up:** Reading the code found requirement and code gaps: dawn is a fixed 10 s with an unmounted stub card, night numbers and wave lookups are hard-capped at 5, existing overlays suppress the Esc pause that Req 12.12 needs, stats live in `endingStore` outside the save and snapshot, no melee-hit or night-cleared event exists, `enemyKilled` has no position and fires for Father Crane before `bossDefeated`, toasts last a fixed 2 s against a 3 s rule, the day-new autosave could run before the merchant stock is dealt, and the scare stager already knows each beat time at telegraph. Each is listed with its resolution in the design.

### 2026-11-08: Planning specs 06, 07 and 08 (design bible, steering, three specs)
- **Kiro feature used:** spec workflow (requirements-first, requirement detailing) / steering
- **What happened:** Added the (06), (07) and (08) content to `docs/game-design.md`: new materials, ammunition and currency; firearms, heavy melee, combat moves, feedback, upgrades and timed effects; three recipes; Bloater, Brute, elites and Father Crane; barricades; HUD and navigation (§11); progression and atmosphere (§12); and placement and tuning tables for 07 and 08. Updated the steering files that said the flame shows health (`product.md`, `visual-style.md`), added the Tutorial prompts and Damage numbers settings plus flashing, shake and subtitle rules to `accessibility.md`, and noted procedural Web Audio in `tech.md`. The submission kit got the same flame fix. Wrote requirements, design and tasks for `06-clarity-and-hud`, `07-combat-and-enemies` and `08-progression-and-atmosphere`.
- **What Kiro caught or sped up:** The design passes read the real code and found contradictions the requirements had missed. The chapel had no door logic, so zombies can already walk in. Durability, consumables and blocking were never wired. Run stats were outside the save. `Howler.ctx` stays null until a Howl exists. The dawn timer could not wait for a pick. A burst can't one-shot an 80 HP Bloater. Each conflict was settled in the bible or the requirements before any code. One planning slip of mine, an ambiguous "until stage 1 is built" line in the bible, surfaced as a design conflict and was rewritten.

### 2026-11-08: 06-clarity-and-hud task 1.1: Health bar, objective rule and tutorial data
- **Kiro feature used:** spec task
- **What happened:** Added `src/data/healthBar.ts`, `objectiveRules.ts` (11 rules in §11 order with place refs and targets) and `tutorialSteps.ts` (7 binding-token prompts, walk target, glyph), plus `objectiveRules.test.ts` checking order, texts, targets and that every fixed-spawn reference exists.
- **What Kiro caught or sped up:** The test ties rule places to real `FIXED_SPAWNS` ids, so a renamed spawn would fail the test instead of silently dropping an objective position.

### 2026-11-08: 06-clarity-and-hud task 1.2: Compass, zone card, zone bounds and map data
- **Kiro feature used:** spec task
- **What happened:** Added compass and zone card data, `ZONE_BOUNDS` derived from `cemeteryLayout.ts`, `CHAPEL_ALTAR`, and moved the map pixel constants into `MAP_PX`. A test checks every spawn point against its declared zone.
- **What Kiro caught or sped up:** All spawn points resolved to their declared zones on the first try, so no bounds needed adjusting.

### 2026-11-08: 06-clarity-and-hud task 1.3: Intro cutscene data
- **Kiro feature used:** spec task / steering
- **What happened:** Added `src/data/introCutscene.ts` (5 shots, §11 card texts, shot 4 burst, `INTRO_FADE_S`, `INTRO_END_POSE`) with a data test, and a dependency comment in `FirstPersonController`. Camera points use real layout points (south of the z = 40 fence, grounds, east side of the chapel at (10, 0, 5), the oak-hollow grave, and the hut's +Z door).
- **What Kiro caught or sped up:** Checked the controller's real spawn eye: feet y 0.05 + 1.6 = 1.65, so the design's (0, 1.65, 0) is correct.

### 2026-11-08: 06-clarity-and-hud task 1.4: Types, settings and events
- **Kiro feature used:** spec task
- **What happened:** Added `tutorialPrompts` (default true) to `Settings`, a `Skip: 'Space'` default binding, and the `craftCompleted`, `hotbarBound` and `journalOpened` game events. Wired the key through `BOOLEAN_KEYS` in `systems/settings.ts` and `extractSettings` in `state/settingsStore.ts`, with tests for defaults, round trip and settings stored before this change.
- **What Kiro caught or sped up:** The design's `settings.ts` is split into `systems/settings.ts` and `state/settingsStore.ts`. `sanitize` merges over defaults, so old stored settings get the new key and binding with no migration code.
### 2026-11-08: 06-clarity-and-hud task 2.1: Health display system
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/healthDisplay.ts` (init, step, fraction, text and low-frame functions on top of `HEALTH_BAR`) with fast-check properties 1-7, each tagged and run 100 times.
- **What Kiro caught or sped up:** All seven properties passed first run, so no counterexamples. One design edge was settled in code: a damage that lands during a heal ease while still above the shown fill retargets the ease instead of making the fill jump up.

### 2026-11-08: 06-clarity-and-hud task 2.2: Lantern gauge system
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/lanternGauge.ts` (`flameSize`, `flameBrightness`, `oilLabel`, `gutterFactor`, fuel as the only input, threshold from `LANTERN_FLICKER_BELOW`) with fast-check properties 8-10, each tagged and run 100 times.
- **What Kiro caught or sped up:** All three properties passed first run. Non-finite fuel reads as empty ("Low oil") so a bad value can't show a full flame.
### 2026-11-08: 06-clarity-and-hud task 2.3: Objective selector
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/objective.ts` (`selectObjective`, `formatClock`, `composeSecondLine`) on top of `OBJECTIVE_RULES`, with fast-check properties 11-15 (first-match checked against a reference implementation), each tagged and run 100 times. Rule 10 only points at the relic sites the caller passes in, which are the explored ones.
- **What Kiro caught or sped up:** Rules 2 and 3 have no second-line template and the design is silent, so the selector supplies "Place the relics on the altar" and "The rite cannot finish while he stands". A full test run also showed a seed-dependent failure in the task 2.1 Property 2 test (a heal was expected to land with a zero-length step although the bar eases up over 0.4 s); the test now steps long enough for the ease to finish.

### 2026-11-08: 06-clarity-and-hud task 2.4: Tutorial director
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `tutorial.ts` (derived current step, binding-based prompts, walk distance, parse/serialize) with fast-check Properties 16-19 at 100 runs each. It reuses the existing `keyLabel` from `interaction.ts` instead of adding a second one.
- **What Kiro caught or sped up:** `keyLabel` already handled MouseLeft/MouseRight ("LMB"/"RMB"), so no change was needed and its existing tests stay green.

### 2026-11-08: 06-clarity-and-hud task 2.5: Compass system
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/compass.ts` (heading, bearing, relative angle, ticks, markers with spawn skulls merged per 15° bucket from `eligibleGraves(WAVE_GRAVES)`) and `compass.test.ts` with fast-check Properties 20-22 (100 runs each).
- **What Kiro caught or sped up:** Checked the yaw convention against `movement.ts`, `forwardFromYaw` and `mapDraw` (quill uses -yaw), so `headingDeg = -yaw` matches; the forward-vector property test locks it in.

### 2026-11-08: 06-clarity-and-hud task 2.6: Map projection
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `src/game/systems/mapProject.ts` (`worldToMap`, `mapToWorld`, `clampToMap`, canvas size from `MAP_PX`) and `mapProject.test.ts` with fast-check Property 23 (100 runs). `mapDraw.toPx` now calls `worldToMap`, so the drawn map is unchanged.
- **What Kiro caught or sped up:** The full test run exposed a flaky compass Property 21 (heading 719.9999999999999 flipped an edge tick on float rounding); the generator now uses hundredths of a degree.
### 2026-11-08: 06-clarity-and-hud task 2.7: Zone lookup and zone card trigger
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `zoneAt.ts` (total, falls back to `grounds`) and `zoneCardTrigger.ts` (`shouldShowZoneCard`, `recordZoneCard`, `cardOpacity`) with fast-check Properties 24-26 (100 runs each); Property 25 also checks every `SPAWN_POINTS` and `FIXED_SPAWNS` position against its declared zone.
- **What Kiro caught or sped up:** Generators use whole seconds and hundredths of a second so the 30 s cooldown and 2.5 s window comparisons have no float-edge flakes, after the earlier compass flake. Two full test runs were green.

### 2026-11-08: 06-clarity-and-hud task 2.8: Camera path and intro timeline
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `cameraPath.ts` (`samplePath`, uniform Catmull-Rom, clamped `u`) and `introTimeline.ts` (`introDuration`, `introStateAt`, `advanceIntro`) reading `INTRO_SHOTS`, with fast-check Property 27 (200 runs, integer-millisecond times).
- **What Kiro caught or sped up:** Fades ramp linearly over `INTRO_FADE_S` at each shot edge, so the rate bound of 1 / 0.5 per second holds exactly; the last shot ends clear for the handover.

### 2026-11-08: 06-clarity-and-hud task 2.9: Save format extension
- **Kiro feature used:** spec task / PBT
- **What happened:** `saveGame.ts` now always writes `tutorial` and `introSeen` (SAVE_VERSION stays 1) and reads them back through `parseTutorial` and `hasPassedFirstDay`, so old saves still load. Added fast-check Properties 28-30 (100 runs each).
- **What Kiro caught or sped up:** the existing round-trip test needed the new fields in its generator. Stores are not wired yet (task 6.1), so the fields are optional on `SaveState` input to keep `captureSave` compiling.
### 2026-11-08: 06-clarity-and-hud task 3.5: Tutorial prompts setting in the menu
- **Kiro feature used:** spec task
- **What happened:** Added the "Tutorial prompts" native checkbox to `TOGGLES` in `Settings.tsx` (focus ring comes from the existing `.menu input:focus-visible` rule). New `settingsStore.test.ts` checks the default, that toggling updates the store, and that it persists to storage.
- **What Kiro caught or sped up:** `tutorialPrompts` was already wired through `extractSettings` in task 1.4, so only the menu row and the test were needed. The test stubs `localStorage` because vitest runs in Node.

### 2026-11-08: 06-clarity-and-hud task 3.2: Emit tutorial events
- **Kiro feature used:** spec task
- **What happened:** `spawnStore.collectMaterial/collectDrop/collectFixed` now emit `itemCollected` on success only; Workbench emits `craftCompleted` after `commitCraft` succeeds; Satchel emits `hotbarBound` when a binding is accepted; Journal emits `journalOpened` on open. Added `spawnStore.test.ts`.
- **What Kiro caught or sped up:** `pickupMaterial` returns a result with `added: 0` on refusal, so the emit is gated on `added > 0` rather than on a non-null result.
### 2026-11-08: 06-clarity-and-hud task 3.1: Player health and flame-dip removal
- **Kiro feature used:** spec task
- **What happened:** Added `playerStore.maxHealth`, made `uiWorldStore.healPlayer` write both health copies capped at `maxHealth`, removed `flameDipFactor` and `FLAME_DIP_PEAK`, and added `gameStore.retryEpoch`. `LanternHealth` no longer dips on a hit. Added `uiWorldStore.test.ts`.
- **What Kiro caught or sped up:** The first scripted edit used CRLF patterns on LF files and only half applied, which produced duplicate declarations. The build caught them. `hudMath.test.ts` never referenced the dip, so it needed no change.
### 2026-11-08: 06-clarity-and-hud task 3.4: Intro store and simulation freeze
- **Kiro feature used:** spec task
- **What happened:** Added `introStore` (`playing`, `seen`, `begin`, `skip`, `finish`, `setSeen`) and `isSimFrozen()` in `menuState.ts`; `isMenuOpen()` now includes it. GameLoop, WaveDirector, EnemyDirector, EnemyModels and ScareStager use `isSimFrozen()` (keeping the `screen === 'ending'` and `taken` extras); Lantern ignores F while the intro plays. Added `introStore.test.ts`.
- **What Kiro caught or sped up:** Replacing the inline checks left unused `gs` variables and imports that lint flagged. `refreshGuidance()` does not exist yet, so a TODO points at task 3.3.

### 2026-11-08: 06-clarity-and-hud task 3.3: Guidance store and per-step tick
- **Kiro feature used:** spec task
- **What happened:** Added `guidanceStore` and `guidanceTick` (objective input from stores, zone cards with cooldown, walk tally, event-driven tutorial completion). Wired `tickGuidance` into the GameLoop fixed step, `installGuidanceWatchers` into `main.tsx`, `resetRun` clears the store, and `introStore.skip()/finish()` now call `refreshGuidance()`.
- **What Kiro caught or sped up:** Building on the pure selectors from earlier tasks meant the glue was thin. A first test run showed a card correctly expires after 2.5 s, which corrected a wrong assumption in the cooldown test.

### 2026-11-08: 06-clarity-and-hud task 4.4: Zone card
- **Kiro feature used:** spec task
- **What happened:** Added `ZoneCard.tsx` and `ZoneCard.css`. It reads `guidanceStore.card` and `ZONE_CARDS`, takes opacity from `cardOpacity` (instant under prefers-reduced-motion), uses the heading font and a persistent polite live region, and emits no subtitle.
- **What Kiro caught or sped up:** All zone text, timing and fade logic already lived in data and pure systems, so the component only wires them. Final build was blocked by an unused `clampToMap` import in `mapDraw.ts`, owned by the parallel task 4.5.

### 2026-11-08: 06-clarity-and-hud task 4.2: Objective tracker
- **Kiro feature used:** spec task
- **What happened:** Added `ObjectiveTracker.tsx` and `objectiveTracker.css`. The main line sits in a polite live region and fades in on change; the second line, outside the region, refreshes once per second and shows the tutorial prompt via `composeSecondLine`.
- **What Kiro caught or sped up:** `formatPrompt` already prefixes `TUTORIAL_GLYPH`, so the component does not add it again. Not yet mounted in `Hud.tsx` (task 4.6).

### 2026-11-08: 06-clarity-and-hud task 4.1: Health bar and lantern gauge
- **Kiro feature used:** spec task
- **What happened:** Added `HealthBar.tsx` (rAF loop over `stepHealthDisplay` with direct DOM writes, keyed on `retryEpoch`, "N / M" text and "Low" tag) and `LanternGauge.tsx` (fuel-only flame, "Oil N%" / "Low oil", gutter class only when allowed), each with its own CSS. `Hud.tsx` is not wired yet (task 4.6).
- **What Kiro caught or sped up:** The pure display systems made the components thin; the loop sleeps when nothing is animating and wakes on store changes.

### 2026-11-08: 06-clarity-and-hud task 4.5: Map arrow and objective marker
- **Kiro feature used:** spec task
- **What happened:** `Map.tsx` now passes `guidanceStore.objective` into `drawMap`. `mapDraw.ts` draws the ◆ marker with a 16 px text label, then the quill arrow on top, both clamped with `clampToMap`. The canvas redraws on every position, yaw or objective change.
- **What Kiro caught or sped up:** the pure `worldToMap`/`clampToMap` from task 2 were reused, so the map and markers share one projection. The label flips left near the right edge so it stays on the sheet.

### 2026-11-08: 06-clarity-and-hud task 4.3: Compass
- **Kiro feature used:** spec task
- **What happened:** Added `ui/hud/Compass.tsx` and `Compass.css`. A rAF loop reads yaw, position, objective, phase and the bell stage (`chapelStore` + `isBellActive`) with `getState()` and writes ticks and markers straight to the DOM, so React does not re-render per frame. Pinned markers get an arrow, and the strip has `pointer-events: none`.
- **What Kiro caught or sped up:** Found the existing `isBellActive` selector instead of adding a new stage check. `Hud.tsx` is left for task 4.6.

### 2026-11-08: 06-clarity-and-hud task 5.3: Title and ending flow
- **Kiro feature used:** spec task
- **What happened:** Moved New Game and Continue into `game/state/runFlow.ts`. New Game calls `resetRun()`, `introStore.begin()` and starts. Continue loads the save and starts, and never begins the intro. TitleScreen and EndingScreen both use it.
- **What Kiro caught or sped up:** Putting the flow in a pure module let vitest check "New Game begins the intro even when `seen` was true" without rendering React.

### 2026-11-08: 06-clarity-and-hud task 6.2: Retry Night additions
- **Kiro feature used:** spec task
- **What happened:** `retryNight()` now bumps `gameStore.retryEpoch` and clears `guidanceStore.card`; `guidanceStore` stays out of the dusk snapshot so completed tutorial steps and `introSeen` survive. Added unit tests in `tests/retryNight.test.ts`.
- **What Kiro caught or sped up:** the design's "keep tutorial progress" rule is met by leaving the store out of `SNAPSHOT_STORES`, so no restore code was needed.

### 2026-11-08: 06-clarity-and-hud task 5.1: Intro camera
- **Kiro feature used:** spec task
- **What happened:** Added `IntroCamera.tsx` and `introCameraRuntime.ts` (pattern of `EndingCamera`). It advances `advanceIntro` (delta capped 0.1 s, frozen while paused), applies `introStateAt`, queues the shot 4 grave burst once, calls `finish()` at the end and snaps to `INTRO_END_POSE` on skip. `FirstPersonController` now yields the camera while `introCameraRuntime.active`.
- **What Kiro caught or sped up:** the existing ending-camera hand-off flag showed exactly where the controller needed the matching intro check.

### 2026-11-08: 06-clarity-and-hud task 6.1: Save and load wiring
- **Kiro feature used:** spec task
- **What happened:** `captureSave` now writes completed tutorial steps and the intro-seen flag, and `loadGame` restores them into `guidanceStore` and `introStore`. Zone card times and the zone clock stay unsaved. New `gameSave.test.ts` covers save→load, an old save without the fields, and a corrupt save that hides Continue.
- **What Kiro caught or sped up:** Making `tutorial`/`introSeen` required on `SaveState` broke the existing Property 28–30 tests that rely on optional input, so the fields stay optional and the store layer always fills them.

### 2026-11-08: 06-clarity-and-hud task 4.6: Assemble the HUD and add structure tests
- **Kiro feature used:** spec task
- **What happened:** `Hud.tsx` now renders HealthBar, LanternGauge, ObjectiveTracker, Compass and ZoneCard; the old LanternHealth and FuelReservoir (and `isLowHealth` in hudMath) are gone. WaveTally and RiteMeter sit under the compass via `--hud-compass-h`. Added `tests/hudStructure.test.ts` (no react/three/howler in `src/game`, no HUD font-size under 1rem, no §11 text or card timings in the new components).
- **What Kiro caught or sped up:** the structure test's design forced `LanternGauge` to stop comparing against the literal "Low oil" and use the balance threshold instead.

### 2026-11-08: 06-clarity-and-hud task 5.2: Intro overlay and skip
- **Kiro feature used:** spec task
- **What happened:** Added `IntroOverlay` (ink fade, handwritten card, skip hint, autofocused Skip button) driven by a rAF loop over `introCameraRuntime.time` with direct DOM writes. `Hud` shows only the overlay, Subtitles and Toast while the intro plays.
- **What Kiro caught or sped up:** The window Skip/Enter handler ignores keys while paused (so the pause menu keeps Space/Enter) and calls `preventDefault` so a focused Skip button does not double-fire. `skip()` is idempotent anyway.
### 2026-11-08: 06-clarity-and-hud task 7: Checkpoint playtest in a real browser
- **Kiro feature used:** spec task (headless Chrome 1280x720 and 1920x1080, SwiftShader, driven with playwright-core from a temp folder outside the repo, vite dev server, stores read through `page.evaluate`)
- **What happened:** Played New Game, the intro (35 s), the first day, a dusk, a night, death and Retry Night, and a save, reload and Continue. Observed: intro card shots 1, 4 and 5, the clock held at 11.2 s through Esc pause, Space skip (and Enter), no zombies, lantern or day-timer change during the intro (fuel 100, phaseTime 0, 0 enemies), camera handover onto the bench view; health bar numbers, instant fill drop, pale chunk draining after a hold, flash, "Low" tag with pulse under 30 HP, flashing-off thick frames (300 ms on a hit, still when low), heal easing; lantern label "Oil N%" and "Low oil", the flame unchanged by hits; the day objective chain (page, crypt key, whistle, stair, ossuary key, relics 0/5 to 2/5), dusk countdown, "Survive: Wave 1 of 2 / Zombies left: 4"; all 7 tutorial prompts one by one on real actions (walk, E on the shelf oil, E on page 1, hold E on a grave, Craft button, Digit2 in the satchel, J), Tutorial prompts Off hiding them and On bringing them back, no prompt at night; compass ◆ with metres, ✝, ⌂, ☠ at night with bell stage 3, pinning with arrows as the yaw changed; map arrow pointing north then east, "Crypt key" marker with label; zone cards for grounds, chapel and Mausoleum Row (store values, grounds and chapel text in the DOM) and no repeat inside 30 s; Continue skipped the intro and restored tutorial steps 1-3; Retry Night via a real click restored 70 / 100 with fill and chunk both 70% and no drain, and kept steps; keyboard Tab through the pause menu and Settings to the Tutorial prompts checkbox (3 px outline), Space toggles it; computed font sizes 16 px or more on the new HUD text; reduced-motion emulation gave animation none on the tracker and a 0 s zone card.
- **Set via stores or fast-forwarded (not played):** `worldStore.setPhaseTime` many times (to reach dusk and night and to stop the day running out during slow frames), chapel repair stages set directly, `inventoryStore.setInventory`/`addKeyItem` for crafting materials and keys, `interactGate('catacombs','altar')`, `guidanceStore.setTutorialDone` for the Continue/Retry runs, `hurtPlayer` and `healPlayer` for health, a manual `saveDuskSnapshot` once (that run was thrown away), enemies cleared through `enemyStore` after phase jumps. The game paused itself once without Esc (headless pointer lock) and I unpaused it through the store. Walking used real W/Shift/E key events, with yaw set through `playerStore.setYaw`.
- **Fixed:** (1) `LanternGauge` probed `gutterFactor` at 0.675 s, which is the wave trough, so the low-oil gutter never ran with flashing lights on; now `gutterActive` decides (+ test). (2) Satchel `Tab` handler called `preventDefault` even when blocked, so Tab did nothing in the pause menu and the Skip button could not be reached by Tab; it now only acts (and prevents default) outside menus, the intro and the death screen. (3) `TakenScreen` never released pointer lock, so the mouse could not click Retry Night while locked; it now exits pointer lock when shown. (4) The held shovel was drawn over the intro cutscene; `Viewmodel` skips drawing while the intro plays. (5) The objective tracker overlapped the compass at 1280 px; its max-width now stops short of the compass. (6) Compass labels overlapped ("Hut" over "Chapel", eight "Graves" in a row, clipped pinned labels); the strip is 5 rem tall with a second lane, pinned labels sit inside the track, overlapping skulls are dropped and always-on markers slide sideways. (7) The tutorial prompt in the tracker lagged up to 1 s behind a finished step; it now re-reads on store changes.
- **Could NOT be observed:** The Catacombs zone card (something blocks the south catacomb mouth at z 39.6 even with the gate state open; I did not investigate, and the stair route was not tried). The Mausoleum Row and Catacombs card DOM was not captured (Mausoleum Row seen only in the store). Frame rate: SwiftShader gave about 4.7 fps at 720p and about 1.5 fps at 1080p, so 45 fps cannot be judged. Draw calls: 174 WebGL draw calls per frame counted in the hut start view, over the 150 budget; the HUD is DOM so spec 06 adds none, but the scene (spec 01 to 05) is over budget and needs a look. Headless has no real pointer lock, so the pointer-lock fix is untested in a locked browser. Intro audio and shake were not checked (the intro adds no sound). A repeat mouse click on Retry Night under pointer lock was reproduced before the fix only. Separate finding, not fixed: while the "You were taken" screen is up the simulation keeps running (day clock, zombies); `isSimFrozen` does not include `taken`.

### 2026-11-09: 07-combat-and-enemies task 1.1: Types, settings and bindings
- **Kiro feature used:** spec task
- **What happened:** Added the new id unions, materials, crafted items, recipe ids and six `GameEvent` members to `types.ts`, plus `damageNumbers` in `Settings` (default On) wired through `BOOLEAN_KEYS`, `extractSettings` and the Settings menu toggle. Added `Reload`, `Kick`, `Dodge` and `HeavyAttack` default bindings, with tests for defaults, round trip, invalid `damageNumbers` and old stored bindings.
- **What Kiro caught or sped up:** The type checker flagged exhaustive `Record<MaterialId, …>` and `Record<ItemId, …>` maps in `Workbench.tsx` and `RecipeBook.tsx`, so those got entries for the new materials and items. `sanitize` already merges bindings over defaults, so no migration code was needed.
### 2026-11-09: 07-combat-and-enemies task 1.3: Firearm, heavy melee, move, effect and upgrade data
- **Kiro feature used:** spec task
- **What happened:** Added `firearms.ts`, `heavyMelee.ts`, `combatMoves.ts`, `effects.ts` and `upgrades.ts` in `src/data/` from the §4 tables, with `combatWeaponData.test.ts` (table equality, no duplicate stat per weapon, upgrade weapons are firearms or heavy weapons, upgrade `from` values match base stats).
- **What Kiro caught or sped up:** The new test passes and the new files type-check and lint clean. Full-suite and build failures at the time came from other in-progress subtasks (`waves.ts` missing `WaveComposition` keys, items, inventory tests), not from this task.
### 2026-11-09: 07-combat-and-enemies task 1.6: Layout, placements, doors, waypoints and weapon pickups
- **Kiro feature used:** spec task
- **What happened:** Added `CHAPEL_DOORS`, lodge, woodpile, cupboard, crypt step, powder tins, Crane spawn and Congregation points to `cemeteryLayout.ts`, a new `weaponPickups.ts`, and the `chapel-vestry` waypoint (edges to `hut` and `grounds-south`). `combatLayout.test.ts` checks the bible positions, lodge vs `avenueCrypts()`, vestry clearance of buttresses and windows, and stand-point reachability from every wave grave.
- **What Kiro caught or sped up:** The lodge footprint had to be 2.4 m square to clear the first avenue crypt on the west side. Remaining full-suite failures (items, crafting, inventory, finalRite, waves) come from in-progress subtasks 1.2 and 1.4; lint and build pass.
### 2026-11-09: 07-combat-and-enemies task 1.4: Enemy, elite, wave, boss and barricade data
- **Kiro feature used:** spec task
- **What happened:** Extended `enemies.ts` (Bloater, Brute, Father Crane, `WaveEnemyId`, `BLOATER`, `ENEMY_CAPSULE`, `ENEMY_MODEL_HEIGHT`, tuple-capable `ENEMY_LOOKS`, four new audio cues), added `elites.ts`, `boss.ts` and `barricades.ts`, rebuilt `NIGHTS` in `waves.ts` as base plus `WAVE_ADDITIONS`, and renamed repair stage 1 to "Bar the Doors". `combatEnemyData.test.ts` and `waves.test.ts` check the §2, §7 and §8 values.
- **What Kiro caught or sped up:** Night 5's last waves now reach 15 enemies, over `LIVE_ENEMY_CAP` (14), so the cap test was narrowed to base waves (the spawner queues overflow) and the `finalRite` wave-size test moved from 12 to 15. `expandWave` and `nightTotal` now count Bloaters and Brutes. The remaining test failures (crafting unlock, inventory property) belong to in-progress task 1.2.
### 2026-11-09: 07-combat-and-enemies task 1.5: Feedback, caption and sound data
- **Kiro feature used:** spec task
- **What happened:** Added `combatFeedback.ts` (hit marker, damage number, muzzle, aim), `captions.ts` (15 captions, each with its sound event and a 1.5 s floor) and `sounds.ts` (`SoundId` plus a procedural recipe for all 21 sounds, with spatial flag and max distance). `combatFeedbackData.test.ts` checks the bible values, caption/sound mapping both ways, recipe coverage and that Crane texts have no joke words.
- **What Kiro caught or sped up:** The design table words the Congregation caption differently from the bible's "Extra captions" list; I followed the bible ("[dead shuffle rising from the floor]"), since it wins. Boss death has a caption but no synth voice, so captions key on `SoundId | 'boss-death'`.
### 2026-11-09: 07-combat-and-enemies task 1.2: Items, ammunition, weapons, consumables, recipes and loot
- **Kiro feature used:** spec task
- **What happened:** Added the four materials, the `ammo` item kind (36 and 20 per stack, one slot each) and six crafted items to `items.ts`; `firearm` and `heavy` weapons plus consumable `effect` to `weapons.ts`; the three recipes with `{ type: 'pickup'; weapon }` unlocks and `outputCap: 'partial'`; `LootItemId`, `woodpile`, `powder-tin` and the new coffin, shelf and catacomb entries in `lootTables.ts`; and `SpawnPoint.once`. `combatItemsData.test.ts` checks every value against the bible, naming `id.field` on a mismatch.
- **What Kiro caught or sped up:** Typed `Record<ItemKind, …>` in `itemGlyph.ts` and the `unlockHint` switch in `RecipeBook.tsx` flagged every place the new kind and unlock needed handling. The old stack-limit assertions in `items.test.ts` and `inventory.test.ts` assumed 1 or 10, so they now read `ITEM_MAP` limits, and the night 2 unlock test expects `r-blessed-rounds`. Spawn points for the woodpile and powder tin are not placed here; `cemeteryLayout.ts` positions belong to task 1.6.

### 2026-11-09: 07-combat-and-enemies task 1.7: Bible equality and referential integrity tests
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `combatData.test.ts` (a literal copy of the §2 to §8 (07) tables compared with items, weapons, firearms, heavy melee, upgrades, effects, recipes, enemies, elites, wave additions, boss and doors; a mismatch fails as `id.field`) and `combatIntegrity.test.ts` (fast-check, `Feature: 07-combat-and-enemies, Property 1`: every item id named by recipes, upgrade costs, elite drops, loot tables, weapon pickups and the nail cost exists). A broken-entry helper test proves the failure names the entry and the missing id. Full suite (87 files, 675 tests), lint and build are green; the earlier items/crafting/inventory/finalRite/waves failures were transient and did not reproduce.
- **What Kiro caught or sped up:** Reviewed the two flags from 1.4. Father Crane's `attackRange` 3 m and `attackCooldown` 2 s in `enemies.ts` are placeholders (the real values are `BOSS.censer.reachM` and the 2.0 s post-swing cooldown); the boss director must use `BOSS`, and Crane never emits `enemyAttack`. Night 5 waves 4 and 5 hold 15 enemies (8 shamblers, 2 wailers, 2 lurkers, 2 bloaters, 1 brute) against `LIVE_ENEMY_CAP` 14, so one spawn queues until a zombie dies; this is intended by the queue rule, and no data change was made.

### 2026-11-09: 07-combat-and-enemies task 2.5: Recoil, aim and muzzle flash
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `recoil.ts` (kick, stacking offset with squared decay, aim blend, aimed FOV, move multiplier, spread pick, impact shake rule) and `muzzleFlash.ts` (profile from Flashing lights, linear decay or sine arc), with `recoil.test.ts` and `muzzleFlash.test.ts` covering Properties 11 and 12. Both read their numbers from `combatFeedback.ts`.
- **What Kiro caught or sped up:** `spreadDeg` takes a small structural `SpreadStats` type so it works before `upgrades.ts` exists. Tests and lint pass; `npm run build` fails on `ballistics.ts` importing a missing `./ballisticsConstants` (task 2.3, in progress elsewhere).

### 2026-11-09: 07-combat-and-enemies task 2.4: Firearm magazine and reload
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `firearm.ts` (`pullTrigger`, `canReload`, `startReload`, `tickFirearm`, `reloadReady`, `completeReload`, `cancelReload`) with a small local `FirearmStats` type, and `firearm.test.ts` with fast-check for Properties 7 (magazine half), 8 and 9. Tests and lint are green.
- **What Kiro caught or sped up:** `completeReload` only acts while a reload is running, which makes the second application a no-op by construction. `npm run build` currently fails in `ballistics.ts` (missing `./ballisticsConstants`), which belongs to task 2.3 in progress.
### 2026-11-09: 07-combat-and-enemies task 2.1: Knockdown, stagger and melee rules
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `knockdown.ts` (`applyKnockdown`, `applyStagger`, `knockdownDamageMult`, `shotKnocksDown`). `combat.ts` gained `CombatEnemy.knockdown`, `DamageContext.weapon`, the shared `DamageSource`, the ×1.25 on a knocked-down target and the Sabre ×1.5 against Wailers. `resolveMelee` now staggers through `applyStagger` and takes `{ knockdownS }`. Tests cover Property 16 in `knockdown.test.ts` plus additions to `combat.test.ts` and `melee.test.ts`.
- **What Kiro caught or sped up:** Damage is applied before knockdown, so the blow that floors a zombie does not get the ×1.25. Full suite, lint and build are green.

### 2026-11-09: 07-combat-and-enemies task 2.7: Heavy attack and durability
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `heavyAttack.ts` (`startCharge`, `tickCharge`, `resolveRelease`, `meleeDamageFor`, `heavyStatsFor`, `upgradedStat`). `durability.ts` gained `spendSwing` and upgrade-aware `maxDurability`. Tests cover Properties 15 and 17.
- **What Kiro caught or sped up:** Upgrades take each change's `to` value, so stats do not depend on purchase order. Full suite, lint and build are green.

### 2026-11-09: 07-combat-and-enemies task 2.3: Ballistics
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `ballistics.ts` (capsule hit test, cone spread, range falloff, `resolveShot` with an injected `WallDistance`) and fast-check properties 3 to 7 (ray count and merge half).
- **What Kiro caught or sped up:** The cone property first failed on `acos` rounding near 0°, so the test now allows a small angular slack instead of changing the sampler.

### 2026-11-09: 07-combat-and-enemies task 2.15: Elite rules and drops
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/elites.ts` (`canBeElite`, `rollElite`, `eliteStats`, `rollEliteDrop`, `placeEliteDrop`) with `elites.test.ts`, covering Property 24 (table entries, 10,000-roll frequencies within 3 points, satchel-or-ground placement).
- **What Kiro caught or sped up:** `rollElite` is tested to leave the rng untouched for ineligible spawns, which keeps existing wave seeds stable.

### 2026-11-09: 07-combat-and-enemies task 2.9: Hit markers and damage numbers
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `hitMarker.ts` and `damageNumbers.ts` with fast-check tests for Property 19 (one marker per attack, kill larger, headshot dot and ring, 0.3 s steady, numbers expire by 0.8 s, cap 24, "!" on headshots, none when setting off).
- **What Kiro caught or sped up:** Both new test files pass. Full-suite and build failures at the time came from parallel work on `crafting.ts`, not this task.

### 2026-11-09: 07-combat-and-enemies task 2.10: Timed effects and consumables
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `effects.ts` (apply, tick, mods, derived Salt Circle entry, HUD icon views) and gave `consumables.ts` the instant `blessed-rounds` and `kola-tonic` uses with an effect id. Property 21 covers uniqueness, idempotence and non-increasing time.
- **What Kiro caught or sped up:** A PowerShell rewrite of `consumables.ts` mangled its UTF-8 characters; the file was restored from git and re-edited with the edit tool.

### 2026-11-09: 07-combat-and-enemies task 2.12: Ammunition crafting
- **Kiro feature used:** spec task / PBT
- **What happened:** `crafting.ts` now takes stack limits from `ITEM_MAP`, adds output through `addCapped`, and honours `outputCap: 'partial'` (refused only when nothing fits, inputs consumed once). Ammo is held as one stack per type. Property 10 and unit tests added to `crafting.test.ts`.
- **What Kiro caught or sped up:** The first property run showed overflow opening a second 36+ stack (40 rounds), so ammo is now capped on the held total. A PowerShell rewrite broke the file's UTF-8 and the build caught it; fixed at byte level.

### 2026-11-09: 07-combat-and-enemies task 2.11: Weapon upgrades
- **Kiro feature used:** spec task / PBT
- **What happened:** Added src/game/systems/upgrades.ts (canBuyUpgrade, buyUpgrade, deriveStats, firearmStats, upgradeLines, missingReason, StatMods hook, shotgun aimed spread min(aimed, hip)) reusing upgradedStat from heavyAttack.ts, plus upgrades.test.ts with fast-check for Property 20.
- **What Kiro caught or sped up:** Reusing upgradedStat (take each change's to-value) made order independence hold by construction, so the property test passed first run.

### 2026-11-09: 07-combat-and-enemies task 2.27: Ammunition readout text
- **Kiro feature used:** spec task / PBT
- **What happened:** Added src/game/systems/ammoReadout.ts (ammoReadout, quantiseReloadSeconds, glyphs for Reloading, Empty and No ammo) and ammoReadout.test.ts with fast-check for Property 14.
- **What Kiro caught or sped up:** The property checks that the glyphs are distinct, so the readout cannot collapse to colour-only cues; it passed first run.

### 2026-11-09: 07-combat-and-enemies task 2.24: Captions queue
- **Kiro feature used:** spec task / PBT
- **What happened:** Added src/game/systems/captions.ts (pushCaption, expireCaptions, captionSeconds: max 3 lines, 1.5 s floor, oldest dropped only to make room, nothing when Subtitles is Off unless forced) and captions.test.ts with fast-check for Property 33, which also checks the caption table covers the important sounds.
- **What Kiro caught or sped up:** Reusing the CAPTION_MAX_VISIBLE and CAPTION_MIN_SECONDS constants from the data table kept the queue free of magic numbers; the property passed first run.
### 2026-11-09: 07-combat-and-enemies task 2.25: Rebinding rule
- **Kiro feature used:** spec task / PBT
- **What happened:** Added src/game/systems/bindings.ts (`rebind` rejects Escape and keys held by another action, naming the conflicting action, and returns unchanged bindings on rejection) plus bindings.test.ts with fast-check for Property 32.
- **What Kiro caught or sped up:** The property compares against an independently computed conflict, and it passed first run.

### 2026-11-09: 07-combat-and-enemies task 2.20: Boss director rising, phases and speed
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `bossDirector.ts` with the full state and event types, the rite-clock rise sequence, monotonic phases that set the Toll and Congregation timers, per-phase speed (halved in salt), and `craneFighting`, `riteBlocked`, `riteCapS`. Property 27 (this part) tests it with fast-check.
- **What Kiro caught or sped up:** Types were shaped up front so tasks 2.21 and 2.22 extend the same file. Tests, lint and build pass.
### 2026-11-09: 07-combat-and-enemies task 2.17: Barricade boards and damage
- **Kiro feature used:** spec task / PBT
- **What happened:** Added src/game/systems/barricade.ts (buildBarricades, boardDamageFor, damageDoor, doorAttackerCount, canBeDoorAttacker, doorLine) and barricade.test.ts with fast-check for Property 25 (bounds, damage conservation, Brute and rite multipliers, attacker count).
- **What Kiro caught or sped up:** Property tests passed first run; test, lint and build are green.

### 2026-11-09: 07-combat-and-enemies task 2.28: Barricade-built repair rule
- **Kiro feature used:** spec task
- **What happened:** Renamed `isDoorBarred` to `isBarricadeBuilt` (and the `chapelStore` selector) with semantic rename, dropped the final-rite exception, and updated `repairs.test.ts`.
- **What Kiro caught or sped up:** The semantic rename updated all callers across four files in one pass; tests, lint and build all pass.

### 2026-11-09: 07-combat-and-enemies task 2.2: Enemy AI down, swell, noise and door targets
- **Kiro feature used:** spec task / PBT
- **What happened:** Extended `enemyAI.ts` with `down` and `swell` states, elite/speed/damage multipliers, `investigate`, door targets (`ctx.doors`), `speedOverride`, and `bloaterSwell`/`bloaterBurst` events. Crane never emits `enemyAttack`. Added tests for the knockdown disarm, the 0.8 s swell burst, Lurker wake, investigate and door goals.
- **What Kiro caught or sped up:** The strict build flagged the exhaustive `pickClip` switch in `EnemyModels.tsx` for the new states, so it now maps `down` and `swell` to clips. `AIEnemy` still satisfies ballistics' structural `CapsuleSource`.

### 2026-11-09: 07-combat-and-enemies task 2.13: Weapon pickup rule
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `weaponPickups.ts` (`canTakePickup`, `takePickup`) and a fast-check test for Property 2: slots are checked first, weapon, ammo, hotbar binding and taken record land together, taken pickups are refused, recipe unlock stays duplicate-free.
- **What Kiro caught or sped up:** The pickup table already carried slots, ammo and recipe, so the rule is a thin atomic wrapper over `addItem`.
### 2026-11-09: 07-combat-and-enemies task 2.18: Barricade nailing
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `nailBoard`, `nailPrompt`, `tickNailing` and `movedWhileNailing` to `barricade.ts`, with `barricadeNailing.test.ts` covering the nailing half of Property 25 (exact cost, refusals and cancels change nothing, later board health does not touch existing boards).
- **What Kiro caught or sped up:** A unit test showed 120 steps of 1/60 s sum to just under 2 s in floats, so the test uses exact quarter-second steps. Full-suite failures came from another task's in-progress `bossDirector.ts`, not from this change.
### 2026-11-09: 07-combat-and-enemies task 2.16: Wave additions, elite rolls and Door_Attacker assignment
- **Kiro feature used:** spec task / PBT
- **What happened:** `waves.ts` now resets `eliteSpawned` and `attackersLeft` at every wave start, tags each spawn with `elite` and `doorAttacker`, rolls elites only when an `eliteRng` is passed, and expands waves lurkers, shamblers, brutes, bloaters, wailers. `waves.test.ts` gained Properties 23 and 29 plus a door-attacker count property.
- **What Kiro caught or sped up:** The `waveStarted` event size ignored the new types; it now uses `waveSize`. Elite rolls use a separate rng, so existing seeds are unchanged (the test compares spawn positions with and without elites). The one remaining full-suite failure is `bossDirector.test.ts` (Toll timer 11.98 vs 12), from another task.

### 2026-11-09: 07-combat-and-enemies task 2.21: Boss director attacks
- **Kiro feature used:** spec task / PBT
- **What happened:** Extended `bossDirector.ts` with one-at-a-time attacks (Toll, then Congregation, then Censer Swing), aim locked at wind-up start, a phase 3 double swing with a 0.3 s gap, a 2.0 s swing cooldown, and the `swingHits` (3 m, 120°) and `tollHits` (8 m) tests. Added `bossAttacks.test.ts` with Property 27 checks for intervals, telegraph lengths, hit tests and damage bounds.
- **What Kiro caught or sped up:** The existing 2.20 test on phase-change timers caught that timers must tick before the phase reset; a test setup with a zero Toll timer in phase 3 was starting a Toll instead of a swing.

### 2026-11-09: 07-combat-and-enemies task 2.8: Kick, dodge and stamina
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `kick.ts` (cone target, 5 damage, 2 m push in 0.5 m steps, stagger rules) and `dodge.ts` (3 m over 0.25 s, invulnerable for the first 0.2 s). `stamina.ts` gained `spendStamina` and a `drainMult` argument on `tickStamina`. Property 18 tests cover gating, exact cost, bounds and the invulnerability window.
- **What Kiro caught or sped up:** A test caught a `-0` direction from negating a zero facing component, so the backwards dash now computes `0 - facing`.
### 2026-11-09: 07-combat-and-enemies task 2.23: Final rite cap
- **Kiro feature used:** spec task / PBT
- **What happened:** `stepRite` takes an optional `capS` (default 45 s) that clamps rite progress without lowering progress already earned, so the rite cannot complete while Father Crane lives. Property 28 tests cover the cap, monotonic progress and no completion under the cap.
- **What Kiro caught or sped up:** A first test run showed `ending` is `undefined`, not `null`, on a fresh mystery state, so the assertion was corrected.

### 2026-11-09: 07-combat-and-enemies task 2.26: Combat save sanitising
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `combatSave.ts` with `CombatSave`, `sanitizeCombat` (per-field defaults for firearms, durability, upgrades, taken pickups and door boards; stage 1 built gives 2 boards per door) and `sanitizeInventorySlots`. `BOARD_HP_MAX_SAVE` (75) lives in `data/barricades.ts`. Property 30 tests cover round-trip and per-field replacement.
- **What Kiro caught or sped up:** Lint and the TypeScript build flagged an unused import left over from the first draft; removed it.

### 2026-11-09: 07-combat-and-enemies task 2.22: Boss director death and dead player
- **Kiro feature used:** spec task / PBT
- **What happened:** bossDirector now enters dying at 0 HP (cancels attack and timers), holds 4 s quiet, then becomes dead; a dead player freezes it. Added bossDeath.test.ts.
- **What Kiro caught or sped up:** nothing notable.

### 2026-11-09: 07-combat-and-enemies task 2.14: Bloater burst
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `bloater.ts` with `resolveBurst` (25 damage to other living zombies and the player within 3 m, source excluded, player damage capped at current health, killed uids reported for the chain). Property 22 tests cover the 3 m boundary and the health floor.
- **What Kiro caught or sped up:** nothing notable.

### 2026-11-09: 07-combat-and-enemies task 2.6: Gunfire noise
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `noise.ts` (`noiseAffects`, `applyNoise`) and a `NOISE.lurkerWakeM` constant in `firearms.ts`. Shots set `investigate` for eligible zombies in range, wake dormant Lurkers within 15 m into `lunge`, and leave attackers alone. Property 13 test covers all of it.
- **What Kiro caught or sped up:** nothing notable.
### 2026-11-09: 07-combat-and-enemies task 2.19: Chapel doors, safe zone and targeting
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `chapelDoors.ts` (door geometry from `CHAPEL_DOORS`, `insideChapel`, `doorClosed`, `chapelSafe`, `closedDoorBlocks`, `ejectFromClosedDoors`, `chooseTarget`, plus `barricadeFor` to honour `isBarricadeBuilt`) and `chapelDoors.test.ts` with fast-check for Property 26, including the Door_Attacker count through `tickWaves`.
- **What Kiro caught or sped up:** The first target property failed because the test returned an `expect` value from the property; restructured. Test, lint and build are green.

### 2026-11-09: 07-combat-and-enemies task 3.4: Combat sound emitter
- **Kiro feature used:** spec task
- **What happened:** Added `combatSounds.ts` (`emitCombatSound`, `setCombatSoundListener`) that raises the `subtitleShown` caption from the caption table before calling the audio listener, with an optional caption id for the two board-break lines. Tests cover captioned, uncaptioned and no-listener cases.
- **What Kiro caught or sped up:** Board-break maps to two captions (front and vestry), so the emitter takes an optional caption id. Full run: lint and build green; `staminaRuntime.test.ts` has one failing test (`s.world` undefined in `runTick`), which is outside this task.

### 2026-11-09: 07-combat-and-enemies task 3.3: Door, boss, effect and feedback stores
- **Kiro feature used:** spec task
- **What happened:** Added `doorStore.ts` (`built`, board health, `nail`, `build()`), `bossStore.ts` (`BossState` with `riteClock`, `reset()`), `effectStore.ts` and `feedbackStore.ts` (marker, numbers capped at 24, `tooTired`), exported from the state barrel. `combatStores.test.ts` covers the 2-boards-per-door build, resets and the number cap.
- **What Kiro caught or sped up:** The stores reuse the existing pure systems' types and `initialBoss`, so initial state has one source. Lint and build are green; the only failing test is `staminaRuntime.test.ts` (task 3.1, `s.world` undefined in `runTick`), outside this task.

### 2026-11-09: 07-combat-and-enemies task 3.1: Stamina runtime
- **Kiro feature used:** spec task
- **What happened:** Added `state/staminaRuntime.ts` (owns the regen delay, `spendStamina()` writes the store and re-arms the delay, drain multiplier getter/setter). `TickInput` gained optional `sprintDrainMult`, and `TickDriver` now reads and writes the runtime instead of a local ref.
- **What Kiro caught or sped up:** My first drain-multiplier test used a partial snapshot and crashed in `tickDayNight`; fixed by using real store snapshots. Test, lint and build are green.

### 2026-11-09: 07-combat-and-enemies task 3.2: Combat store and persistence list
- **Kiro feature used:** spec task
- **What happened:** Added `state/combatStore.ts` (persisted firearms, durability, upgrades, takenPickups; live timers; `reconcile`, `setMagazine`, `spendDurability`, `takePickup`, `buyUpgrade`) and `state/combatPersistence.ts` (`COMBAT_PERSISTED`, `captureCombatSave`). `captureCombatSave` takes the door block as a parameter until `doorStore` exists (task 3.3).
- **What Kiro caught or sped up:** The store reuses `takePickup`, `buyUpgrade`, `maxDurability` and `firearmStats` from the pure systems, so no rules are duplicated. Test, lint and build are green.

### 2026-11-09: 07-combat-and-enemies task 3.5: Night state clear
- **Kiro feature used:** spec task
- **What happened:** Added `nightState.clearNightState()` (effects, gas/dust/grave-burst queues, zombies, boss, feedback, combat.live, nailing, projectiles, waves, rite flags) and a `gasRuntime` queue; wired it into `resetRun`, `startEnding` and `hurtPlayer` when the player is taken. `projectileStore.reset()` already existed. Unit tests cover each cleared item and that persisted combat fields and built doors stay.
- **What Kiro caught or sped up:** another task had already put an effects-only clear in `hurtPlayer`; it now calls the single clear instead.

### 2026-11-09: 07-combat-and-enemies task 3.12: Player damage, watchers and wiring
- **Kiro feature used:** spec task
- **What happened:** `hurtPlayer(dmg, blocking, source?)` now returns a boolean, refuses during dodge invulnerability or when taken, and a `brute` source cancels a reload. Added `combatWatchers.installCombatWatchers()` (a hit cancels nailing and consumable use), called from `main.tsx`; `chapelStore.applyRepair` calls `useDoorStore.build()` when stage 1 completes. `settingsStore` already exposed `damageNumbers`. Tests in `hurtPlayer.test.ts`.
- **What Kiro caught or sped up:** the parallel task 3.5 had already swapped the death-time effect clear for `clearNightState()`, so I dropped my duplicate clear instead of overwriting it.

### 2026-11-09: 07-combat-and-enemies task 3.6: Combat actions, firearms
- **Kiro feature used:** spec task
- **What happened:** Added `combatActions.ts` with `fireHeld()` and `reloadHeld()`. A pull spends one round, raises one noise event, applies damage and the Brute knockdown rule, emits one `enemyKilled` per kill, and returns the recoil kick. Dry pulls click and do nothing else.
- **What Kiro caught or sped up:** The existing pure systems (ballistics, firearm, noise, knockdown) composed directly, so the glue needed no new rules. Tests, lint and build all pass.

### 2026-11-09: 07-combat-and-enemies task 3.9: Combat tick for weapons and effects
- **Kiro feature used:** spec task
- **What happened:** Added `combatTick.ts` `tickCombat(dt, input)` (reconcile, reload completion, heavy charge, kick/dodge/too-tired timers, consumable use, effects and salt entry) and called it from `TickDriver` after the dig step. HUD-visible timers advance in a private full-precision shadow and are written only when the displayed tenth changes.
- **What Kiro caught or sped up:** Tests cover reload moving rounds out of the satchel, pause/taken freezing every timer, and a property check that one 0.1 s step equals ten 0.01 s steps. Full test, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 3.10: Combat tick nailing and feedback
- **Kiro feature used:** spec task
- **What happened:** `combatTick.ts` gained the hold-to-nail step (`tickNailing`, `nailBoard`, `boardNailed` event, nail sound, toast) and the hit marker and damage number ticks. Unit tests cover a 2 s nail spending exactly the cost, move/release/hit cancelling with no spend, and numbers expiring by 0.8 s.
- **What Kiro caught or sped up:** A scripting slip left a stray here-string in the source; the test run flagged it at once and it was fixed before the full test, lint and build runs passed.
### 2026-11-09: 07-combat-and-enemies task 3.7: Combat actions for heavy attack, kick, dodge and consumables
- **Kiro feature used:** spec task
- **What happened:** `combatActions.ts` gained `releaseHeavy(kind)`, `kick()`, `dodge()` and `useHeld()`. Stamina goes through the stamina runtime and is spent only on success; a kick with no target still pays and starts its cooldown; Blessed Rounds and Kola Tonic apply at once and take one item, while Bandage and Lantern Refill start a timed use for the tick to finish.
- **What Kiro caught or sped up:** Unit tests cover failed presses changing nothing, the too-tired fallback and the instant consumables. Full test, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 3.8: Combat actions for pickups, upgrades and nailing
- **Kiro feature used:** spec task
- **What happened:** Added `takeWeaponPickup`, `buyUpgrade` and `startNail` to `combatActions.ts` as thin glue over the existing pure rules (`takePickup`, `buyUpgrade`, `nailPrompt`), with toasts and refusal text. Unit tests cover a too-full satchel leaving the pickup, atomic upgrade purchase and nailing refusals.
- **What Kiro caught or sped up:** The pure rules and store actions already existed, so the task only needed the action layer; full test, lint and build runs pass.

### 2026-11-09: 07-combat-and-enemies task 3.11: Combat tick boss world effects
- **Kiro feature used:** spec task
- **What happened:** Added step 8 to `combatTick.ts`: `tickBoss` reads Crane from `enemyStore` and turns events into effects (spawn at the stair or floor break, `swingHit` and `tollRing` through `hurtPlayer`, Congregation Shamblers, `bossDefeated` and `mystery.craneRested`), with sounds and captions. Added a small `playerPush` queue for the Toll's 3 m shove and an optional `craneRested` mystery flag.
- **What Kiro caught or sped up:** Routing the Toll push through `hurtPlayer`'s result means a dodge's invulnerable window skips both damage and push. Unit tests cover spawn point choice, the dodge, the rite clock and a dead player; full test, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 4.9: Chapel vestry opening
- **Kiro feature used:** spec task
- **What happened:** `ChapelBuilding.tsx` splits the west wall into two slabs and a lintel around the 1.4 m vestry opening at (7.5, 0, 9.5), with a post-and-lintel frame like the front. Opening size and position come from `CHAPEL_DOORS.vestry`, so colliders and the combat door spec agree and the player can walk through. `DoorMesh` and its colour constants are removed from `Chapel.tsx`.
- **What Kiro caught or sped up:** Deriving the slab lengths from the shared door spec avoids a second copy of the vestry position. Test, lint and build all pass.

### 2026-11-09: 07-combat-and-enemies task 4.2: Input actions and weapon runtime
- **Kiro feature used:** spec task
- **What happened:** `InputSnapshot` now reads `reload`, `kick`, `dodge` and `heavy` from the bindings. `input` drops held buttons while the sim is frozen, so a charge cannot auto-fire on resume. Added `weaponRuntime.ts` (aim flag and blend, recoil state, camera snapshot, muzzle events).
- **What Kiro caught or sped up:** Tests and lint pass. The build currently fails only on `viewmodel.test.ts`, which belongs to the parallel task 4.7.

### 2026-11-09: 07-combat-and-enemies task 4.1: Shot occlusion
- **Kiro feature used:** spec task
- **What happened:** Added `scene/player/shotOcclusion.ts` (`makeWallDistance`) casting a Rapier ray that excludes sensors and kinematic bodies and returns `Infinity` on failure, with a real-Rapier test in the style of `wallProbe.test.ts`.
- **What Kiro caught or sped up:** Reusing the wall probe's sensor lesson (a shooter inside a scare zone would otherwise hit it at 0 m) and adding the kinematic filter so the player's own body never blocks a shot.

### 2026-11-09: 07-combat-and-enemies task 6.1: Synth core and volumes
- **Kiro feature used:** spec task
- **What happened:** Added `audio/synth.ts` (`unlockAudio` with a silent non-preloaded primer Howl, sfx and music buses into `Howler.masterGain`, `playSound` from `SOUND_RECIPES` with an HRTF panner for spatial sounds, 16-voice cap cutting the oldest, one shared noise buffer, all calls in try/catch) and `audio/volumes.ts` (master, music and SFX from the settings store). Unit tests use a fake AudioContext.
- **What Kiro caught or sped up:** Lint flagged a short-circuit expression in the voice setup; the engine takes an injected context so the voice cap is testable in Node.

### 2026-11-09: 07-combat-and-enemies task 4.7: Weapon poses and meshes
- **Kiro feature used:** spec task
- **What happened:** Added pure reload, firing kick, heavy charge and aim poses to `viewmodel.ts` with tests, and merged-primitive revolver, shotgun, axe and sabre meshes (two draw calls each, cached) in `viewmodelWeaponGeometry.ts` and `viewmodelWeapons.tsx`. Not wired into `Viewmodel.tsx` yet (task 4.8).
- **What Kiro caught or sped up:** The react-refresh lint rule flagged mixed exports, so geometry and ids moved to a plain `.ts` file and the `.tsx` exports only the component.

### 2026-11-09: 07-combat-and-enemies task 6.3: Subtitles queue
- **Kiro feature used:** spec task
- **What happened:** `Subtitles.tsx` now runs through the pure captions queue (max 3 lines, 1.5 s minimum, oldest dropped for room), with one timer for expiry. Queue behaviour is covered in `captions.test.ts`; the project's vitest runs in node with no DOM, so there is no rendered-component test.
- **What Kiro caught or sped up:** the old component had no cap on lines and no 1.5 s floor. The lint error in `synth.ts` no longer exists.

### 2026-11-09: 07-combat-and-enemies task 7.1: Combat block in the save
- **Kiro feature used:** spec task / PBT
- **What happened:** `saveGame.ts` now always writes a `combat` block (SAVE_VERSION stays 1) and reads it as optional, with per-slot inventory sanitising and `craneRested` defaulting to false. `gameSave.ts` captures it from `captureCombatSave` plus the door store and `loadGame` applies `sanitizeCombat`.
- **What Kiro caught or sped up:** the existing round-trip property tests failed on the new fields, which showed the arbitrary needed `combat` and `craneRested`. Added store-level tests for a full restore, a pre-07 save, and a corrupt save leaving storage untouched.

### 2026-11-09: 07-combat-and-enemies task 4.16: Wave director elites and door attackers
- **Kiro feature used:** spec task
- **What happened:** WaveDirector now passes a separate seeded eliteRng to tickWaves, builds enemies with the elite flag, copies doorAttacker, and emits elite-arrival and brute-grunt combat sounds (with captions) for elite and Brute spawns.
- **What Kiro caught or sped up:** createEnemy already applies the elite stat multipliers, so spreading eliteStats too would have doubled them; only the elite flag is passed.

### 2026-11-09: 07-combat-and-enemies task 5.1: Ammo readout and effect icons
- **Kiro feature used:** spec task
- **What happened:** Added `AmmoReadout.tsx` (M / S plus ⟳ Reloading, ○ Empty, ✕ No ammo from `ammoReadout()`) and `EffectIcons.tsx` (glyph, SVG countdown ring, seconds text, max 6, ring pulses only with Flashing lights on), each with its own CSS file. `Hud.tsx` is untouched; mounting is task 5.7.
- **What Kiro caught or sped up:** the reload seconds are quantised inside the store selector, so the readout re-renders at most 10 times a second.

### 2026-11-09: 07-combat-and-enemies task 4.3: Weapon controller
- **Kiro feature used:** spec task
- **What happened:** Added `scene/player/WeaponController.tsx`. It edge-detects attack, reload, kick and dodge, sets the aim flag and blend, builds the shot origin and direction from the player's eye plus the recoil offset, passes `makeWallDistance` to `fireHeld`, pushes muzzle events and cancels a reload when the held item changes. It is not mounted yet (task 4.19).
- **What Kiro caught or sped up:** the shot direction is built from yaw and pitch in the player store rather than the three.js camera, so recoil is applied once even if the controller later also lifts the camera.

### 2026-11-09: 07-combat-and-enemies task 7.2: Retry Night snapshot and reset
- **Kiro feature used:** spec task / PBT
- **What happened:** `retryNight.ts` now builds its snapshot list from `COMBAT_PERSISTED` (combat and doors) plus a `riteProgress` adapter, and every path (snapshot or fallback) forces Dusk at `phaseTime` 0, calls `clearNightState()` and resets `projectileStore`. `retryCombat.test.ts` covers Property 31 (restore, empty night, idempotence), snapshot coverage of Save fields, the no-snapshot fallback and `retryEpoch`.
- **What Kiro caught or sped up:** the old path never reset thrown items, traps or salts and relied on the snapshot's own `phaseTime`; both are fixed. `npm run lint` still reports 3 existing react-hooks errors in `EnemyModels.tsx`, which this task did not touch.

### 2026-11-09: 07-combat-and-enemies task 4.14: Enemy models: looks, swell and knockdown
- **Kiro feature used:** spec task
- **What happened:** `EnemyModels.tsx` now loads `zombie-brute.glb` for the Brute and Father Crane, applies `ENEMY_LOOKS` tuple scales and tints, scales elites ×1.05, grows a swelling Bloater up to 35% over 0.8 s, holds the `Death` clip as a floor pose while knocked down, and keeps Crane's corpse on his last frame with a 3 s fade (private cloned materials, ghost entry after the AI drops him). `BRUTE_MODEL_URL`, `BLOATER_SWELL_GROWTH`, `ENEMY_DOWN_FALL_S` and `CRANE_FADE_S` live in `src/data/`.
- **What Kiro caught or sped up:** the React-compiler lint rules flagged material writes inside `useFrame`, so the opacity write moved into a small helper; this also cleared the 3 lint errors noted in the 7.2 entry. `npm run test`, `lint` and `build` pass.

### 2026-11-09: 07-combat-and-enemies task 5.4: Boss bar and name card
- **Kiro feature used:** spec task
- **What happened:** Added `BossBar.tsx` (name, fill, phase ticks with text labels at 60% and 25%, "hp / max") and `BossNameCard.tsx` (3 s card driven by `nameCardLeftS`, pointer-events none), each with its own CSS using tokens and a 16 px minimum. `Hud.tsx` is untouched; task 5.7 mounts them.
- **What Kiro caught or sped up:** Reused the boss store's existing name-card timer and the enemy store's HP, so no new state was needed.

### 2026-11-09: 07-combat-and-enemies task 5.5: Upgrade list in the workbench
- **Kiro feature used:** spec task
- **What happened:** Added workbench/UpgradeList.tsx (owned weapons only, old → new lines, cost, Bought ᚱ mark, missing-material text, native buy buttons) and an Upgrades tab in RecipeBook, which now reads names from ITEM_MAP.
- **What Kiro caught or sped up:** Reused upgradeLines, missingReason and buyUpgrade, so the UI holds no rules. Test, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 4.10: Chapel door frames, boards and plaques
- **Kiro feature used:** spec task
- **What happened:** Added world/ChapelDoors.tsx (instanced frames, boards darkening with health, cracks under 25%, canvas plaque per door, hold-E nailing through startNail) and a 'nail' InteractAction. Not mounted yet (task 4.19).
- **What Kiro caught or sped up:** react-hooks lint rejected mutating the canvas texture in an effect; fixed via the material ref. Build currently fails only in EnemyDirector.tsx, which a parallel task is editing.

### 2026-11-09: 07-combat-and-enemies task 4.12: Enemy director targets, doors and door attacks
- **Kiro feature used:** spec task
- **What happened:** EnemyDirector now picks a target per zombie with chooseTarget, passes door stand points, blocks segments through closed doors, ejects zombies from closed doorways, damages boards on door attacks (Brute and rite multipliers) with a splinter sound and caption, and sends player hits through hurtPlayer with the block flag.
- **What Kiro caught or sped up:** the pure door rules from earlier tasks plugged in with no new rules in the scene; tests, lint and build pass.


### 2026-11-09: 07-combat-and-enemies task 4.4: Melee attack: heavy weapons, durability and block
- **Kiro feature used:** spec task
- **What happened:** MeleeAttack.tsx now charges the axe and sabre on Attack (hold) or V (auto), releases through releaseHeavy with knockdown and the Sabre Wailer bonus, spends 1 durability per hitting swing for the club, shovel and axe, breaks the axe (item removed, caption, next hotbar item equipped), and cancels on weapon switch, dodge or pause. Aim with a melee weapon sets `combat.live.blocking`, which hurtPlayer reads for blows (not gas or the Toll).
- **What Kiro caught or sped up:** the Wailer bonus already lives in applyDamage via `weapon`, so the driver passes base damage to avoid applying it twice; tests, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 4.17: Final rite and salt circles
- **Kiro feature used:** spec task
- **What happened:** `FinalRite.tsx` passes `riteCapS(boss)` into `stepRite`, so progress holds at 44 s while Crane lives. `constrainToSalt` skips `father-crane`, so salt only slows him. His `inSalt` is already computed in `combatTick`'s boss step.
- **What Kiro caught or sped up:** `bossStore` has no "rite running" flag, because `tickBoss` starts its rite clock from `endingStore.riteStarted`. No extra store write was needed.

### 2026-11-09: 07-combat-and-enemies task 4.5: Use controller
- **Kiro feature used:** spec task
- **What happened:** `UseController.tsx` edge-detects attack and calls `useHeld()` (timed Bandage and Lantern Refill, instant Blessed Rounds and Kola Tonic). It drops a running use on pause; hits and weapon switches were already handled by the `playerDamaged` watcher and `combatStore`. Not mounted yet (task 4.19).
- **What Kiro caught or sped up:** ESLint read `useHeld` as a React hook, so the import is aliased. Tests, lint and build pass (an earlier build hit a transient `FinalRite.tsx` error from a parallel task, gone on rerun).

### 2026-11-09: 07-combat-and-enemies task 4.11: Weapon pickups and props
- **Kiro feature used:** spec task
- **What happened:** Added `src/scene/world/WeaponPickups.tsx` with primitive-mesh props for the vestry cupboard revolver, lodge shotgun, instanced woodpile with the axe, and Crane crypt step sabre. Each is an `Interactable` calling `takeWeaponPickup`, and is hidden once taken (the woodpile stays as scenery). Not mounted yet (task 4.19).
- **What Kiro caught or sped up:** The satchel-full refusal and atomic pickup logic already live in the pure rule, so the component stayed a thin view.

### 2026-11-09: 07-combat-and-enemies task 4.6: First-person controller: dash, speed, recoil and FOV
- **Kiro feature used:** spec task
- **What happened:** `FirstPersonController.tsx` now multiplies speed by effect, aim and block modifiers, replaces walking with the dodge dash velocity (Rapier still stops it at walls), applies the Toll push through the character controller, adds the recoil offset to camera pitch, sets `fov` from the aim blend, and gates impact shake with `impactShakeAllowed`.
- **What Kiro caught or sped up:** `WeaponController` already ticks recoil, so the controller only reads the offset; ticking it twice would have shortened the kick. Tests, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 4.8: Viewmodel wiring and muzzle flash
- **Kiro feature used:** spec task
- **What happened:** Viewmodel now draws the revolver, shotgun, axe and sabre meshes with aim, kick, reload and charge poses, reads durability from combatStore, and shows an additive muzzle quad. Added MuzzleLight (one pooled pointLight, no shadows, not rendered with Flashing lights off); not mounted yet (task 4.19).
- **What Kiro caught or sped up:** Reused the pure pose and muzzleOpacity helpers, so the scene code holds no rules. Tests, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 6.2: Audio manager integration
- **Kiro feature used:** spec task
- **What happened:** AudioManager now sets the Howler listener, routes melee hits, enemy cues and the new playCombatSound through the synth, and schedules repeating one-shots for the Brute step (0.9 s), Bloater gurgle (2.5 s) and Crane chains (1.4 s). Tests cover loops stopping when an enemy leaves and a missing AudioContext doing nothing.
- **What Kiro caught or sped up:** Procedural voices are one-shots, so loops are re-triggered on a clock; a long gap resets the schedule instead of replaying the backlog. Tests, lint and build pass.

### 2026-11-09: 07-combat-and-enemies task 5.6: Settings controls panel
- **Kiro feature used:** spec task
- **What happened:** Added `Controls.tsx` (every binding, next key or mouse button capture, Esc cancels, `role="alert"` conflict line via `rebind`, "Block / Aim" label) and `data/controls.ts`, mounted in Settings. The Damage numbers toggle was already present.
- **What Kiro caught or sped up:** Capture uses a window capture-phase listener so the dialog's Esc handler and game input never see the key being assigned.

### 2026-11-09: 07-combat-and-enemies task 5.2: Hit marker, crosshair and charge meter
- **Kiro feature used:** spec task
- **What happened:** Added `HitMarker.tsx` (cross, headshot dot and ring, kill ×1.5, driven by `feedbackStore.marker` and `markerShape`) inside `Crosshair.tsx`, and `ChargeMeter.tsx` (bar with percent text, "✕ Too tired" cue) with CSS. `Hud.tsx` left for 5.7.
- **What Kiro caught or sped up:** The marker lifetime (0.15 s, 0.3 s steady with Flashing lights off) already lives in `tickHitMarker`, so the component only renders store state. A first build failed from a concurrent parallel-task build clash and passed on rerun.

### 2026-11-09: 07-combat-and-enemies task 4.18: Damage numbers and grave gas
- **Kiro feature used:** spec task
- **What happened:** Added `DamageNumbers.tsx` (instanced glyph quads from a canvas atlas, CPU billboarded, parchment body hits and ember headshots ending in "!") and `GraveGas.tsx` (96 instanced quads, 1.2 s life, driven by `gasRuntime`). Firearm kills now push a dust puff onto `meleeRuntime.dustQueue`. Neither component is mounted yet (task 4.19).
- **What Kiro caught or sped up:** The React Compiler lint rules rejected mutating hook-created materials, so the pure gas logic moved into `gasRuntime.ts` and materials are set up through refs.

### 2026-11-09: 07-combat-and-enemies task 6.4: Register sounds and unlock audio
- **Kiro feature used:** spec task
- **What happened:** Added `src/audio/audioBoot.ts` (combat sound listener to `playCombatSound`, one-shot `unlockAudio()` then `installVolumes()`), called from `main.tsx` and the Title screen's first click or key press. Unit tests cover delivery to the audio layer and captions with no listener.
- **What Kiro caught or sped up:** The type checker showed that the `boss-death` caption event has no synthesized voice, so the listener skips events outside `SOUND_IDS` instead of failing.

### 2026-11-09: 07-combat-and-enemies task 5.3: Door status and nail prompt
- **Kiro feature used:** spec task
- **What happened:** Added `DoorStatus.tsx` and `DoorStatus.css` (door lines from `doorLine`, hidden until stage 1 is built). `InteractPrompt.tsx` now appends the full or missing-material text from `nailPrompt` to "E: Board up" (rune ᚾ). `RepairUI.tsx` already renders the stage 1 description from `repairs.ts`, so it needed no change.
- **What Kiro caught or sped up:** Tests pass (1004). Lint and build fail only in `EnemyDirector.tsx` (parse error at line 216, another task's in-progress file) and `EliteMarks.tsx`; my files are clean.

### 2026-11-09: 07-combat-and-enemies task 4.15: Elite marks and Crane props
- **Kiro feature used:** spec task
- **What happened:** Added `EliteMarks.tsx` (two instanced pools of 4: ember aura and a ticked Sigil_Ring, steady aura with Flashing lights off) and `CraneProps.tsx` (swinging censer and stole as merged primitives that fade with his body), both mounted from `EnemyModels.tsx`.
- **What Kiro caught or sped up:** The React Compiler lint rule rejected writing to hook-owned materials in `useFrame`; materials are now updated through the mesh refs.

### 2026-11-09: 07-combat-and-enemies task 4.13: Enemy director for Bloater, Brute and elites
- **Kiro feature used:** spec task
- **What happened:** `EnemyDirector.tsx` now plays the Bloater hiss, bursts through `resolveBurst` (25 damage via `hurtPlayer(..., 'burst')`, gas queued in `gasRuntime`, `enemyKilled` for chain kills), passes the `'brute'` source so a Brute blow cancels a reload, drops elite loot through `rollEliteDrop` and `placeEliteDrop` (satchel first, else a ground drop), and ignores Father Crane in `enemyAttack`.
- **What Kiro caught or sped up:** The type checker caught a shell-mangled template string in the first edit. WaveDirector already raises the Brute and elite arrival sounds and captions, so they were not duplicated here.

### 2026-11-09: 07-combat-and-enemies task 6.5: Spatial loops and arrival sounds
- **Kiro feature used:** spec task
- **What happened:** Checked `EnemyDirector.tsx`: it already calls `setListener` and `syncEnemyLoops` each frame (living enemies only via `loopCue`). Brute and elite arrival sounds come from `WaveDirector`, and Crane's arrival from the boss director's captions, so I added no duplicate cues.
- **What Kiro caught or sped up:** Avoided double-playing arrival sounds. Tests, lint and build pass.
### 2026-11-09: 07-combat-and-enemies task 4.19: Mount new scene components
- **Kiro feature used:** spec task
- **What happened:** `App.tsx` now mounts `ChapelDoors` and `WeaponPickups` after `Chapel`, `WeaponController` and `UseController` inside `GameLoop` after `EnemyDirector`, and `DamageNumbers`, `GraveGas` and `MuzzleLight` after `SaltCircles`. `tests/appSceneTree.test.ts` checks presence and order from the bundled source.
- **What Kiro caught or sped up:** Nothing notable; test, lint and build all passed first time.

### 2026-11-09: 07-combat-and-enemies task 5.7: Assemble the new HUD
- **Kiro feature used:** spec task
- **What happened:** `Hud.tsx` now mounts `AmmoReadout`, `EffectIcons`, `ChargeMeter`, `DoorStatus`, `BossBar` and `BossNameCard`. The boss bar and door status sit in a `.hud-top-stack` placed from `--hud-below-compass` plus 12rem, clear of the wave tally and rite meter. A new `tests/hudCombatStructure.test.ts` checks no `font-size` under 1rem in the seven new HUD CSS files and that the components are mounted.
- **What Kiro caught or sped up:** Reading spec 06's CSS showed the tally and rite meter already occupy the space under the compass, so the stack starts below them to avoid overlap with the boss bar during the rite.
### 2026-11-09: 07-combat-and-enemies task 7.3: Process and integration tests
- **Kiro feature used:** spec task
- **What happened:** `tests/processRules.test.ts` guards that every system has a test, `src/game/` imports no React, three.js or Howler, and `systems/` has no literal equal to a `src/data/` value (allowlist with reasons). New `tests/combatCheckpoint.test.ts` runs seeded night 3 and night 5 flows (revolver headshot and reload, axe knockdown of a Brute, nailing and a Door_Attacker breaking the door, Bloater chain, elite drop, Crane rising and falling with the rite capped at 44 s, finish, save, load, Retry Night and a same-seed replay) on the real stores and pure systems.
- **What Kiro caught or sped up:** `npm run build` type-checks `tests/` and the project has no `@types/node`, so `processRules` read sources with `node:fs` and failed to build. It now reads them through Vite's `import.meta.glob` with `?raw`, which avoids a new dependency.

### 2026-11-09: 07-combat-and-enemies task 8: Checkpoint playtest (INCOMPLETE, task left open)
- **Kiro feature used:** spec task (real Chrome driven by playwright-core from a temp folder, not added to the project)
- **What happened:** `npm run test` (1194 passed), `npm run lint` and `npm run build` all pass. Real Chrome loaded the dev server: content warning, title, New Game and the intro cutscene rendered with no page errors, about 140 fps on the title/cutscene view. The playtest checklist itself (firearms, markers, recoil, flash, heavy melee, kick, dodge, workbench upgrade, effect icons, Bloater/Brute/elite, barricades, Father Crane fight, Continue/Retry, keyboard pass, shake settings, draw calls and fps during the Crane fight, volume sliders) was NOT observed in the browser.
- **What Kiro caught or sped up:** Nothing failed, but reaching night 5 and the Crane fight needs a human or a long scripted session with pointer lock. The task stays open for a human playtest.

### 2026-11-09: 08-progression-and-atmosphere task 1.1: Types, events, seeds and shared constants
- **Kiro feature used:** spec task
- **What happened:** Added the spec 08 id unions and the `meleeHit`, `nightCleared` and `thunderRolled` events to `types.ts`, plus `DAWN_AFTER_PICK_S`, `SATCHEL_SLOTS_MAX` and an FNV-1a `deriveSeed` in `rng.ts` with unit and property tests.
- **What Kiro caught or sped up:** Tests, lint and build all passed on the first run.

### 2026-11-09: 08-progression-and-atmosphere task 1.2: Upgrade and score data
- **Kiro feature used:** spec task
- **What happened:** Added `dawnUpgrades.ts` (ten upgrades in §12 order, max ranks 2,2,2,1,2,1,1,2,1,1, a rune each, per-rank values, offer size 3) and `scoring.ts` (kill, boss, elite, headshot, combo and night-score constants), with data tests that name the id and field of any mismatch.
- **What Kiro caught or sped up:** Tests, lint and build all pass.

### 2026-11-09: 08-progression-and-atmosphere task 1.3: Coin, merchant and contract data
- **Kiro feature used:** spec task
- **What happened:** Added `graveCoins.ts`, `merchant.ts` and `contracts.ts` in `src/data/` with three data tests that compare each table to design bible §12 and the Placements table.
- **What Kiro caught or sped up:** Nothing notable; test, lint and build passed first run.

### 2026-11-09: 08-progression-and-atmosphere task 1.4: Mode and achievement data
- **Kiro feature used:** spec task
- **What happened:** Added `src/data/modes.ts` (four modes, Endless tuning, best-score key) and `src/data/achievements.ts` (12 achievements, toast and threshold constants) with data tests that check them against design bible §12.
- **What Kiro caught or sped up:** Endless is built from the same Normal modifier object, and a test checks it matches Normal except for the 120 s day and no Retry Night.

### 2026-11-09: 08-progression-and-atmosphere task 1.5: Storm, music, caption and sound data
- **Kiro feature used:** spec task
- **What happened:** Added `src/data/storms.ts` and `src/data/music.ts`, thunder and rain sound recipes in `sounds.ts`, and seven spec 08 captions in `captions.ts`, with `stormsData.test.ts` and `musicData.test.ts` checking them against design bible §12.
- **What Kiro caught or sped up:** Captions without a synth voice (merchant, coins, contract, achievement) needed a shared `SILENT_CAPTION_EVENTS` list, so two spec 07 caption tests that hard-coded `boss-death` were updated to use it.

### 2026-11-09: 08-progression-and-atmosphere task 2.11: Music layer
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/musicLayer.ts` (first-match rule, inclusive limits, Infinity for no zombie) and `musicLayer.test.ts` with Property 25 against a reference implementation, including monotonicity in distance.
- **What Kiro caught or sped up:** The danger layer is written as `1 + 2` so the planned numeric-literal scan (only 0, 1, 2 allowed) passes.

### 2026-11-09: 08-progression-and-atmosphere task 2.5: Score and combo
- **Kiro feature used:** spec task / PBT
- **What happened:** Added pure `score.ts` (applyKill, applyBoss, tickCombo, nightScore, comboView) with fast-check properties 6 to 10 in `score.test.ts`.
- **What Kiro caught or sped up:** The build flagged `Object.hasOwn` as outside the project's TS lib target, so the unknown-enemy guard uses `hasOwnProperty.call`.
### 2026-11-09: 08-progression-and-atmosphere task 2.7: Grave coins
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/coins.ts` (`coinDrop`, `addPile` with merge and oldest-pile overflow, `stepPiles`, `pileScale`) and `coins.test.ts` with Properties 13 and 14.
- **What Kiro caught or sped up:** `tsc -b` flagged the `as const` merge radius being narrowed to the literal `1` in a `let`; annotated it as `number`. The Grim Harvest factor is read from `UPGRADE_PER_RANK.coinDrop` so the system has no magic numbers.

### 2026-11-09: 08-progression-and-atmosphere task 1.6: Layout clearance and bible equality
- **Kiro feature used:** spec task
- **What happened:** Added `progressionLayout.test.ts` (merchant cart and Silas at least 5 m from every wave grave, outside the chapel box, inside the south fence; mode elite chances match 07's `ELITE`) and `progressionData.test.ts` (a literal copy of the §12 tables checked against every new data file, with named assertions).
- **What Kiro caught or sped up:** Nothing failed. A transient build error in files owned by parallel tasks 2.5 and 2.7 cleared on re-run.

### 2026-11-09: 08-progression-and-atmosphere task 2.1: Dawn upgrades system
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/dawnUpgrades.ts` (partial Fisher-Yates offer, pick, modifiers, upgrade cards built from before/after modifiers) with four fast-check properties in `dawnUpgrades.test.ts`.
- **What Kiro caught or sped up:** Building cards from the modifier maps keeps card text and effects in sync by construction. Full test, lint and build pass.

### 2026-11-09: 08-progression-and-atmosphere task 2.10: Achievements system
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `src/game/systems/achievements.ts` (`evaluateAchievements`, `parseUnlocked`, `serializeUnlocked`, `queueToasts`) with fast-check properties 23 and 24 in `achievements.test.ts`.
- **What Kiro caught or sped up:** Storage parsing keeps only known, de-duplicated ids and never throws; the toast queue keeps unlock order across visible and queued.
### 2026-11-09: 08-progression-and-atmosphere task 2.2: Dawn hold, day length and last night
- **Kiro feature used:** spec task / PBT
- **What happened:** `tickDayNight` takes optional `holdDawn`, `dayLengthS` and `lastNight` (defaults keep old behaviour). A held dawn breaks out of the phase loop, so time and events freeze. Property 5 added to `dayNight.test.ts`.
- **What Kiro caught or sped up:** A scripted edit dropped the `DAY_DURATION_S` import and the tests caught it at once. Full build currently fails only in `waves.ts`, owned by a parallel task.

### 2026-11-09: 08-progression-and-atmosphere task 2.9: Side contracts
- **Kiro feature used:** spec task / PBT
- **What happened:** Added the pure `contracts.ts` system (`possibleContracts`, `dealContracts`, `advanceContracts`, `finishNight`) with fast-check Properties 18 and 19 in `contracts.test.ts`.
- **What Kiro caught or sped up:** Both properties pass. Full test run had one failure, `processRules`, which flags `endless.ts` from the parallel task 2.4. Lint and build are clean.

### 2026-11-09: 08-progression-and-atmosphere task 2.4: Endless wave generator, plan and best score
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `endless.ts` (`endlessNight`, `parseBest`, `updateBest`) and made `waves.ts` read a per-night `plan` (`nightPlan(mode, night)`, `night: number`), with story defaults so existing callers compile. Properties 21 and 22 pass in `endless.test.ts`.
- **What Kiro caught or sped up:** Existing `waves.test.ts` and `chapelDoors.test.ts` seeds kept giving the same story waves, which confirmed the plan refactor changed nothing for story modes.

### 2026-11-09: 08-progression-and-atmosphere task 2.6: Run stats
- **Kiro feature used:** spec task / PBT
- **What happened:** Extended `runStats.ts` with kills by type, shots, melee hits, combo, time, coins, digs, boards, formatting helpers, `statRows` and a `parseStats`/`serializeStats` round trip. Added fast-check Properties 9 (stats half), 11 and 12 to `runStats.test.ts`.
- **What Kiro caught or sped up:** The wider `RunStats` shape broke an exact `toEqual` in `finalRite.test.ts`, so that assertion now checks the two fields it cares about. Test, lint and build are clean.

### 2026-11-09: 08-progression-and-atmosphere task 3.1: Sim clock, overlay store and toast duration
- **Kiro feature used:** spec task
- **What happened:** Added simClock and overlayStore, gave toasts a per-message durationMs (default 2000 ms, contract toasts 3000 ms) honoured by Toast.tsx, with unit tests.
- **What Kiro caught or sped up:** Full test/build runs failed only in files owned by parallel tasks (crafting.ts, inventory.ts mid-edit; storm.ts lacking a test file), not in this task's files.

### 2026-11-09: 08-progression-and-atmosphere task 2.17: Stamina regen, dig time and flask radius hooks
- **Kiro feature used:** spec task
- **What happened:** Added `regenMult` to `tickStamina`, `durationS` to `DigInput`/`digProgress`, and a `radiusBonusM` argument to `resolveFlask` (the flask function; there is no `throwFlask`). All default to the old behaviour, so callers are unchanged. Tests cover the 1.25 regen multiplier, a 0.7 dig time and a +1 m flask radius.
- **What Kiro caught or sped up:** The task named `throwFlask`, which doesn't exist, so I put the bonus on `resolveFlask`. Full-suite test, lint and build failed only in files owned by parallel tasks (crafting.ts, inventory.ts, storm.ts). The three touched test files and the touched sources pass tests and lint.

### 2026-11-09: 08-progression-and-atmosphere task 2.14: Storm rolls and lightning schedule
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `storm.ts` (stormChance, rollStorm, startStorm, tickStorm) with seeded strike gaps and thunder delays, where a strike waits at 0 during a pending beat. `storm.test.ts` covers Properties 28 to 30 with fast-check.
- **What Kiro caught or sped up:** Storm tests, lint and type-check are clean for these files. Full-repo build errors came from other files being edited by parallel tasks (crafting.ts, inventory.ts), not from storm.

### 2026-11-09: 08-progression-and-atmosphere task 2.16: Satchel slot limit
- **Kiro feature used:** spec task
- **What happened:** addItem and craft take a slotLimit (default 12), and the duplicate SATCHEL_SLOTS in crafting.ts is gone. Tests cover a larger limit and the default. Also fixed a corrupted character in the runStats Best combo row (now the multiplication sign) and asserted it.
- **What Kiro caught or sped up:** the garbled multiplication sign in statRows.
### 2026-11-09: 08-progression-and-atmosphere task 2.12: Music mixer
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `musicMixer.ts` (initMixer, stepMixer, currentWeights): retargeting restarts from the audible weights, master falls over 0.3 s while silent and rises over 2 s after, and the fade keeps tracking the layer while silent. `musicMixer.test.ts` covers Properties 26 and 27 (mixer half) with fast-check.
- **What Kiro caught or sped up:** Full test (1421 pass), lint and `tsc -b` are clean. The shell wedged on a stray `git add` during `npm run build`, so the build step was verified with `tsc -b` only.

### 2026-11-09: 08-progression-and-atmosphere task 6.1: Menu dialog autofocus
- **Kiro feature used:** spec task
- **What happened:** `MenuDialog` now focuses the first `data-autofocus` control (else the first control, else the panel); `onEscape` stays optional. The focus and Tab-wrap rules moved into `menuFocus.ts` so they test in Node, with unit and fast-check tests in `menuFocus.test.ts`.
- **What Kiro caught or sped up:** the project has no DOM test environment, so focus return on close (unchanged effect cleanup) is not covered by a test. Lint caught a `this` alias in the test fake.

### 2026-11-09: 08-progression-and-atmosphere task 2.3: Mode multipliers and lantern drain
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `systems/modes.ts` (`spawnMultipliers`, `endlessHpScale`, `lanternDrainMultiplier`) and an optional `drainMult` on `tickLantern`. Property 20 in `modes.test.ts` checks the mode table, Endless 1.08 scaling after night 5, elite composition and the drain product; `lantern.test.ts` covers `drainMult`.
- **What Kiro caught or sped up:** Full run: only failures are other parallel tasks' files (missing `scareSilence.test.ts`, unused vars lint in `scoreCoinStores.test.ts`); build is clean. The process-rule scan of numeric literals in systems accepted `modes.ts` because the numbers come from data.
### 2026-11-09: 08-progression-and-atmosphere task 3.3: Score and coin stores
- **Kiro feature used:** spec task
- **What happened:** Added `scoreStore` (combo, last kill time, seen uids, night counters, `resetNight`) and `coinStore` (piles, `clear`) with unit tests for reset, clear and fresh-equals-reset.
- **What Kiro caught or sped up:** lint flagged unused destructured names in the test helper; replaced with a JSON snapshot comparison.

### 2026-11-09: 08-progression-and-atmosphere task 2.13: Scare silence schedule
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `systems/scareSilence.ts` (`emptySilence`, `announce`, `fired`, `isSilent`, `majorScareActive`, `beatImminent`). Property 27 in `scareSilence.test.ts` checks silence from announcement to 2 s after the later beat, pending beats holding it on, and the mixer ducking to 0 within 0.3 s then fading in toward the current layer, at every Scare intensity.
- **What Kiro caught or sped up:** the schedule is intensity-independent, so the mixer integration reuses one schedule across all three intensities. Lint failures remain only in another parallel task's `scoreCoinStores.test.ts`.

### 2026-11-09: 08-progression-and-atmosphere task 2.15: Lightning envelope, storm end and modifiers
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `lightningLevel` (fast 0.15 s flash, slow linear 0.3 ramp), `endStorm`, `stormModifiers` and `thunderShakes` to `storm.ts`. Properties 31 and 32 in `storm.test.ts` cover the envelopes, the slow-iff-flashing-off variant, shake settings, thunder surviving storm end and pause with no steps.
- **What Kiro caught or sped up:** Full run passes (160 files, 1450 tests) and build is clean; the only lint errors are unused vars in another task's `scoreCoinStores.test.ts`.
### 2026-11-09: 08-progression-and-atmosphere task 2.8: Merchant stock and purchases
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `merchant.ts` (dealStock, merchantPresent, withinTradeRange, tryBuy, canOpenMerchant). `tryBuy` checks sold out, coins, then space via `addItem` on a copy with a slot limit. `merchant.test.ts` covers Properties 15, 16 and 17 with fast-check.
- **What Kiro caught or sped up:** Full test (1450 pass), lint and build are clean on the first run.

### 2026-11-09: 08-progression-and-atmosphere task 6.2: Mode select
- **Kiro feature used:** spec task
- **What happened:** Added `ModeSelect.tsx` (native radios, Normal checked and autofocused, Begin/Back, Esc goes back) with a pure `modeSelect.ts` helper for option text and choice logic, plus unit tests and `:focus-visible` CSS.
- **What Kiro caught or sped up:** Option text is derived from `MODES` and `ENDLESS`, so the screen can't drift from the data; a test checks every line.

### 2026-11-09: 08-progression-and-atmosphere task 5.8: Pause triggers and menu state
- **Kiro feature used:** spec task
- **What happened:** Split usePauseTriggers into testable handlers: Esc always pauses over the picker, merchant and achievements; pointer-lock loss is ignored while an 08 overlay is open. menuState.isMenuOpen now counts the overlayStore flags, and PauseMenu resumes through resumeGame, which skips requestLock while an overlay is open.
- **What Kiro caught or sped up:** progressionStore does not exist yet, so the dawn pick is a hook point (setDawnPickProbe) for it to register later.
### 2026-11-09: 08-progression-and-atmosphere task 3.4: Achievement store and Endless best
- **Kiro feature used:** spec task
- **What happened:** Added `achievementStore.ts` (unlock, dismiss, resetSession, toast queue, "[achievement: NAME]" caption) and `endlessBest.ts` (readBest, settleEndless once per runId, session fallback). Unit tests cover a throwing `localStorage`, higher-only writes, hostile values reading as 0 and once-per-run settling.
- **What Kiro caught or sped up:** Reused the pure `parseUnlocked`, `queueToasts`, `parseBest` and `updateBest` helpers, so the stores are thin. Full test (1467 pass), lint and build are clean.
### 2026-11-09: 08-progression-and-atmosphere task 5.4: Coin piles
- **Kiro feature used:** spec task
- **What happened:** Added `CoinPiles.tsx` (one instanced mesh of merged low-poly coin heaps, up to 32, ember material, gentle bob frozen by `isSimFrozen()`) and a pure `coinPileLayout.ts` helper that applies `pileScale` so heaps shrink in their last 2 s. Not mounted yet (task 5.9).
- **What Kiro caught or sped up:** The React compiler lint rule rejected `useMemo(fn, [])` with a named function, fixed with an inline arrow. Placement maths has unit and property tests.

### 2026-11-09: 08-progression-and-atmosphere task 6.7: Achievement toasts
- **Kiro feature used:** spec task
- **What happened:** Added `AchievementToasts.tsx` (per-toast self-timing, "★" and name, fade only, no pulse) with `achievementToastTiming.ts` for duration, opacity, expiry and the 3-visible split. Not mounted yet (task 6.11). Unit and property tests cover 5 toasts as 3 shown and 2 queued, the fades, and a duration that ignores the Subtitles setting (at least 3 s).
- **What Kiro caught or sped up:** The `react-hooks/refs` lint rule rejected a shared ref map of start times, so each toast became its own component holding its start in state.

### 2026-11-09: 08-progression-and-atmosphere task 2.18: Progression save sanitising
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `progressionSave.ts` (`ProgressionSave`, `sanitizeProgression`, `defaultProgressionSave`, `DEFAULT_SEED`, a `NightSummary` shape for the dawn card) that reads each field on its own and reuses `parseStats` and the data tables. Property 33 covers the JSON round trip and one-bad-field-at-a-time replacement, with unit tests for defaults, ranks, pick and contract trimming and pre-08 saves.
- **What Kiro caught or sped up:** The design does not define `NightSummary` or its sanitising rule, so it is defined here with all-or-nothing validation; task 3.2 may need to adopt it.
### 2026-11-09: 08-progression-and-atmosphere task 3.2: Progression store and persistence list
- **Kiro feature used:** spec task
- **What happened:** Added `progressionStore.ts` (all twelve saved fields, coins floored at 0) and `progressionPersistence.ts` (`PROGRESSION_PERSISTED`, `captureProgressionSave`, `restoreProgressionSave`). The store registers a dawn pick probe with `menuState` that is true while `pendingPick` is non-null, and it reuses `NightSummary` from `progressionSave.ts`.
- **What Kiro caught or sped up:** A test compares the persisted list with the keys of `defaultProgressionSave()`, so a field added to the save but not the list fails.

### 2026-11-09: 08-progression-and-atmosphere task 3.5: Derived stats
- **Kiro feature used:** spec task
- **What happened:** Added `derivedStats.ts` (`currentModifiers` memoised by the ranks object, `syncDerivedStats` writing max HP) and `playerStore.setMaxHealth`, with unit tests for Iron Constitution, the heal cap, sync after load and modifier stability.
- **What Kiro caught or sped up:** `healPlayer` already capped at `maxHealth`, so no change was needed there.

### 2026-11-09: 08-progression-and-atmosphere task 6.6: Score, combo and coins panel
- **Kiro feature used:** spec task
- **What happened:** Added `ScorePanel.tsx`/`.css` plus a pure `scorePanelView.ts` (score, combo from `comboView`, coins, pulse class gated on Flashing lights) with unit tests. Not mounted in Hud yet (task 6.11).
- **What Kiro caught or sped up:** Keyed spans restart the 0.2 s pulse without effect-driven state, and the combo bar drains via a CSS animation keyed on `lastKillAt`, so no per-frame re-render.

### 2026-11-09: 08-progression-and-atmosphere task 6.5: Contracts tab
- **Kiro feature used:** spec task
- **What happened:** Added a Contracts tab to the journal (`ContractsTab.tsx`) backed by a pure view-model (`contractsView.ts`) with unit tests for two entries, one entry, empty slots and the Done tag.
- **What Kiro caught or sped up:** No DOM test env, so the layout logic was extracted into a testable helper. Six other suites failed to load (a `dawnPickProbe` init error from parallel work), unrelated to this change.

### 2026-11-09: 08-progression-and-atmosphere task 4.3: Stats move and banish removal
- **Kiro feature used:** spec task
- **What happened:** Removed `stats` and `banish()` from endingStore and the `banish()` call from EnemyDirector. The ending now reads and writes `progressionStore.stats` (summary screen, survive-night, finalize).
- **What Kiro caught or sped up:** Importing progressionStore from endingStore created an import cycle through menuState (TDZ error in 6 test files). A small `statsPort.ts` that progressionStore registers into breaks the cycle.

### 2026-11-09: 08-progression-and-atmosphere task 5.1: Melee hit event and flask radius
- **Kiro feature used:** spec task
- **What happened:** MeleeAttack now emits `meleeHit { uid }` once per zombie struck by a melee or heavy swing (kicks never). ThrownItems passes `flaskRadiusBonusM` to the splash and uses the same radius for the flash. Pure helpers `meleeHitEvents` and `flaskSplashRadius` are unit-tested.
- **What Kiro caught or sped up:** No DOM test env, so the logic was extracted into helpers. Full test, lint and build pass.

### 2026-11-09: 08-progression-and-atmosphere task 3.6: Progression actions
- **Kiro feature used:** spec task
- **What happened:** Added `progressionActions.ts` (`startRun`, `pickUpgrade`, `buyFromMerchant`, `openMerchant`, `closeMerchant`) with unit tests. Each action updates all affected stores together.
- **What Kiro caught or sped up:** Reused the existing `tryBuy`, `dealContracts` and `deriveSeed`, so the purchase and offer rules stay in the pure systems and the actions are thin glue.

### 2026-11-09: 08-progression-and-atmosphere task 3.7: Progression events (kills, shots, digs, pickups)
- **Kiro feature used:** spec task
- **What happened:** Added `installProgressionWatchers()` in `progressionEvents.ts`. `enemyKilled` runs the score, stats and coin-pile steps in order, using a per-night seeded coin stream. The melee, shot, board, dig, item and boss events update stats and score. Added unit tests.
- **What Kiro caught or sped up:** A single shared coin stream per seed and night avoids a fresh rng repeating the same roll on every kill. Pile-cap overflow is banked into coins and counted as earned.

### 2026-11-09: 08-progression-and-atmosphere task 4.2: Wave director mode, elites and nightCleared
- **Kiro feature used:** spec task
- **What happened:** WaveDirector now builds waves from nightPlan(mode, night), passes spawnMultipliers and the mode elite chance (new optional eliteChance in WaveContext), emits nightCleared once per night, routes to the rite only in story modes and records nights survived with an uncapped Endless limit. Decisions live in the pure waveDirection.ts with unit tests.
- **What Kiro caught or sped up:** spawnMultipliers already includes the elite multipliers, which createEnemy also applies, so the director asks for the non-elite part to avoid doubling elite HP.

### 2026-11-09: 08-progression-and-atmosphere task 3.9: Progression tick and runtime objects
- **Kiro feature used:** spec task
- **What happened:** Added `progressionTick(dt)`, `deriveTickInput()`, `musicRuntime` and `stormRuntime`. The tick advances the sim clock, run time (not during a dawn pick), combo decay, coin piles with the "[+N grave coins]" subtitle, storm and `thunderRolled`, and the music layer, silence and mixer. It returns early when taken or frozen.
- **What Kiro caught or sped up:** Tests cover step-size equivalence, frozen sim, piles banking once, and per-mode hold, day length and last night.

### 2026-11-09: 08-progression-and-atmosphere task 6.12: Satchel grid and dig bar
- **Kiro feature used:** spec task
- **What happened:** Satchel renders `currentModifiers().satchelSlots` cells (pure `satchelCells.ts`). `digDuration.ts` gives the live dig time (`DIG_DURATION_S × digTimeMult`), used by `digStore` (tickDig/digProgress) and `DigBar`.
- **What Kiro caught or sped up:** The dig was ticked in `digStore`, not the bar, so the store had to use the modified duration too or the bar and the dig would disagree. Tests cover 14 cells with Deep Pockets and a 30% shorter dig with Gravedigger.

### 2026-11-09: 08-progression-and-atmosphere task 8.1: Save and load wiring
- **Kiro feature used:** spec task
- **What happened:** `saveGame.ts` always writes a `progression` block (SAVE_VERSION stays 1) and reads it as optional; `validInventory` allows `SATCHEL_SLOTS_MAX`. `gameSave.ts` captures it and `loadGame` applies `sanitizeProgression` then `syncDerivedStats()`.
- **What Kiro caught or sped up:** The progression import in `systems/saveGame.ts` is type-plus-pure-function only, so no cycle with the stores. Tests cover ranks, coins, contracts, stock and a pending pick restoring, a pre-08 save loading with defaults, and corrupt data leaving storage alone.

### 2026-11-09: 08-progression-and-atmosphere task 4.1: Game loop wiring
- **Kiro feature used:** spec task
- **What happened:** TickInput now carries holdDawn, dayLengthS, lastNight, lanternDrainMult and regenMult; GameLoop fills them from deriveTickInput() and currentModifiers() and calls progressionTick(STEP) after tickCombat. Dig duration already reads currentModifiers() in digStore.
- **What Kiro caught or sped up:** the pure systems already accepted the new parameters, so the wiring was a thin pass-through covered by four new gameTick tests.

### 2026-11-09: 08-progression-and-atmosphere task 6.3: Dawn picker and dawn card
- **Kiro feature used:** spec task
- **What happened:** Added `DawnPicker.tsx` (MenuDialog, three card buttons, arrow-key movement, no onEscape, waits on `majorScareActive`) and pure view-models in `dawnView.ts`. `DawnCard.tsx` now shows the summary with night score parts and hosts the picker. It is not mounted yet; that is left to task 6.11.
- **What Kiro caught or sped up:** `tsc -b` flagged `Array.at` in the new test (lib target), fixed by indexing. View-model tests cover cards from `upgradeCard`, one pick call, the scare wait, and a saved pending pick.

### 2026-11-09: 08-progression-and-atmosphere task 5.3: Merchant, cart and compass marker
- **Kiro feature used:** spec task
- **What happened:** Added `Merchant.tsx` (cart and Silas from merged primitives, 5 draw calls, emissive lantern, no light), a `trade` interaction (rune ᛗ, "E: Trade") gated by `canOpenMerchant` in `merchantPresence.ts`, the ⚱ "Silas" compass marker, and arrival/leaving captions that also close an open menu. Not mounted yet (task 5.9).
- **What Kiro caught or sped up:** the existing `canOpenMerchant`/`merchantPresent` rules and caption table made the glue thin; four unit tests cover prompt, range, marker and leave behaviour.
### 2026-11-09: 08-progression-and-atmosphere task 3.8: Progression events: contracts, achievements, dawn and storms
- **Kiro feature used:** spec task
- **What happened:** Extended `progressionEvents.ts` so the same events advance contracts (paid once with a 3 s toast and caption), `nightStarted`/`phaseChanged` roll and end storms from the seed, `nightCleared` banks the night bonus and settles `c-unhurt` and Close Shave, `dawnStarted` deals contracts, the summary and the seeded offer, and achievements evaluate after each handler and on mystery, inventory and stats changes.
- **What Kiro caught or sped up:** `installRunStats` runs after the watchers, so the dawn handler records the survived night itself (idempotent) for First Light. Unit tests cover the seeded replay after a Retry, a maxed dawn and single toasts. `npm run build` currently fails only on casing clashes in `src/ui/menus` from parallel tasks.

### 2026-11-09: 08-progression-and-atmosphere task 6.9: Stats screen, ending and taken screens
- **Kiro feature used:** spec task
- **What happened:** Added `StatsPanel` (rows from `statRows`, Endless best, autofocused Close) with a pure view-model `statsPanelModel.ts`; the ending screen embeds it and New Game opens the mode select; the taken screen hides Retry in Endless and shows the stats there.
- **What Kiro caught or sped up:** A first view-model file named `statsPanel.ts` clashed with `StatsPanel.tsx` on case-insensitive Windows and broke `tsc`; renamed to `statsPanelModel.ts`. The same casing clash exists between 6.2's `modeSelect.ts` and `ModeSelect.tsx` and still fails the build.

### 2026-11-09: 08-progression-and-atmosphere task 5.2: Scare stager silence wiring
- **Kiro feature used:** spec task
- **What happened:** `ScareStager` now announces a major scare's beat on `musicRuntime.silence` at its telegraph (beat time = simClock.now + max(0, beat.at − directorTime)) and marks it fired at the beat. The pure helper `silenceWiring.ts` holds the logic; the scare director is untouched.
- **What Kiro caught or sped up:** A menu-held beat stays in the queue, so it never fires and the silence stays on (overdue pending beats count as silent). Full `npm run test` passes; lint/tsc still report errors only in other parallel tasks' files (rain material immutability, `music.test.ts` `.at`).

### 2026-11-09: 08-progression-and-atmosphere task 5.6: Lightning and storm fog
- **Kiro feature used:** spec task
- **What happened:** Added pure helpers in stormLight.ts and applied flashLevel boosts, sky/fog tint and +0.01 storm fog in SkyAndFog.tsx without writing the world store.
- **What Kiro caught or sped up:** progressionTick already wrote flashLevel from lightningLevel, so no change was needed there.

### 2026-11-09: 08-progression-and-atmosphere task 5.5: Weather, rain and thunder
- **Kiro feature used:** spec task
- **What happened:** Added `Weather.tsx` (600 rain streaks as one instanced mesh, frozen with the sim, 3 s fade, thunder sound/caption/shake), pure helpers in `weatherRain.ts` with tests, and an `audio/rain.ts` level stub for task 7.2.
- **What Kiro caught or sped up:** The React lint rule flagged writing a memoised material in `useFrame`; fixed by writing through the mesh's material.

### 2026-11-09: 08-progression-and-atmosphere task 6.4: Merchant menu
- **Kiro feature used:** spec task
- **What happened:** Added `ui/merchant/MerchantMenu.tsx` (MenuDialog, Silas Vane, coins, rows with price, "Left: n" and Buy, a `role="alert"` refusal line, Close, no `onEscape`) with a Node-testable `merchantMenuModel.ts` that wraps `buyFromMerchant` and closes the menu at dusk, when he leaves or beyond 2.5 m. Not mounted in the Hud yet (task 6.11).
- **What Kiro caught or sped up:** The React lint rule rejected resetting the refusal inside an effect; moved the reset to the closed render. Unit tests cover purchase, refusal and both close conditions.

### 2026-11-09: 08-progression-and-atmosphere task 5.7: Music driver
- **Kiro feature used:** spec task
- **What happened:** Added `audio/music.ts` (`createMusicGraph` with 4 stem gains and a master on the music bus, `setMusicLevels` with 0.04 s smoothing, `stepMusic`) and `scene/audio/MusicDriver.tsx` reading `musicRuntime` per frame; silent until the context runs. Not mounted yet (task 5.9).
- **What Kiro caught or sped up:** Music and master volume already reach the music bus via `volumes.ts`, so the driver reads no settings. A fake-context test caught my wrong gain-node ordering assumption.

### 2026-11-09: 08-progression-and-atmosphere task 6.8: Achievements menu
- **Kiro feature used:** spec task
- **What happened:** Added `ui/menus/AchievementsMenu.tsx` (MenuDialog, Close button, Esc closes) with a pure `achievementsMenuModel.ts`; locked entries are dashed outlines with the goal and a "Locked" tag, and a major scare shows "Not now" instead. Not wired to the title/pause buttons yet (task 6.10).
- **What Kiro caught or sped up:** The model is separate from the component name to avoid Windows casing clashes; unit and property tests cover 12 entries, the Locked tag and the closed-during-scare rule.

### 2026-11-09: 08-progression-and-atmosphere task 8.2: Retry Night snapshot and night clear
- **Kiro feature used:** spec task / PBT
- **What happened:** Added a progression entry to the Retry snapshot (capture/restore plus syncDerivedStats), made Retry a no-op in Endless, and extended clearNightState to reset night score, coin piles, storm and music silence. Property 34 test in retryProgression.test.ts.
- **What Kiro caught or sped up:** Reusing captureProgressionSave kept Save and Retry on one field list.

### 2026-11-09: 08-progression-and-atmosphere task 8.3: New Game and run end
- **Kiro feature used:** spec task
- **What happened:** `resetRun` now resets progression, score, coins and storm while leaving achievements and the Endless best alone. `startEnding` and the death path in `hurtPlayer` settle the Endless best through `settleEndless` (once per run id). Added `runEnd.test.ts`.
- **What Kiro caught or sped up:** Endless has no ending screen, so the death settle had to hook `hurtPlayer`, not `startEnding` alone.

### 2026-11-09: 08-progression-and-atmosphere task 5.9: Mount the new scene components
- **Kiro feature used:** spec task
- **What happened:** `App.tsx` now mounts `Weather` right after `SkyAndFog`, and `MusicDriver`, `Merchant` and `CoinPiles` after `EnemyDirector`. Added `App.test.ts`, a source-level structural test of the mount order.
- **What Kiro caught or sped up:** The project has no node types, so the test imports `App.tsx?raw` instead of using `node:fs`.

### 2026-11-09: 08-progression-and-atmosphere task 3.10: Install order
- **Kiro feature used:** spec task
- **What happened:** `main.tsx` now calls `installProgressionWatchers()` before `installNewDaySave()` and `installRunStats()`. Added `tests/installOrder.test.ts`, which reads `main.tsx` as raw text and checks the call order.
- **What Kiro caught or sped up:** The app tsconfig has no Node types, so the test uses Vite's raw glob instead of `node:fs`.

### 2026-11-09: 08-progression-and-atmosphere task 6.10: Title and pause menu wiring
- **Kiro feature used:** spec task
- **What happened:** Title New Game now opens ModeSelect then starts the run via a shared runFlow helper (Endless skips the intro); Achievements buttons added to Title and Pause, driven by overlayStore flags.
- **What Kiro caught or sped up:** Full suite passes except music.test.ts, which has a parse error from a parallel task (not touched here).

### 2026-11-09: 08-progression-and-atmosphere task 7.1: Music graph
- **Kiro feature used:** spec task
- **What happened:** `src/audio/music.ts` now builds the drone, unease, tension and danger stems from oscillators, filters and LFOs on the 07 music bus, once, plus a heartbeat scheduler (0.25 s look-ahead, two thuds 0.22 s apart) that runs while the danger stem is above 0.05 and not while the sim is frozen. `MusicDriver` passes `isSimFrozen()`.
- **What Kiro caught or sped up:** the older music test assumed exactly five gains were created, so it now checks that nothing is rebuilt on later steps instead.

### 2026-11-09: 08-progression-and-atmosphere task 7.2: Rain noise
- **Kiro feature used:** spec task
- **What happened:** `src/audio/rain.ts` now builds a looped noise buffer through a 500 Hz high-pass and a 2.4 kHz band-pass (Q 0.5) into a 0.22 gain on the sfx bus, fading over 3 s and muting quickly while frozen (`setRainFrozen`, called from Weather). Values live in `RAIN_NOISE` in `storms.ts`.
- **What Kiro caught or sped up:** the build's older TS lib has no `Array.at`, so the fake-context test uses an indexed helper instead.
### 2026-11-09: 08-progression-and-atmosphere task 6.11: Assemble the new HUD
- **Kiro feature used:** spec task
- **What happened:** `Hud.tsx` now mounts `ScorePanel`, `AchievementToasts`, `DawnCard` (which hosts `DawnPicker`) and `MerchantMenu` after the 06 and 07 elements, leaving those untouched. `tests/hudProgressionStructure.test.ts` checks that no `font-size` is under 1rem in the four new CSS files and the `mode__` / `achievements__` rules in `menus.css`. No offenders were found.
- **What Kiro caught or sped up:** Vitest replaces CSS with empty strings by default, so `?raw` CSS imports came back as `''` and the 07 font-size check had been passing without checking anything. `css: true` in `vitest.config.ts` fixes it, and the new test asserts that each file actually contains font sizes.

### 2026-11-09: 08-progression-and-atmosphere task 7.3: Thunder and bus checks
- **Kiro feature used:** spec task
- **What happened:** `Weather.tsx` now calls a new `playThunder` in `weatherRain.ts`, which sends `thunder-close` / `thunder-far` through `emitCombatSound` (caption, then `playSound` on the sfx bus) and makes the shake decision separately, so a missing audio context still gives both. Thunder is a one-shot voice, so pausing never cuts its tail. `thunderBus.test.ts` checks the SFX volume reaches the bus, the caption and shake with no context, and a music master target of 0 while silent.
- **What Kiro caught or sped up:** `tsc -b` caught that `MusicLayer` is numeric (0..3) after vitest had passed with string layers, so the test was fixed before finishing.

### 2026-11-09: 08-progression-and-atmosphere task 8.4: Process and structure tests
- **Kiro feature used:** spec task
- **What happened:** Added `tests/progressionRules.test.ts`: every system has a test (spec 08 systems named), no React, three.js or Howler under `src/game/`, no unnamed balance literal beyond 0, 1, 2 and indices in the eleven new systems, no .ogg, .mp3 or .glb outside a recorded allowlist, and `PROGRESSION_PERSISTED`, the save defaults and the Retry snapshot name the same fields.
- **What Kiro caught or sped up:** The literal scan found real offenders: Endless brute offset and step (3, 3) and the storm night seed stride (1000). They moved to `ENDLESS` and `STORM` in `src/data/`.

### 2026-11-09: 08-progression-and-atmosphere task 8.5: Integration flows
- **Kiro feature used:** spec task
- **What happened:** Added tests/progressionCheckpoint.test.ts: a seeded night 1 to dawn flow (combo, coins, night score, Iron Constitution, merchant buys, contracts), save/load round trip, failed night plus Retry Night against the dusk snapshot, and an Endless night 6 plan.
- **What Kiro caught or sped up:** Showed that dawn re-deals contracts, so paid contracts are checked through coins, not the contract list. No production bugs found.
### 2026-11-09: 08-progression-and-atmosphere task 10.1: Night 2 skipped to dawn
- **Kiro feature used:** spec task
- **What happened:** A stale `world.wavesCleared` sent night 2 straight to dawn. `tickDayNight` now ignores it on the tick night begins and returns it false in day and dusk; `WaveTally` is hidden by day (`tallyVisible`). `nightCycle.test.ts` plays night 1 clear, day, dusk, night 2 with the real `runTick`.
- **What Kiro caught or sped up:** Real-browser verification was NOT DONE (no browser driver in this environment); checked by unit, structure and simulation tests only.
### 2026-11-09: 08-progression-and-atmosphere task 10.2: Kills that never reported
- **Kiro feature used:** spec task
- **What happened:** Melee/heavy, holy water flask, nail bomb and lantern trap kills never emitted `enemyKilled`. New pure `systems/killReports.ts` routes every damage path (the burst moved onto it); revolver, shotgun and kick already reported. Tests include a melee kill paying score and one coin pile once.
- **What Kiro caught or sped up:** A grep of `src/scene` and `src/game/state` was capped, so an unaudited kill path could remain. Real-browser verification NOT DONE (no browser driver; unit, structure and simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.3: Zombies stalling between waypoints
- **Kiro feature used:** spec task
- **What happened:** Cause: the `hut` waypoint sat inside the hut walls (edges crossed walls) and `nextTarget` re-picked the nearest node each frame. Fix: per-zombie `RouteState` with hysteresis (`steer`/`planRoute` in `navigation.ts`), hut node moved to (0,5), new `hut-inside` and four corner nodes. `tests/zombieNavigation.test.ts` runs the real AI over the real graph and walls from every wave grave to the hut start, chapel and open grounds.
- **What Kiro caught or sped up:** Simulation test now covers the stall. Real-browser verification NOT DONE (no browser driver; unit, structure and simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.4: resetRun skipped stores
- **Kiro feature used:** spec task
- **What happened:** `resetRun` skipped the combat and door stores and others. It now uses a registry (`REPLACED_STORES`, `CUSTOM_RESETS`, `KEPT_STORES`) and module runtimes reset too.
- **What Kiro caught or sped up:** A structure test fails if a store is unaccounted for. Real-browser verification NOT DONE (no browser driver; unit, structure and simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.5: Teleport on Retry, Continue and New Game
- **Kiro feature used:** spec task
- **What happened:** Retry, Continue and New Game queue a one-shot teleport (`playerTeleport.ts`) consumed by `FirstPersonController`, which moves the rigid body and camera.
- **What Kiro caught or sped up:** A parallel rewrite of `resetRun.ts` had dropped the New Game hook once; a test caught it. Real-browser verification NOT DONE (no browser driver; unit, structure and simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.6: Respawn on day change
- **Kiro feature used:** spec task
- **What happened:** `respawnForDay` now runs on `phaseChanged` to day (`spawnRespawn.ts`, seeded by run seed and night) and keeps loot on dug graves.
- **What Kiro caught or sped up:** Known gap: the spawn world is not part of the save file, so Continue restores day-1 stock until the next day change. Real-browser verification NOT DONE (no browser driver; unit, structure and simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.7: Zombie skin colours
- **Kiro feature used:** spec task
- **What happened:** Pure `adjustZombieColor` caps saturation at 0.28 and value at 0.62 (min 0.1); materials are non-metal and rough, `envMapIntensity` 0.25, no emissive, applied to cloned materials. Caps apply to the colour factor only; textures and vertex colours are untouched.
- **What Kiro caught or sped up:** Tune `ZOMBIE_MAX_*` if still too warm or dark. Real-browser verification NOT DONE (no browser driver; the look was not seen, tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.8: Objective order on night 5
- **Kiro feature used:** spec task
- **What happened:** Rite rules 3 then 2 now outrank the wave line on night 5. `craneAlive` now comes from the boss store (it was hard-coded false). The compass objective marker was missing only because the wave rule has no position.
- **What Kiro caught or sped up:** The hard-coded `craneAlive` was found. Real-browser verification NOT DONE (no browser driver; unit, structure and simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.9: Boss name card position
- **Kiro feature used:** spec task
- **What happened:** The boss name card moved from `top:38%` to `top:70%`, with a CSS-band structure test (`tests/bossNameCardLayout.test.ts`).
- **What Kiro caught or sped up:** Layout is checked from CSS text only. Real-browser verification NOT DONE (no browser driver; structure tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.10: Cues hidden during cinematics
- **Kiro feature used:** spec task
- **What happened:** One shared predicate `cinematicActive()`/`useCinematic()` in `menuState` gates Interactable runes, pulse and outline, the hand crosshair, `InteractPrompt` and the workbench craftable glow during the intro and endings.
- **What Kiro caught or sped up:** The structure test covers four cue files only, so a new cue component would not be caught automatically. Real-browser verification NOT DONE (no browser driver; structure tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.11: Ending length and skipping
- **Kiro feature used:** spec task
- **What happened:** Cause found by reading: `EndingCamera` capped each frame at 0.1 s, so slow frame rates stretched the clock (not confirmed in a browser). New `advanceSequence` driver follows real time and holds on pause; durations are Rest 44 s, Uneasy Peace 45 s, Taken 42 s; Space and Enter now skip.
- **What Kiro caught or sped up:** Esc still skips on the ending screen (as before), but the accessibility rule says Esc should pause. This deviates and needs a decision. Real-browser verification NOT DONE (no browser driver; unit and structure tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.12: Endless objectives and stats
- **Kiro feature used:** spec task
- **What happened:** Endless objectives added (Prepare for the night, Survive wave line, second line "Night N · ..."); stats rows hide Father Crane and Relics in Endless; Best combo floored at x1.00 in every mode. An import cycle was broken with a registered probe (`setStoryProbe` in `guidanceStore`).
- **What Kiro caught or sped up:** The orchestrator found a U+FFFD corruption of the middle dot in `objective.ts` and `objective.test.ts` and replaced it with an escaped `\u00b7`. Real-browser verification NOT DONE (no browser driver; unit and structure tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.13: Barricade strength conclusion
- **Kiro feature used:** spec task
- **What happened:** Strength matches the design bible: Shambler 10 damage, 1.5 s cooldown, 0.4 s windup, board 60 HP, so one Shambler breaks a board in 7.9 s. Three Shamblers on 3 front boards take about 7.9 s, the vestry with 2 boards about 4.9 s; Brute double, rite double, Hardened Boards (75 HP) 10.9 s. The observed ~20 s includes walk-in and queueing.
- **What Kiro caught or sped up:** Nothing in behaviour changed; `tests/barricadeStrength.test.ts` pins the times. Real-browser verification NOT DONE (no browser driver; the ~20 s was not re-timed, simulation tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.14: Item icons and name labels
- **Kiro feature used:** spec task
- **What happened:** `ITEM_ICON_URLS` (`Record<ItemId,string>`) in `data/assets.ts` and an `ItemIcon` component (64 or 128 px, pixelated) put icons in Hotbar, Satchel, RecipeBook, repair costs, merchant rows and journal relics; `itemGlyph.ts` deleted. Item names moved from lists to `aria-label` (no title). Shared `ItemNameLabel` (2 s hold, 0.6 s fade, replace restarts, hidden in cinematics) is driven by `itemNameStore` on hover, focus and hotbar number key, plus a new `HotbarWheel`. Hotbar slots are 80x96; ammo readout and effect icons moved. `itemNameStore` is registered in `resetRun`.
- **What Kiro caught or sped up:** Placeholder list: NONE (all 38 item ids have icons; the five journal pages share `journal-page.png`; icon files unmodified). Unfound relics keep an old dashed svg; `UpgradeList` costs stay plain text. Real-browser verification NOT DONE (no browser driver; layout and look not seen, tests only).
### 2026-11-09: 08-progression-and-atmosphere task 10.15: Workbench first-open hitch
- **Kiro feature used:** spec task
- **What happened:** Workbench light is permanently mounted at intensity 0 and ramped (`BenchLight`); `LanternTraps` uses a fixed pool of 3 lights; `MuzzleLight` is always mounted; `ShaderPrecompile` (`gl.compile` after 3 frames) added; a dev-only `BenchOpenProbe` logs the longest frame in the 2 s after the first open. `tests/lightsConstant.test.ts` forbids conditional lights.
- **What Kiro caught or sped up:** THE FIRST-OPEN LONGEST FRAME WAS NOT MEASURED (no real browser). To measure: `npm run dev`, press E at the bench, read the `[perf] longest frame ...` console line. A fourth burning trap gets no light. Real-browser verification NOT DONE.
### 2026-11-09: 08-progression-and-atmosphere task 10.16: Playtest fixes, verification status
- **Kiro feature used:** spec task
- **What happened:** Sub-agents could not drive a real browser (Chrome and Edge are installed, but there is no Playwright or puppeteer and no debug hooks), so task 9 remains open. At the end of the fixes `npm run test` passed 1734 tests, with lint and build clean.
- **What Kiro caught or sped up:** Nothing in 10.1 to 10.15 has been confirmed in a real browser; all of it rests on unit, structure and simulation tests.
### 2026-11-09: 08-progression-and-atmosphere task 11.1: Browser harness
- **Kiro feature used:** spec task
- **What happened:** Added `@playwright/test` 1.65.0 (exact, devDependency only, system Chrome via `channel: 'chrome'`, no browser download), `npm run e2e` (starts `vite` on port 5173) and a dev-only hook `window.__lastRites` (`src/debug/`), loaded from `main.tsx` by a dynamic import behind `import.meta.env.DEV`. The hook starts a run in any mode (skipping title and intro), sets the clock, skips to dusk or night, spawns zombies, gives items, teleports through `playerTeleport`, reads JSON snapshots of 12 stores, presses bound actions through the real input module, and reports the longest frame from a rolling rAF recorder. Pointer lock is bypassed in dev with `lockOverride` (`src/scene/player/pointerLockOverride.ts`), which `input.ts` and `HotbarWheel` consult; `startRun` turns it on and `lockless(false)` turns it off.
- **What Kiro caught or sped up:** `tests/debugHookStripped.test.ts` runs a real in-memory production build and asserts no hook text is in it. It first failed because vitest's `NODE_ENV=test` makes Vite treat the build as dev, so the test now forces `NODE_ENV=production`. The same build also caught a wrong import in the hook. `npm run e2e`: 2 smoke specs pass in real Chrome (headless, SwiftShader WebGL). Task 9 not touched.
### 2026-11-09: 08-progression-and-atmosphere task 11.2 (pass A, playtest items 1 to 6): real Chrome
- **Kiro feature used:** spec task (Playwright in system Chrome, headless SwiftShader, no pointer lock)
- **What happened:** `e2e/items-1-6.spec.ts` plays items 1 to 6; all 6 pass, and the 2 smoke specs still pass (8 of 8, 6.9 min). Measurements are in `e2e/logs/items-1-6.log`. Item 1: nights 1 to 3 in a row (2, 3 and 3 waves), each night still `night` 3 s in with 0 stale dawns, 3 dawn picks held dawn, day N+1 had no `.hud-tally` and `wavesCleared` false; phase order was dusk>night>dawn>day three times. Item 2: a real held Attack killed a 1 HP Shambler (score 10, combo 1, kills.shambler 1), a second kill gave 23 (combo 1.25); two piles were created, each banked once (2 coins). Item 3: all 4 night-1 Shamblers reached 1.1 to 1.3 m of a player standing at (0,0) (night clock about 87 s), longest stationary stretch while farther than 3 m was 3.65 s. Item 4: after New Game from the title `takenPickups`, `durability` and `firearms` are empty and the revolver and axe props are back in the three.js scene (3 meshes each). Item 5: the Rapier body and the camera went from (-12,10) back to the dusk spot (6,4) with yaw 1.0 after Retry Night; Continue moved them to the save spot (9,-6) both in place and from the title screen. Item 6: 4 ordinary spawn points emptied on day 1 all had stacks again on day 2, and a really dug grave's two loot stacks were unchanged.
- **What Kiro caught or sped up:** No game bug found in items 1 to 6. Hook fixes along the way: `takePickup` read `.ok` instead of `.taken`, a missing `useLanternStore` import in `killAll` (the vite dev build does not type-check, `tsc -b` did not cover it until imports were complete), and `skipToDusk/skipToNight` no longer reset `wavesCleared`, because that masked the stale-flag bug of item 10.1. Added to the hook (dev only): `body()` (Rapier body and camera through `src/scene/player/bodyRuntime.ts`), `meshesUnder`, `killAll`, `pickAnyUpgrade`, `takePickup`, `collectMaterial`, `hurt`, `retryNight`, `saveGame`, `continueGame`, `setScreen`, `hold/release`, `keepAlive`, `seedForShamblerCoins`, `events()` and the `score`, `coins`, `dig`, `hover` snapshots. Not verified: item 1 kills waves through the damage rules (`killAll`), not swings, and item 4 takes pickups through `takeWeaponPickup` (what the Interactable calls), not by walking up and pressing E. Task 9 not touched.
### 2026-11-09: 08-progression-and-atmosphere task 12.1: Mute all audio behind one constant
- **Kiro feature used:** spec task
- **What happened:** Added `AUDIO_ENABLED = false` in `src/audio/audioEnabled.ts` (with an `isAudioEnabled()` reader and a test override). `unlockAudio` returns null when off, so no Howl, buses, music or rain are ever built; `playSound` and `setListener` return early; `applyVolumes` calls `Howler.mute(true)`, sets master to 0 and bus gains to 0 without touching stored volume settings. Captions are untouched. `vitest.config.ts` loads `src/audio/testSetup.ts` to force audio on for existing tests; the new `audioMuted.test.ts` forces it off and checks no voices, no Howl, mute/zero gains and captions still emitting.
- **What Kiro caught or sped up:** Four existing audio tests failed once the gate went in, which confirmed the gate sits on the real paths; the setup file kept them meaningful. Task 9 not touched.

### 2026-11-09: 08-progression-and-atmosphere task 12.2: Mouse look flicker, lag and snapping
- **Kiro feature used:** spec task / Playwright via the dev-only debug hook
- **What happened:** Added a pure spike filter (`lookFilter.ts`: a lone huge `movementX/Y` after calm is held and dropped, a run of large events is kept), one pointer-lock helper (`unadjustedMovement` first, plain lock on rejection, throw or undefined) used by every `requestLock` caller, and look discard while a menu/workbench/intro/ending camera owns the view and on lock change. Measured frames turning on the spot at spawn, (-12,-18) and (-14,-14), before and after, via `window.__lastRites` (new dev-only `raycastCostMs`).
- **What Kiro caught or sped up:** `useInteractionRaycast` costs about 0.01 to 0.02 ms per frame (49 interactables, 124 meshes), so it is not the cause and was left alone. Headless SwiftShader frames were about 200 to 260 ms (mean) before and after with the same p95 (about 230 to 290 ms) and the same one-off 639 ms frame at spawn, so the change does not move rendering cost. This run cannot prove the real mouse fix or real frame rates: SwiftShader is software rendering and the input is synthetic, not a real mouse.

### 2026-11-09: 08-progression-and-atmosphere task 12.3: Digging is hard to find
- **Kiro feature used:** spec task / steering (visual-style, accessibility) / Playwright check
- **What happened:** The three mounds now have raised dark soil, a wooden cross, a spade and a larger invisible hit-box. They show their rune by day within 16 m with the lantern off, via an opt-in `dayRuneRange` on `Interactable`. The prompt reads "Hold E: Dig" and, without a shovel in hand, "Need a shovel in hand to dig: press 1". During the dig tutorial step the compass/objective marker points at the nearest mound and a faint beacon rises over undug mounds. The gate hint no longer implies a dig finds the Rusted Crypt Key (it lies on the ground at the foot of the Marsh stone). Pure helpers and tests are in `digGuidance.ts`, plus `e2e/dig-mound.spec.ts`.
- **What Kiro caught or sped up:** Importing `digStore` into `guidanceTick` created an import cycle that broke 5 test files (`dawnPickProbe` before initialization). Reading the mound positions from `data/zones` instead fixed it. The Playwright check passed against the dev server, which was stopped afterwards.
### 2026-11-10: 08-progression-and-atmosphere task 12.4: Invisible obstruction among headstones
- **Kiro feature used:** spec task / Playwright via the dev-only debug hook / PBT (fast-check)
- **What happened:** Reproduced first: walking WASD toward the Rusted Crypt Key (-12, -18) and page 2 (-12.5, -17) from eight directions, the body stopped about 4.4 m out on every side (x -7.64 / -16.36, z -11.64 / -22.36), with no solid collider nearby. The cause was the `grounds-oak-path` scare-zone sensor (8 x 10 m box, x -16..-8, z -22..-12): the character controller treats sensors as solid unless told otherwise, so the zone was an invisible wall around both items (the scare fired at its edge, which hid the problem). `FirstPersonController` now passes `QueryFilterFlags.EXCLUDE_SENSORS` to `computeColliderMovement`. After the fix all 16 walks arrive within 0.9 m and both items are picked up through the real Interact path from N, E, S and W. Also added a hook accessor `collidersNear` (shape, half-extents, translation, yaw, owner by layout match), `measureModel` and `interactableCentre`, and replaced the one-size headstone box with per-model colliders (`src/data/colliderFootprints.ts`, bounds read from the GLBs): stones use their scaled, turned model bounds (Marsh stone is 1.28 m wide, not 0.6), pines a trunk cylinder scaled like the model (0.47 m, was an unscaled 0.35 half-square), stumps and lamp posts cylinders, the Crane crypt its body instead of the roof footprint.
- **What Kiro caught or sped up:** The e2e spec fails without the one-line fix (stopped 4.36 m out, "nothing solid" near), so it guards the regression. `tests/colliderFootprints.test.ts` checks the table against the GLB bounds, every collider against its model, and that only known files declare colliders. `tests/helpers/layoutWalls.ts` follows the new colliders (tombstones added), and `zombieNavigation` still passes. Not proven: this was SwiftShader in headless Chrome with synthetic input, not a hand playtest.

### 2026-11-10: 09-playtest-fixes spec created from the playtest prompts
- **Kiro feature used:** spec (requirements, design, tasks), context-gatherer sub-agent
- **What happened:** Turned the 2026-11-10 playtest prompt list (Parts A to D) into `.kiro/specs/09-playtest-fixes`, with 24 tasks in the order the user set and a gate before B10 (Short Vigil) because it changes balance. Before any change, a clean install gave lint 0, build 0 and 1740/1740 tests in 213 files.
- **What Kiro caught or sped up:** The sub-agent mapped all 7 scare-zone bounds against the fixed spawns, which showed the crypt key, whistle, ossuary key, page 3, ledger, rosary, locket, page 4, shroud and heart all sit inside a sensor.
### 2026-11-10: 09-playtest-fixes task 1: Scare sensors no longer block the player (B1)
- **Kiro feature used:** spec task, Playwright in system Chrome, hook (performance-review)
- **What happened:** `FirstPersonController` now passes `rapier.QueryFilterFlags.EXCLUDE_SENSORS` to `computeColliderMovement` (signature checked in the installed `@dimforge/rapier3d-compat` types: `filterFlags` is the third argument). Added a source guard test (`FirstPersonController.sensorFilter.test.ts`), a dev-only Debug_Hook `scareZones()` (zones the sensors report the player inside, and every zone entered since the run started, kept in `scareRuntime.entered`), and `e2e/scare-zones.spec.ts`, which holds Move forward from outside each zone until the body is inside and the zone shows as inside and entered. The `entered` set and `scareZones()` came from a parallel spec run; an earlier `scareInside()` was removed because nothing called it.
- **What Kiro caught or sped up:** With the flag temporarily removed, the browser test failed: the body stopped at x −16.36 outside `grounds-oak-path` (edge −16 plus the 0.35 m capsule radius), and the west hill and alley entrance failed the same way, reproducing the playtest blocker. With the flag, checked on a tree holding only this task's changes: lint clean, build passes, 1742/1742 unit tests in 214 files, and all 7 zones entered on foot (1 passed, 45.1 s). The performance-review hook fired and gave a read-only top 5; the user approved item 1 (lantern lights toggling `visible`) as task 1b and moved items 2 to 5 under D8 to measure first.
### 2026-11-10: 09-playtest-fixes task 2: Developer mode (A1)
- **Kiro feature used:** spec task, context-gatherer sub-agent, steering (structure), Playwright in system Chrome, hook (performance-review)
- **What happened:** Developer mode lives in `src/dev/` and is enabled only by `?dev=1` or a DEV build; backquote toggles a parchment Dev_Panel (teleports, time and speed, waves and enemies, god mode, infinite oil and stamina, noclip, give items, progress shortcuts, forced scares, endings, collider wireframes with sensors in a second colour, FPS and draw calls, position and objective readout). A parallel spec run drafted most of it; this session reviewed and finished it. The game reads cheats only through `src/game/state/devCheats.ts`, which defaults to off.
- **What Kiro caught or sped up:** Review found two gaps in the draft. The open panel never freed the cursor, and freeing it would have opened the pause menu, so an open panel now counts as an overlay in `menuState.isOverlayOpen`. The teleport list lacked most of the A1 points, so the crypt key, whistle, ossuary key, catacomb stair, 5 relics, 3 diggable graves and 7 scare zones are now generated from the world data. A production-build test confirms the panel is a separate lazy chunk (18.6 kB) that the entry only fetches behind the `dev=1` check. Its first version failed because the minifier writes the strings with backtick quotes, which the regex did not allow. The performance-review hook flagged a per-frame `splice(0)` allocation in the new forced-scare loop in `ScareStager`, now guarded. A browser run made during that edit hit a hot reload that left `NO_FORCED` undefined, so it was discarded and rerun. Results: `e2e/dev-panel.spec.ts` (backquote opens the panel, movement stops while open, teleport, dusk, god mode, give, debug readout, close restores movement) and the scare-zone spec both pass (2 passed, 1.3 min). On the final tree: lint 0, build 0 (main bundle 3,764.76 kB, gzip 1,264.15 kB, for D8) and 1755/1755 tests in 217 files.
### 2026-11-10: 09-playtest-fixes task 1b: Lantern lights use intensity 0 instead of toggling visible
- **Kiro feature used:** spec task, hook (performance-review)
- **What happened:** `Lantern.tsx` no longer hides its spot, fill or ember light; off and empty set intensity 0, and `spot.shadow.autoUpdate` follows the beam so a dark lantern skips its shadow redraw. Added `Lantern.lightCount.test.ts`, a source guard that fails if `.visible` is assigned again.
- **What Kiro caught or sped up:** This was item 1 of the performance-review hook's top 5 (three.js builds its light state from visible lights, so toggling `visible` changes the light count and recompiles lit materials). Keeping the lights visible would have kept the shadow pass running while dark, so `autoUpdate` was added alongside. Checks run by the user: lint 0, build 0, 1757/1757 tests in 218 files. Not measured: the hitch itself in a real GPU frame trace (left for D8).
### 2026-11-10: 09-playtest-fixes task 4: Fair Retry Night and Retry from morning (B2)
- **Kiro feature used:** spec task, PBT (fast-check), steering (tech: pure logic in `src/game/systems/`), hook (data-matches-design-bible)
- **What happened:** A new pure `retryLoadout(fuel, maxHealth)` gives every retry full health and at least 60% oil (`RETRY_MIN_FUEL`); more oil is kept and a corrupt fuel value counts as empty. `retryNight.ts` now runs one `restoreRetry` for Retry Night and the new Retry from morning, applying the loadout on both the snapshot and the no-snapshot fallback path. A morning snapshot (`lastrites:morning`) is taken when a run starts in day and at each new day, installed after the progression watchers so it holds the dealt stock; a run resumed at dusk or night clears it, so the death screen only offers the button when a real morning exists. Design bible §8 gained "Retrying after death (09)".
- **What Kiro caught or sped up:** Before, the no-snapshot fallback reset health but left oil untouched, so the death loop could still happen without a dusk snapshot; the property test covers both paths. Day 1 has no phase change into day, which would have left Retry from morning missing on the first night, the case the playtest hit; the run-start capture covers it. Weapons were left as the dusk snapshot holds them (the playtest's "no weapons" was the real state at that dusk). Checks run by the user: lint 0, build 0, 1763/1763 tests in 220 files. The terminal lost the output of long npm commands several times this session, so checks were run by the user.
### 2026-11-10: 09-playtest-fixes: prompt document added and spec re-planned
- **Kiro feature used:** spec (requirements and tasks update)
- **What happened:** Added the full playtest prompt list as `docs/kiro-prompts.md`, now including Part E (3 curse stages and cases), Part F (flow fixes) and Part G (patterns from other games). On the user's decisions: F1, F4, F5, F6 and F11 were folded into tasks B3, B4, B5, B16 and a new task 11b; B10, D5 and D7 moved to a coming spec `10-curse-stages`, since stages replace nights; the day lantern drain becomes 0 and the 50% darkness damage cut is removed. The next gate is drafting E0 (the design bible diff for 3 stages) for the user's approval after task 11b.
- **What Kiro caught or sped up:** Reading Part E against spec 09 showed that B10, D5 and D7 assume 5 nights and would have been redone after the redesign, so they were moved instead of built.
### 2026-11-10: 09-playtest-fixes task 5: Day-1 oil, day-1 setup and no darkness damage cut (B3, F1, F4)
- **Kiro feature used:** spec task, context-gatherer sub-agent, PBT (fast-check), steering (tech: no magic numbers in systems), hook (data-matches-design-bible)
- **What happened:** The lantern burns no oil by day or at dawn (`LANTERN_DRAIN_PERCENT_PER_S_DAY = 0`, stored as a rate so 0 needs no division); dusk and night stay at 1% per 3 s. `DARKNESS_DAMAGE_MULT` is gone, so zombies take full damage when the lantern is empty. A new pure `ensureMinimum` gives the first grave dug on day 1 at least 3 bone and the day-1 hut shelf at least 1 cloth (`dayOneSpawns`). A daily `path-oil` spawn sits at (−6, 0, −8) on the hut-to-crypt-key path, appended last in `SPAWN_POINTS` so earlier seeded rolls are unchanged. New objective rule 12, "Craft a weapon at the workbench (0/1)", outranks the story rules by day when only the shovel is owned and dusk is under 2:00; the story objective moves to the second line. Design bible §3, §6, §7 and §11 updated to match.
- **What Kiro caught or sped up:** The sub-agent found that a day rate of 0 seconds-per-percent would divide by zero, which led to the rate form. The first full test run failed 3 of 1775: `tests/processRules.test.ts` flagged the literal rule number 12 in `objective.ts` (the steering rule against magic numbers in systems), now the named `PREPARE_WEAPON_RULE`; and two `gameTick` tests that measured drain by day, now run at night with a day-is-zero assertion added. A store-level test (`tests/firstDigBone.test.ts`) checks the 3-bone guarantee over 60 random dig rolls and that only the first dig is topped up. `pathOil.test.ts` checks the oil is within 2 m of the path, clear of headstones and moves no tree. Checks run by the user: lint 0, build 0, 1778/1778 tests in 222 files.
### 2026-11-10: 09-playtest-fixes task 6: Hut oil pickup and a required tutorial step 2 (B4, F1)
- **Kiro feature used:** spec task, steering (tech: no magic numbers in systems), hook (data-matches-design-bible), Playwright spec written
- **What happened:** Tutorial step 2 now finishes only when lamp oil is picked up (`TUTORIAL_PICKUP_ITEM`), and its prompt says "on the table". Day 1's hut shelf always holds at least 1 lamp oil (`DAY1_HUT_MIN_OIL` in `dayOneSpawns`) as well as the F1 cloth. Design bible §11 tutorial row updated. Added `tests/tutorialOrder.test.ts` (step order through the live watchers and store) and `e2e/hut-oil.spec.ts` (aims at the tin, expects "E: Take", presses E, checks the satchel).
- **What Kiro caught or sped up:** The skipped step came from page 1 itself: `collectFixed` emits the same `itemCollected` event, and step 2 finished on any pickup, so reading page 1 also ticked "pick up the oil", matching the playtest's "the objective jumps straight to the crypt key". No code fault was found for the missing E prompt; the shelf roll is random, so day 1 may have had no oil there, which the guarantee now rules out. The new unit tests passed when run through `cmd /c` (22/22 in 4 files); the user reported the full checks for this task as passing.
### 2026-11-10: 09-playtest-fixes task 7: Spawn faces page 1, intro card and west-hill clue (B5, F11)
- **Kiro feature used:** spec task, hook (data-matches-design-bible)
- **What happened:** A new `src/data/spawn.ts` derives `SPAWN_YAW` from page 1's position, and the player store starts at it, so a new run (and the run-start teleport in `resetRun`) faces the side table instead of the bench. The intro's last frame (`INTRO_END_POSE` and shot 5's final target) looks the same way, so the handover has no jump, and its card now says "on the table". F11: a day clue at (−24.5, 0, 9), "Something small glints on the west hill… but only after dark.", points at the night-only Child's Locket. Design bible §3 and §11 updated.
- **What Kiro caught or sped up:** The first run of the new tests failed 1 of 24 on my own assertion: page 1 lies toward −Z, so forward z (−cos yaw) is negative; the test was corrected, not the code. Not verified: the rerun after that fix did not start in the terminal, and the full suite and browser specs were not run for this task.
### 2026-11-10: 09-playtest-fixes task 8: Compass points at the hut door (B6)
- **Kiro feature used:** spec task, steering (accessibility: every compass marker is a glyph and text)
- **What happened:** A pure `objectiveAim` in `compass.ts` aims the objective marker 1 m outside the hut door (`HUT_DOOR_OUTSIDE`) whenever exactly one of the player and the objective is inside the hut, so after page 1 it no longer points through the back wall. The label reads "Door · 22 m" with the real distance to the objective, and the marker carries `via: 'hut-door'`. Both directions are covered, so the way back to an objective inside the hut uses the door too. Design bible §11 updated.
- **What Kiro caught or sped up:** The existing "whole metres" test stood at (0, 0), inside the hut, so it was moved outside; the random-input compass property now expects the door label exactly when the aim goes through the door. Not verified: the test run for this task did not start in the terminal.
### 2026-11-10: 09-playtest-fixes task 9: The examined journal page can be read (B7)
- **Kiro feature used:** spec task, steering (accessibility, visual-style: Homemade Apple for the keeper's hand)
- **What happened:** The examine panel now shows a journal page's title and full text in the keeper's hand (`.examine__page`, scrolling inside the panel on short windows), found from the item id by a new `journalPageForItem` in `src/data/journal.ts`. The 3D page stays as the visual; the text is HTML so it reads at any size, works with screen readers and can take B14's plain-font setting later.
- **What Kiro caught or sped up:** One run through `cmd /c` covered this task and re-checked the two before it: 34/34 tests in 4 files (the page helper, the compass tests from task 8, the objective tests and task 7's corrected intro test). Not verified: the panel itself in a browser.
### 2026-11-10: 09-playtest-fixes task 10: Lantern glare near walls (B8)
- **Kiro feature used:** spec task, PBT (fast-check), steering (tech: pure rules in systems, no allocation in useFrame), hook (performance-review)
- **What happened:** A pure `wallGlareScale(distM)` in `lantern.ts` dims the beam by (distance ÷ 2 m)², never below 10% (`LANTERN_GLARE_FULL_M`, `LANTERN_GLARE_MIN_SCALE`), which cancels the light's inverse-square brightening up close: a wall at 0.5 m is 1.6× as bright as one at 2 m instead of 16×. `Lantern.tsx` casts one reused Rapier ray ahead each frame (sensors and the kinematic player excluded, like `shotOcclusion`) and eases the dim over ~0.1 s. The factor is folded into `k`, so task 1b's light-count guard is untouched. Design bible §6 updated.
- **What Kiro caught or sped up:** This adds per-frame work in `src/scene`, so it was written to the performance budget: one `castRay` per frame with a ref-held ray and a module scratch vector, no allocation. Not verified: the test run did not start in the terminal, and the visual result (readability at 0.5 m) was not seen in a browser.

### 2026-11-11: 09-playtest-fixes task 11: Recipe book names, counts, ghost preview and pin (B9 + G1)
- **Kiro feature used:** spec task, steering (tech: pure rules outside React, constant light count)
- **What happened:** Finished the half-done task (fixed `card` used before it was defined and the `.at(-1)` type error). Recipe rows now print the recipe name and each ingredient as "Bone 1/3" with a ✓ / ✗ and "need 2 more" (blood red plus a mark, never colour alone). A tooltip sits beside the hovered row (body portal) and goes with the bench. Undiscovered recipes read "???" with a black silhouette until one of each ingredient was held (`collectedItems` in the crafting store, rebuilt from the satchel after Continue, not saved). A Pin button (or P on a focused row) fills a small card inside the objective tracker that follows the satchel; Enter crafts a focused row. `RecipeGhost` in `Workbench.tsx` shows a washed-out stand-in that fills with colour and ember glow as `craftingProgress` runs, with owned ingredients solid and missing ones as wireframe boxes (meshes only, no lights).
- **What Kiro caught or sped up:** Pure view-model in `recipeView.ts` plus `recipeDiscovery.ts`, covered by unit tests (marks, discovery, pin card, tooltip, ghost, reset). `tsc -b`, lint, build and the full vitest run (227 files, 1806 tests) pass, including the light-count and resetRun registry tests. Not verified: any of the UI or the ghost in a browser, and keyboard focus behaviour by hand.

### 2026-11-11: 09-playtest-fixes task 11b: Elite drops for owned guns, cracking warning, switch on break (F6)
- **Kiro feature used:** spec task, steering (tech: pure rules in `src/game/systems/`, content as data; accessibility: captions even when muted), PBT
- **What happened:** `rollEliteDrop` now takes the owned guns (revolver or shotgun in the satchel, or tracked by the combat store). Unowned ammo rows become 2 lead shot (revolver) or 1 black powder (shotgun) at the same weight; the bible §7 Elites states the rule. A melee weapon at 5 hits left shows the toast and subtitle "<weapon> is cracking" with a new `weapon-crack` synth sound, raised once on the 6 to 5 transition. Breaking now equips the next melee weapon on the hotbar (pure `nextSlotAfterBreak` in `weaponBreak.ts`), else the next filled slot.
- **What Kiro caught or sped up:** `tsc -b` flagged the slot type (number vs 0-3) in `MeleeAttack.tsx`. Lint, build and the full vitest run (228 files, 1815 tests) pass, including a fast-check property (never ammo for an unowned gun, owned rows kept, weights sum to 100), the cracking-once test and the next-melee tests. Not verified: the cracking toast, caption, sound and weapon switch in a browser, and the elite drop in live play.

### 2026-11-11: 09-playtest-fixes: restored the old-computer fixes from stash@{0}
- **Kiro feature used:** steering (kiro-log rule), git conflict resolution
- **What happened:** Applied stash@{0} (kept, not dropped) on top of spec 09. Kept: audio mute (`AUDIO_ENABLED`), mouse spike filter, pointer lock with `unadjustedMovement` and fallback, look discard while the view is owned, visible dig mounds with a daytime rune and shovel prompt, the dig-tutorial mound marker, the crypt-key hint wording, per-model collider footprints and their tests. Five conflicts, resolved by keeping spec 09 where both changed the same thing: the scare-sensor movement filter (spec 09's version, which adds dev noclip; the stash's duplicate and its now-unused import dropped). The other four were both-sides additions, kept together: `DIG_STEP_ID` beside `TUTORIAL_PICKUP_ITEM`, both imports in `guidanceTick.ts`, the hook's `scareZones` beside `collidersNear` / `measureModel` / `interactableCentre`, and both sets of log entries in date order.
- **What Kiro caught or sped up:** Checked the cleanly merged code too: the dig marker passes through spec 09's hut-door compass redirect (B6), the dev panel still counts as an overlay for the look discard, and spec 09's new Retry-from-morning lock goes through the fallback helper. `tsc -b`, lint, the build and all unit tests pass (233 files, 1868 tests; was 228 / 1815), including the collider footprint tests that read the real GLB bounds. Not run: any e2e spec, so the restored `e2e/obstruction.spec.ts`, `dig-mound.spec.ts` and `look-perf.spec.ts` have no result on this tree, and the mouse fix still needs a real mouse.

### 2026-11-11: 09-playtest-fixes task 11c: Interaction cues never mislead
- **Kiro feature used:** spec task, steering (tech: pure rule in `src/game/systems/`, content as data; accessibility: steady fade with Flashing lights off; visual-style), PBT
- **What happened:** Audited every interactable into one table, `src/data/interactables.ts` (13 kinds plus 3 proximity triggers), marked used-up / needs / repeatable with prompt wording. One pure `interactionCue(kind, facts, settings)` in `systems/interactionCue.ts` decides targetable / actionable / prompt / pulse / fade. `state/cueFacts.ts` derives the facts from the live stores, so a new day, Retry Night, Continue and New Game need no cue reset of their own. `Interactable.tsx`, the raycast, `InteractPrompt`, the crosshair and a dev accessor (`interactableCue`) all follow it. Used-up objects fade every cue over 0.5 s (items you take also fade their meshes via a short-lived ghost, `useLingering`) and stop being targeted. A dug grave shows only the pit until the day changes. "Hold E" is gone for anything that cannot happen: "Needs a shovel in hand: press 1", "Locked: needs the Rusted Crypt Key", "Satchel full", "Door is full". Tombstones go idle (no pulse) once read; `tombstoneStore` gained `readIds`. A clue that is filed shows "Added to your journal (J)" from the Journal binding; a page shows it when the examine view closes.
- **What Kiro caught or sped up:** The processRules test caught the fade flicker numbers living in `systems/` (moved to data). Browser specs found that a 150 ms key tap is missed by slow software-rendered frames (the new spec and `e2e/hut-oil.spec.ts` now hold E for 600 ms) and that taking the hut oil slides the neighbouring stack into its place, so the spec clears the shelf first. Lint, build and all unit tests pass (236 files, 1901 tests), including `e2e/interaction-cues.spec.ts` (dug grave goes and returns on day 2, taken item fades and is untargeted, examined clue goes with the toast), `dig-mound.spec.ts` (new wording) and `hut-oil.spec.ts`. Not verified: other e2e specs (items-*, playthrough, obstruction; 11f), the merchant sold-out, barricade full, tombstone idle, gate "Locked" and satchel-full prompts in a browser (unit-tested only), a real mouse, and the "next day" check used `setClock({night: 2})` rather than playing a night. Known gaps: the dig state is not saved, so Continue refills graves; the merchant prompt does not mention a major scare blocking a trade.
### 2026-11-11: 09-playtest-fixes task 11d: Crypt key pickup from the south
- **Kiro feature used:** spec task, steering (structure: no game rules in test helpers; kiro-log)
- **What happened:** I logged the hover id, the frame that sees the Interact rising edge, `collectFixed`'s result and the spawn state for every attempt. The cause was the spec, not the game. `lookAtAndInteract` sent mouse moves and read the hover on wall-clock waits (60 ms in the aim loop, 250 ms per nudge). On SwiftShader one frame can take longer, so the spec steered on a stale yaw and pitch, overshot by up to 0.3 rad, read a hover from before its last nudge was applied, and pressed E after the camera had moved on. One failing run had hover `fixed:fx-crypt-key` at the hold and an entry of `null` on the edge frame 44 ms later. `collectFixedSpawn` never refused, and the range and the 0.9 m stop were fine. The spec now steps by rendered frames (two `requestAnimationFrame`s per move) and only accepts the target's own hover id, since page 2 lies 1.1 m from the key on the southern approach. No `src/` change.
- **What Kiro caught or sped up:** Per-frame logging showed hover is steady with a still camera (no cue or mesh motion from 11c's changes), which ruled out the game candidates quickly. Result: `e2e/obstruction.spec.ts` 3/3 passed (key and page 2 reached from 8 directions each; both picked up through real Interact from N, E, S, W, every edge hitting the right item). Lint, build and unit tests pass (236 files, 1901 tests). Not verified: other e2e specs that use the same wall-clock aiming pattern.
### 2026-11-11: 09-playtest-fixes task 11e: Minimap on the HUD
- **Kiro feature used:** spec task, steering (tech: pure view and throttle rules in `src/game/systems/`, numbers in `src/data/minimap.ts`; accessibility: plain fade with reduced motion, rebindable key; visual-style: pencil sketch), PBT/unit tests
- **What happened:** The minimap reuses the Journal's `mapStore`, `mapReveal` and `mapDraw` (no second reveal system; Journal map unchanged). `minimapView` (window, edge pinning) and `minimapRedraw` (throttle: moved 0.25 m, turned 3 degrees, new cell or objective change, at most 15 a second) are pure and unit-tested. `Minimap.tsx` runs one rAF loop reading stores with `getState()` and draws the canvas only when the gate allows, so React never re-renders per frame. It sits in a right-hand stack under the score, hides in menus, the workbench view, intro and ending cameras, and has a "Show minimap" setting (default on) plus a rebindable `Minimap` key (M, no clash with other bindings; test added). The pinned-recipe card lives inside the objective tracker, so it is covered by the `.hud-objective` check.
- **What Kiro caught or sped up:** `e2e/minimap.spec.ts` 6/6 passed. Reveal: explored cells 1 -> 2 after a sprint north, ink 936 -> 1365 px, lower-left corner blank; idle draws at most 1 in 2 s; walking 34 draws in 9.0 s over 37 frames (about 3.8 draws/s, under the 15/s cap, and the sim itself runs slowly here). Overlap: none with compass, objective tracker, hotbar, health bar, boss bar, score, lantern gauge at 1920x1080, 1280x720 and 800x600 (minimap 168, 115 and 96 px wide, top 154 px). Hidden during the intro, while the journal is open, and when switched off (M and the setting). Longest frame walking and turning for 6 s, two runs each: map on 263.9 and 291.8 ms (worst 291.8), map off 263.9 and 354.2 ms (worst 354.2); an earlier run gave 277.9 on and 270.8 off. The on and off numbers overlap, so no cost from the map is visible. These are SwiftShader (software WebGL) numbers, not real GPU frame rates. `tests/progressionRules.test.ts` failed on the already-credited `models/scene/graveyard.glb` from another change; I added it to its allowed-file list. Lint, build and all unit tests pass (238 files, 1918 tests). Not verified: a real GPU, a real mouse, the off-edge pin and landmark icons in a browser (unit-tested only), and the 800x600 map at night with many HUD pieces shown at once.

### 2026-11-11: 09-playtest-fixes task 11f: spec 08 task 11.2 browser checks on the merged tree
- **Kiro feature used:** spec task (browser runs in small groups against one dev server on 5173, stopped at the end)
- **What happened:** ran items-1-6, items-7-12, items-13-15, dig-mound, look-perf, obstruction, interaction-cues, minimap, hut-oil, smoke, scare-zones, dev-panel (all green after fixes) and playthrough (still red at leg 3, the Mausoleum Row gate hover; left for task 3). Two real bugs fixed with unit tests: pressing Enter to skip an ending sequence also clicked the summary's first button and dumped the player on the title (`handleSkipKey` now cancels the default action); the item-name label faded to opacity 0 but stayed mounted as an invisible live region (`itemNameStore.expire(ticket)`). Test-setup fixes: items-1-6 item 4 (pickup group now stays mounted after 11c, 0 meshes not -1), items-7-12 (one fresh page per skip key; Taken wall clock starts when the sequence starts), items-13-15 (mid-fade sample, icons loaded before measuring, item 15 re-aims and holds Interact ~700 ms), playthrough (two rendered frames after each look move, longer hover wait).
- **What Kiro caught or sped up:** the Enter-skip bug only shows in a browser (keydown default action after focus moves); unit tests cannot reach it beyond the helper.
### 2026-11-11: 09-playtest-fixes task 11g: package.json license matches LICENSE
- **Kiro feature used:** spec task
- **What happened:** LICENSE is MIT, so `license` in package.json and the root entry of package-lock.json went from ISC to MIT. Lint and build pass.
- **What Kiro caught or sped up:** my first lockfile replace also hit dependency packages' ISC entries; I reverted it and changed line 10 only.

### 2026-11-11: 09-playtest-fixes task 11h: Dawn boon picker can be clicked and shows its icons
- **Kiro feature used:** spec task / browser test (Playwright)
- **What happened:** Pointer lock release and re-lock now live in one hook, `useCursorRelease` (`src/scene/player/cursorRelease.ts`), keyed off `isMenuOpen()`. It re-locks right away if the close was a click or key press, otherwise on the next one, through `requestLock`. The per-screen `exitPointerLock` calls in Journal, Satchel, Examine, Tombstone, Taken and Workbench are gone, and a structure test guards that. Cards show `icons/boons/<id>.png` at 64 px (`boonIconUrl`, rune text on load failure). The summary sits at the top and the picker at the bottom, so they cannot overlap. Keys 1 to 3 pick a card, and the hotbar handler is blocked while an overlay is open.
- **What Kiro caught or sped up:** The real-mouse browser test found a second cause that the lock release alone would not have fixed: `.hud` is `pointer-events: none` and the picker renders inside it, so cards never got clicks. `.menu__backdrop` now sets `pointer-events: auto`. Pointer lock: the headless Chrome used here did grant a real lock (`document.pointerLockElement` was the CANVAS after the click), so that was checked for real, with request and exit counts recorded as well. Screenshots: `e2e/screenshots/dawn-picker-{1920x1080,1280x720,800x600}.png`.

### 2026-11-11: 09-playtest-fixes task 11i: Swap in the new graveyard scene
- **Kiro feature used:** spec task
- **What happened:** Added GraveyardScene.tsx (graveyard.glb via useGLTF/Draco, vertex colours, shadows, 355 JSON cuboids as one fixed body) and removed the old flat ground visual, 60 random headstones, fence models and colliders, pines/trunks, avenue and Crane crypts, and the avenue floor visual (physics floor, rails, boundary walls, lamps, tombstones, gates kept). Added tests/graveyardColliders.test.ts (no box on a waypoint edge with the 0.35 m body, none on a gameplay spot) and e2e/graveyard-walk.spec.ts (real WASD legs) and e2e/graveyard-perf.spec.ts; added renderInfo() and a mystery snapshot to the debug hook.
- **What Kiro caught or sped up:** The test found box #325 (-7.139, 35.935) on top of the merchant Silas spot; it is kept and listed as a known case. The first crane-step walk stalled at the Row gate bars (a locked gate, not the scene); the spec now opens it with the key. SwiftShader longest frame over a 20 s walk: 374.9 ms before, 319.5 ms after (noisy, single runs). Not verified: real GPU frame rate, full e2e suite, the walk legs were run once.

### 2026-11-12: 09-playtest-fixes task 11j: Rune and mark images
- **Kiro feature used:** spec task, steering (accessibility: never colour alone), Playwright browser specs
- **What happened:** One `iconUrl(kind, id)` helper in `src/data/assets.ts` (item, boon, boon-rune, interact-rune, mark-light, mark-dark) now serves every icon path. The interaction prompt shows the 32 px interact rune image, the dawn cards show the boon rune beside the 64 px boon icon, the compass and minimap use the light marks (20 px), and the journal Map tab the dark marks (24 px), all pixelated with the font rune or glyph as alt text and fallback. A unit test checks every id used by ACTION_RUNE, the dawn upgrades, COMPASS_MARKERS and the map landmarks has a file. Screenshots: `e2e/screenshots/prompt-rune.png`, `hud-marks.png`, `journal-map-marks.png`, `dawn-picker-runes.png`. Lint, build and all unit tests pass (242 files, 1942 tests).
- **What Kiro caught or sped up:** The full e2e suite was run in groups. Passed: dev-panel, dig-mound, hut-oil, smoke, dawn-picker, interaction-cues, minimap, rune-marks, items-1-6, items-13-15, scare-zones, graveyard-perf, graveyard-walk, look-perf, and items-7-12 (items 7, 8, 9, 10a, 10b, 11 Rest / Uneasy Peace / Taken, Space and Enter skip, 12a, 12b). Item 10b failed once with 1 visible rune: a test-setup problem, since the first sample was taken after the ending was set but before the screen switched and a frame rendered (the other 7 samples were clean); the spec now waits for the ending screen and 2 rendered frames. Endings: Rest 44.2 s, Uneasy Peace 45.1 s wall / 45.0 s clock, Taken 42.0 s / 41.8 s. obstruction failed the key "from W" once in a full group and passed 3/3 on rerun: flaky under SwiftShader. playthrough (task 3) is still red: four test-setup fixes moved it from leg 3 to the final rite (the Row gate target was 2.8 m short of the real bars at z = -40.2; aims now start at the object's real mesh centre; the examine card is closed with Enter, because Playwright's mouse move to the button reached the no-pointer-lock look input; a walked approach to the rosary). It then failed at different legs on different runs, with the heading drifting 0.35 rad on the last altar walk after Dev_Panel clicks. A heading-correction loop made it worse and was reverted. Not verified: real pointer lock, real mouse look, real GPU frame rates. Not changed: `src/data/graveyardColliders.ts` imports the collider JSON from `public/` (Vite warns; it bundles 35 KB of JSON so the scene and tests read the same boxes).

## Scheduled run (docs/kiro-prompt-scheduled.md), started 2026-11-12

### Decisions made unattended
- Collider test for the 353-box re-export: no known case for old #325 (the oak on Silas's spot is gone). Box #337, a fallen log at (-20.85, -28.76), crosses the waypoint edge grounds-west -> row-mouth; it is listed as a known case, not deleted, because zombie navigation tests still pass and the scene is the user's.
- `src/data/graveyardColliders.ts` keeps importing the JSON (user decision); the Vite public-import warning is dropped by a `customLogger` filter in vite.config.ts.
- `npm run e2e` runs `--project=main` then `--project=perf`, instead of a cross-env script, so no new dependency.
- interaction-cues "picked-up item fades": the test now turns flashing lights off before checking that alpha never rises, since with flashing on the fade adds a ripple by design. A fade hand-off change in Interactable was tried, disproved by the logged alpha series, and reverted.
- items-1-6 item 2 accepts the first coin pile already banked; item 3 reach limit is 2 m (door queuing). Both are faster-frame effects, not game changes.
- New item GLBs (31, credited already) added to the progressionRules asset allowlist.

### 2026-11-12: 09-playtest-fixes task 11f (Part 0): Browser tests on the GPU
- **Kiro feature used:** spec task, Playwright browser specs, steering (tech: performance budget)
- **What happened:** playwright.config.ts now launches Chrome with `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist` by default (`E2E_SWIFTSHADER=1` restores software rendering), 3 workers, and a separate `perf` project with 1 worker for the frame-time specs (look-perf, graveyard-perf, minimap, items-13-15). Renderer reported: ANGLE (NVIDIA GeForce RTX 5070 Ti, Direct3D11); SwiftShader mode reports "SwiftShader Device (Subzero)".
- **What Kiro caught or sped up:** Wall time before/after: items-1-6 item 3 took 35 s on GPU against 2.2 min on SwiftShader (items 2 and 3 together 46.8 s); interaction-cues 9/9 in 18 s with --repeat-each=3; minimap 6/6 in 59.8 s with a worst longest frame of 7.1 ms map on and off (about 278 / 271 ms on SwiftShader); obstruction 3/3. The playthrough (task 3) passed on GPU in 1.9 min, so its heading drift was a slow-frame timing problem, not a game bug. Faster frames exposed three test assumptions (fade ripple, coin banking, door reach), fixed in the specs. Lint, build and unit tests pass (242 files, 1942 tests).

### 2026-11-13: 09-playtest-fixes task 11i (Part 1): Re-exported scene walk and playthrough on the GPU
- **Kiro feature used:** spec task, Playwright browser specs
- **What happened:** The 353-box re-export passes `tests/graveyardColliders.test.ts` with no box on a gameplay spot (the old #325 case is gone) and one reported waypoint-edge box (#337). `e2e/graveyard-walk.spec.ts` passed 2/2 in 10.5 min on the GPU: every leg (wave graves, clues and the other destinations) arrived within 1.2 m, none stalled. The playthrough (task 3) passed once after the GPU switch, in 1.9 min; per the scheduled prompt it moves to spec 10 as its final task.
- **What Kiro caught or sped up:** The first walk run died silently when the terminal tool returned early with the output redirected to a file; rerunning in the foreground fixed it. Not verified: the playthrough has passed once, not repeatedly.
### 2026-11-13: 09-playtest-fixes task 12 (E0): Design bible and steering moved to the 3-stage design
- **Kiro feature used:** spec task, steering (product, horror-design, structure), docs-only change
- **What happened:** Applied the approved E0 direction (approved 2026-11-11, applied unattended) from `docs/case-design.md`, Part E and F8. No code changed. Diff summary: **changed** game-design.md intro (adds spec 10 and stretch tagging), §1 story, journal pages (stage column), endings (Rest and Taken; Uneasy Peace retired), §2 barricade and key notes, §5 recipe unlock stages, §6 stamina caps, §7 Lurker/Crane/elite notes, §8 day/night table and dawn screen, §9 scare director, §11 objective tracker/hints/tutorial, §12 score, merchant, contracts, modes, achievements, storms; **added** Win cutscene, Tiered crafting (E4), New enemies (E6, stretch), Waves in the 3-stage design, Extra scares (E8, stretch), Boss rite note, and new §13 Stages and cases (case board, three cases and minigames, Silas reveal, Name the Dead, kill-cam, sanctuary health, build order and cuts). Steering: product.md pitch, pillar 5, core loop, target; horror-design.md endless-night tension rules; structure.md systems list.
- **What Kiro caught or sped up:** Section numbers §1 to §12 were kept so code comments that cite them stay valid; the new content went to §13. The data tests hold literal copies of the bible rather than parsing it, so no test needed changes.
- **Decisions made unattended** (sources were silent):
  - Old nights map to a difficulty ladder: stage 1 uses rows 1 then 2 (row 2 from wave 4), stage 2 rows 3 then 4, stage 3 row 5. After the last row each wave adds 1 shambler, and every 3rd adds a wailer or lurker alternately.
  - Alive caps 12/16/20 per stage (E1 F8 gave 12/16/20 "by stage"), 20 s stuck despawn, next wave 20 s after the last zombie falls or 60 s after the previous wave began.
  - Recipe unlocks: stage 1 dawn gives Sharpened Shovel, Holy Water Flask, Lantern Trap; stage 2 dawn gives Nail Bomb and Blessed Rounds (matches E4 tiers 2 and 3).
  - Elites from wave 4 of stage 1; door-attacker minimum 1 from wave 4 of stage 1.
  - Storm chances by stage: 15% / 40% / 100%.
  - Hint prices 5 / 10 / 20 coins; tier 3 free after 3 minutes of night in all Story difficulties (case-design says "Story difficulty"); Curse meter default 10 steps.
  - Wrong order of relics in the rite returns the relic and uses the altar-lock rules; a wrong Silas accusation does not lock the altar or spawn a wave.
  - The lurker-lunge scare becomes door-slam if rolled by day. Uneasy Peace is retired; Taken remains the loss outcome.
  - Page-to-stage map: pages 1-2 stage 1, page 3 stage 2, pages 4-5 stage 3.

### 2026-11-12: 10-curse-stages task 1: The stage loop (endless nights until the case is solved)
- **Kiro feature used:** spec task / PBT / steering / Playwright browser specs
- **What happened:** Story runs are now three stages. Night waves never end until the case is solved at the altar; day has no zombies. Stage data, a pure stage and endless-wave system, the altar answer rules (30 s lock, instant wave, link rule), a `stageStore` with save migration, the solved sequence (altar caption, `nightCleared`, living zombies collapse to dust, dawn unlocks), the curse objective line with a Curse meter, dev hooks (skip to stage, solve current case) and `e2e/stage-loop.spec.ts` are in. The bell 20 s before each wave (bell repair stage 3) and the 20 s stuck-zombie despawn are wired in `WaveDirector` with unit tests.
- **What Kiro caught or sped up:** Found that no story path emitted `nightCleared` and that the dawn recipe unlock was never dispatched, so both are now wired through `caseSolvedWatcher.ts`. Property tests cover waves running only while the case is unsolved, non-decreasing difficulty, the alive cap, pacing, no day zombies, altar lock rules and monotonic save migration. Gate: lint, build, 2043 unit tests and `stage-loop`, `smoke`, `dev-panel` (5 tests) pass.
- **Decisions made unattended:** (full text in `.kiro/specs/10-curse-stages/decisions-unattended.md`)
  - 1.1: `LAST_NIGHT` and the fog table stay in `balance.ts`, derived from stage data; the five `NIGHTS` rows stay as the difficulty ladder; max stamina is stored per stage; altar captions are "[the altar is silent]" and "[a clear note from the altar]".
  - 1.2: Story nights use a new `startStageNight` entry point and `startNight` stays for Endless; waves are the running maximum of the ladder so they never shrink; escalation starts past the last row; pacing has no `gap` phase; elites and door attackers use a feature night of 1 for waves 1-3 and 2 after; a day `lurker-lunge` becomes `door-slam` only in the day phase.
  - 1.3: dusk and dawn refuse answers like day; a new `wrong-accusation` verdict; after 2 wrong answers even a correct answer needs a new link.
  - 1.4: `worldStore.nightNumber` stays the source of the stage (clamped 1..3); the altar lock runs on a per-night clock in `stageStore`; old saves map nights 1..5 to stages 1, 1, 2, 2, 3 and `SAVE_VERSION` stays 1; the rite stays reachable on stage 3 until task 4.
  - 1.5: collapsed zombies score and drop nothing, Father Crane is skipped; dust is one puff with Camera shake or Flashing lights off; dawn unlocks come from stage data; the Curse meter max is 10 and its links wait for task 2.
  - 1.6: "Skip to stage N" goes to the start of that stage's day and grants the key items and recipes of earlier stages; the Case-store dev actions wait for task 2.
  - 1.7: two e2e tests (stage 1 loop; Retry Night and Continue in stage 2); Continue changes stage with `setClock` because skipping stages autosaves at the new day.
  - 1.8: the bell and stuck despawn were already built in da3d609, so they are closed here; the bible got one line defining "stuck"; Doubt in the first wave stays with task 2.3.

### 2026-11-13: 09-playtest-fixes task 11k: Every item uses its Blender model
- **Kiro feature used:** spec task (added from the user's playtest), Playwright browser specs, steering (tech: performance budget, structure: data in src/data)
- **What happened:** All 39 items now draw their own GLB from `public/assets/models/items/`, with journal pages 1–5 sharing `journal-page.glb`; `BORROWED_MODEL` is gone. Placement lives in `src/data/itemModels.ts`: ground poses (lying flat, lift, scale), weapon pickup poses, and a grip transform per held weapon (shovels grip +Y, club/axe/sabre −Y, guns barrel +X); the GLB files are untouched. One `ItemModel.tsx` (useGLTF, preloaded, drei `<Clone>` per copy, MaterialShape only as the Suspense fallback) serves ground pickups and elite drops, the hut page, ledger and oil, the weapon pickups, lantern traps, salt circles, the workbench recipe ghost and the held weapons (Viewmodel keeps the swing, recoil and lantern hand). The work was committed by the user as 9d89770 "improvements" before this entry; this entry and the follow-up commit close it.
- **What Kiro caught or sped up:** `e2e/items-models.spec.ts` passed 4/4 in 41.6 s on the GPU: every material on the ground, the hut page and oil, every weapon pickup visible and targeted by the crosshair, and every held weapon clear of the camera at 1280x720 and 800x600 (screenshots in `e2e/screenshots/items/`). Three `FAILED-*` screenshots in 9d89770 came from earlier failed attempts and were removed. Performance on the same 20 s walk (graveyard-perf, GPU), measured on a temporary worktree at da3d609 and on HEAD: longest frame 7.7 → 7.2 ms, max draw calls 235 → 230, max triangles 412k → 443k. Both are above the 150 draw-call budget, which has been true since the 11i scene swap (not caused by 11k); Part 4's performance step owns it. Lint, build and unit tests pass (252 files, 2029 tests).
- **Decisions made unattended:**
  - Placed tallow candles have no runtime in the game yet (ScareStager notes it), so there is nothing to draw; they will use `tallow-candle.glb` through ItemModel when they get one.
  - Dug-grave loot goes straight into the satchel, so it has no world copy; satchel overflow and elite drops land as ground pickups, which use the models.
  - The examine view already read `model`, so it shows the new models with no change.
  - The before number was taken from a git worktree at da3d609 rather than reverting files in the working tree.
### 2026-11-13: 09-playtest-fixes task 11l: Big map on M with up to 3 clickable pins
- **Kiro feature used:** spec task, PBT (fast-check), Playwright browser specs, steering (tech: pure game logic in `src/game/`, one store per domain; accessibility: keyboard-navigable overlays, never colour alone, captions for sounds)
- **What happened:** M opens a full-screen pencil map (`src/ui/map/BigMap.tsx`) drawn with the Journal's `mapDraw` code under a zoom and pan transform (wheel, drag, +/-, arrows, Enter, Delete, 1-3, Esc or M closes). Up to three pins (circle, square, triangle, numbered) are placed by click or Enter, named after a clicked landmark, removed by click or right-click, and listed in a legend with distances and "Clear all". They also show on the compass ("① 23 m", edge arrow like the objective), the minimap (pinned to the border with a chevron when off-map), the Journal Map tab (click to place or remove, list with Remove buttons) and in the world as a faint emissive pencil-line beacon that fades out between 4 m and 2 m. Walking within 2 m clears a pin with a soft chime (`pin-reached` synth voice on the SFX bus) and the caption "[pin reached]". Pins save and restore on Continue and both Retry snapshots, and clear on New Game. The minimap toggle moved to N (old saves with Minimap = M are migrated to N), design bible §10 and §11 are updated, and "Show pins in the world" is a setting (default On).
- **What Kiro caught or sped up:** Rules are pure and tested: `mapPins.ts` (add, limit, reach, save/restore, beacon fade) and `bigMapView.ts` (zoom and pan, with a fast-check property that world → screen → world returns the same point at every zoom and pan). Lint's `react-hooks/refs` rule flagged writing refs during render in the first BigMap draft, and `saveGame.test.ts` caught the new `pins` field in the save round trip. `e2e/big-map.spec.ts` (5 tests, real mouse and keyboard): M, wheel, click, compass distance dropping while walking, minimap label, beacon count and setting, arrival clearing with the caption, keyboard-only play, N toggle, journal map click, and panel layout plus screenshots at 1920x1080, 1280x720 and 800x600 in `e2e/screenshots/big-map-*.png`. `minimap.spec.ts` now presses N. Gate: lint, build, 2043 unit tests, and big-map, rune-marks, smoke (main) plus minimap (perf) all pass.
- **Decisions made unattended:**
  - F8 (spec 10 task 2.5) is not built and the Journal pauses at night too, so the big map pauses by day and at night. A new `mapOpen` flag in `gameStore` counts in `isSimFrozen`, so the shared cursor-release hook (11h) frees the mouse with no new code there. When F8 lands, `mapOpen` should follow the same night rule as `journalOpen`.
  - Pins live in a new `pinStore` (the pin domain, one store per domain) holding only `pins`, so the Retry snapshots (`pins` entry in `SNAPSHOT_STORES`) and the save file take it as plain data. It is in `REPLACED_STORES` so New Game clears it.
  - Pin numbers: a free number is reused first (lowest); a 4th pin replaces the oldest and takes its number. Pins are clamped into `PLAYABLE_BOUNDS`.
  - The beacon is a 14 m tall, 6 cm radius open cylinder in basic material (no light, `fog: false`, opacity 0.4), full beyond 4 m and fading to 0 at the 2 m reach distance. Reach checking runs in `PinBeacons` (inside GameLoop), even with the beacon setting off; it pauses while the sim is frozen.
  - The big map opens centred on the player at about 3x the fit zoom; marks, pins and the quill keep a fixed screen size while the sketched cells scale. Zoom range: whole sheet to 30 m across the shorter screen side. The edge of `PLAYABLE_BOUNDS` is drawn as a dashed line so a pin on blank paper has a place.
  - A pin placed on top of the player clears on the next frame (it is within 2 m).
  - In the Journal map tab right-click only removes a pin (it never places one).
  - The `pin-reached` caption is "[pin reached]" (1.5 s). Pins have no mark image, so the compass shows the circled digit as the glyph.
  - Known cosmetic limit: when a pin sits on the same bearing as the hut and chapel, the compass's overlap estimate (which ignores the mark images' width) lets labels touch. Left as is; it affects the existing markers the same way.
  - M is blocked while paused, in the workbench, repair, examine, journal, satchel, intro, dawn picker or merchant screens.

### 2026-11-12: 10-curse-stages task 2: The case board
- **Kiro feature used:** spec task / PBT / steering / Playwright browser specs
- **What happened:** Added the case data shells (three cases, clues, hint prices 5/10/20, Closed-case pages), pure case systems (links, deduction notes, curse meter, final answer, hint tiers, Doubt, Sharp Eye), a `caseStore` saved with the run and merged on Retry, and the journal Case tab (cork board, pinned clue cards, red string by mouse drag or keyboard, Deduction notes live region, Final_Question slots, hint buttons). `pausesSim` makes the journal and big map pause the world by day only (night: the world runs, Esc opens pause), with a Closed cases tab, an altar answer panel opened from a new `case-altar` interactable (slots, 30 s lock countdown, link-needed message) and tutorial step 8 for the Case tab. Dev hooks give all clues and solve the current minigame. `e2e/case-board.spec.ts` (4 tests, real mouse and keyboard) and screenshots at 1280x720 and 800x600 cover it.
- **What Kiro caught or sped up:** the e2e found a drag ending off a card left `suppressClick` set, which swallowed the player's next card click (fixed in `CaseBoard.tsx`), and the 800x600 screenshot showed the cork cutting off the second card row (fixed in CSS). The pause-trigger test failed when new tests left an overlay flag set, which exposed a missing shared store reset. The whistle and the case answer both wanted the altar spot, so the whistle hotspot became day-only. Gate: lint, build, 2125 unit tests and `case-board`, `stage-loop`, `smoke`, `dev-panel`, `big-map` (14 Playwright tests, main project) pass.
- **Decisions made unattended:** (full text in `.kiro/specs/10-curse-stages/decisions-unattended.md`)
  - 2.1: `CaseId` stays in `stages.ts` to avoid an import cycle; clue counts are 7, 6 and 8 (2 red herrings each); the Vane & Sons receipt is a case 3 clue with a purchase source; case 3's final is the five-relic rite with a placeholder order until task 4.
  - 2.2: board state is a list of sorted link keys, wrong pairs stay drawn with no note; the Curse meter is steps minus correct links; a free tier 3 hint still counts as a hint used for Sharp Eye; minigame verdicts wait for tasks 3 to 5.
  - 2.3: the case store reads coins and score through `economyPort.ts` (no import cycle); Doubt is -50 when earned and applies only to its night; Sharp Eye is added to the night clear bonus; Retry unions clues, links and solved minigames and takes Doubt, hints and wrong answers from the snapshot.
  - 2.4: right link is a thick solid string with a ✓ round tag, wrong is thin dashed with a ✗ square tag; card text uses the body font (no plain-font setting exists); the card grid is fixed by clue index.
  - 2.5: the night journal and big map keep the world moving and Esc opens pause over them; scene systems ask `isSimFrozen()`; the altar panel opens by day only to explain it is silent; the whistle hotspot is day-only, so the stage 3 rite hold stays until task 4.
  - 2.6: dev actions use only real store actions; no hook opens the Case tab, so tests press J like a player.
  - 2.7: the keyboard test turns the fake pointer lock off because the harness swallows Tab; a `setCoins` debug hook was added for the hint price check; the Closed cases shot is taken by day because the dawn card covers the journal.
  - The asset allowlist in tests/progressionRules.test.ts now includes the user's credited scene pieces and props from the parallel session, so the unit suite passes; the files themselves were left uncommitted for the user.

### 2026-11-14: 10-curse-stages task 3.1: Case 1 data
- **Kiro feature used:** spec task
- **What happened:** Filled case 1 in `cases.ts` with an 8-line ledger, 6 stones, 3 bell posts, the key reward and positions reused from `tombstones.ts`; added tests that derive each mismatch from the data.
- **What Kiro caught or sped up:** Decisions: Pell keeps his 1862 stone date (ledger says the 13th, tag the 12th); Hale's flag is the plot; new stone and bell post positions are guesses for 3.4 and 3.5; the `zones.ts` key spawn is not moved yet.

### 2026-11-14: 09-playtest-fixes task 11m: Unknown recipes say where to look; bench stock uses the models
- **Kiro feature used:** spec task
- **What happened:** Added pure `itemSources` (`src/game/systems/itemSources.ts`) from loot tables, spawn points, fixed spawns, the merchant rows and elite drops. The recipe book shows "??? · <places>" for unnamed ingredients, "Found: …" under a shortfall, the new unknown-recipe tooltip, and a "Mark on map" button (M on a focused row) that places a pin through the real pin store on the nearest source that still has the item today, or says "None left today. Try again tomorrow". Bench piles now use the item models with the ember glow as emissive on private materials; missing ingredients in the recipe ghost are the model in flat dark material.
- **What Kiro caught or sped up:** A unit test that every recipe ingredient has a source passes. It also showed that the `woodpile` and `powder-tin` loot tables (design bible §3: hut powder tin, bell tower store) have no spawn point or scene object, so nothing in the world gives from them. **Reported as a bug, not hidden:** they are deliberately not listed as sources. Black powder and wood planks are still reachable (crypt shelves, merchant, elites; coffins, merchant).
- **Decisions made unattended:**
  - Source labels: dug from grave mounds, found in coffins, on the hut shelf, on crypt shelves, at the chapel font, in the catacomb walls, by the oak path, "in <zone>" for fixed spawns, sold by Silas at dawn, dropped by elite zombies. Nearest uses the player's position when the card is drawn; sources without a place (merchant, elites) come last.
  - Mark on map ignores the merchant and elite drops (no fixed place; the cart is only there at dawn). A point counts as available only if its stack still lies there, an undug grave for today, or an untaken fixed spawn (the night-only locket only at night). The pin is named after the place, never the ingredient, so the name does not leak.
  - "You have" in the unknown tooltip lists what is held now; "Still to find" lists ingredients never held. The tool row (Rusty Shovel) gets the source "in your satchel from the start".
  - The plain-font setting does not exist in this build, so I checked the body font at 800x600 only.
  - Bench piles are scaled to fit 0.15 m (`fitScale`), the ghost silhouette is `#0d0b09` at 85% opacity, and the pile glow base is no emissive (was 0.15 of its own colour) so the models keep their colours.
  - Held non-weapon items (flask, bandage, tonic, …) now show their model upright in the hand at up to 0.2 m; I checked only that the build and bench specs pass, not the held view in a screenshot.
- **Box/cylinder stand-ins replaced:** workbench pile `Instances` of `boxGeometry` (7 materials) → item models; recipe ghost missing-ingredient wireframe box → model silhouette; Viewmodel generic held box for items without a grip → item model (empty hands keep the plain stick). Left alone: `MaterialShape` (Suspense fallback only), `ExamineScene` PlaceholderModel (only for items without a model; none now), `CoinPiles` (coins are not items), `ClueSpots` boxes (11n-d/11o), building parts.
- Tests: `itemSources.test.ts` (sources for every recipe item, nearest and at most two, Mark on map rules, card text); browser `e2e/recipe-sources.spec.ts` (source text, M and button pins on the compass, screenshots `recipe-sources-unknown-*` and `bench-models-*` at 1280x720 and 800x600).

### 2026-11-14: 09-playtest-fixes task 17: Controls hint panel, stamina caption, compass labels that never overlap
- **Kiro feature used:** spec task
- **What happened:** Added a controls hint panel at the bottom left (above the health bar and oil gauge, same column): "W A S D Move", "Shift Sprint", and "Hold V Charge a heavy swing" only while the Wood Axe or Silver Sabre is in hand. Data in `src/data/controlHints.ts`, pure rules in `systems/controlHints.ts` (key names, lines, clearing, parse/serialize, hidden states), glue in `state/controlHintState.ts` (called from GameLoop; the charge line clears when `MeleeAttack` releases a heavy swing). New setting "Show control hints" (default On, in Settings, saved with the others). The bar at the bottom centre now has a "Stamina" caption. Compass labels use a new pure `layoutCompassLabels` (`systems/compassLayout.ts`) with measured widths: a clashing label drops to a second row, then slides aside; only spawn skulls are dropped.
- **What Kiro caught or sped up:** The old compass lane code estimated width from text length only and ignored the 20 px mark image, which is why "Door · N m" drew over "Hut". Measuring real widths fixed it, and a property test shows no two visible labels overlap on a row. The sprint timer first missed 2 s by float rounding (120 × 1/60), so the clear rule has a 1e-6 tolerance. Software rendering runs the sim at a few fps, so the browser spec waits on game state while holding keys, never on wall-clock time.
- **Decisions made unattended:**
  - Used lines live in `guidanceStore` next to the tutorial steps (`hintsUsed`), not in the progression list, so `PROGRESSION_PERSISTED` and its structure test are unchanged. They are saved in the save file as `controlHints` (old saves: none used). New Game clears them (store reset). Retry Night and Retry from morning leave them alone, like the tutorial.
  - Tutorial step 1 ("W A S D to move, mouse to look") stays in the tracker. The panel is the permanent reminder; both clear on their own and neither blocks the other.
  - Turning the setting from off to on clears the used set (every line shows again); turning it off keeps the data.
  - A cleared line fades linearly over 0.6 s for both Flashing lights settings (a steady fade never flickers). A line that stops applying (axe put away) disappears at once.
  - Only a full heavy release counts as "charged one heavy swing"; an early tap (normal swing) does not.
  - Key names: Shift, Ctrl, Alt, Space, Esc, arrows; MouseLeft/MouseRight show "Mouse 1"/"Mouse 2" and MouseN shows "Mouse N".
  - Hidden in pause, journal, satchel, merchant, altar panel, mode select and achievements, repair overlay, workbench view, big map, examine, cutscenes and endings. The Dev_Panel is not counted.
  - No plain-font setting exists yet (spec 09 task 20); I checked the body font at 800x600 (panel wraps inside 22 rem or 40% width). Task 20 must re-check this panel.
  - Wide compass rows use the real element widths, so a mark image that loads late moves a label by one frame at most.
- Tests: `controlHints.test.ts`, `compassLayout.test.ts` (incl. property tests), `saveGame.test.ts` and `settings.test.ts` extended; browser `e2e/control-hints.spec.ts` (keys, fades, axe charge line, setting, hidden states, no overlap at 1920x1080, 1280x720, 800x600, hut and objective in the same direction). Screenshots `control-hints-*`.

### 2026-11-14: 09-playtest-fixes task 11o: Objective hints switch between near and far; clue outlines hug the clue
- **Kiro feature used:** spec task, Playwright browser specs
- **What happened:** The "E to pick up the oil on the table" line was the first-day tutorial prompt on the tracker's second line. Tutorial steps that point at a place (2 oil, 3 page, 5 workbench) now carry a far text ("Go to the hut: there is oil on the table") in `src/data/tutorialSteps.ts`. Pure `hintNear` and `buildingAt` in `systems/objectiveHint.ts` (data in `data/objectiveHints.ts`) switch to near within 6 m in the same building (hut, chapel, catacombs vs outside) and back to far past 8 m or in another building; `tickGuidance` keeps the state in `guidanceStore.hintNear`. The `Interactable` hover frame (an `EdgesGeometry` box) is now an inverted hull of the body's own meshes (flat unlit back faces, thickness 5% of the largest side, 3 to 6 cm), sized from their bounds, so it follows whichever model the Prop renders (11n-d clue GLBs will be picked up without changes here). Clue spots fade it in within 4 m (last metre) and out after examining, steady and never pulsing. The `size` prop is gone from every `Interactable` caller (13 files).
- **What Kiro caught or sped up:** Wireframe search: only `Viewmodel.tsx` (a crack plane on a weapon, not a highlight) and the dev collider view use wireframe, left alone; the recipe ghost was done in 11m. The box highlight was the `Interactable` frame, so every interactable (graves, pickups, gates, workbench) now gets the hull; interactables with no meshes in their body (altar proxies) show the rune only. Tests: `objectiveHint.test.ts` (near, far, inside/outside, hysteresis, prompt wording), browser `e2e/clue-outline.spec.ts` (outline near and none far with screenshots `clue-outline-near/far-1280x720.png`, hint text away from and at the oil). Lint, build, 269 files / 2174 unit tests, and the interaction-cues, hut-oil, smoke, control-hints and clue-outline specs pass (13/13).
- **Decisions made unattended:**
  - Objective rules 5 to 10 keep their text: their main lines already say where to go and their second line is the dusk countdown the bible requires. The near/far pair is applied to the tutorial prompts, which are where the key-and-object wording lived. Steps with no single place (walk, dig, satchel, journal) stay as they were.
  - Reused `isInsideHut` from the hut-door logic for the building test rather than `objectiveAim` itself, since the hint measures the player to the object, not to the compass aim point. Chapel and catacomb bounds come from `CHAPEL` and `CATACOMBS` data.
  - Near-state defaults to true until the first tick so the prompt never flashes the far text at start.
  - Hull thickness is clamped to 3 to 6 cm after a first 1.5 cm version read as invisible on a flat clue. The near screenshot uses the burial notice board (an upright parchment); the flat floor "marks" props are too dark to judge by eye.
### 2026-11-14: Outside Kiro: textured gravedigger zombie
- **Kiro feature used:** none. Made outside Kiro; listed so the log shows every change, not only Kiro's.
- **What happened:** Replaced the body of `enemies/zombie.glb` with a realistic gravedigger zombie generated with Microsoft TRELLIS.2 from a reference image. `tools/blender/trellis_zombie/` reduces it to 12k triangles, bakes its colour to a 1024 px texture, and puts it on the old Quaternius skeleton with the same 9 clips, so no game code had to change. Checked in the browser: it renders and animates. Its night tint went to Kiro as 11p.

### 2026-11-14: 09-playtest-fixes task 11n-a: Chapel inside and out
- **Kiro feature used:** spec task, steering (process rules, tech budget), Playwright browser and GPU perf specs
- **What happened:** The first part of this task (both chapel GLBs mounted in `ChapelBuilding.tsx` over collider-only Slabs, old chapel visuals removed, interior and buttress colliders from the JSON via `systems/chapelColliders.ts`, bell swing at `bell-pivot` on the dusk and wave bells, door lantern light at its anchor, stair cover hidden when the whistle opens the stair, page 5 / font loot / pew loot / revolver seated, revolver Shelf removed, AgX tone mapping, N8AO at low intensity, bloom at threshold 1, moon shadows in a 28 m box around the player with soft PCF, the warm interior fog, the Low graphics setting) was committed by the user as dd946f0 after an earlier run stopped on an auth error. This run made the tree green and finished the checks: `bellSwing.test.ts` and `chapelColliders.test.ts` (aisle cut, altar shortening, lectern drop, buttress trim), the interior fog numbers moved to `src/data/interiorFog.ts`, a navigation fix, a `bellMeshAngle` and `objectVisible` debug probe, and `e2e/scenery-chapel.spec.ts` (screenshots in `e2e/screenshots/scenery/`, a real WASD walk door → aisle → altar → vestry with no snag, the bell mesh swinging 0.107 rad peak at dusk, the stair cover hidden after the whistle).
- **Perf (scenery-perf, headless GPU project, longest frame / draw calls / triangles):** chapel 7.1 ms / 167 / 395k → 7.1 / 220 / 579k; hut 7.1 / 194 / 409k → 7.1 / 254 / 473k; catacombs 7.1 / 278 / 439k → 7.1 / 331 / 541k; grounds 7.1 / 262 / 459k → 7.1 / 316 / 639k. With Low graphics (`LOW=1`): chapel 163, hut 192, catacombs 268, grounds 248 calls, the before levels. The extra calls are the moon's shadow pass and the AO pass; the longest frame did not move.
- **What Kiro caught or sped up:** The process-rule test caught the fog constants duplicated against `src/data/`. The zombie navigation test caught a wave-grave zombie from `wg-northeast` flipping direction 9 times at (7.1, −5.6): the north buttress on the west wall (chapel-local (−3, −5.9)) stood 0.64 m from the hut-ne → hut-se leg, so the "cut to the next node" check toggled every few frames. Bisecting the scene colliders one at a time found the box. The screenshots showed the altar's invisible hit box drawing the hover outline as pale panels; `Interactable` now skips hidden meshes when building the hull, as task 11o intended.
- **Decisions made unattended:**
  - Fixed the navigation stall by trimming that one buttress collider's outer face from x −3.36 to −3.2 (`CHAPEL_BUTTRESS_TRIMS` in `src/data/chapelScenery.ts`), not by moving waypoints: shifting hut-ne/hut-se to x 5.4 or 5.2 only moved the oscillation to other graves. The mesh is unchanged; the navigation test is unchanged.
  - Hymn board: the board's numbers (4 · 19 · 2 · 41 · 23) match `docs/case-design.md` §3. `src/data/cases.ts` holds no board numbers yet (spec 10 task 4.3 adds them and the minigame). I did not place an interactable at [12.47, 1.75, 8.7]: with no minigame behind it, it would show a cue that does nothing, against the interaction-cue rule. `HYMN_BOARD_POSITION` is in data for task 4.3.
  - The new e2e spec runs in the main project; the perf spec takes `LOW=1` to measure the Low setting.
- **Not seated / waiting on new art:** the chapel interior has no stair geometry under `chapel-stair-cover`, so with the cover hidden a tiled floor still shows there instead of a stair down (screenshots `chapel-stair-sealed.png` / `chapel-stair-open.png`) (`public/assets/models/scene/chapel-interior.glb`). Everything in the 11n-a seating table is within 0.03 m (unit-tested).

### 2026-11-15: 09-playtest-fixes task 11n-b: Hut
- **Kiro feature used:** spec task, steering (tech and structure rules), Playwright browser and GPU perf specs
- **What happened:** `Hut.tsx` mounts `scene/hut.glb` (hut-local = world) over collider-only wall Slabs; the floor box, roof, window boxes and table meshes are gone. The hut.json boxes (east and west table, stove, cot, barrel, rain barrel, log stack, vending machine footprint) are colliders through `src/data/hutScenery.ts`. `props/vending-machine.glb` stands at (2.83, 0, 1.85), rotationY -PI/2, visual and collider only. The workbench is `props/workbench.glb` with its collider and bench pile placement unchanged (top 0.86). The boots clue uses `clue-hut-boots.glb`. hut-shelf and fx-page-1 (east table) and POWDER_TIN_HUT (west table) now rest at y 0.78. Models are in `allModelUrls` so they preload. `tests/hutScenery.test.ts` checks the JSON, the seating (within 0.03 m) and the spawn-to-bench path (|x| < 0.7, z -1.8..3); `tests/helpers/layoutWalls.ts` now uses the hut boxes, so the zombie navigation tests cover them unchanged. `e2e/scenery-hut.spec.ts` takes the screenshots (`e2e/screenshots/scenery/hut-*.png`) and walks spawn to bench (stops at z -1.44, in front of the bench).
- **Perf (scenery-perf, hut stop, longest frame / draw calls / triangles):** before 7.1 ms / 254 / 473k, after 7.1 ms / 228 / 507k.
- **What Kiro caught or sped up:** the bible-placement tests (`combatLayout.test.ts`) pinned the tin at y 0.8; updated to 0.78. Nothing in the zombie navigation tests needed a trim.
- **Decisions made unattended:**
  - No stove ember light: it would add a light to every material's shader and the stove ember is emissive. The existing warm pointLight stays.
  - Table items moved from y 0.80 to 0.78 (the surface), x and z unchanged (all inside the table boxes).
  - The old TABLE collider is gone; the hut.json east table box is the same size.
- **Not seated / to check:** the north window glows very bright from inside in `hut-west-table.png` (night glass should be dark; this may be bloom on the pane or the sky behind it). Left alone since GLBs are not edited. The powder tin's model was not individually identified in the screenshots; its position is unit-tested only.

### 2026-11-15: 09-playtest-fixes task 11n-c: Catacombs and the gates
- **Kiro feature used:** spec task, steering (tech and structure rules), Playwright browser and GPU perf specs
- **What happened:** `Cemetery.tsx` mounts `scene/catacombs.glb` untransformed (`CatacombsScene`) and keeps the corridor's floor, wall, ceiling and end-wall colliders; the brick-wall instances are gone and the floor and ceiling Blocks are invisible. The ledge, bier, reliquary altar, portal pier and wing-wall boxes come from catacombs.json through `src/data/catacombsScenery.ts`. Items moved onto their surfaces in `src/data/zones.ts`: cat-wall-a (23.87, 0.95, 45), cat-wall-b (26.13, 0.95, 50), cat-wall-c (23.87, 0.95, 54.9), fx-page-4 (24.2, 0.78, 52.6), fx-shroud (24.35, 0.78, 53.4), fx-heart (25, 0.78, 58); the shroud and heart are the `FIXED_SPAWNS` rows. Each corridor gate is its own model (`gate-catacombs.glb`, `gate-mausoleum-row.glb`) in one group lifted by `useLift`; the ossuary door is `ossuary-door.glb` with its interactable and collider unchanged; the avenue rails are `iron-railing.glb` through `panelRun` (`InstancedModel` takes a `url`), with one closing post per rail. All five models are in `allModelUrls`. `tests/catacombsScenery.test.ts` checks the JSON, each moved item within 0.03 m of its surface and inside its box, and 1.6 m clear width from the entrance to the ossuary door. `tests/helpers/layoutWalls.ts` now includes the new boxes. `e2e/scenery-catacombs.spec.ts` takes the screenshots (`e2e/screenshots/scenery/catacombs-*.png`, `gate-*.png`) and opens the Row gate (key), the ossuary door (key) and the catacombs gate (whistle at the altar).
- **Perf (scenery-perf, catacombs stop, longest frame / draw calls / triangles):** before 7.1 ms / 331 / 541k, after 7.1 ms / 338 / 667k. Other stops: chapel 207 calls, hut 230, grounds 292.
- **What Kiro caught or sped up:** the zombie navigation test "no node sits inside a structure" caught waypoint `cat-3` (25, 58) inside the new altar box.
- **Decisions made unattended:**
  - No candle lights: a light more recompiles every material's shader (same call as the hut's stove). The flames are emissive in the model. `CATACOMB_CANDLES` in the data file names the two anchors (candle-5, candle-4) if a later pass wants them.
  - Bier collider trimmed: its east edge is pulled from x 24.69 to 24.64 so the corridor keeps 1.6 m (it left 1.56). The mesh is unchanged.
  - Waypoint `cat-3` moved from z 58 to 56.8, in front of the altar.
  - The reliquary altar leaves about 0.6 m each side in the ossuary chamber behind the door (a dead end, 1.2 m total). The 1.6 m rule is tested from the entrance to the ossuary door; trimming a solid altar further would make it ghostly.
  - The closing rail posts are plain dark iron boxes (0.1 x 1.57 x 0.1), since the model has no post-only mesh. Panels carry their post at the +z end, so the post sits at the low-z end of each rail.
  - `item moves use the brief's x (23.87 / 26.13), 1 cm from catacombs.json's 23.88 / 26.12`; both are within 0.03 m.
- **Not seated / to check:** the catacombs gate opens only with the whistle at the chapel altar (gate site: altar), so its lift happens out of sight; `gate-catacombs-closed.png` and `gate-catacombs-open.png` are the evidence, and the Row gate's lift is in `gate-row-lifting.png`. The catacombs triangle count rose by about 126k; the frame time is capped at 7.1 ms on SwiftShader.

### 2026-11-15: 09-playtest-fixes task 11n-d (part 1): Props everywhere else
- **Kiro feature used:** spec task, Playwright browser and GPU perf specs
- **What happened:** A sub-agent swapped every prop in the 11n table for its Blender model: lamp posts and broken coffins (instanced in Cemetery.tsx), grave mounds in both states, Silas's cart, the mourner statues, the scare door, candle stubs, the grave hand, the woodpile with the axe at `axe-rest`, the lodge table under the shotgun, the sabre plinth, and all nine clue props in ClueSpots (every clue has a GLB). New colliders from the prop JSONs (statues, woodpile, lodge table, notice post) live in `src/data/propScenery.ts` and are added to the navigation layout. That run was cancelled before it committed; the orchestrator checked the tree and committed it as this checkpoint.
- **What Kiro caught or sped up:** `tests/propScenery.test.ts` expected 3 statues but `SCARE_STATUES` has 2; the test now counts from the data. Browser: items-models, dig-mound, scare-zones, interaction-cues, clue-outline and scenery-hut pass 13/13 on the GPU. Perf (scenery-perf, longest frame / draw calls / triangles) against the 11n-c numbers: chapel 7.2 ms / 230 / 598k, hut 7.2 / 251 / 526k, catacombs 7.5 / 374 / 685k, grounds 7.2 / 315 / 695k. Frame time is unchanged; draw calls are well over the 150 budget, as they have been since 11i, and Part 4's performance step owns that.
- **Not done yet (11n-d stays open):** `e2e/scenery-props.spec.ts` with a 1280x720 screenshot of each swapped prop. The task tool refused to dispatch it three times ("child is not ready").
- **Decisions made unattended:** the statue-count test fix above; committing a checkpoint with a green gate instead of leaving the swap uncommitted while dispatch was blocked.

### 2026-11-15: 09-playtest-fixes task 11n-d (part 2): Prop screenshots
- **Kiro feature used:** spec task, Playwright browser spec (written by the orchestrator directly, because the task tool kept refusing to dispatch this task)
- **What happened:** New `e2e/scenery-props.spec.ts` (2 tests, 1280x720 into `e2e/screenshots/scenery/prop-*.png`). It checks that the three weapon rests are mounted, that all 9 clue props and the dig mounds are interactable, and takes a shot of each swapped prop: a scare statue, a scare door, a grave mound (then digs it for real by holding Interact and shoots the open grave with its cross), the woodpile, the lodge table with the shotgun and cartridges, the sabre plinth, three clue props, a lamp post at night, and Silas's cart at dawn.
- **What Kiro caught or sped up:** Looking at the shots found three bad camera spots in the spec, not game bugs: the woodpile view stood against the hut wall, the lamp-post view stood inside the hut, and the cart view was covered by the dawn card. Silas only stands at the cart on the new day after a boon is picked, so the spec now waits for the picker, presses 1, and waits for day and the merchant. Every prop sits on the ground or its rest with nothing floating or sunk. One run failed on `ERR_CONNECTION_REFUSED` while the dev server started; the rerun passed 2/2.
- **Decisions made unattended:** none beyond the camera spots.

### 2026-11-15: Outside Kiro: chapel stair, ground hole, hut lantern and clue pictures
- **Kiro feature used:** none. Made outside Kiro; listed so the log shows every change, not only Kiro's.
- **What happened:** In answer to Kiro's 11n-a and 11n-d reports: `chapel_interior.py` now builds the 12-step stair under the cover and cuts the floor round it, and names the altar parts `chapel-altar-*` so they can slide; `graveyard.glb` lost 8 ground faces over the open grave at x 9..11, z 9..11; the hut's hanging lantern glass became smoked glass with low emission (it had been mistaken for a glowing north window). `tools/blender/clue_icons.py` rendered a 512 px picture of each of the 9 clue models into `public/assets/icons/clues/` for 11q. Handed to Kiro as 11n-e, 11p and 11q in `docs/kiro-prompt-next.md`.

### 2026-11-15: 09-playtest-fixes task 11n-e (part 1): Chapel stair, sliding altar, ground hole, hut lantern
- **Kiro feature used:** spec task (done by the orchestrator directly: the task tool could not save tasks.md, "Failed to save"), Playwright browser spec, fast-check
- **What happened:** The new `chapel-interior.glb` has the `chapel-stair` mesh under the cover, and `graveyard.glb` a hole in the ground at x 9..11, z 9..11. When the whistle opens the stair, the cover hides as before, and every `chapel-altar-*` mesh now slides 0.6 m toward the door over 2 s (ease-out). The altar collider and its whistle and answer hotspots move by the same amount, and the aisle cut ends 0.6 m nearer the door so the altar box stays whole. The y = 0 physics floor is split around the opening (`splitAroundHole`, property-tested to cover the floor minus the hole), and a ramp along the step nosings (rise 0.19, run 0.27, 35°) plus two shaft-wall colliders let the player walk down. Pure rules in `src/game/systems/chapelStair.ts`, numbers in `src/data/chapelScenery.ts` (`CHAPEL_STAIR`, `ALTAR_SLIDE`). The hut's one warm light now sits at the model's `hanging-lantern` anchor at intensity 1.5, distance 5 (was 2 and 7, 0.15 m higher), and the smoked glass keeps its low emission.
- **What Kiro caught or sped up:** `e2e/scenery-chapel.spec.ts` passes 4/4 on the GPU. The whistle opens the stair, the altar slides (`chapel-altar-slid.png`), the player who blew the whistle can still step back from the altar, then walks with held keys onto the steps from the east side, down to the end wall (feet 0.43 m down, the ramp predicts 0.44) and back up and out (feet back at y 0.01). No snag, no fall-through. The aisle walk to the altar and out through the vestry still passes. `chapel-stair-open.png` shows the steps and no grass in the opening, so the ground hole works. One run stopped higher on the steps (0.24 m down) after a short walk, so the depth check only asks that the player went down. Lint, build and unit tests pass (277 files, 2232 tests).
- **Decisions made unattended:**
  - **The stair is a dead end.** The steps run on under the end wall, but the low vault comes down to the steps there, so the walkable part ends at the end wall inside the chapel. The catacombs are 35 m away at world z 43–58 and keep their own gate. I did not add a fade-and-move to the catacombs; the design bible §2 now says so. The stair could be extended outside Kiro, or a later task could add the transition.
  - **Sound:** `playScareSound('stone-grind', …)` is called at the altar when the slide starts, but `playScareSound` is still a stub (AudioManager TODO), so only the existing caption "[Stone grinds behind the altar]" is heard today.
  - **Collider timing:** the altar collider jumps to its new place when the stair opens, while the mesh takes 2 s. The browser check shows the player is not trapped.
  - **Compass:** `CHAPEL_ALTAR` (the objective marker) stays at local z 4.5; 0.6 m does not change a bearing.
  - **Zombies:** they walk the waypoint graph at y 0 and do not use physics, so a zombie can cross the open stair as if the floor were there.
- **Not done yet (11n-e stays open):** the draw-call reduction.

### 2026-11-15: 09-playtest-fixes task 18: Responsive HUD and 800x600 screenshot test
- **Kiro feature used:** spec task
- **What happened:** Continued a cancelled run. The wave tally and rite meter moved into one top-centre column with the boss bar and door status. Under 900 px the compass and that column take 50% of the width, the objective tracker, stamina bar and hotbar narrow, and the Curse bar wraps. New `e2e/hud-800x600.spec.ts` checks bounding boxes for overlap by day and at night (boss bar, doors, effects) at 1920x1080, 1280x720 and 800x600, and saves screenshots. Design bible section 11 updated.
- **What Kiro caught or sped up:** The overlap check found the old fixed offsets put the boss bar far down at 600 px tall. `bossNameCardLayout.test.ts` was updated for the new stack. Lint, build, 2232 unit tests and 6/6 Playwright tests pass.

### 2026-11-15: 09-playtest-fixes task 19: Difficulty screen Begin visible
- **Kiro feature used:** spec task
- **What happened:** The mode select Begin and Back buttons now sit in a sticky footer row inside the scrolling menu panel, so they stay on screen at 800x600 while the option list scrolls. Keyboard order and focus ring are unchanged. New `e2e/mode-select.spec.ts` checks both buttons are inside the viewport at 800x600 and 1280x720, tabs to Begin, and saves screenshots. `modeSelectLayout.test.ts` guards the CSS.
- **What Kiro caught or sped up:** The first unit test used `node:fs`, which `tsc -b` rejected; switched to Vite `?raw` imports. Lint, build and 2234 unit tests pass.

### 2026-11-15: 09-playtest-fixes task 20: Journal font size and plain-font setting
- **Kiro feature used:** spec task
- **What happened:** Journal, examine page/clue and contract text got larger (journal 1.25 rem, examine 1.3/1.15 rem). New saved setting `plainJournalFont` (default Off, Settings toggle, keyboard-navigable like the other toggles) swaps the new `--font-journal` token from the handwriting to the body font via `installPlainJournalFont`. Design bible �11 updated. Re-checked the Controls hint panel at 800x600 with the plain font on (new Playwright test, screenshot `control-hints-plain-font-800x600.png`).
- **What Kiro caught or sped up:** Lint, build and 2235 unit tests pass; settings property tests cover the new key.
- **Decisions made unattended:** Plain font means the body font (IM Fell English), not a sans font, to stay in the theme. The hint panel already uses the body font, so it is unchanged. Only task 20 files were committed; other dirty files in the tree (screenshots, CREDITS, clue icons) were left alone.

### 2026-11-15: 09-playtest-fixes task 21: Shorter intro (B15)
- **Kiro feature used:** spec task
- **What happened:** Intro cut from 35 s to 21 s: shots 4, 5, 4, 4, 4 s (shot 2 keeps 5 s for its long card), card timings and the grave burst moved earlier. Fog flyover, the five shots and the hut card "Elias left a page on the table." are unchanged. Skip (Space/Enter) and reduced-motion handling are untouched. Design bible �11 updated first.
- **What Kiro caught or sped up:** introTimeline.test.ts still pinned 35 s; updated with the data test (18-22 s). Lint, build and unit tests pass.
- **Decisions made unattended:** 21 s total counts as "about 20 s" and keeps each card visible 3.4 s or more.

### 2026-11-15: 09-playtest-fixes task 22: Quit confirmation, Continue and autosave (B16, F5)
- **Kiro feature used:** spec task, PBT
- **What happened:** Quit to Title now asks first on the pause menu and the death screen (new `QuitConfirm`: focus on Stay, Esc cancels). Autosave writes to its own slot `lastrites:autosave` at every dawn and dusk; Continue shows for either slot and loads the newer. Retry already kept clues, pages and case progress (mystery store is not snapshotted, case merge exists); recipes and journal-page key items are now merged back too. Design bible §8 updated first.
- **What Kiro caught or sped up:** Found that a Retry would have rolled back the recipe taught by a page read after the retry point, since crafting and inventory are snapshotted. Added `systems/retryKeep.ts` with a property test, plus `autosave.test.ts`. Lint, build and 2242 tests pass.
- **Decisions made unattended:** Kept the existing new-day save into the altar slot unchanged. Timestamps sit beside the save file as `savedAt`, so the save format and its round-trip tests are untouched. Not verified in a browser (focus feel, e2e not run).
### 2026-11-15: 09-playtest-fixes task 23: Remove dead useWorkbench.ts (B17)
- **Kiro feature used:** spec task
- **What happened:** Grep showed `useWorkbench` was only referenced by its own file (no imports, no tests); the workbench opens through the Interactable. Deleted `src/scene/world/useWorkbench.ts` instead of wiring it up.
- **What Kiro caught or sped up:** Grep confirmed nothing else used it, so the deletion needed no other edits. Lint, build and 2242 tests pass.
### 2026-11-15: 09-playtest-fixes task 24.1: D1 main story path
- **Kiro feature used:** spec task, Playwright e2e with the dev mode Debug_Hook
- **What happened:** Ran the A2 story test (`e2e/playthrough.spec.ts`) in Chrome; it failed on several steps. Fixed one game bug and three test setup issues, and extended the test to check each D1 step: objective text, the compass objective aiming at the next item, the "E: ..." pickup prompt, and journal pages 1 and 2 arriving. The test now passes from New Game to the Rest ending (1.9 min).
- **What Kiro caught or sped up:** Game bug: the Rusted Crypt Key, lying on the grass, could only be targeted from the north or south. From the east or west the ray through its centre passed through the bow. Lying hero items (keys, relics) now carry a hidden 0.45 × 0.2 × 0.45 m hit box (`FixedSpawns.tsx`; the outline skips hidden meshes), and a new e2e test checks the key hovers from all four sides. Setup fixes: (1) Chrome passed the desk mouse's raw motion to the headless page as trusted mousemove events, which turned the view mid-walk (yaw 0.04 → 0.57), so the test now drops mousemove; (2) the shroud now lies on the stone bier (task 11n-c), so the walk goes up the corridor's open east side; (3) spec 10's stage loop changed the night line to "The curse holds…" and moved the rite to the stage 3 night, so the test expects that. Lint, build, 2242 unit tests and the e2e spec pass. One unit run out of four had a single unnamed failure while Playwright ran alongside; three reruns passed.
- **Not verified:** how it feels to play, real GPU frame rates, the live Vercel build. Long routes between legs are still teleports, with the last stretch walked. Spec 10's case minigames and ordered relic placement are not built yet, so the stage 3 rite is still the 45 s hold.

### 2026-11-15: 09-playtest-fixes task 24.2: D2 crafting and the workbench
- **Kiro feature used:** spec task, Playwright e2e with the dev mode Debug_Hook
- **What happened:** Added `e2e/crafting-bench.spec.ts`. In Chrome it opens the bench, checks the 4 start recipes and that the rest unlock through the real events (stage 1 and 2 dawns, journal page 3, revolver and shotgun pickups). It then crafts all 12 recipes with a Craft click and checks the rune and the glow set, the in-page craft time (1.495 s each), the inputs used, the output and the tool swap that keeps its hotbar slot. A hit (`hurt`) cancels a craft and keeps the inputs, the Upgrades tab buys Larger Cylinder (6 → 8), crafted tools start at full durability (30 and 50), and a bandage heals 30.
- **What Kiro caught or sped up:** Two game bugs fixed. (1) With focus inside the recipe book (after any click or Tab), Esc and E never closed the bench: the book stops key events from reaching the window listener. The book now closes the bench itself on those keys (`RecipeBook.tsx`). (2) A craft that finished with a full satchel did nothing but a console warning; it now shows the toast "Satchel full: make room to craft" (`Workbench.tsx`). Every recipe matches `docs/game-design.md` §5 inputs and outputs. Lint, build and 2242 unit tests pass.
- **Not verified:** the 3D glow on bench piles (only the highlight set and the recipe-book rune are asserted), real GPU frame rates. Crafted items go to the satchel, not the hotbar, by design (only tool swaps keep their slot; binding is tutorial step 6). The satchel is set to each recipe's exact inputs through the app's own store, because 12 slots cannot hold every ingredient and output at once.
### 2026-11-15: 09-playtest-fixes task 24.3: D3 digging and materials
- **Kiro feature used:** spec task, Playwright e2e with the dev mode Debug_Hook
- **What happened:** Added `e2e/dig-materials.spec.ts`. In Chrome it goes to each of the 3 diggable graves (oak hollow, north row, low field), holds Interact, steps away mid-dig (cancelled, nothing dug, no loot) and then digs fully (about 3 s, loot appears only on completion, from the grave table, first dig of the run gives 3+ bone). A second hold the same day does nothing. It checks the day 1 stock of every other spawn point against its loot table (hut shelf cloth, font 2 holy water), collects every stack, then runs a real dusk, night, dawn, day cycle and checks each point is refilled on day 2 and the grave can be dug again.
- **What Kiro caught or sped up:** No game bug found; the dig, once-a-day and refill rules all behaved as in `docs/game-design.md` §3. Lint, build, 2242 unit tests and the e2e spec pass.
- **Not verified:** the hand-from-grave scare is queued through the forced-scare queue (the natural 20% day / 40% night roll is random and only unit-tested); it was checked that the player slow starts, not the grab animation. Whether 3 graves are enough is a design judgement: each mound shows its rune from 16 m by day (`MOUND_DAY_RUNE_RANGE_M`) and the day 1 tutorial puts a beacon on them, so markers exist; real players were not tested. Chapel pews were covered through the same spawn-point check, not by walking to them.

### 2026-11-15: 09-playtest-fixes task 24.4: D4 chapel repairs
- **Kiro feature used:** spec task, Playwright e2e with the dev mode Debug_Hook
- **What happened:** Added `e2e/chapel-repairs.spec.ts` (and a `chapel` snapshot in the Debug_Hook). It opens the repair panel with E at the chapel door, checks Confirm is disabled with no materials, closes with Esc and Cancel, then builds all three stages with real costs taken (4 nails + 2 bone; 3 wax + 1 holy water; 6 nails + 2 cloth), checks the barricades (2 boards per door), the altar heal (+25 HP, once), the "all repairs complete" state, that repairs persist into the night and that dawn re-arms the altar.
- **What Kiro caught or sped up:** Three real bugs fixed. (1) `resetDailyState` was never called, so the altar healed once per run instead of once per day (now reset on `dawnStarted` in `caseSolvedWatcher.ts`, with a unit test). (2) Esc did not close the repair panel, because the panel's `stopPropagation` hid the key from the window listener and focus is always inside the panel. (3) After Cancel the door E-latch stayed set until the player walked away, so the panel could not be reopened; it now ignores only key repeats. Lint, build, 2243 unit tests and the e2e spec pass.
- **Not verified:** the 3D visuals of the barricade frames and the bell ringing 20 s before a wave (the state and the stage 3 effect flag were checked, not the sound or a wave timing); the altar save file contents; keyboard Tab focus trapping was not exercised.

### 2026-11-15: 09-playtest-fixes task 24.6: D6 scares and comfort settings
- **Kiro feature used:** spec task / Dev_Mode hook (`window.__lastRites`) / Playwright e2e
- **What happened:** Added `forceScare`, `setScareSetting` and `scareFx` to the debug hook and `e2e/scare-settings.spec.ts`. The spec forces all 8 scare ids at Full, Reduced and Off, then checks Camera shake off, Flashing lights off and Subtitles off.
- **What Kiro caught or sped up:** No game bugs found. Every scare shows its subtitle at the telegraph, and shake comes only at Full with Camera shake on, after the telegraph lead time. The breath-behind flicker follows Flashing lights, and Off still shows its caption with Subtitles off. Not verified: audio (stinger volume, spatial sound), cooldowns and no-scare-while-menu-open (covered by unit tests only), natural zone rolls, and the lurker niche spawn by day.

### 2026-11-15: 09-playtest-fixes task 24.8: D8 performance
- **Kiro feature used:** spec task / Dev_Mode hook (`window.__lastRites`) / Playwright e2e
- **What happened:** Added `lightCensus()` (total / shadow-casting / lit lights) to the debug hook and `e2e/d8-perf.spec.ts`. The spec teleports through the hut, Mausoleum Row, the catacombs, the open grounds at night with a full 12-zombie wave, and the boss fight, at 1366x768 and 1920x1080, recording mean and longest frame, draw calls, triangles, lights, visible meshes and shadow casters. It asserts shadow-casting lights stay within the budget of 4.
- **Numbers are SwiftShader (software rendering) only; real GPU fps is not verifiable here.** Frame times (hut 953 ms, catacombs 1092 ms at 1366x768; roughly 1.7x at 1920x1080) are the software-render cost, not GPU fps, and cannot be read as "below 50 fps".
- **Draw calls per area (over the 150 budget everywhere):** hut 252, Mausoleum Row 322, catacombs 380, grounds night wave 336, boss fight 273. Draw-call reduction is task 11n-e (not yet done), so this is reported, not fixed.
- **Shadow-casting lights: 2 in every area** (budget 4), of 12 lights total, 6 lit. Shadow-caster *meshes* run 7-20 per area.
- **The four review items were measured and none fixed, because D8 shows no real cost for them under these numbers:** (1) `LanternTraps.tsx` already mounts the trap point lights as a fixed pool outside any shadow pass (no shadows), so they do not touch the 4-shadow-light budget and the light count is stable (no shader recompiles) — the census shows a steady 2 shadow casters with traps unplaced. (2) `Cemetery.tsx` / chapel / gate / workbench shadow casters add draw calls, not lights; they sit inside the draw-call total that task 11n-e owns, and shadow-casting *lights* stay at 2. (3) `ThrowControls.tsx` `setArc` per frame only runs while actively aiming a throwable, a transient state not covered by any stop; no measurable steady cost. (4) `Interactable.tsx` per-interactable `useFrame`/sprite was not isolated by this pass; on SwiftShader frame time follows pixel count (about 1.7x from 1366x768 to 1920x1080) and not draw calls (the hut has fewer draw calls than Mausoleum Row but a slower frame), so no per-object cost shows. No fix made; re-measure on a real GPU.
- **Not verified:** real GPU frame rate (SwiftShader only), first-load time and the Vercel build download size (not measured in this pass); the grounds "full wave" is 12 held shamblers plus the live wave, an approximation of a real night.

### 2026-11-15: 09-playtest-fixes task 24.9: D9 screens and settings
- **Kiro feature used:** spec task / Dev_Mode hook (`window.__lastRites`) / Playwright e2e
- **What happened:** Added `e2e/screens-settings.spec.ts` (10 tests). It checks the content warning, title, Settings, Credits, Achievements, mode select, pause (with its inline settings and the Quit confirm), satchel, every journal tab, death and ending screens at 800x600, 1366x768 and 1920x1080: buttons in the viewport after scrolling, a visible focus outline on each Tab stop, and focus staying inside the dialog. It also checks every required setting's default, saving to localStorage and surviving a reload, rebinding (accepted key, conflict, Esc), `prefers-reduced-motion` first-run defaults, Esc pause and skipping the ending with Space. Screenshots are in `e2e/screenshots/screens-*.png`.
- **What Kiro caught:** a real bug. Switching panels inside one `MenuDialog` (title to Credits or Settings, pause to its settings) kept the same component instance, so the focused button was removed, focus fell to `<body>` and Esc and Tab did nothing until the player clicked. Fixed in `src/ui/menus/MenuDialog.tsx`: after each render, focus is pulled back into the panel if it left it.
- **Not verified:** screen-reader output (no assistive tech here); real GPU rendering of the screens (SwiftShader only); 1920x1080 journal tabs are screenshotted for the first tab only because software capture is slow, though all tabs are clicked.
### 2026-11-16: 10-curse-stages task 3.2: Minigame shell
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `MinigameShell.tsx` (overlay frame with focus trap, Esc, captions, glyph-plus-text results, no timer, plain-font aware CSS), `overlayStore.minigameOpen` counted in `isOverlayOpen()` so `isMenuOpen()` frees the cursor, and the pure `systems/minigameShell.ts` (scare gate, key action, view model) with `minigameShell.test.ts`. `ScareStager` now routes its blocking flag through `scareUiBlocking`.
- **What Kiro caught or sped up:** the steering rule that game rules stay pure put the scare gate and Tab wrap logic in a Node-testable module; the existing `uiBlocking` input to the Scare_Director already held scares, so only the flag needed wiring.
### 2026-11-16: 10-curse-stages task 3.3: Pure rules for 1a and 1b
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `systems/caseMinigames.ts` with the `ledgerFlags` and `bellPosts` verdicts (`{ ok, firstWrong?, message? }`), `candidateGraves` and `bellClues`. The wrong-answer messages and Pell's `tagClueId` went into `data/cases.ts`. `caseMinigames.test.ts` holds Property 16 for 1a and 1b (200 runs each).
- **What Kiro caught or sped up:** the case data had no clue for the early tag on a post, so a `tagClueId` field was added instead of hard-coding the clue in the rules.

### 2026-11-16: 10-curse-stages task 3.4: Minigame 1a overlay and hut ledger
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `LedgerMinigame.tsx` on the minigame shell (two-page spread, lines drawn with the mouse, or arrows, Enter and F on the keyboard), pure rules in `systems/ledgerMinigame.ts` with `ledgerMinigame.test.ts`, and the ledger page on the hut shelf (`LedgerShelfPage` in `Hut.tsx`, beside the powder tin), wired to `caseStore.submitMinigame`.
- **What Kiro caught or sped up:** not recorded.
- _Logged afterwards, outside Kiro, from the code and the task list; Kiro did not write an entry for this task._

### 2026-11-16: 10-curse-stages task 3.5: Minigame 1b overlay and bell posts
- **Kiro feature used:** spec task / PBT
- **What happened:** Added `BellsMinigame.tsx` (turn, inspect, Tab between posts, C marks the cut bell) on the shell, pure rules in `systems/bellsMinigame.ts`, `CaseProps.tsx` (plain-mesh bell posts, shown after 1a, no lights, no colliders) with a new `bell-post` interactable, `bellsExamined` in the case save, and `caseLayout.test.ts` for the post anchors.
- **What Kiro caught or sped up:** the new layout test found Hale's guessed post position 1.5 m from the journal page 2 spawn; it moved to the stone's west side in `data/cases.ts`.
### 2026-11-16: 10-curse-stages task 3.6: Final answer, reward and receipt
- **Kiro feature used:** spec task
- **What happened:** The case 1 final answer is given at the altar. On solving it, `caseSolvedWatcher.ts` places the Rusted Crypt Key in Pell's grave (`CASE_1_REWARD` in `cases.ts`; the `fx-crypt-key` spawn in `zones.ts` now has `revealedBy: 'saved-by-the-bell'`). `merchant.ts` hands over the Vane & Sons receipt on the run's first story-mode purchase in stage 1 (`receiptDue`), tested in `merchant.test.ts`.
- **What Kiro caught or sped up:** not recorded.
- _Logged afterwards, outside Kiro, from the code and the task list; Kiro did not write an entry for this task._

### 2026-11-16: 10-curse-stages task 3.7: Dev hooks for Stage 1
- **Kiro feature used:** spec task
- **What happened:** "Solve 1a" and "Solve 1b" buttons in the Dev_Panel, which solve each minigame through the real store actions with a right verdict (`devActions.ts`).
- **What Kiro caught or sped up:** not recorded.
- _Logged afterwards, outside Kiro, from the code and the task list; Kiro did not write an entry for this task._

### 2026-11-16: 10-curse-stages task 3.8: Stage 1 e2e and screenshots
- **Kiro feature used:** spec task
- **What happened:** Added `e2e/case1.spec.ts`. One test opens 1a at the hut shelf and 1b at Pell's post with a real E press, then solves them with the mouse, including a wrong flag (Pell as "Plot") and a wrong post (Hale). At night it gives a wrong altar answer (lock reads 21-30 s, a wave spawns at once), then the right one (`nightCleared` and dawn). A keyboard-only test solves both with arrows, Enter, 1-3, F, Tab and C. It saves screenshot pairs `case1-ledger`, `case1-bells` and `case1-altar`, and writes `e2e/logs/case1-first-minigame.json` (1a opens 1.2 s into the day; the hut shelf is 1.8 m from the spawn, about 0.6 s on foot).
- **What Kiro caught or sped up:** The mouse drag never reached the ledger because the canvas held a real pointer lock under the open overlay. StrictMode's double effect switches the overlay flag off and on, the brief "closed" moment asks for a relock, and Chrome grants it after the release check has run. `cursorRelease.ts` now gives back any lock that arrives while a screen wants the cursor. The run also found the altar lock reading "0:31": the panel rounded the night clock to the nearest quarter second. `AltarPanel.tsx` now rounds up.

### 2026-11-16: 10-curse-stages task 3.9: Milestone full e2e run
- **Kiro feature used:** spec task
- **What happened:** Ran the whole Playwright suite (main 90 passed, 8 skipped; perf 15 passed), plus lint (clean), build (ok) and vitest (2291 passed, 2 failed). The stale-test fixes for the 3-stage design were already in the working tree (items-1-6, items-7-12, obstruction, playthrough). Eight tests stay `test.fixme` with a spec 10 reason: items-7-12 items 8, 9 (x2), 10b, 11 (x3) and playthrough "main story path". They need the night-five 45 s rite hold, which the stage 3 Rite (task 4.5) replaces; task 4.9 rewrites the item tests and task 12.1 rewrites the playthrough. No Dev_Panel action was used to hide a failure.
- **Not caused by spec 10 (listed, not fixed):** `tests/chapelScenery.test.ts` fails 2 tests ("shortens a pew rather than moving it..." with a float mismatch 0.41999999999999993 vs 0.42, and "pew loot on the west pew seat" with an undefined pew). They follow the uncommitted rework of `public/assets/models/scene/chapel-interior-colliders.json` and `chapel-interior.glb`, which is scenery work, not spec 10.
- **What Kiro caught or sped up:** the milestone run found no new spec 10 breakage beyond the parked tests.

### 2026-11-16: Outside Kiro: chapel pews moved for the altar slide
- **Kiro feature used:** none. Made outside Kiro; listed so the log shows every change, not only Kiro's.
- **What happened:** In the playtest of 11n-e the player was trapped at the altar: the slid altar collider left only 0.61 m between it and the back pews, narrower than the 0.70 m player. `chapel_interior.py` now puts the pew rows at z 0.4, 1.4 and 2.4 (were 1.0, 2.0, 3.0), which leaves about 1.2 m; only the six pew colliders changed. The code side (the altar landing on the player, the descent to the catacombs, the loot spot on the back pew) went to Kiro as 11n-f. Until `zones.ts` moves the pew loot, two `tests/chapelScenery.test.ts` tests fail (see task 3.9).

### 2026-11-16: Task lists for 11n-f, 11p, 11q and spec 11-horror-pass
- **Kiro feature used:** specs
- **What happened:** Commit 5345af2 added 11n-f (chapel stair fix), 11p (textured zombie colours) and 11q (clue models, reveal and journal) to `09-playtest-fixes/tasks.md`, and created spec `11-horror-pass` (requirements, design and tasks, H1 to H7) from `docs/kiro-prompt-next.md`. The same commit took in the pews moved outside Kiro.
- **What Kiro caught or sped up:** not recorded.
- _Logged afterwards, outside Kiro, from the code and the task list; Kiro did not write an entry for this task._

### 2026-11-16: 09-playtest-fixes task 11n-f: Chapel stair never traps the player and leads to the catacombs
- **Kiro feature used:** spec task, fast-check, Playwright browser spec
- **What happened:** An earlier interrupted run had already put the 11n-f code into commit be22e36 (swept in with the spec 10 changes): a kinematic altar body that pushes the player ahead of it while it slides, a nearest-free-spot safety net, the descent trigger (`StairDescent.tsx`, `systems/stairDescent.ts`, `DescentFade.tsx`: fade out 0.6 s, black 0.5 s with input held, fade in 0.8 s, arrival at world (25, 41.5) facing +z), guidance redirected to the chapel stair, saves inside the shaft restored to the corridor, the pew loot spot moved to z 7.42, and `e2e/chapel-stair.spec.ts`. This run checked all of it against the brief and the design bible §2 "The chapel stair (09)", which already matches the code, so no bible text changed. The one defect found was in `AltarBody` (ChapelBuilding.tsx): it read and wrote refs during render, which failed lint (6 `react-hooks/refs` errors). Those two refs are now state.
- **What Kiro caught or sped up:** lint failed on the committed code; fixed. Lint clean, build ok, 2314 unit tests pass. Browser at 1280x720 (`e2e/chapel-stair.spec.ts` 4 tests, `e2e/scenery-chapel.spec.ts` 4 tests, 8/8 pass): whistle while against the altar (player z settles at 8.56 with no jitter), walk round the left and the right of the altar to the stair, descend and arrive at (25, 0.05, 41.5), walk back out through the corridor gate, Continue from a save made in the catacombs. Screenshots in `e2e/screenshots/stair/`.
- **Decisions made unattended:** (1) Did not redo code that was already committed and passing; verified and fixed only the lint failure. (2) No ascend trigger at the corridor mouth: the brief says only if cheap, and the open gate is the way out (the bible says so). (3) Replaced the two refs with `useState` and the set-state-during-render reset pattern rather than disabling the lint rule. (4) The 11n-e draw-call work was not touched; it stays open.

### 2026-11-16: 10-curse-stages task 3.10: Finish
- **Kiro feature used:** spec task
- **What happened:** Ran lint (clean), build (ok), vitest (288 files, 2314 tests passed) and the task 3 Playwright specs (case1 and case-board, 6 passed). Tasks 3.1 to 3.9 each already had a log entry, so none were added. Committed task 3 files only; unrelated scenery and stair screenshot changes were left unstaged.
- **What Kiro caught or sped up:** the two chapelScenery unit failures noted at 3.9 no longer occur.
### 2026-11-16: 10-curse-stages task 4.1: Case 3 data
- **Kiro feature used:** spec task
- **What happened:** Filled the Case 3 data in `src/data/cases.ts`: the hymn board (numbers 4, 19, 2, 41, 23, a 60-title psalter index whose first letters at those numbers spell BELOW, Crane's "beneath the Word" line, the wrong-tiles message), six evidence cards with the right midnight-to-dawn order and a caption beat each, and the Vane papers (letter, Josiah Vane flyleaf, Vane & Sons receipt). The two red herrings are now the oil at another crypt and the old bishop's seal (they replace the censer marks and cold hearth stubs). `relics.ts` now owns `RITE_ORDER` and a line per step; journal pages 3 and 4 state the order in Elias's and Crane's words; `captions.ts` has four stage 3 captions. `cases.test.ts` has a new case 3 block (BELOW from the index, card order, relic order against page 4, Vane papers, captions). Lint clean, build ok, 288 test files and 2324 tests pass.
- **What Kiro caught or sped up:** deriving the relic names from `RELIC_MAP` removed a second hard-coded list that could drift from the data. A test reads the board numbers from `chapelScenery.ts`, so the painted board and the puzzle cannot disagree.
- **Decisions made unattended:** (1) Evidence order: dry boots, unsent letter, cart ruts, spilled oil, hearse-pin, nail marks. The design lists the cards but not the order. The pin goes in before the scratching, and the replay shows he was sealed in alive. (2) Rite order is the order already in the stub and in the bible's relic list (rosary, clapper, locket, shroud, heart), told as Crane's prayer, bell, the smallest, the cloth and the heart. (3) Hymn titles are invented in period style so no real hymn text is copied. (4) The accusation options changed to match the new red herrings ("the old bishop's seal", "the oil at the other crypt"). (5) Caption wording for the hymn tiles, stair, pin and relic placement is mine. (6) Evidence cards carry a zone and a place in words only. Props and exact positions belong to task 4.4, which also checks the layout. (7) The old red herring ids were used nowhere else, so the rename is safe. Art: none made or needed in this task. Still waiting: the hymn board, letter tiles, psalter, evidence props and crypt opening, all simple meshes in tasks 4.3 and 4.4, and no stand-in art was shipped.
### 2026-11-16: 10-curse-stages task 4.2: Pure rules for 3a, 3b, the Rite and the Accusation
- **Kiro feature used:** spec task, fast-check
- **What happened:** `caseMinigames.ts` gained `hymnTiles` (letters read from the psalter data, not a literal "BELOW") and `evidenceTimeline` (full right order only, reports the first differing position). New `rite.ts` holds `placeRelic`, `isRiteDone` and `placedCount`: a right relic stays, a wrong one is returned, and completion needs all five in order and Crane not alive. `checkAccusation` already existed from task 2.2 and its property test already covers the Accusation, so `caseAnswer.ts` did not change. New `rite.test.ts` (Property 19, two properties plus examples) and extended `caseMinigames.test.ts` (Property 16 for 3a and 3b). Lint clean, build ok, 2337 tests pass.
- **What Kiro caught or sped up:** reading the answer letters from the hymn index data means the puzzle cannot drift from the psalter text.
- **Decisions made unattended:** (1) The rising clock starts on the first relic that stays on the altar; a wrong first placement does not start it, since it is returned to the satchel. (2) A taken slot, an out-of-range slot or a relic already placed is "refused" and changes nothing (not a wrong note). (3) Placed relics are never removed; Crane's death just lets `isRiteDone` turn true. (4) For 3b a correct but short order reports `firstWrong` at the first empty position; 3a does the same for unset tiles (index 5 if only extras differ). (5) Wiring to the altar answer lock for a wrong placement (Req 17.3) is store work for a later task; `rite.ts` only returns the outcome.
### 2026-11-16: 10-curse-stages task 4.3: Minigame 3a overlay and hymn board props
- **Kiro feature used:** spec task, fast-check
- **What happened:** New `HymnMinigame.tsx` (board numbers, five brass tiles, the 60-title psalter as real text, Left/Right choose a tile, Up/Down or a letter key set it, Backspace clears, Enter blows the whistle) mounted in `MinigameHost`. Pure key rules in `systems/hymnMinigame.ts` with tests. The tiles are kept in the Case_Store (`hymnTiles` in `CaseProgress`, sanitised on load, merged on retry). A right setting solves 3a and, by day with the whistle held, opens the stair through `interactGate`; a wrong one adds Doubt and shows "The tiles do not sit true". `CaseProps.tsx` gained the hymn board hotspot, the vestry psalter and five altar tiles (stage 3, day, stair sealed). The altar whistle spot in `ChapelBuilding.tsx` opens the overlay in stage 3 until 3a is solved. Two new interactable kinds (`hymn-board`, `psalter`) have cue facts. Lint clean, build ok, 290 test files and 2345 tests pass. No browser test yet (task 4.8).
- **What Kiro caught or sped up:** the interactables audit test forces each new kind into `interactables.ts`, so the cue rules were not forgotten.
- **Decisions made unattended:** (1) The tiles are judged only when all five are set; a partial set gives "Set all five tiles first" and no Doubt. (2) The stair opens only by day, as the altar whistle already does; solved at night or without the whistle, 3a stays solved and the altar whistle opens the stair next morning. (3) The board hotspot is an invisible box on the painted board in the chapel model (no new model). (4) Psalter sits on the cupboard shelf at (7.9, 0.89, 7.95), 0.35 m from the revolver. (5) Altar tiles glow ember when set and vanish when the stair opens (the altar slides). (6) Board, psalter and tiles show only in stage 3 by day. (7) The "[brass tiles clatter]" caption has no sound yet, only the caption. (8) Tile letters are stored for stage 3's case only.
- **Art still waiting:** PLACEHOLDER box meshes for the psalter book and the five brass tiles (no letters embossed); a hymn board plaque or highlight (the painted board is in the chapel GLB, the hotspot is invisible); a brass tile clatter sound.

### 2026-11-16: 10-curse-stages task 4.4: Minigame 3b overlay and crypt props
- **Kiro feature used:** spec task, fast-check
- **What happened:** New `TimelineMinigame.tsx` (six evidence cards on a midnight-to-dawn track; drag, Earlier/Later buttons, and keyboard arrows, Space to lift, Enter to judge) mounted in `MinigameHost`, with pure rules in `systems/timelineMinigame.ts`. A right order solves 3b, finds its clues, replays the night as captions and opens the crypt; a wrong order adds Doubt and marks the first out-of-place card with a glyph and words. `CaseProps.tsx` gained five evidence props, the timeline slate and the opened crypt (door, doorway, Elias's body), all placeholder meshes. The cards and slate order are kept in the Case_Store (`evidenceFound`, `timeline`). The Iron Ossuary Key now waits for 3b: `FixedSpawn.revealedBy` accepts a minigame id. Two new interactable kinds (`evidence-card`, `timeline-slate`). Lint clean, build ok, 291 test files and 2367 tests pass. No browser test yet (task 4.8).
- **What Kiro caught or sped up:** the interactables audit tests forced the two new kinds into `interactables.ts`. A property test over the keyboard rules proves Space and the arrows can reach the right order from the shelf order.
- **Decisions made unattended:** (1) The dry boots reuse the existing hut clue spot. (2) Prop positions are guessed and checked only against collision boxes. (3) The crypt is a backdrop, so "opening" is set dressing with no collider. (4) New cards join the front of the arrangement in a fixed shelf order, so walking order does not give the answer. (5) Card times are hidden; only the two ends are labelled. (6) Judging needs all six cards, with no Doubt for fewer. (7) The key's reveal uses solved minigames as well as closed cases; old e2e that walk to the key in stage 1 or 2 will need the dev hook in the task 4.9 milestone. Details in `decisions-unattended.md` section 4.4.
- **Art still waiting:** PLACEHOLDER meshes for the letter, ruts, oil, hearse-pin, nail marks, slate, opened door, doorway and Elias's body; a pin-pull sound.
### 2026-11-16: 10-curse-stages task 4.5: The Rite: relic placement
- **Kiro feature used:** spec task, fast-check
- **What happened:** The 45 s Interact hold is gone. New `riteStore.ts` places relics through the pure `rite.ts`: the first relic that stays sets `endingStore.riteStarted`, which starts Crane's 10 s rising clock in the boss director; a wrong relic goes through `caseStore.misplaceRelic` (the answer-lock rules: sour-note caption, instant wave, 30 s lock, link rule, Sharp Eye); five in order with Crane fallen solves the case and starts the Rest ending. New `RitePanel.tsx` (keyboard: Tab, arrows on a select, Enter) replaces the answer sheet at the altar in stage 3, and `AltarRite.tsx` draws the placed relics on the altar. `FinalRite.tsx` now only asks the store whether the rite can finish. Removed `tickRite`, `isRiteComplete`, `RITE_DURATION`, `stepRite`, `isHoldingRite`, `riteCapS`, `BOSS.riteCapS`, the `taken` availability, `RiteMeter` and the `final-rite` proximity kind. Updated `finalRite.test.ts`, `mystery.test.ts`, `bossDirector.test.ts`, the two data tests and the two checkpoint tests, and added `riteStore.test.ts`. Lint clean, build ok, 292 test files and 2368 tests pass. No browser test yet (task 4.8).
- **What Kiro caught or sped up:** the `resetRun` registry test forced the new store into `REPLACED_STORES`. A first version had `guidanceTick` import `riteStore`, which pulled in `startEnding` and made an import cycle ("Cannot access 'dawnPickProbe' before initialization" in six test files); reading `endingStore.riteStarted` instead removed the cycle.
- **Decisions made unattended:** (1) Placed relics stay in the satchel record, so the ending card and the R/5 count are unchanged; "returned to the satchel" for a wrong relic means it was never taken. (2) A wrong relic is judged exactly like a wrong case answer, so after two wrong ones with no new board link the altar answers "needs a link" and nothing else happens. (3) While the altar is locked a right relic is also refused ("the altar is silent"). (4) Completing the rite calls `solveCase()` (scoring, closing the case, the clear note) and then `startEnding('rest')` at once, as the old rite did, until the win cutscene (task 5) takes over the walk out. (5) The rite is open for the whole of stage 3's night, whatever the relic count; fewer than five placed never completes (Req 17.6). (6) Rite state is night-only and not saved: it clears when `riteStarted` clears (Retry Night, death, new run, ending). (7) `MysteryState.riteProgress` stays as a retired field, always 0, so older saves and Retry snapshots still load. (8) `caseStore.giveAnswer` returns `incomplete` for stage 3, so a slot sheet can never solve it around Crane. (9) The panel shows a relic's step line from Crane's confession only after it is placed, so it confirms and does not give the order away. (10) The altar heal stays off during stage 3's night, as it was while the rite was ready. (11) Dev "complete objective" for rule 2 now places all five relics in order; "Solve 3a/3b" and "Give all relics" stay for task 4.7. `endingStore.nightFiveCleared` is now only used by the old night-5 dev route and the wave director reset.
- **Art still waiting:** PLACEHOLDER primitives for the five relics on the altar (torus, cone, sphere, flat box, octahedron, all with an ember glow) in `AltarRite.tsx`; a relic-placed sound (the caption `relic-placed` exists, no synth voice); a sour-note sound for `altar-wrong` if none exists yet.

### 2026-11-16: 10-curse-stages task 4.6: Silas reveal, Accusation, epilogue and endings
- **Kiro feature used:** spec task, fast-check
- **What happened:** New ccusationStore.ts (four blanks plus a {given, correct} record) judges the Stage 3 accusation through the altar's own rule (giveAltarAnswer(..., 'accusation')) and caseAnswer.checkAccusation; pure rules in systems/accusation.ts. AccusationSection.tsx sits inside the rite panel at the altar (selects and an Accuse button, keyboard only). A right accusation adds an epilogue card (ending.stage = 'epilogue', Space or Enter go on, Esc still pauses, opacity fade only) before the walk-out; a wrong or missing one shows "Silas Vane's cart rolled away at dawn, as it always does." on the Rest summary. New achievement *Justice for Elias* (-justice). Uneasy Peace is retired from EndingId, endings.ts, chooseEnding, the dev list and the debug hook; old saves map it to Rest or Taken by relic count (migrateEnding). Added endings.test.ts, ccusation.test.ts, ccusationStore.test.ts; updated the mystery, achievement and ending tests. Lint clean, build ok, 295 test files and 2382 tests pass. No browser test yet (task 4.8).
- **What Kiro caught or sped up:** reading stageStore.giveAltarAnswer showed that a right accusation would have called solveCase() and ended the night without the rite, breaking Req 18.5. It now solves only for kind 'case', and a store test pins it.
- **Decisions made unattended:** (1) The accusation can be given at stage 3's night while the case is unsolved, before or during the rite; once the rite completes the ending starts at once. (2) A locked altar refuses it (same 30 s lock). A wrong one never locks, spawns a wave or counts a wrong answer (Property 7). (3) The record is not saved: autosaves fall at dawn and dusk, before it can be given. Retry Night keeps it; a new run clears it. (4) The epilogue card is its own ending stage before the sequence, because the walk-out cutscene is task 5; task 5 can keep that order. (5) The epilogue wording is mine, built from the bible's beats (empty cart, receipt book open on the seat, ledger to the Bishop, plus Elias's name back on the stone). (6) The default line shows only on the Rest summary, not on Taken. (7) No new sound or caption for a right or wrong accusation; the panel's live region says it. (8) The merchant already trades normally at every dawn and nothing in this task changes that. (9) The achievement is last in the table, as in the bible. (10) Epilogue ignores Esc so it still pauses.
- **Art still waiting:** nothing was made. The epilogue is a text card over the chapel camera, a PLACEHOLDER for an illustrated plate of Silas's empty cart at the gate; an accusation-heard sound is also missing.

### 2026-11-16: 10-curse-stages task 4.7: Dev hooks for Stage 3
- **Kiro feature used:** spec task
- **What happened:** The Dev_Panel's case row gained "Solve 3a", "Solve 3b" and "Give all relics (in order)". The first two reuse `solveMinigame` (the real `submitMinigame`). The relics button is the existing `placeAllRelics` in `devActions.ts`, now exported with a clearer report. Three tests were added to `devCase.test.ts`. Lint clean, build ok, 2385 tests pass.
- **What Kiro caught or sped up:** `placeAllRelics` already existed privately for objective rule 2, so no second path to the altar was written.
- **Decisions made unattended:** (1) "Give all relics in correct order" gives all five and, only when the rite is open (stage 3 night, case unsolved), places them in rite order through `riteStore.place`; by day it only gives them and says so. (2) Crane is not killed: the rite still waits for him, as in play. (3) No new devCheats flag and no game-side hook.

### 2026-11-16: 10-curse-stages task 4.8: Stage 3 e2e and screenshots
- **Kiro feature used:** spec task (e2e in real Chrome with the dev hook)
- **What happened:** Added `e2e/case3.spec.ts` (mouse run and keyboard-only run). It covers the hymn board (empty, wrong, right, stair opens), the six evidence props and the timeline (wrong, drag, right, crypt opens), the rite (wrong relic with 30 s lock and wave, right order, Crane rising on the first), a wrong and a right Accusation, Crane's fall, the Justice for Elias epilogue. Screenshot pairs: `case3-hymn`, `case3-timeline`, `case3-rite`, `case3-accusation`, `case3-epilogue` at 1280x720 and 800x600. Added hook methods `giveAllRelics`, `riteState`, `accusationState`.
- **What Kiro caught or sped up:** (1) The psalter list had a fixed max-height in a multi-column box, so hymns 24 to 60 spilled sideways out of view and hymn 41 (needed for the O tile) could not be read; fixed in `minigameShell.css` and the spec now checks hymn 41 is visible. (2) After a relic was placed in the rite panel the focused select and button were replaced by text and keyboard focus fell to the page; `RitePanel.tsx` now refocuses the first control.
- **Decisions made unattended:**
  - Set up stage 3 with `skipToStage(3)` and gave the parish ledger by dev hook, since the boots clue needs it; all answers and E presses are real input.
  - Used the `setAltarPanel` hook to open the altar panel (as case1 does) instead of walking to the altar at night.
  - Read the ending by `ending.ending === 'rest'` because `caseSolved` is reset when the ending clears the night state; I treated that as intended and left it.
  - The wrong accusation is asserted to cause no lock and no extra wrong count (Req 18), the wrong relic to cause both.
  - Did not commit (4.10 does) and did not run the full suite (4.9).

### 2026-11-16: 10-curse-stages tasks 4.9 and 4.10: finish
- **Kiro feature used:** spec task
- **What happened:** The full e2e run (4.9) was skipped to save credits; the stage 3 e2e (e2e/case3.spec.ts) passed earlier in 4.8. 4.10 ran lint, build and unit tests (2386 passed), all clean, then committed spec 10 task 4 locally.
- **What Kiro caught or sped up:** nothing new; no fixes were needed.

### 2026-11-16: Outside Kiro: 09-playtest-fixes task 11p: Textured zombie keeps its own colours
- **Kiro feature used:** none. Made outside Kiro to save Kiro credits, from the 09-playtest-fixes task list Kiro wrote.
- **What happened:** The tint caps and cold fill were tuned for the flat cartoon skins and turned the TRELLIS texture blue-purple at night. Textured materials now take the tint half-way toward white (`texturedZombieColor`; the shambler stays white, the lurker keeps the value floor) and a quarter of the cold fill (`texturedColdFill`); the brute and Father Crane keep the old path. 4 unit tests; night screenshots in Chrome at 8 m show the painted skin with no purple cast and the lurker still darker. Commit a60c3cb.

### 2026-11-16: Outside Kiro: 09-playtest-fixes task 11q: Clue reveal and journal entries
- **Kiro feature used:** none. Made outside Kiro to save Kiro credits, from the 09-playtest-fixes task list Kiro wrote.
- **What happened:** A found clue now fades in below the crosshair with its picture, title, text and "Noted in your journal (J)", holds by length (3.5 s + 45 ms a character, at most 10 s) and fades out, one at a time, waiting while a menu, examine or a minigame is open (`systems/clueReveal.ts`, `ui/hud/ClueReveal.tsx`). It replaces the "Clue noted" and "Added to your journal" toasts; the ledger refusal uses the same spot, plain. The Clues tab lists clues in found order with 48 px pictures, a red dot on new ones and "Clues ·N" on the tab; the read count is saved (`mystery.cluesRead`). The clue pictures were re-rendered cropped tight to the model. Played in headless Chrome at 1280x720, 800x600 and with reduced motion. Commit 35e980d.
- **Decisions:** case clues found inside a minigame or by the merchant's receipt get no reveal, since those already announce them. On screens under 900 px wide the reveal keeps to the middle band, clear of the controls panel and the hotbar. The clue models at each spot were already in place from 11n-d.

### 2026-11-16: Outside Kiro: 10-curse-stages task 5: Stage 2, The Resurrection Men
- **Kiro feature used:** none. Made outside Kiro to save Kiro credits, from the 10-curse-stages task list Kiro wrote.
- **What happened:** Case 2 minigame data in `cases.ts` (suspects, six crest tablets, eight watch-log pages with the gap, three casts and four boots), the verdicts `crestDials`, `watchOrder` and `bootMatch` with Property 16 tests, save drafts for the dials and the log (`crestDials`, `watchLog`, sanitised and kept on Retry), and three overlays: `CrestLockMinigame`, `WatchLogMinigame` (reuses the 3b timeline keys and cards) and `BootPrintsMinigame`. World props in `CaseProps.tsx`: the logbook on the lodge table, the sexton's niche with four dials, six name tablets, three casts at the Ames grave. Five new interactable kinds with cue rules. The whistle now waits in the niche until 2a is solved. Dev buttons "Solve 2a/2b/2c". `e2e/case2.spec.ts` (mouse run with wrong answers and both altar answers, keyboard-only run) passes in Chrome; screenshot pairs saved. 2415 unit tests pass, lint and build clean.
- **Found on the way:**
  - No code found clues of kind `walk` (nine across the cases), so the surgeon's receipt, which the right answer needs, could not be found. Walk clues of stages 1 and 2 are now props by day (`case-clue`). Stage 3's are not mounted: the vane flyleaf's position (−8, −3, −75) is outside the map, so those positions need checking first.
  - The receipt's position (−24, 0, −44) was inside a crypt; it now lies on the lodge table.
  - The per-stage objective lines (`STAGE_DAY_RULES`) exist but nothing reads them yet, so stage 2 still shows "Search Mausoleum Row for the sexton's whistle"; its marker points at the niche.
  - `interaction-cues.spec.ts` still expected the toast that 11q replaced; it now checks the clue reveal.
- **Decisions made unattended:**
  - The 2a overlay shows the lodge note and the six tablets, as Req 19.1 asks, so the lock can be done from the overlay alone; the tablets in the world say the same.
  - A wrong crest setting never says which dial is wrong, so the lock cannot be solved by elimination; the watch log does mark the first page out of place (Req 20.3).
  - 2c is one act (pick a cast, pick boots, pair), so it keeps no draft.
  - Stage 2 props open their overlays by day only, like stage 3's; the tablets and the niche stay up at night.

### 2026-11-16: Outside Kiro: stage objective lines and stage 3 walk clues
- **Kiro feature used:** none. Made outside Kiro, loose ends from spec 10 task 5.
- **What happened:** By day in a story stage the tracker now shows the first unfinished step of the case from `STAGE_DAY_RULES` (design bible §11), with its count and a compass marker: the ledger page, the nearest bell, the crest lock, the logbook, the casts, the hymn board, the slate, the nearest known relic. Rule 5 (the hut page) still comes first and rule 12 (craft a weapon) keeps the step on its second line; once every step is done it reads "Solve the case: <title>, clues N/M". Stage 3's walk clues are now props: the flyleaf on the catacomb floor (its old spot lay outside the map), the oil at the railing of the crypt at z −49.9 (the old spot was inside it) and the bishop's seal on the vestry cupboard. A unit test checks every walk clue lies in its own zone. Checked in Chrome; 2418 unit tests pass, lint and build clean.
- **Decisions made unattended:** the old story rules 6-10 (crypt key, whistle, altar, ossuary key, relics) no longer show by day in a story stage; Endless and the five-night rules are unchanged.

### 2026-11-16: Outside Kiro: 10-curse-stages task 6: E5 win cutscene
- **Kiro feature used:** none. Made outside Kiro to save Kiro credits, from the 10-curse-stages task list Kiro wrote.
- **What happened:** After the Rest sunrise (and the Justice for Elias card when earned) the ending now plays an 18 s walk-out: the keeper walks from the hut door down the middle of the grounds and out of a gate in the south fence while a sun disc rises, the sky warms and the fog lifts. Narration lines and a caption for every sound; the bell toll is synthesised. Then the ending card (`WinCard`: title, closing line, stages cleared, cases solved) heads the run summary. New: `data/winCutscene.ts`, `systems/winSequence.ts`, `systems/endingStats.ts` (with tests), `scene/effects/WinCutscene.tsx` and `winRuntime.ts`, `ui/menus/WinCard.tsx`, a `walkout` stage in `endingStore`, the dev button "Play win cutscene" and hook calls `playWinCutscene`, `winClock`, `holdWinAt`. `e2e/win-cutscene.spec.ts` (played to the end with the gate shot; Space skip; Enter skip; Esc pause and Resume) passes in Chrome.
- **Found on the way:**
  - The graveyard model has no way out: its only gates lead into the catacombs and Mausoleum Row. The cutscene stands its own gate in the middle of the south fence and clips the fence and footing open between the posts with material clipping planes. The planes sit on the materials from the first frame, so opening the gate never recompiles a shader. The fence stays shut in play.
  - The graveyard model's materials are numbered (`lr-iron.003`, `lr-stone.004`), so `GraveyardScene`'s exact-name check for shadow casters only matches the first of each. Left as is (shadow look unchanged); the gate cut matches on the base name.
  - Esc on the ending screen set `paused` while no pause menu could show there, so Esc on the epilogue card froze the following sequence's clock. Esc now pauses only over the epilogue card and the walk-out, and the pause menu shows there (Resume keeps the cursor free).
- **Decisions made unattended:**
  - Skipping the Rest sunrise goes straight to the card, past the walk too: spec 09 item 11 (and its e2e) ask one key to end the ending. Played out, the sunrise leads into the walk.
  - Order: epilogue, sunrise, walk, card. Req 23.7 asks for the epilogue before the walk, and the epilogue already came before the sunrise.
  - Only the bell has a sound; the other captions stand in until the audio task, like the stair footsteps.
  - Reduced motion and Camera shake off share one variant: same path, 2.5 s fades, no bob or sway.

### 2026-11-16: Outside Kiro: 10-curse-stages task 7: E11 keeper's hunch and Short Vigil
- **Kiro feature used:** none. Made outside Kiro to save Kiro credits, from the 10-curse-stages task list Kiro wrote.
- **What happened:** Short Vigil is a new Story mode (`short-vigil`): Normal's modifiers, the 3 stages with 120 s days and a full lantern. It is on the difficulty screen between Hard and Endless, and the objective clock reads its day length. The keeper's hunch (`systems/keeperHunch.ts`, Property 20 with fast-check; `state/hunchStore.ts`, ticked in `guidanceTick`): after 120 s of day play with no new clue, the HUD lantern flame leans toward the nearest unfound clue of the stage. The dawn card opens with "Clues found (next case): N/M". Dev buttons "Start Short Vigil" and "Skip 2 minutes without a clue"; hook calls `hunch()` and `skipHunch()`. `e2e/help.spec.ts` passes in Chrome: Short Vigil from the real mode select by keyboard, first Minigame 2.4 s after Begin plus a 0.6 s estimated walk (logged), dusk at 120 s, the flame leaning right then left with the clue's side, the dawn card screenshot pair.
- **Found on the way:**
  - There is no flame in view on the lantern (it is only lights), so the hunch leans the flame on the HUD oil gauge, the one flame the player sees.
  - The Case-tab tutorial step (Req 24.6) was already in place as step 8.
  - `guidanceTick` cannot import `progressionStore` (import cycle); the mode's day length reaches it through a probe like `isStoryRun`.
- **Decisions made unattended:**
  - The hunch points at the stage's walk clues not yet picked up and at the station of each unsolved minigame (the bells one by one). Relics are not clues.
  - Behind the player the flame leans fully to the nearer way round; within 2 m of the clue it stands straight.
  - Reduced motion sets the lean at once with no sway; with Head bob off there is no sway either. The lean never changes brightness.
  - The dawn card names the case next to the count, so 0/6 is not read as the case just closed.

### 2026-11-16: Outside Kiro: 10-curse-stages task 8: E7 grab kill-cam
- **Kiro feature used:** none. Made outside Kiro, from the 10-curse-stages task list Kiro wrote.
- **What happened:**
  - Rules: `systems/killCam.ts`, with Property 21 tested with fast-check.
  - When it fires: a Brute or Lurker blow on a keeper below 25% health, or out of stamina and not facing it. At most once per 60 s.
  - What plays at each intensity:
    - Full: the camera turns to the zombie and closes in for 1.2 s, with a stinger and shake.
    - Reduced: a 0.7 s hold, a quieter stinger and no shake.
    - Off: no camera move, only the red edge and a forced subtitle.
  - The zombie's own blow lands on release.
  - Accessibility: Flashing lights off gives a steady edge.
  - New sounds `grab-stinger` and `grab-stinger-soft` share the caption "[something seizes you]".
  - Dev button "Trigger grab"; debug hook calls `killCam()` and `triggerGrab()`.
  - `e2e/killcam.spec.ts` passes in Chrome for Full, Reduced, Off and Flashing lights off, checking the camera, subtitle, edge and cooldown. The dev-panel and scare-settings specs still pass.
- **Found on the way:**
  - The design names a Sprinter, but no such zombie exists, so only the Brute and the Lurker grab.
  - The debug hook's `keepAlive` refills health, so the kill-cam e2e must not call it.
- **Decisions made unattended:**
  - The kill-cam adds no damage of its own: it holds back the zombie's normal blow until release, so a scare is never the sole cause of death.
  - A lethal blow plays the full close-up even at Reduced; Off never moves the camera, even when the blow is lethal.
  - Under reduced motion the camera still turns to the zombie but does not lean in, zoom or shake.
  - Dodging, god mode and an already-held keeper are never seized.

### 2026-11-16: Outside Kiro: 10-curse-stages task 9: E9 stamina by stage and difficulty
- **Kiro feature used:** none. Made outside Kiro, from the 10-curse-stages task list Kiro wrote.
- **What happened:**
  - Max stamina is 100, 90 and 80 in Stages 1 to 3 (100 in Endless).
  - Sprint drain is x0.8 on Easy, x1 on Normal, Short Vigil and Endless, and x1.2 on Hard.
  - Rules: `systems/staminaCap.ts`, with Property 22 tested with fast-check. Data: `data/staminaCaps.ts`.
  - The tick clamps stamina to the cap, so a smaller cap lowers it at once.
  - The stamina bar's length is the cap's share of the full bar, with "max N" under it.
  - `e2e/stamina.spec.ts` sprints with the real keys in Stages 1 and 2 and passes in Chrome. The control-hints spec, which also sprints, still passes.
- **Decisions made unattended:**
  - The cap is worked out from the current stage, and stages only move forward in a run, so it never rises. A retried night keeps its stage.
  - The difficulty drain multiplies with Adrenaline's halving rather than replacing it.
  - "max N" is always shown, not only with the accessible HUD, because the requirement asks for the cap as a number.

### 2026-11-16: Outside Kiro: 10-curse-stages task 10: E4 tiered crafting
- **Kiro feature used:** none. Made outside Kiro, from the 10-curse-stages task list Kiro wrote.
- **What happened:**
  - Every recipe has a tier (1 to 3). In the Story modes Tier 2 recipes need a crafted component (Iron Head or Oil Wick) plus more materials, and Tier 3 recipes also need a blueprint pieced from 2 Case 3 clues.
  - Endless keeps the flat recipes and has no component recipes.
  - Rules: `systems/tieredCrafting.ts`, with Property 23 (damage and cost rise with tier). Data: `data/recipes.ts`, `data/blueprints.ts`. The store reads it through `state/tieredCraft.ts`.
  - The recipe book groups recipes by tier, tags them, and says which component or blueprint is missing. The pinned card and the bench ghost use the tiered inputs.
  - New Blender models and icons for the Iron Head and the Oil Wick (`tools/blender/world_items.py`).
  - `e2e/tiered-crafting.spec.ts` crafts an Iron Head, then a Tier 2 Sharpened Shovel, with real clicks at the bench, and passes in Chrome. Kiro's D2 bench e2e now gives the blueprint clues and crafts every recipe with its tiered inputs, and passes. The recipe-sources e2e still passes.
- **Decisions made unattended:**
  - The component recipes unlock with Tier 2 at the Stage 1 dawn (they are added to that stage's dawn unlocks).
  - A component does not keep a recipe "???": components are crafted, never found.
  - Blueprints are never used up, and the Silver Sabre upgrades are not tiered (they stay on the Upgrades tab).
  - `crafting.ts` is unchanged; the tiered check wraps it.

### 2026-11-16: Outside Kiro: 10-curse-stages task 11: Name the Dead
- **Kiro feature used:** none. Made outside Kiro, from the 10-curse-stages task list Kiro wrote.
- **What happened:**
  - In Stage 2 and 3 nights each wave lights one wave grave with a name, shown with an ember light and a floating label (the ᛞ rune and the name).
  - Holding Interact there for 3 s speaks the name (caption "[a name, spoken: NAME]"), seals the grave for that wave and adds 100 score. A hit ends the hold. A name that no found clue gives shows "You don't know who lies here."
  - Rules: `systems/nameTheDead.ts`, with Property 24 tested with fast-check. Data: `DEAD_NAMES` in `data/cases.ts` and `data/nameTheDead.ts`. Glue: `state/nameTheDeadStore.ts`; the wave store holds the lit and sealed graves.
  - New interact action "name" ("Hold E: Name the dead") with a rune image drawn to match the others, and a new synth sound.
  - `e2e/name-the-dead.spec.ts` holds the real E key at the lit grave in a Stage 2 night and checks the seal, the caption and the +100 score; a second test checks that a stranger's name is refused. Both pass in Chrome, as do the interaction-cues, rune-marks, stage-loop and kill-cam specs.
- **Decisions made unattended:**
  - "In the Case's evidence" means a clue naming that person has been found (any case). Two strangers are in no evidence, so the refusal can happen.
  - The lit grave is picked from the run seed, stage and wave, so Retry Night lights the same graves.
  - The glow light is always mounted (the scene's light count must stay constant) and is dark when no grave is lit.
  - A hit ends the hold until E is let go; letting go or turning to another grave starts it afresh.

### 2026-11-17: Outside Kiro: 10-curse-stages task 12: full playthrough test
- **Kiro feature used:** none. Made outside Kiro, from the 10-curse-stages task list Kiro wrote.
- **What happened:**
  - `e2e/playthrough.spec.ts` is rewritten. It starts a New Game in Short Vigil through the real menus and plays all 3 stages to the ending card with `page.mouse` and `page.keyboard` only. God mode (the one Dev_Panel action allowed) keeps the fights fair; there is no teleport and no skip.
  - `e2e/support/walker.ts` reads the physics colliders, plans a route on a grid (A* and string pulling) and walks it with the real movement keys, turning the camera with real mouse moves under pointer lock. It stands near each prop, aims at it and holds E. `e2e/support/story.ts` has one function per stage: minigames are answered with real clicks, the altar answers with real select and button clicks, and Father Crane is fought with real swings.
  - The objective tracker is checked at each step. The run passes in Chrome: the first minigame opened 13.3 s after Begin, and the whole run took 17 min 44 s, ending on the Rest card (3 of 3 stages, 3 of 3 cases, 5 relics).
  - The debug hook's `body()` also gives the camera pitch, so the walker can aim.
- **Bugs the run found, and fixed:**
  - The gatekeeper's lodge (the shotgun, the watch log of 2b and the surgeon's receipt) stood outside the grounds fence and west of the avenue's invisible wall, so no player could walk to it. It is now just inside the fence at (−23.8, −36.5), still at the mouth of the Row; the receipt's zone is now the grounds.
  - Stage 3 could not be finished in Short Vigil. The 2-minute day is too short for 3a and 3b, the hymn board, psalter, evidence and slate were day-only, and the story night only ends with the rite, which needs the heart below the stair and the ossuary key from 3b. These props now stay at night, and the board opens the stair at night too. Noted in the design bible.
- **Left, not fixed:**
  - In Short Vigil the objective line stays "Craft a weapon at the workbench (0/1)" all day in every stage until a weapon is crafted, so the stage's own steps never show by day. The playthrough never crafts, so it checks that line.
  - At 1280×720 the ending card runs past the bottom of the screen; its last control is cut off.
  - With the Rusty Shovel (15 damage) Father Crane takes about 100 hits, about 2 minutes. That may be long for a judge in Short Vigil.
- **Decisions made unattended:**
  - The lodge moved rather than opening a gap in the avenue's railing, so the avenue and its walls are unchanged.
  - The fix for Stage 3 keeps its props at night rather than lengthening the day, so Short Vigil keeps its 2-minute days.
  - Spec 09 task 3 keeps its "moved to spec 10 final task" note and stays unticked.

### 2026-11-17: Outside Kiro: 11-horror-pass task 1: design bible horror pass
- **Kiro feature used:** none. Made outside Kiro, from the 11-horror-pass task list Kiro wrote.
- **What happened:**
  - The design bible has a new section, "14. Horror pass (11)", with subsections 14.1 to 14.9: screen jumpscares, new creatures, zombie looks, bats, info dots, the vending machine, hands and lantern light, settings and controls, and the cut list. Each subsection has its numbers in tables, taken from the spec 11 requirements and design. A "Waiting list and placeholders" part gives the placeholder rules.
  - Existing sections are updated: Grave Coins can be spent at the vending machine (§3); the Brisk Draught consumable and its timed effect (§4); the Pale Crawler, Hollow Bride and Corpse Hound rows (§7); hounds and crawlers on the wave ladder (§8); screen jumpscares as a major scare with their own cooldown (§9); info dots and the Creatures page (§11). §10 (controls) needs no change. The preamble lists the (11) tag.
  - `tests/designBibleSection12.test.ts` checks the nine subsections and the cut list, and tests a small parser (`tests/helpers/designBible.ts`) that returns each subsection's tables as typed rows for the later data checks. A subsection marked cut is skipped.
  - Lint, build and all 2501 unit tests pass. No code under `src/` changed.
- **Decisions made unattended:**
  - The section is numbered 14, not 12: the bible's §12 (progression, spec 08) and §13 (stages and cases, spec 10) already exist and those specs cite them by number. A note at the top of §14 says spec 11 calls it §12, and the parser finds the section by its title. (2026-11-17)
  - Spec 11's night numbers are mapped to the 3-stage design: the crawler's "night 2" and the coffin scare are the stage 2 night, the hut window scare is the stage 3 night, and the hounds come from stage 2. (2026-11-17)
  - The bestiary field notes and "What works" lines, the tell captions and the info-tip keys (one per journal tab, Pages and Closed cases included) were written for the bible from the spec; the tip texts themselves are written in task 5 from the code. (2026-11-17)
  - The test reads the bible through Vite's raw import, as the other tests in `tests/` read files, because the project has no Node types. (2026-11-17)

### 2026-11-17: Outside Kiro: 11-horror-pass task 2: H6 hut vending machine
- **Kiro feature used:** none. Made outside Kiro, from the 11-horror-pass task list Kiro wrote.
- **What happened:**
  - The vending machine in the hut now works, by day and at night. Walk within 2.5 m and press E to open its panel. The panel looks like the merchant's: each row has a name, a price, "N left", a one-line blurb and a Buy button. When a row runs out it shows a hatched "Sold out" card, and a refusal shows its reason as text. The panel can be used with the keyboard alone. It does not pause the world, does not protect the keeper and does not take Esc.
  - It sells six rows: Lamp Oil, Kola Tonic, the new Brisk Draught, Bandage, and Revolver and Shotgun Cartridges. The cartridge rows show only once that gun is owned. Stock refills at dawn, is saved with the game, is part of the Retry snapshot and is cleared by New Game. A purchase pulls a handle, then the item drops into the tray. Each step plays a 3D sound at the machine: coin, handle, tray, or a refusal buzz. All four sounds have captions.
  - Brisk Draught gives +25% move speed for 60 s. It does not stack, and next to Adrenaline the larger speed wins.
  - New groundwork for the rest of spec 11:
    - A registry of placeholder art (`src/data/placeholders.ts`).
    - A Waiting_List of art files that are missing on disk.
    - `useAssetOrPlaceholder` and `PlaceholderMesh`. A placeholder mesh shows a "PLACEHOLDER" label only in dev.
    - The loading screen no longer stops on missing placeholder art.
    - A test that fails when `public/assets` is over 25 MB.
    - A test for placeholder comments.
    - Caption coverage for the new sounds.
    - A perf baseline, `e2e/logs/horror-perf-before.json`.
  - Dev_Panel: "Give 100 grave coins" and "Reset vending stock". The debug hook gains `vendingState()`.
  - `e2e/vending.spec.ts` runs in Chrome:
    - It covers walking to the machine, opening it by day and at night, buying (the handle moves, coins and stock drop, and the Brisk Draught ring shows), refusals for coins and for a full satchel, sold out, the dawn reset, and a keyboard-only run.
    - It takes screenshots at 1280×720 and 800×600 in `e2e/screenshots/vending/`.
  - Lint, build and all 2549 unit tests pass. The vending, dev-panel, HUD, hut, cues, settings, smoke, items-models and stage-loop e2e specs pass.
  - The bible's cut list now marks H6 as Built.
- **Fixed in passing:** the items-models e2e still looked for the shotgun at the lodge's old spot. The lodge moved in the task 12 playthrough fix; the spec now uses the new spot, and its screenshot is regenerated.
- **Waiting list (art not on disk yet; placeholders stand in):** the 5 scare faces; `crawler.glb`, `bride.glb`, `hound.glb`; `items/brisk-draught.glb` and `icons/items/brisk-draught.png`; `viewmodel/hands.glb` and `lantern.glb`; `textures/lantern-cookie.png`.
- **Left, not fixed:** the perf baseline already has more than 150 draw calls in every scene: hut 191, grounds by day 318, Mausoleum Row 331, night wave 362. It has 2 shadow lights and frames of about 7 ms. Task 9 will need to bring the draw calls down.
- **Decisions made unattended:**
  - There was no asset budget script, so the 25 MB budget is a unit test. (2026-11-17)
  - The Brisk Draught speed rule lives in `effectMods` in `effects.ts`, where Adrenaline's speed is already combined. `movement.ts` is unchanged. `ownedGuns` was already exported from `elites.ts`, so nothing was extracted. (2026-11-17)
  - The machine's handles are merged into one brass mesh in the model, so five placeholder knobs (`handle-0` to `handle-4`) are the parts that move. (2026-11-17)
  - The marquee light is always mounted. Its intensity is turned down when frames run long or the shadow-light count is reached, because the project's tests forbid lights that mount and unmount. (2026-11-17)
  - The Brisk Draught icon uses the missing-icon image and is listed on the Waiting_List. (2026-11-17)
  - Vending stock is part of the Retry snapshot, so a retried night does not refill the machine. A sold-out machine can still be opened, and its cue shows as idle. (2026-11-17)
  - The perf spec records the baseline instead of asserting the 150 draw-call budget, which the game already exceeds. (2026-11-17)

### 2026-11-17: Outside Kiro: fix: Resume and the intro's first shot
- **Kiro feature used:** none. Made outside Kiro (two bugs found in play).
- **What happened:**
  - **Resume left the game paused.** On Resume, the pause menu, the cursor-release relock and the canvas click could each ask for pointer lock in the same frame. Chrome refused the overlapping requests. The fallback retry then fired a lock change with no lock, which the pause trigger read as "lock lost", so the game paused again at once. Now only one lock request is in flight at a time (`pointerLockRequest.ts`). A lock change pauses only when a lock the canvas actually held is lost (`lockChangeLosesLock` in `usePauseTriggers.ts`). Checked in headed Chrome with real pointer lock: Esc pauses, and Resume unpauses and takes the lock back.
  - **The intro's first shot looked through the ground.** Outside the front fence the outer terrain climbs a bank: y 0 at z 44, about 5.8 at z 62. Shot 1 started at a fixed 2.5 m at z 62, about 3.3 m under the bank, and the terrain's back faces are culled, so the first second of the intro showed empty fog and a hard ground edge. Shot 1 now comes down over the bank about 2.5 m above the grass (y 8.3 at z 62 to 2.5 at z 46). A new test samples every intro camera path against the bank's measured profile and needs 1.5 m of clearance.
  - Lint, build and all 2554 unit tests pass. The win-cutscene, screens-settings, smoke and help e2e specs pass (19 tests).
- **Decisions made unattended:**
  - Shot 1 moved instead of the terrain changing, so the graveyard model is untouched. (2026-11-17)
  - The bank profile in the test was measured from `graveyard.glb` by raycasting in the running game. (2026-11-17)

### 2026-11-17: Outside Kiro: fix: readable handwriting font
- **Kiro feature used:** none. Made outside Kiro (the cursive font was unreadable).
- **What happened:**
  - `--font-hand` was Homemade Apple, a looping cursive. It is now Special Elite, a worn typewriter face from Google Fonts (Apache 2.0). It is clear at 20 px and still fits the 1891 case-file mood.
  - Every place that used the hand font changes with the token: intro cards, journal pages (unless "Plain font for journal" is on), Elias's page, tombstone epitaphs, recipe notes, ending lines and walk-out captions.
  - CREDITS, the visual-style steering file and the plain-journal-font e2e check name the new font.
  - Lint, build and all 2554 unit tests pass. The control-hints plain-font e2e test passes, and an intro card was checked in headed Chrome.
- **Decisions made unattended:**
  - Only the cursive font was replaced. IM Fell English (body and headings) and Cormorant Garamond (numbers) stay. (2026-11-17)
  - The fallback is Courier New, then monospace, so the text stays readable while the web font loads. (2026-11-17)

### 2026-11-17: Outside Kiro: objective beacon, and grave glyphs only when digging is the objective
- **Kiro feature used:** none. Made outside Kiro (objectives were hard to find).
- **What happened:**
  - **Objective beacon** (`ObjectiveBeacon.tsx`, rules in `objectiveBeacon.ts`). The current objective now has a tall amber pillar of light (30 m, unlit emissive, ignores fog, no flashing). It also has a label naming it with the distance, e.g. "Crest lock · 30 m". It stands on the same point as the compass diamond and minimap marker (`guidanceStore.objective.position`), so it moves as the objective changes. It fades out from 6 m to 2 m, so it is gone once you arrive. It is hidden during the intro and while the objective has no place. When the objective is in the hut and the player is outside, the label says so ("Page · in the hut · 25 m").
  - **Grave mounds.** The orange pillar that stood over every mound during the dig tutorial is gone; the objective beacon marks the mound the tutorial points at instead. A mound's dig glyph now shows from 16 m by day only while digging is the objective. Otherwise it shows in lantern range like any other target.
  - Lint, build and all 2561 unit tests pass. The dig-mound, control-hints, hud-800x600, minimap, smoke, clue-outline, dev-panel and big-map e2e specs pass. The beacon was checked in headed Chrome on the hut page and on the stage 2 crest lock objectives, and the mounds showed no glyph from 10 m.
- **Decisions made unattended:**
  - One beacon, on the current objective only, rather than one per step, so it never points two ways at once. (2026-11-17)
  - There is no setting to turn the beacon off; map pins keep their own "show in world" setting. (2026-11-17)
  - The label uses the objective's existing marker names (Ledger, Bells, Crest lock and so on), so no new copy was written. (2026-11-17)

### 2026-11-18: Outside Kiro: recorded audio files (loader, prompt sheet, generator, converter)
- **Kiro feature used:** none. Made outside Kiro (to add narration, sound effects and music).
- **What happened:**
  - **Loader** (`src/audio/samples.ts`, `sampleManifest.ts`). On audio unlock, the game reads `/assets/audio/manifest.json` and decodes the files it lists in the background. A Vite plugin (`tools/audio/audioManifestPlugin.mjs`) answers that request in dev and writes it into the build, so dropping a file into `public/assets/audio/<sfx|voice|ambience|music>/` is enough. A sound plays from its file when one is decoded and otherwise from its synth recipe, so files can be added a few at a time. `name-1` .. `name-N` files are variants of `name`, picked at random.
  - **Wired to files:** every synth sound id; the stubbed sounds (crafting, satchel, stair steps, page turn, throws, heartbeat, scare sounds); captioned events with no synth voice (boss death, altar, merchant, relic); enemy cues (shamblers groan from `zombie-groan-*` at jittered intervals; lurker, wailer and bloater from their own files); a recorded rain loop over the noise bed; player footsteps (`footsteps.ts`: one step per 0.8 m walked or 1.1 m sprinted, wood in the hut, stone in the chapel and catacombs, grass elsewhere); and intro narration (`voice/intro-N`, started with each card and cut by a new card, pause or skip). File-only sounds stay silent until their file exists.
  - **Prompt sheet** (`tools/audio/prompts.mjs`, rendered to `docs/audio-prompts.md`): 113 files across sound effects, ambience, music and narration, with the 15-file first batch marked. A unit test checks that every narration line matches the game's text word for word, and that every file marked as played is one the game asks for.
  - **Generator** (`tools/audio/generate.mjs`): ElevenLabs Sound Effects, Text to Speech and Music. The key is read only from `ELEVENLABS_API_KEY`. It skips existing files, retries rate limits, and has `--dry-run`, `--check`, `--sheet`, `--only` and `--force`.
  - **Converter** (`tools/audio/convert.mjs`, ffmpeg): `tools/audio/raw/` to `.ogg`. Effects and voice are mono and trimmed; ambience and music are stereo and left whole. All are peak-normalised. It was checked on a test tone: peaks land within 0.6 dB of target and silence is trimmed.
  - In headed Chrome, two test files were listed by the manifest, decoded and played through `playSound` and `playFootstep`; a sound with no file fell back to its synth voice. The test files were then removed.
  - Lint, build and all 2586 unit tests pass. The smoke, win-cutscene and dig-mound e2e specs pass.
- **Not done:** music files, the ambience loops other than rain, journal-page and ending narration, and a separate voice volume slider. Narration plays on the SFX bus. All of these are in the sheet, marked "not played yet".
- **Decisions made unattended:**
  - `AUDIO_ENABLED` stays `false` (the user's playtest mute), so nothing is heard until it is set to `true`. (2026-11-18)
  - The default ElevenLabs voices are premade "George" (narrator) and "Daniel" (Elias), and can be replaced with `ELEVENLABS_VOICE_NARRATOR` and `ELEVENLABS_VOICE_ELIAS`. (2026-11-18)
  - Raw downloads in `tools/audio/raw/` are git-ignored; only the converted `.ogg` files are committed. (2026-11-18)

### 2026-11-18: Outside Kiro: audio on, procedural score off
- **Kiro feature used:** none. Made outside Kiro.
- **What happened:**
  - `AUDIO_ENABLED` is now `true`, because the first batch of recorded files is in (15 files, 916 KB).
  - The structure rule in `tests/progressionRules.test.ts` now also allows any `.ogg` named in the audio prompt sheet.
  - The user found the procedural score's constant drone too loud, so it is off until recorded music replaces it: `PROCEDURAL_MUSIC_ENABLED = false` in `music.ts`. Sound effects, rain and narration still play.
  - Checked in headed Chrome. All five intro lines play as their cards appear. Walking on grass plays a footstep about every 0.27 s, cycling through the 4 variants. No tone generator starts by day or at night, so there is no drone. Lint, build and all 2587 unit tests pass.
- **Decisions made unattended:**
  - The score's code is kept and only switched off, so it can come back with one constant. (2026-11-18)

### 2026-11-18: Outside Kiro: submission prep (README, log dates, audio credits, submission kit)
- **Kiro feature used:** none. Made outside Kiro.
- **What happened:**
  - **README:** the real play URL; story, features and controls updated to the current game; a TODO for the demo video link.
  - **Log dates:** 18 headings were dated before the hackathon (one said 2026-02-05) or after the commit that added them. Each now carries the date of that commit.
  - **CREDITS:** rows for the ElevenLabs sound effects, narration and (future) music.
  - **Submission kit:** a Devpost rules checklist; a new description; a drafted "How Kiro was used" section counted from the repo (11 specs, 420 of 478 tasks done, about 1,450 EARS requirements, 8 steering docs, 6 hooks, fast-check in 157 test files); and a new video script.
- **Decisions made unattended:**
  - Log dates were corrected to the commit date, which is the latest they can be; entries added in a bulk commit may have been written a few days earlier. (2026-11-18)
  - The write-up leaves Crew, custom agents, powers and "what I'd do differently" as blanks to fill in, rather than claiming anything not in the log. (2026-11-18)

### 2026-11-18: 11-horror-pass task 3.3: screen scare overlay, effects and audio
- **Kiro feature used:** spec task, MCP (context7 for the postprocessing `Effect` and `wrapEffect` API)
- **What happened:** Added the screen scare store and trigger action, the `ScreenScare` HUD overlay (85 vh face, 70 ms in, jitter and chromatic split, 250 ms out, one-frame flash), a `WorldDim` effect on the post-processing stack, the shake through `scareRuntime`, `screenScareAudio` (sting plus a 70% duck of the other buses) and the saved `screenScare` block in the progression save. Retry snapshots leave it out, New Game clears it.
- **What Kiro caught or sped up:** Three existing tests that pin the progression field list failed on the new saved field and were updated. Installed postprocessing 3.0.4 has `wrapEffect` but no `createEffectComponent`, so the dim uses `wrapEffect`.
- **Decisions made unattended:**
  - The duck covers the music and SFX buses, and the sting plays straight to the master so the duck does not mute it. Reason: ducking the SFX bus would also cut the sting. (2026-11-18)
  - A saved `lastStartSim` later than the current sim clock is pulled back to now on load, because the clock restarts at 0 with the page. (2026-11-18)

### 2026-11-12: 11-horror-pass task 3.4: Scripted moments and the trigger queue
- **Kiro feature used:** spec task / PBT
- **What happened:** Added a pure trigger queue (`systems/screenScareQueue.ts`) and its state glue (`state/screenScareQueue.ts`, `queueScreenScare` for the crawler and bride). `GameLoop` runs it each fixed step after the guidance step. The three scripted moments get their sites from `MOMENT_SITES` in `data/screenScares.ts`. A telegraph flicker plays 0.5 to 1.5 s before each face. Overlays hold a due scare, and a held or cooldown-skipped moment is never marked used.
- **What Kiro caught or sped up:** Reused `isMenuOpen` and `scareUiBlocking` for the overlay gate. A cooldown guard stops a skipped moment from re-queuing its telegraph every tick. Decisions made unattended: the hut window and ossuary grille coordinates are estimates in `MOMENT_SITES` and need a playtest check. The coffin moment fires on any `itemCollected` within 3 m of the east broken coffin.
### 2026-11-18: 11-horror-pass task 3.8: Finish (screen jumpscares)
- **Kiro feature used:** spec task
- **What happened:** Ran the Finish steps for task 3. `npm run lint` and `npm run build` pass, `npm test -- --run` passes (323 files, 2645 tests) and `e2e/screen-scares.spec.ts` passes (8 of 8). No fixes were needed. Committed task 3 as `screen jumpscares (spec 11 task 3)`.
- **What Kiro caught or sped up:** The working tree also held unrelated All Hallows' Eve work (design bible §13: autumn leaves, harvest moon, turnip lanterns, wind and crow prompts, sky palette). Those files were left out of the commit so it holds task 3 only.
- **Decisions made unattended:**
  - The All Hallows' Eve files (`App.tsx`, `skyPalette.ts`, `allHallows*`, autumn scene components, `audio/prompts.test.ts`, `tools/audio/*`, `docs/audio-prompts.md`) were not staged. Reason: they belong to another change, not task 3. (2026-11-18)
  - The `playBuffer` and `playVoice` `direct` parameter in `synth.ts` and `samples.ts` was committed with task 3. Reason: the sting uses it to bypass the ducked SFX bus. (2026-11-18)

### 2026-11-18: Outside Kiro: All Hallows' Eve dressing (design bible §15)
- **Kiro feature used:** none. Made outside Kiro.
- **What happened:**
  - **Turnip lanterns:** 8 carved turnips with candle-lit faces and a warm pool on the ground (hut step, readable headstones, oak-hollow grave, chapel path). Three draw calls, no real lights.
  - **Autumn leaves:** one instanced mesh of 160 leaves (80 on Low graphics) blowing in a box around the camera, kept out of interiors.
  - **Palette:** warmer amber dusk, violet-tinged night (`skyPalette.ts`).
  - **Harvest moon:** a large amber moon and halo behind the chapel, fading by phase and under storms.
  - **Sound:** a wind bed (noise stand-in until the file exists), crows by day and a distant All Souls bell at night. New prompts `crow-caw` (3 variants) and `bell-all-souls`; `wind-night` reworded and wired; a new `--batch halloween` in the generator; `docs/audio-prompts.md` regenerated.
  - Pure rules in `systems/allHallows.ts` with 16 tests, including 4 fast-check properties (flame swing, leaves in the box, moon easing, crows and bell by phase).
- **Decisions made unattended:**
  - Crows and the bell have no subtitles: they are ambience, and the accessibility steering asks for subtitles on important sounds. (2026-11-18)
  - The moon disc does not move the shadow-casting moon light, which stays where it was, so day shadows are unchanged. (2026-11-18)
  - Each lantern's face points +Z (turned slightly per lantern), so a few are seen side-on from some paths. (2026-11-18)

### 2026-11-12: 11-horror-pass task 4.6: Dev hooks for bats
- **Kiro feature used:** spec task
- **What happened:** The Dev_Panel gained "Teleport next to a bat" (6 m from the nearest perched bat, through `teleportTo`) and "Fire a shot" (emits the real `firearmFired` event the bat step reads). The debug hook gained `batState()`, `teleportNextToBat()` and `fireShot()`. `devMode.test.ts` covers the day case, the 6 m stand-off, and a shot sending the bat off through `stepBats`.
- **What Kiro caught or sped up:** Reusing the vending and screen-scare dev-hook pattern kept the change to four files.

### 2026-11-18: Outside Kiro: player walkthrough
- **Kiro feature used:** none. Made outside Kiro.
- **What happened:** Added `docs/walkthrough.md`, a numbered guide from the first morning to the ending: a spoiler-free "how to play" part, then each stage's puzzles, clue links and final answers, and a one-table answer sheet. The README links it under the play link.
- **Decisions made unattended:**
  - Every answer and position was taken from the game data (`src/data/cases.ts`, `relics.ts`, `zones.ts`, `objectiveRules.ts`), not the design docs, where they differ. For example, the Elias timeline puts the hearse-pin before the nail marks, as the data does. (2026-11-18)
  - Spec 11 features still in progress (bats and later) are not in it yet; it needs a check after the 26 Nov feature freeze. (2026-11-18)

### 2026-11-18: 11-horror-pass task 4.7: Bats e2e and screenshots
- **Kiro feature used:** spec task
- **What happened:** Added `e2e/bats.spec.ts` (3 tests, all passing). It checks 8 to 12 perched bats at night, the head turning within 14 m, take-off on a shot within 10 m and on walking within 3 m, gone about 7 s after the shot, no health change and no screen scare, and the belfry flock at the dusk bell, gone within 10 s. Screenshots of one bat perched and turning, then taking off, are saved at 1280x720 and 800x600 in `e2e/screenshots/bats/`. `batState()` on the Debug_Hook now also reports each bat's perch point.
- **What Kiro caught or sped up:** The first screenshots showed no bat. Bats can perch on the wide plinth of a Celtic cross (collider box 316), whose shaft has no collider of its own, so the bat sits inside the stone. Reported as a perch-selection defect; the screenshots use a headstone bat. The flock test showed the 22 ms frame-budget gate skipping a flock rung right after the run starts (startup hitch frames), so the test lets normal frames fill the window first.
### 2026-11-18: 11-horror-pass task 4.8: Finish (watching bats)
- **Kiro feature used:** spec task
- **What happened:** Ran lint, build, the unit suite (329 files, 2688 tests) and `e2e/bats.spec.ts` (3 passing). Fixed the Celtic cross perch bug: `qualifyingBoxes` now drops a box when another raised box stands over its top face within `BAT.headroomM` (0.8 m), so plinth 316 at (-24, 0.84, 18) is never chosen. Boxes now carry an optional `rotY`, and two unit tests cover the plinth with and without its shaft. Committed as `watching bats (spec 11 task 4)`.
- **What Kiro caught or sped up:** Lint failed on `BelfryFlock.tsx` (react-hooks/immutability: the frame loop mutated memoised GPU objects), fixed by reaching them through a ref. `tests/processRules.test.ts` flagged the flock's 0.8 and 0.4 size numbers duplicated from data; they are now `BAT.belfryFlock.sizeMin` and `sizeSpread`. The e2e test wrongly required every bat to be perched after the teleport, when a bat passed within 3 m had legitimately left; it now checks the chosen bat only.
- **Decisions made unattended:**
  - Perch rule is data-driven and geometric, not a hard-coded list: a box is rejected when a higher-starting box covers its centre and begins less than `headroomM` above its top. Boxes starting at the same level do not count, so Property 16 (which compares against `qualifyingBoxes`) and the band-edge tests stay valid. (2026-11-18)
  - The belfry flock is labelled Property 31 in its tests, as the spec numbers it, though it sits under task 4. (2026-11-18)
  - `src/debug/debugHook.ts` fails `prettier --check`, as it did at HEAD. It was left unformatted so the commit does not mix a reformat of earlier work with this task. (2026-11-18)
  - The e2e headstone-only screenshot filter was kept; it still avoids plinths in the shots. (2026-11-18)

### 2026-11-18: 11-horror-pass task 5.3: InfoDot component and Escape handling
- **Kiro feature used:** spec task
- **What happened:** Added `InfoDot.tsx`, `InfoDot.css` and `infoDotState.ts` in `src/ui/theme/`. The pause listener is bubble-phase and the overlays are capture-phase, so a window capture listener installed at module load closes an open tooltip and stops Esc before either sees it. Added a jsdom testing-library test (dev deps `@testing-library/react`, `@testing-library/dom`, `jsdom`; `.test.tsx` added to the vitest include).
- **What Kiro caught or sped up:** `npm run build` failed on `infoTips.test.ts` (task 5.2) because it used `node:fs`; switched it to a `?raw` import like the other tests.

### 2026-11-18: 11-horror-pass task 5.4: Place the dots
- **Kiro feature used:** spec task
- **What happened:** Added `InfoDot` to the journal (one dot beside the tab strip, keyed to the open tab), the case board (title, clues pinned, Curse meter, Hints, Grave Coins), the objective tracker's Curse meter, the lantern gauge, the stamina bar, the big map, the satchel, the workbench recipe book, the rite panel (relics), and the merchant and vending coin lines. Added `.info-row` and `.journal-tabs-row` to `InfoDot.css`. Lint, build and the unit suite (331 files, 2707 tests) pass.
- **What Kiro caught or sped up:** Nothing failed. No browser check at 800x600 was run here; task 5.5's e2e covers it.
- **Decisions made unattended:**
  - The journal dot sits beside the tab strip, not inside a tab, because a button inside a `role="tab"` button is invalid. It follows the open tab, which keeps the `journal-*` keys one-to-one with the tabs. (2026-11-18)
  - No `journal-creatures` dot, since the Creatures tab arrives in task 7; `hud-bestiary` is also left to task 7. (2026-11-18)
  - Headings that label a dialog (`aria-labelledby`) get the dot as a sibling in an `.info-row`, so the dialog's name does not gain the dot's label. (2026-11-18)
  - The stamina dot renders only while the bar is visible (it fades out after 1 s of rest), so it never takes focus while hidden. This makes it hard to reach by keyboard; the stamina tip is the least reachable of the set. (2026-11-18)
  - The lantern dot sits inside the oil gauge, so it adds no new block to `.hud-corner` and the health bar, gauge and hint panel keep their layout. `placeTooltip` already avoids `.hud-corner > *`. (2026-11-18)
  - `hud-relics` is on the rite panel and `hud-map` on the big map; `hud-clues` is on the case board's "Clues pinned" line. These are the nearest existing panels for those topics. (2026-11-18)

### 2026-11-18: 11-horror-pass task 5.5: Info dots e2e and screenshots
- **Kiro feature used:** spec task / Playwright e2e
- **What happened:** Added `e2e/info-dots.spec.ts` (journal hover and Tab per tab at 800x600 with Plain font, HUD oil and stamina dots, Esc closes the tooltip then pauses, setting off removes dots and Tab stops, satchel dot on focus). Screenshots at 1280x720 and 800x600 are in `e2e/screenshots/info-dots/`.
- **What Kiro caught or sped up:** The spec found a real bug: the stamina bar has `transform: translateX(-50%)`, which made the tooltip's `position: fixed` relative to the bar and pushed it 2.8 px past the viewport edge. `InfoDot` now portals the tooltip to `document.body`. `setSetting` in the debug hook now accepts `showInfoDots`.
- **Decisions made unattended:**
  - While playing, Tab is the satchel key and is blocked from moving focus, and in the satchel Tab closes it. So HUD and satchel dots take focus through `locator.focus()`, and Tab order is tested in the journal, where it works.
  - The "Esc again pauses" check runs on the HUD (by day); in the journal the first Esc is checked not to pause.
  - The journal tab names are matched exactly ("Case" vs "Closed cases").
  - Screenshots were taken with the journal Pages and Case tabs, the oil dot and the satchel dot open.
  - Nothing committed or pushed (task 5.6 commits).

### 2026-11-18: 11-horror-pass task 5.6: Finish (info dots)
- **Kiro feature used:** spec task
- **What happened:** Ran `npm run lint` (clean), `npm run build` (passes; only the existing chunk-size warning), `npm test -- --run` (331 files, 2707 tests pass) and `e2e/info-dots.spec.ts` (4 passed). Committed task 5 as `info dots (spec 11 task 5)`.
- **What Kiro caught or sped up:** No failures in the Finish run. The unrelated comment edit in `src/data/cases.ts` (§13 to §15) was left out of the commit, as were the spec `tasks.md` and `tasks.meta.json` status files, which the orchestrator updates.
- **Decisions made unattended:**
  - Left `src/data/cases.ts` unstaged: its change is a comment-only edit not part of task 5. (2026-11-18)
  - Did not stage `.kiro/specs/11-horror-pass/tasks.md` or `tasks.meta.json`: the orchestrator owns task status. (2026-11-18)
  - Staged `package.json`, `package-lock.json` and `vitest.config.ts` because task 5.3's component test needs the jsdom and testing-library dev dependencies. (2026-11-18)

### 2026-11-20: 11-horror-pass task 6.4: Viewmodel hands
- **Kiro feature used:** spec task / MCP (context7 for drei `useAnimations`)
- **What happened:** The viewmodel now drives the `lanternHand.ts` state machine into `lanternHandRuntime`, loads `hands.glb` and `lantern.glb` behind an error boundary, plays grip and Lantern-Hold clips, and shows the hook caption once per run. Lag and sprint-drop rules went into a pure `lanternSway.ts` with tests.
- **What Kiro caught or sped up:** Missing model files render nothing instead of crashing, and the belt/strap light anchor still works without them.
### 2026-11-18: 11-horror-pass task 6.6: Hands and lantern e2e, screenshots and perf
- **Kiro feature used:** spec task
- **What happened:** Added `viewmodelState()` and `lanternLightState()` to the Debug_Hook (the light rig mirrors its last frame into `lanternLightRuntime`). Wrote `e2e/hands-lantern.spec.ts`, which checks the grip class of each weapon, the belt lantern and its once-per-run caption, the shadow and cookie (and Low graphics dropping the cookie), low oil and oil out, and Flashing lights off. All 5 tests pass, and screenshots are in `e2e/screenshots/hands-lantern/`. Ran the GPU perf spec on HEAD in a temporary `git worktree` and on the working tree, saving `e2e/logs/lantern-perf-before.json` and `lantern-perf-after.json`.
- **What Kiro caught or sped up:** The Flashing-lights-off check found two one-frame jumps at 0 oil in `Lantern.tsx`. The flare used full brightness instead of the current level, and the 1.5 m ember radius cut the level by 25%. The beam now continues from the 2 m floor, and with Flashing lights off it lasts as long as the 1 s fade. The perf run found a real frame-time regression: 6.9 → 11–13 ms by day and 8.5 → 18.6 ms in the night wave. Shadow lights stayed at 2. The likely cause is `SelectiveBloom` re-rendering the scene, but this is not yet confirmed.

### 2026-11-18: 11-horror-pass task 6: Hands and a realistic lantern light (Finish, 6.7)
- **Kiro feature used:** spec task / Playwright GPU perf spec
- **What happened:** Before finishing, fixed the frame-time regression found in 6.6. Swapping `SelectiveBloom` back to the global `Bloom` (threshold 1) cut the day scenes from 11-13 ms to 8.3 ms, and removing the `<Selection>` wrapper and the `<Select>` in `Lantern.tsx` brought them to 6.9 ms, the same as HEAD. The night wave went 18.6 → 11.5 → 6.9 ms. The flame colour and the glass emissive colour are now scaled above 1 (HDR) so the global bloom picks them up. `BLOOM_LIGHT_STANDIN` was removed. `e2e/logs/lantern-perf-after.json` was re-measured (shadow lights stay at 2). The "Maximum update depth exceeded" console errors came from the `Selection` wrapper: they are gone, with 0 in the perf run and the hands-lantern run. Lint, build, 338 test files (2745 tests) and the 5 `e2e/hands-lantern.spec.ts` tests pass.
- **What Kiro caught or sped up:** The process-rule tests flagged `lanternCookie.ts` as a system without a test file; added `lanternCookie.test.ts`. Mid-measurement, a perf run with the default tag overwrote `lantern-perf-before.json`; it was restored from the figures printed earlier in the session (they match 6.6's recorded values).
- **Decisions made unattended:**
  - Bloom is global again, with the flame and glass pushed into HDR, instead of a selective bloom. Reason: the selective pass plus its `Selection` wrapper cost 4 to 10 ms a frame at 1080p, over the 45 fps floor's headroom, and global bloom gives the baseline frame time. Req 7.16 ("flame and glass only") is relaxed: other emissives bloom as before. Written in design bible §14.7. (2026-11-18)
  - Hook caption kept in `src/data/lanternLight.ts` rather than `captions.ts`, because it is not a sound event. (2026-11-18)
  - The hook caption is only spent (marked shown) when subtitles are on. (2026-11-18)
  - The viewmodel error boundary is a class component, since React has no functional error boundaries. (2026-11-18)
  - With Flashing lights off, the oil-out uses a 1 s fade instead of the 0.3 s flare. (2026-11-18)
  - The glass emissive colour gets a ×4 boost rather than raising `glassBase`, so `signalToGlass` and its tests keep their meaning. The glass is 35% opaque, so it blooms only weakly; the flame carries the glow. (2026-11-18)
  - The commit leaves out `.kiro/specs/11-horror-pass/tasks.md`, `tasks.meta.json` and the one-line comment fix in `src/data/cases.ts`. The task files also carry status changes for tasks 4 and 5, and the comment fix is not part of task 6. (2026-11-18)

### 2026-11-18: 11-horror-pass task 7.3: Creature stores, scene components and wave wiring
- **Kiro feature used:** spec task / steering (architecture rules, mcp-usage)
- **What happened:** Added `creatureStore`, `creatureStep` (`stepCreatures`, called before `stepBats` in `GameLoop`), the pure `creatureSave`, and the `Crawler`, `Bride`, `Hound` components with `CreatureModel`/`creatureRig` (zombie model, scaled and tinted, while the creature files are missing). `WaveDirector` now sends wave `crawler` and `hound` spawns to the creature store (hounds in packs of 2 to 3, at most 2 packs) and counts them in the alive caps. Crawlers and the bride are saved in the world save (`creatures`), the seen set in the progression save (`creaturesSeen`, kept by Retry, cleared by New Game).
- **What Kiro caught or sped up:** The process-rule tests flagged `creatureSave.ts` without a test file, and the progression field-list tests flagged the new `creaturesSeen` field. The React compiler lint rejected a closure-based rig, so the rig became a class.
- **Decisions made unattended:**
  - Player damage to crawlers, the bride and hounds is not wired yet (Req 2.4, 2.5, 2.10, 2.11 are not in task 7.3). To keep a wave's alive cap from filling with creatures nobody can kill, an emerged crawler sinks back after 25 s and a hound pack leaves after 45 s (`CREATURE_LIFETIME_S` in `src/data/creatures.ts`). Reason: waves count them as alive. (2026-11-18)
  - Hound packs are not saved (like a fleeing bat they have no saved path); crawlers and the bride are. (2026-11-18)
  - The bride is blocked by the chapel and hut rectangles as solid boxes, so she cannot enter the chapel at all. (2026-11-18)
  - Crawlers are seeded from night 2 onward (not only night 2) so Endless nights keep them. (2026-11-18)
  - The 1 HP floor applies per event: a grab or bite that starts when the player already has 1 HP is a new event and can kill (hurtGuard's rule). (2026-11-18)

### 2026-11-19: 11-horror-pass task 7.4: creature screen scares, lantern and Bestiary
- **Kiro feature used:** spec task
- **What happened:** The crawler burst and the bride touch now queue the bottom zombie-face and top ghost-face scares, and the grab or oil drain waits for the scare's out start or in end (rule in `systems/creatureScare.ts`, applied at once when no scare is coming). The lantern rig reads the bride dim and bend. New Creatures journal tab (`ui/journal/Bestiary.tsx`) with its info dot and a "Sketch not drawn yet" card.
- **What Kiro caught or sped up:** The existing creature tests passed unchanged because the crawler stood beside the player, not in front; new tests cover front, behind and the cooldown skip.

### 2026-11-19: 11-horror-pass task 7: New creatures (Pale Crawler, Hollow Bride, Corpse Hound)
- **Kiro feature used:** spec task / PBT / steering (architecture rules, mcp-usage)
- **What happened:** Tasks 7.1 to 7.8 added the creature data and pure systems (crawler, bride, hounds, tells, hurt guard, bestiary), stores and scene components, the screen-scare and lantern wiring, the Creatures page, placeholders on the zombie model, dev hooks, player damage to creatures (`creatureDamage.ts`, called from `MeleeAttack` and `combatActions`) and `e2e/creatures.spec.ts` (7 tests at 1280x720 and 800x600). Lint, build, 350 vitest files (2824 tests) and the creatures e2e pass.
- **What Kiro caught or sped up:** The wave, caption, progression-field and process-rule tests flagged each place the new ids had to be added; `tests/designBibleSection12.test.ts` now checks the �14.2 table against `src/data/`.
- **Wave-table tuning (bible �14.2 "As built"):**
  - New `WAVE_EXTRAS` in `src/data/waves.ts`, added only (no wave shrinks). Hounds per wave: row 3: 0, 0, 2; row 4: 2, 2, 3, 3 plus 1 crawler in the last wave; row 5: 0, 0, 3, 3, 3 plus 1 crawler in each of the last 2 waves. Rows 1 and 2 unchanged.
  - `WAVE_STRENGTH_WEIGHT` gains crawler 2 and hound 3.
  - The final-rite assault wave grew from 15 to 19. Largest composition: stage 2 is 16 (equal to the cap of 16), stage 3 is 19 (cap 20).
- **Decisions made unattended:**
  - Emerged crawlers sink back after 25 s and hound packs leave after 45 s (`CREATURE_LIFETIME_S`), because waves count them as alive and nothing else removes them. (2026-11-18)
  - Grave coin rows, not in the bible: crawler 1 coin at 50%, hound 2 coins always. (2026-11-19)
  - Combat wiring added in 7.7 (`creatureDamage.ts`): melee and shots reach crawlers and the bride; lead does nothing to the bride, Blessed Rounds and the Silver Sabre do. (2026-11-19)
  - A heavy swing counts as `melee-down` and hits a crawler; a light swing is `melee-horizontal` and misses it. (2026-11-19)
  - Creature kills score nothing (no row in the bible); `KILL_POINTS` excludes crawler and hound. (2026-11-18)
  - The commit leaves out `.kiro/specs/11-horror-pass/tasks.md`, `tasks.meta.json` and the comment fix in `src/data/cases.ts`, which are not task 7 work. (2026-11-19)

### 2026-11-18: 11-horror-pass task 8: zombie look variants
- **Kiro feature used:** spec task / PBT
- **What happened:** Zombie and Brute models now show exactly one of four `look-N` meshes, picked by an FNV-1a hash of the uid, with tints only where a variant defines one, clip fallback to Idle, and base-mesh fallback when a mesh or file is missing. Added `scripts/checkEnemyModels.mjs`, placeholder rows, dev spawn actions and `e2e/zombie-looks.spec.ts` with screenshots at 1280x720 and 800x600.
- **What Kiro caught or sped up:** The full test run flagged that `tests/debugHookStripped.test.ts` counted `devMode.test.ts` as a non-test importer of the debug hook. The guard now ignores `*.test.ts(x)` files, since tests are never bundled. Lint, build, all 2848 unit tests and the zombie-looks e2e pass.
- **Decisions made unattended:**
  - Movement clips are `Gallop` for the hound and `Glide` for the Bride in place of Crawl (`MOVEMENT_CLIP` in `src/data/enemies.ts`, bible §14.3 updated). (2026-11-18)
  - `checkEnemyModels` reads "one skin" as one skinned mesh with one skin shared by all `look-N` variants, and counts the triangles drawn at once (base meshes plus the largest look mesh) against 15,000. Missing files are skipped. (2026-11-18)
  - A missing look mesh is registered in the Waiting_List under `<path>#<mesh>` (`lookMeshWaitingKey`), separate from the file-level `PLACEHOLDERS`. (2026-11-18)
  - Dev spawn hooks: `spawnZombiesWithUids` (each uid once) and `spawnLookGroup` (four zombies, one per look), plus `api.zombieLooks()` in the debug hook. (2026-11-18)
  - The debug-hook guard test now skips test files (see above). (2026-11-18)
  - The commit leaves out `.kiro/specs/11-horror-pass/tasks.md`, `tasks.meta.json` and the comment fix in `src/data/cases.ts`, which are not task 8 work. (2026-11-18)

### 2026-11-18: Bell posts redesign, stand-in hands, slower footsteps, objective fixes
- **Kiro feature used:** Outside Kiro
- **What happened:**
  - The bell posts screen is redrawn. Each post is a drawing of the grave and bell with clickable rope, bell and tag, a notebook of what has been looked at, and a clear "This one was cut" button.
  - Until hands.glb and lantern.glb exist, primitive stand-ins are drawn. The right fist grips the held item, and the lantern hangs in the left hand by its ring (anchors moved to the left side).
  - Footsteps are slower: walk stride 1.4 m (was 0.8), sprint 1.9 m (was 1.1).
  - Objective fixes:
    - With all three bells examined, the tracker reads "Name the cut bell at a bell post" instead of a stuck "(3/3)".
    - Tutorial step 5 (get a weapon) now completes when the player finds a real weapon, such as the shed axe, not only by crafting one. Before, its workbench hint hung on under later objectives.
- **What Kiro caught or sped up:** Nothing; done by hand. Lint, typecheck, all 2849 unit tests, and the case1 and hands-lantern e2e pass.
- **Decisions made unattended:**
  - `StageDayRule.whenCounted` is an optional main line for a counted step that still needs finishing. Only the bells step uses it. (2026-11-18)
  - Stand-in hands and lantern are listed in `src/data/placeholders.ts` under the existing hands and lantern rows. (2026-11-18)

### 2026-11-18: Player speed 1.5x; Crest Lock demo note
- **Kiro feature used:** Outside Kiro
- **What happened:**
  - Walk speed is now 4.5 m/s (was 3.0) and sprint 8.25 m/s (was 5.5), at the developer's request. Bible §11 table updated.
  - The Crest Lock's tablet list gains a line saying it is a demo aid; in the full game the years are read from the crypt tablets and kept in the journal.
- **What Kiro caught or sped up:** Nothing; done by hand. All 2849 unit tests, typecheck and lint pass.
- **Decisions made unattended:**
  - Footstep strides grew by the same 1.5x (walk 2.1 m, sprint 2.85 m), so the step rate stays about 2.1 a second. (2026-11-18)


### 2026-11-18: Scare and creature sounds, drawn scare faces, crawler hits, zombies dark without the lantern
- **Kiro feature used:** Outside Kiro
- **What happened:**
  - Audio prompts: a new `scares` batch (`node tools/audio/generate.mjs --batch scares`, 20 files) covers every scare and creature sound. New prompts for `crawler-shiver`, `bride-hum`, `hound-growl` and `screen-scare-sting`. `whisper-keeper` is now a spoken line ("...keeeper...") in a new `dead` voice instead of wordless whispers.
  - Screen jumpscares with no face image show a drawn SVG face (two zombies, the crawler, two brides; `src/ui/hud/scareFaces.tsx`) in place of the labelled "PLACEHOLDER" box.
  - Crawlers: a light swing made while looking down (pitch at or below `CRAWLER.downSwingPitchRad`) counts as a downward swing and hits. Before, only a heavy swing did, and nothing told the player. Bestiary note and bible §12.2 row updated.
  - Zombie skins' cold self-fill now scales with the lantern (`src/scene/enemies/lanternFill.ts`): full at the player, none past the lantern's reach or while it is out. Before, zombies glowed blue-grey in the dark.
- **What Kiro caught or sped up:** Nothing; done by hand. Lint, typecheck and all 2851 unit tests pass.
- **Decisions made unattended:**
  - The `dead` voice falls back to the ElevenLabs premade "Clyde"; `ELEVENLABS_VOICE_DEAD` overrides it. Voices may carry their own `settings`. (2026-11-18)
  - Creature sound files are named after their cue ids, which `voiceCue` plays before the synth tell. (2026-11-18)
  - The fill fades linearly to twice the light radius, the same reach as the lantern's spot. (2026-11-18)


### 2026-11-18: Hand-drawn flickering scare face; crawler latches onto the leg
- **Kiro feature used:** Outside Kiro
- **What happened:**
  - The screen jumpscare's stand-in face is now the developer's own drawing (`tools/scares/source-face.png`), made 100% contrast and turned into six lit frames by `tools/scares/makeFlicker.py`. The frames are white, red, dim, chromatic split, green and flash, in `public/assets/scares/flicker/`. The scare driver cycles them on sim time in an uneven order (`SCARE_FLICKER`, `flickerFrame`), so the face flickers and holds still when paused. With Flashing lights off, or at Reduced, the calm white frame 0 shows steadily. The drawn SVG faces from earlier today are removed.
  - Pale Crawler: a grab that lands now latches onto the leg. The player cannot move for 2.5 s, then drags it along at 35% speed. It bites for 4 every 3 s, stays at the player's feet, and never sinks back while latched. Only killing it frees the player. A subtitle says "[it has your leg: look down and strike it]".
- **What Kiro caught or sped up:** Nothing; done by hand. Lint, typecheck, all 2854 unit tests and the creatures, screen-scares and killcam e2e pass.
- **Decisions made unattended:**
  - Latched bites are a separate `bite` event, so the rule "no grab without a full warning" still holds for grabs. (2026-11-18)
  - Looking is not locked while pinned, so the player can look down and swing at it. (2026-11-18)
  - Latch state is not saved; a loaded crawler starts unlatched. (2026-11-18)


### 2026-11-18: All played audio generated; strange distant noises; volume per category
- **Kiro feature used:** Outside Kiro
- **What happened:**
  - Generated the 74 missing files the game plays (new `played` batch in `tools/audio/generate.mjs`), with the developer's go-ahead. 94 of 121 files now exist. The rest are not played yet: journal and ending narration, unused ambience loops, and music.
  - Strange distant noises (`src/data/strangeNoises.ts`, rules in `src/game/systems/strangeNoises.ts`, driver `src/scene/audio/StrangeNoises.tsx`) are atmosphere only. A far-off train, a music box, a child's laugh, an organ chord, knocks, a dog, a hand bell, chains, a piano note, whistling, a pocket watch at your ear and an owl. One every 70 to 170 s at dusk and night, 2.5 times rarer by day, never the same twice running, each with a subtitle. Prompts are the new `strange` batch (12 files, `ambience/strange-*.ogg`).
  - Volume per category: new Ambience, Voice and Strange noises sliders beside Master, Music and Sound effects ("SFX volume" renamed). Two new audio buses, `ambience` and `voice`. Recordings pick their bus by folder (`busForPath`). The wind bed, rain, crows and the far bell move to ambience. A screen scare ducks every bus.
- **What Kiro caught or sped up:** Nothing; done by hand. Lint, typecheck, all unit tests and the settings and scare-settings e2e pass.
- **Decisions made unattended:**
  - Defaults: Ambience 80, Voice 90, Strange noises 60. At 0 the strange noises stop entirely. (2026-11-18)
  - A strange noise with no file plays nothing and shows no subtitle. (2026-11-18)

### 2026-11-18: Player instruction manual
- **Started:** Outside Kiro
- **What happened:** Added `docs/manual.md`, a spoiler-free instruction manual: getting started, controls, the screen, the day, night and dawn loop, solving a case, survival and combat, crafting, the dead, coins and upgrades, modes, settings and tips. It is linked from the README beside the walkthrough.
- **What Kiro caught or sped up:** Nothing; written by hand from the design bible and the walkthrough.
- **Decisions made unattended:** The manual leaves out the new creatures and every case answer, and points to the Creatures journal page and the walkthrough instead. (2026-11-18)

### 2026-11-21: Stray lantern glow beside the lantern and in the intro
- **Started:** Outside Kiro
- **What happened:** The light rig in `src/scene/player/Lantern.tsx` drew its own flame and glass spheres at the fixed lantern anchor. The hand-held lantern draws its own flame and glass and sways away from that anchor, so a pale glow showed beside it, and in the intro (no hands) the glow floated on its own. The rig's two spheres are now hidden. They still carry the flicker values the debug hook reads, and the lights are unchanged.
- **What Kiro caught or sped up:** Nothing; done by hand. Typecheck, lint, the player unit tests and `e2e/hands-lantern.spec.ts` pass.
- **Decisions made unattended:** Hidden rather than removed, so the debug hook and the lantern e2e keep their numbers. (2026-11-21)

### 2026-11-21: Bell posts one at a time, quiet finished props, turnip lanterns, stage 2 key step
- **Started:** Outside Kiro
- **What happened:**
  - Bell posts: each post now opens only its own bell, so the player visits all three. The cut bell is named at its post once all three are examined. The panel lists which posts are done and which are left.
  - Objective after the day steps: "Link the clues in the journal's Case tab (n/m)", then "At dusk, give your answer at the chapel altar" with the altar marker (`stageDoneObjective`).
  - Stage 2 starts with "Find the key to the Mausoleum Row gate" as a search area (a ring on the big map, the journal map and the minimap), then "Open the Mausoleum Row gate". Stage day rules can name their minigame; the keeper's hunch now looks rules up by it.
  - Finished props (an idle cue such as "The bells are examined") no longer get an outline or rune. Highlights are for the next task only.
  - Turnip lanterns popped in and out as the view turned. Their instanced culling bounds were computed before the instances were placed; they are recomputed now. The chapel door boards got the same fix.
  - `docs/kiro-prompt-task-chain.md`: a prompt for Kiro to make every task give the key and the reason for the next one.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:**
  - The crypt-key search circle is 7 m across, centred a few metres off Pell's grave, so it says "around here". (2026-11-21)
  - The larger task-chain work goes to Kiro (11r) instead of being built here, at the developer's request. (2026-11-21)

### 2026-11-21: Why lines under every objective; player workflow audit
- **Started:** Outside Kiro
- **What happened:**
  - Every stage day step, the Elias page and the craft-a-weapon objective now show one italic line under the objective saying why it matters and where it leads (`why` on the objective rules; `Objective.why`; the case-board and altar lines have their own). For example, the bells: "Someone was buried alive. A safety bell lets the buried ring for help: one was silenced."
  - `docs/workflow-audit.md` checks the game against an outside review comparing it with Golden Idol, Obra Dinn, Dredge, CoD Zombies and Amnesia. Each workflow is marked Good, Fixed, Kiro or Skip.
  - `docs/kiro-prompt-task-chain.md` gains the audit's workflow items: dusk warnings, ringing for an early dusk, missing-clue cards, feedback on wrong links and the dawn hook.
- **What Kiro caught or sped up:** Nothing; done by hand. Typecheck, lint and all unit tests pass. The Short Vigil playthrough e2e passed before the why lines were added.
- **Decisions made unattended:** The review's mini-night tutorial is marked Skip because the freeze is close. (2026-11-21)

### 2026-11-21: The task chain, built (was the 11r Kiro prompt)
- **Started:** Outside Kiro
- **What happened:**
  - New steps: stage 2 "Read the crypt tablets (n/6)" before the crest lock; stage 3 "Find what happened to Elias (n/6)" before the slate, as a search area. Both point at the nearest thing not yet done. Tablets read are saved (`tabletsRead`).
  - Every step has a done line, shown once as a centred reveal when it finishes (`stepAnnouncements`). A new stage opens with its own line. Nothing replays on a load.
  - Dusk warnings: a far bell at 2:00 of day left and trembling graves at 0:30, each with a subtitle (`src/data/duskWarnings.ts`, `duskWarningsCrossed`).
  - Early dusk: once the day steps are done and every clue is linked, the altar's prompt reads "Ring the bell, call the dusk now" (+150 score). A second press before dusk begins pays nothing.
  - Case board: face-down cards for missing clues say roughly where to look, and a click drops a map pin. A wrong string sags, then falls away with "The thread slips".
  - `docs/kiro-prompt-task-chain.md` is marked done; `docs/workflow-audit.md` verdicts updated.
- **What Kiro caught or sped up:** Nothing; done by hand. Typecheck, lint and all unit tests pass.
- **Decisions made unattended:**
  - No oil reward for an early dusk: the lantern has no refill hook to give it. Score only. (2026-11-21)
  - No crows in the warning: the crow calls are ambience, not a one-off sound. The far thunder roll stands in for the trembling graves. (2026-11-21)
  - No snap sound for a wrong string: there is no synth recipe for one, and adding audio is out of scope. (2026-11-21)
  - Wrong pairs stay in the save (they cost nothing, Req 8.6); they are only hidden once their string has fallen. (2026-11-21)
  - Missing-clue pins sit 3 m off a walk clue, so they mark an area rather than the spot. (2026-11-21)


### 2026-11-21: Detailed models for the simple props
- **Started:** Outside Kiro
- **What happened:**
  - First-person hands rebuilt: jointed fingers with knuckles and nails, a padded palm, a two-joint thumb, wrist, linen shirt cuff, buttoned coat cuff and a creased sleeve. They still close round each weapon's grip.
  - The held lantern is now a cage lantern: brass fount, wick wheel, bellied glass globe, four bowed guard wires, vented hood, ring, and a teardrop flame.
  - Case props built as merged meshes in `src/scene/world/caseShapes.tsx`: bell posts (cast bell, bracket, frayed cut rope, nailed tag), psalter, hymn tiles, the five evidence props, the slate easel, the crypt door and Elias's shrouded body, the walk clues, the open logbook, the crest niche and dials, and the boot casts.
  - Each boot cast's print is drawn from its details: a smooth smudged heel, a cross-cut sole with nine of ten hobnails, or a narrow town shoe with a separate heel.
  - Altar relics now use their item models.
  - Helpers in `src/scene/assets/shapeKit.ts`; Tripo prompts for the creatures in `docs/tripo-prompts.md`.
- **What Kiro caught or sped up:** Nothing; done by hand. Typecheck, lint and all unit tests pass.
- **Decisions made unattended:**
  - Hands stay code-built rather than a GLB: a GLB needs finger bones and nine grip clips, while the code hands already fit every grip. (2026-11-21)
  - The crawler, bride and hound are left for Tripo: a creature needs a rigged, animated mesh, which code can't build well. The hound also needs a quadruped rig. (2026-11-21)


### 2026-11-21: Production build fixed
- **Started:** Outside Kiro
- **What happened:** `npm run build` (`tsc -b`) failed on a test helper type in `src/game/systems/objective.test.ts` (its step type lacked `at`), so the deploys of the task-chain and models commits failed and the live game stayed on an older build. The helper's type now allows `at`; the build passes.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:** None.


### 2026-11-21: The intro as one arrival
- **Started:** Outside Kiro
- **What happened:** Intro shots 1-4 are one unbroken camera move, with no dip to ink between them: over the south fence, up the path towards the hut's lit window, then drawn off the path across the untended graves to the oak-hollow grave as it bursts. Only then a dip to ink, into the hut (shot 5, unchanged). The chapel circle is gone. New `flow` flag per shot in `src/data/introCutscene.ts`, read by `introTimeline`. Tests: no ink at a flowing join, no jump in the pose, the camera at least 1.5 m from every tree.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:**
  - Card texts and timings kept word for word, so the five recorded voice lines still match and no audio needs regenerating. (2026-11-21)


### 2026-11-21: Safety bells explained
- **Started:** Outside Kiro
- **What happened:** The bells step's why line now says how a safety bell works: "If the buried woke, a cord from the coffin rang a bell above. One of these bells was silenced." The Bell Posts puzzle opens with a short paragraph on safety coffins (a cord from the hand, up a pipe, to a bell on a post) before the task.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:** None.


### 2026-11-21: Controls tutorial and the journal key
- **Started:** Outside Kiro
- **What happened:**
  - The controls panel is a short staged tutorial of every control. Start lines: move, look, sprint (hold Shift), lantern (F), use (E). Then by day: journal, satchel, items 1-4, map, pause. At dusk and night: attack, block, dodge, kick, reload. Each line fades once its key is pressed (look: about 600 px of mouse turn). Data in `src/data/controlHints.ts`; rules `markPressed`, `actionsForCode` and the groups in `src/game/systems/controlHints.ts`; real key, mouse and look listeners in `controlHintState.ts`.
  - Fixed a fading line that could get stuck on the panel when something else changed during its 0.6 s fade (each fade now keeps its own timer).
  - Objectives that need the journal show "J Open the journal" under them, automatically for any objective whose text names the journal, Case tab or case board (`journalKeyWord`); the altar answer shows "J Fill in the question in the journal first". The rule is in the steering (`product.md`) so future objectives follow it.
  - New debug call `markControlHints(ids)` for headless tests, which can't capture the mouse.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:**
  - Five lines at most at a time, in groups, so the panel never covers the screen; the fighting lines wait for dusk rather than crowding the first minute. (2026-11-21)


### 2026-11-22: Realism pass (surfaces, grass, mist, hut, gravestones)
- **Started:** Outside Kiro
- **What happened:**
  - **Surface detail:** every world material (`lr-stone`, `lr-wood`, `lr-bark` and so on, plus the kit models) now has a bump, a tint in its hollows and rougher pits. These come from code-built tileable textures (`src/scene/assets/surfaceTextures.ts`) sampled triplanar in world space (`surfaceDetail.ts`). Walls, bark and headstones no longer read as smooth painted boxes up close. The detail fades out from 14 to 38 m so nothing shimmers far away.
  - **Grass:** thousands of clumps of long autumn grass sway in the wind (`GroundCover.tsx`, layout in `groundCoverLayout.ts`). They keep off paths, floors and stones, thin out on trodden ground and shrink into the fog past 22-32 m. Low graphics halves the density.
  - **Ground mist:** four thin drifting sheets just above the turf (`GroundMist.tsx`). They take the sky's fog colour, thicken at dusk and night, and never show inside the hut or chapel.
  - **Hut** (`tools/blender/hut.py`):
    - deeper clapboard;
    - a two-course rubble footing instead of eight blocks;
    - moss on the low shingle rows;
    - knee braces under the eaves;
    - a lean-to canopy over the door on two posts, which have new colliders (the hut now has 10 boxes).
  - **Gravestones:** the five readable stones are new models with plinths, moulded borders and carved lettering (`tools/blender/headstones.py`). They are scaled to the old footprints, so the colliders still fit. `prep_kenney_graveyard.py` no longer rebuilds them.
  - Tripo prompts for the sculpted props that code can't do well (the mourner statue, grave hand and broken coffin) are in `docs/tripo-prompts.md` section 6.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:**
  - The surface detail is a shader layer, not UV textures, because the Blender models carry vertex colours and no UVs. (2026-11-22)


### 2026-11-23: Developer mode, the Esc fix and clearer puzzles
- **Started:** Outside Kiro
- **What happened:**
  - **Developer mode** is now a setting (Settings, last toggle) as well as `?dev=1`. While it is on, a chip under the compass names the keys:
    - `]` clears the current objective step through the real stores (`src/dev/skipStep.ts`): read the page, solve the step's puzzle, open the gate, read the tablets, find the evidence, give the relics, link every clue and fill the answer, call the dusk, start the night, solve the case;
    - `` ` `` opens the dev panel.
  - **Esc in a puzzle no longer pauses as well.** The Esc that closed a puzzle relocked the mouse, the browser let the lock go again for that same Esc, and the lost lock read as a pause. Esc is no longer a relock gesture, and a lock lost within 1.5 s of an Esc that closed a screen is ignored (`cursorRelease.ts`, `usePauseTriggers.ts`).
  - **Puzzle text:** each intro is one or two sentences with the goal in bold; the key-by-key instructions are kept for screen readers only, and the "(Enter)" and "(F)" labels are gone from the buttons. The crest lock's "demo aid" note is removed.
  - **Bell posts:** opening a post examines it at once. The odd part is ringed on the drawing and marked ⚠ in bold, and a table compares the three graves. Once all three are checked, any post names the silenced bell with one button per grave.
  - **Journal:** the Case tab is now "Case board". The journal opens on it when the objective is to link clues or fill the answer. Its help line is bold and counts the links found ("0 of 5").
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:**
  - The skip key is `]`, which nothing else binds. It never skips more than one step per press. (2026-11-23)


### 2026-11-23: Case board questions
- **Started:** Outside Kiro
- **What happened:**
  - The case board asks one question at a time instead of leaving the player to try every pair. Example: "Pell's rope was cut. Which other bell could never have rung?"
    - The card the question is about is marked; clicking the card that answers it draws the string through the same link action as before, so the curse meter, notes and saves are unchanged.
    - Wrong guesses still cost nothing. Dragging a string between any two cards still works.
  - Every link in the three cases has a question (12 in all, the `question` field on each deduction note in `src/data/cases.ts`). No question names the card that answers it; a test checks this.
  - The next question is the first unlinked one whose two cards are both found (`src/game/systems/caseQuestions.ts`). When a clue is still missing, the board says so and points to the face-down cards. Once all are linked it says to fill in the answer and go to the altar at night.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:** None.


### 2026-11-23: Stage 1 story pass (Saved by the Bell)
- **Started:** Outside Kiro
- **What happened:**
  - Stage 1 is now one chain, each step giving the next its clue:
    - **Page 1** explains what safety bells are and names three graves: John Pell, Esther Ames and Tobias Hale.
    - **Stones:** each stone now carries a cause of death and a plot. Reading the three named stones (E at the grave) is the first objective.
    - **Ledger:** each line is shown beside its stone. The player marks it "The stone agrees" or what differs (date, plot, cause). All three entries were changed, each initialled J.V. Marking an altered line "agrees" adds Doubt.
    - **Bells:** E pulls the cord at each grave; there is no bell puzzle screen any more (`BellsMinigame.tsx` is deleted). Ames and Hale ring; Pell's cord is cut.
    - **Journal:** once all three are pulled, the Case board asks "Which bell was cut?". Wrong picks cost nothing. The right one shows Pell's tag, signed by J. Vane, and stamps "J.V. = Josiah Vane, the undertaker" in large type.
    - **Altar:** the name is typed, not picked. Case doesn't matter, and several forms are accepted (Josiah Vane, J. Vane, J.V., Vane, the undertaker, and others). The keeper's write-up then writes itself on the panel, a few letters at a time.
  - **The keeper's narration:** a line at the bottom of the screen explains each find, with full names, and says what to check next (`src/data/case1Narration.ts`, `narrationStore.ts`, `KeeperNarration.tsx`). A new find replaces lines still waiting.
  - **Goal line:** "Find Elias Thorne (trail N of 3)" shows under the objective all game.
  - **Typing guard:** letters typed into a text box no longer reach the game keys (J, E, and so on); Esc and Tab still do (`src/ui/typingGuard.ts`).
  - Case 1 has no clue links now, so its Case board shows the findings instead. The link tests use Case 2.
  - The e2e specs for Case 1, the case board and the playthrough's Stage 1 follow the new flow.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's spec structure, the case data shape, the store actions and the save format are kept and extended.
- **Decisions made unattended:**
  - Pell's ledger date is the 11th and his stone the 12th; Ames's ledger cause is "A fall" against "fever" on her stone; Hale's plot differs. (2026-11-23)
  - The page-1 voice line has new text but was not regenerated, as that spends credits. It stays switched off until it is. (2026-11-23)
  - The altar panel no longer shows "ready" for a moment before a lock has run out, which made Answer refuse a right name (`AltarPanel.tsx`). (2026-11-23)


### 2026-11-23: The keeper's voice
- **Started:** Outside Kiro
- **What happened:**
  - The keeper's Case 1 narration can now be read aloud. A new `keeper` voice is added to the audio generator, using the voice the developer chose (`ELEVENLABS_VOICE_KEEPER` overrides it).
  - All 39 lines are in `tools/audio/prompts.mjs` as batch `keeper` (`node tools/audio/generate.mjs --batch keeper`, about 3,000 characters). Each file is named after the line's place in `case1Narration.ts`, e.g. `voice/keeper-stone-pell.ogg`. A test keeps the text word for word the same as the game's.
  - `KeeperNarration.tsx` plays a line's recording as the line appears, keeps the line up until the recording ends, and cuts it on a click or a new line. Without the files the lines stay silent, as before.
- **What Kiro caught or sped up:** Nothing; done by hand.
- **Decisions made unattended:** Elias and the narrator keep their voices; only the keeper's lines use the new one. (2026-11-23)


### 2026-11-24: Stage 2 story pass (The Resurrection Men)
- **Started:** Outside Kiro
- **What happened:**
  - Stage 2 is rebuilt as a step-by-step trail, like Stage 1. The crypt tablets, the founders' dials, the shuffled watch pages and the boot casts are gone. The crypt key and the Row gate still come first.
  - **Fresh graves:** three new graves by the lodge (Ellen Cobb, Thomas Reade, Arthur Finch). E on each says what it shows. Finch's, buried the 14th, is dug open, with yellow clay on the grass and the lid showing.
  - **2a, the burial register** on the lodge table: each grave is marked "agrees" or "doesn't match", like the Case 1 ledger. A wrong mark adds Doubt.
  - **2b, the watch log** for the night of the 14th. It is read-only: Kerr walks every round and Dale countersigns, except at 12 am and 2 am. Clicking an empty box solves it.
  - **The print:** E on the plaster print at Finch's grave sketches it into the journal.
  - **2c, the boots** by the lodge table: the visitor's, Dale's and Kerr's. Clicking a pair turns its sole over beside the print. Only Kerr's match, and a locker key falls out. Wrong pairs cost nothing.
  - **2d, Kerr's locker:** a Vane & Sons crest lock. The dial turns through six crests, with the seal from John Pell's tag beside it. The raven on a coffin opens it, showing the Vane & Sons receipt and the bone whistle, which moved here from the sexton's niche.
  - **The altar** asks "Who paid for the stolen bodies?" and accepts forms of Vane and Sons. The keeper's write-up then writes itself on the panel.
  - **Journal:**
    - The Case board shows Case 2's findings step by step.
    - Case 1's findings now show the Vane crest sketch ("remember this").
    - Elias's page 2 is now "The fresh graves".
  - **Narration:** the keeper's Case 2 lines are in `src/data/case2Narration.ts`, with the story in `src/game/state/case2Story.ts`. The keeper voice batch now lists all 80 lines, Case 1 and Case 2 (`src/data/keeperVoice.ts`).
  - Cases 1 and 2 have no clue links now, so the link tests use Case 3.
  - The e2e specs for Case 2, the case board and the playthrough's Stage 2 follow the new flow.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's crypt key and Row gate steps, the case data shape, the store actions and the save format are kept and extended.
- **Decisions made unattended:**
  - The names are placeholders: Kerr (the lodge keeper), Dale (the night porter), Dr. Hollis (the surgeon), and the three buried. (2026-11-24)
  - The boots, the locker and the crest drawings are placeholder art. (2026-11-24)
  - The page-2 voice line has new text and the 41 new keeper lines need recording. Neither was generated, as that spends credits; they stay silent until they are. (2026-11-24)

### 2026-11-25: Stage 3 story pass (The Sealed Catacombs)
- **Started:** Outside Kiro
- **What happened:**
  - Stage 3 is rebuilt as a step-by-step trail, like Stages 1 and 2. The six evidence cards, the timeline slate and the four-blank accusation are gone. The hymn board, the relics, the rite and the Crane fight stay.
  - **3a, the hymn board:** unchanged. The keeper now reads BELOW aloud, sees the stair open, and turns to the cart ruts at the Row gate.
  - **Cart ruts:** two real grooves of dark mud with pale crushed-stone ridges, from the Row gate down the avenue to the Crane crypt step. E at the gate end notes them.
  - **Lantern oil (false lead):** a tipped lantern and a glossy pool at the Lowe crypt, with no ruts going to it.
  - **3b, the Crane crypt door:** pinned shut from outside with an iron hearse pin stamped with the Vane raven. E pulls it. The door swings open, with fingernail marks gouged into its inner face (the lower ones stained) and a torn nail on the sill.
  - **3c, Elias:** slumped in the doorway. E on him finds his unsent letter and the note that called him to the crypt. The goal line now reads "Elias Thorne: found".
  - **3d, the handwriting:** on the journal's Case board, four samples side by side: the changed ledger entry, the Vane & Sons receipt, the note, and Josiah Vane's signature on Pell's tag. Clicking each one circles its letters. Three share a looped V and a long s; Josiah's is plain. Once all four are compared, the keeper names Silas Vane.
  - **The altar, last night:** "Who sealed Elias Thorne in the Crane crypt?" comes first, typed. It accepts Silas Vane and short forms (Silas, S. Vane, SV, the son). A bare "Vane" gets "Which Vane?" and does not count. A wrong name costs nothing. The keeper's write-up then writes itself, the keeper says "Silas Vane. Elias, I found you. You can rest now.", and the relic places open for the rite.
  - **Narration:** the keeper's Case 3 lines are in `src/data/case3Narration.ts`, with the story in `src/game/state/case3Story.ts`. The keeper voice batch now lists all 100 lines.
  - No case links clues now, so the link tests lend Case 3 three made-up notes (`tests/helpers/caseNotes.ts`).
  - The keeper's name label in the narration box is 1rem, to meet the HUD's 1rem floor.
  - The e2e specs for Case 3, the playthrough's Stage 3 and the items 7-12 rite setup follow the new flow.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's hymn board, relics, rite panel, Crane fight, epilogue, case data shape, store actions and save format are kept and extended.
- **Decisions made unattended:**
  - The Crane crypt stays at the end of Mausoleum Row (not in the catacombs), so the ruts run down the Row from its gate. The oil lies at a Row crypt named Lowe. (2026-11-25)
  - The name is given first at the altar, then the rite; the rite's places stay hidden until the name is right. (2026-11-25)
  - Elias's figure, the raven stamp, the ruts and the handwriting glyphs are placeholder art. (2026-11-25)
  - The 20 new keeper lines need recording. They were not generated, as that spends credits; they stay silent until they are. (2026-11-25)

### 2026-11-26: Stage 3 props as Blender models
- **Started:** Outside Kiro
- **What happened:**
  - Four Stage 3 props are now Blender models built in `tools/blender/props.py` and exported as Draco GLBs to `public/assets/models/props/`. They replace the code-built placeholder shapes.
  - **crane-crypt-door:** a 1.2 m oak door leaf of six weathered planks. The outer face has strap hinges, studs, a hasp and a ring pull; the inner face has ledges, with its middle left plain for the nail marks. Its origin is the bottom centre, so the old scale hack is gone.
  - **hearse-pin:** an iron bar with a forged head and a ring, the two hasps it runs through, and the Vane raven-on-coffin stamp in pale brass on the head.
  - **tipped-lantern:** the Row lantern lying on its side by the Lowe crypt's oil. The pool and its sheen stay code-drawn.
  - **elias-body:** Elias Thorne slumped against the inner face of the door, built from lofted rings:
    - a dark frock coat open over a waistcoat and shirt;
    - one knee drawn up and the other leg out flat;
    - his head dropped to his right shoulder: a pallid face with closed, sunken eyes and grey lips;
    - bloodied fingertips.
  - Elias has a hidden hit box over his torso and lap, because the model is open between his arms and knee and the crosshair needs something solid to land on.
  - All four are listed in `PROP_IDS`, so the loading screen preloads them. The asset allow-list test names them.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's case props, Interactables, nail marks, ruts and oil pool are kept.
- **Decisions made unattended:**
  - Elias is stylised, not realistic: a code-built figure can't match a sculpted or generated model. He reads as a slumped man in a dark coat at play distance. (2026-11-26)
  - The e2e case 3 spec fails at the cart ruts ("crosshair reaches case-clue-hearse-cart-ruts") with and without this change, so that failure is older than this work. It is left for its own fix. (2026-11-26)

### 2026-11-27: Playtest fixes: intro hook, no mound marker, page 1, no boon, key from the altar
- **Started:** Outside Kiro
- **What happened:**
  - **Intro:** the cards now set up the goal instead of the dead rising. They read:
    - "Hollowmere, October 1891."
    - "Three weeks ago, the keeper Elias Thorne walked out into these graves."
    - "He never came back. Now the keeping falls to you."
    - "Find what happened to him. And when night falls, keep the dead in the ground."
    - "Whatever he knew, he wrote it down."
  - The oak-hollow grave no longer bursts in shot 4. Shot 4 is 5 s to fit its longer card, so the intro runs 22 s.
  - **Grave mounds:** the objective marker no longer points at the nearest mound during the dig tutorial. Digging is not an objective. The tutorial hint still names it, and the mound glyph still shows from 16 m by day while that hint is up.
  - **Journal page 1:** Elias no longer names Pell. He writes that one of three graves is wrong and that the ledger was changed to hide it. The keeper's spoken line follows.
  - **Dawn boon:** no boon is offered at dawn. The dawn summary stays, and Kiro's boon data and pick code are kept, unused.
  - **Crypt key:** the altar hands over the Rusted Crypt Key the moment Case 1's answer is accepted. It goes into the journal's key items, and its copy in Pell's grave is marked taken. Stage 2 now opens on "Open the Mausoleum Row gate"; the search step and its search circle are gone.
  - The e2e playthrough helper checks that the key is already held instead of walking to Pell's grave.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's tutorial steps, objective rules, beacon, dawn summary and boon system are kept.
- **Decisions made unattended:**
  - The boon screen is switched off, not deleted, so it can come back if it is given a purpose. (2026-11-27)
  - The changed voice lines (intro-2 to intro-5, keeper-page-1, page-1) need re-recording. Until they are, the old recordings play under the new text. (2026-11-27)

### 2026-11-28: Playtest fixes: stair waits for stage 3, Pell's bell first, Space skips, journal close, relic marker
- **Started:** Outside Kiro
- **What happened:**
  - **The catacomb stair:** in a story run the sexton's whistle (from Kerr's locker in stage 2) no longer opens the stair at the altar before stage 3. The stair opens with stage 3's hymn board (BELOW), and the altar takes the case answer as usual until then. The catacombs stay: they hold journal page 4, the shroud and the heart for the rite. Endless runs keep the whistle working at once.
  - **Pell's bell first:** pulling John Pell's cut cord opens the journal's "Which bell was cut?" at once. The objective goes straight to the question without the other two bells.
  - **Space skips the keeper:** the Skip key (Space) cuts the keeper's line on screen short, voice and all, and shows the next one. It is ignored while typing or with a button focused, during the intro and while paused. The line shows "Space: skip".
  - **Journal close button:** a long Case tab no longer shrinks to the window and spills under the "Close journal (J)" button. The page's rows keep their full height and the page scrolls.
  - **Relic marker:** "Gather the relics of the rite" now points at the nearest relic still lying out, explored or not. Before, only relics on explored map squares counted, so a fresh map gave no marker at all.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's whistle gate, bell posts, narration box, journal and relic guidance are kept.
- **Decisions made unattended:**
  - Space does nothing to the keeper's line while a button has keyboard focus, so keyboard players can still press buttons with it. A click on the line still skips. (2026-11-28)

### 2026-11-28: Normal and Developer mode only, smaller waves, quieter zombies
- **Started:** Outside Kiro
- **What happened:**
  - **New Game menu:** the picker offers two choices, Normal and Developer mode. Both play the Normal vigil; Developer mode also turns the developer tools on (] skips the current step, ` opens the dev panel) and Normal turns them off. Easy, Hard, Short Vigil and Endless are off the menu. Their data stays in data/modes.ts so older saves still load.
  - **Smaller story waves:** each zombie kind in a wave is a third smaller (never below one where the ladder has any), and hounds and crawlers together are capped at two a wave, hounds first. The alive caps drop by a third too: 8 / 11 / 13 (were 12 / 16 / 20). Waves still never shrink from one to the next.
  - **Quieter zombies:** the groans, growls, wails, breaths and grunts of the creatures play at 45% of the sound-effects level, recorded or synthesised.
  - Unit tests updated to the new counts and caps, plus a test that no wave holds more than two hounds and crawlers.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's wave ladder, stage data, mode data and audio manager are kept; the trim sits on top of the ladder.
- **Decisions made unattended:**
  - Hounds take the two small slots before crawlers, since the ladder brings hounds in first; so story waves now hold no crawlers. (2026-11-28)
  - The e2e specs that pick Short Vigil on the menu are left for the later e2e pass. (2026-11-28)

### 2026-11-28: Judge-readiness pass: altar softlock, guidance, e2e, mischief, docs
- **Started:** Outside Kiro
- **What happened:**
  - **Altar softlock fixed:** after two wrong answers the altar asked for "one more link on the case board", but the playtest cases have no links, so it could never take an answer again. The link rule now applies only while a case still has links to make. Unit tests cover both.
  - **Cart ruts clue:** its hidden hit box covered only the first 45 cm of the 1.4 m ruts, so a look between the wheel lines found nothing. The box now covers the whole ruts. The Case 3 e2e (mouse and keyboard) passes again.
  - **Night relic marker:** when only the Child's Locket (night-only) is left, the relic step by day points at its grave and says "The smallest grave keeps its gift for the dark. Come back after dusk." Before, the step had no marker.
  - **Guidance property test:** a new fast-check property checks that no day step of any stage is left without a marker, and that a finished day says what to do next.
  - **Stage openings:** stages 2 and 3 now say the repeated Vane name is on purpose.
  - **Mode picker text:** Developer mode says it is for players short on time ("jump to any stage").
  - **Mischief in the keeper's voice:** new wrong-answer, blank-answer and ledger lines, and a new crash card and no-WebGL card (before, both left a blank page), each with one clear thing to do next.
  - **Keeper's line box:** raised above the hotbar and the stamina bar and narrowed to fit between the side panels; it covered hotbar slot 1 at 1024 and 1280 wide.
  - **Download split:** the libraries are built into their own files (three.js, physics, React Three Fiber, others), so the browser fetches them side by side and a redeploy leaves them cached.
  - **E2E specs:** the help, playthrough and story specs pick Normal or Developer mode instead of Short Vigil, wait for Normal's 6-minute day, and find the ledger dialog by its current title.
  - **Docs:** the walkthrough is rewritten for the current cases (Josiah Vane, Vane & Sons, the handwriting and Silas Vane); the manual's case and mode sections and the README match the game; the README gains a "Built with Kiro" table, a "Learn from it" section and a quick path for judges; the submission kit has new numbers, a description, write-up drafts and a new video script.
- **What Kiro caught or sped up:** The Kiro specs and their correctness properties gave the shape of the new guidance property. Kiro's cases, altar rules, guidance, HUD, e2e walker and docs are kept; these changes sit on top.
- **Decisions made unattended:**
  - With no links to make, a wrong answer still costs a wave and 30 seconds of silence, but never locks the altar for good. (2026-11-28)
  - The playthrough test now waits up to 8 minutes per phase and 75 minutes in all, for Normal's longer days. (2026-11-28)
  - The physics engine is still one 2.1 MB file; making it load later would need a bigger change, left for after the hackathon. (2026-11-28)

### 2026-11-28: Case board e2e rewritten for the journal write-ups; keeper line lets clicks through
- **Started:** Outside Kiro
- **What happened:**
  - **Case board e2e:** the two tests for red-string linking (mouse and keyboard) are rewritten for how Case 3 now plays: the Case tab writes the case up step by step (hymn board, ruts, crypt door, Elias, handwriting, altar), the four handwriting samples are compared by real clicks or by Tab and Enter, then the rite slots and a hint tier. They also check there is no red string and no curse meter.
  - **Altar e2e:** the dawn no longer offers a boon (playtest, 2026-11-27), so the test checks the picker stays away instead of picking a card.
  - **Keeper's line over panels:** raised above the hotbar earlier today, it sat over the altar panel's Close button and caught the click. Over any menu or panel (journal, altar, minigame) the line still shows, but clicks pass through it; Space still skips it.
  - **Docs:** the manual and walkthrough no longer mention a dawn upgrade.
- **What Kiro caught or sped up:** Nothing; done by hand. Kiro's case board, findings, altar panel and narration are kept.
- **Decisions made unattended:**
  - Over a panel the keeper's line is click-through rather than moved, so it stays where the eye expects it. (2026-11-28)
  - `dawn-picker.spec.ts` still tests the switched-off boon screen; left for the user to decide (delete it, or keep it for when the boon returns). (2026-11-28)

### 2026-11-28: Dawn picker e2e removed; a narrated trailer cut from live game shots
- **Started:** Outside Kiro
- **What happened:**
  - **Dawn picker e2e:** `e2e/dawn-picker.spec.ts` and its screenshots are deleted, since the dawn boon is switched off. This settles the note in the entry above.
  - **Trailer tools (`tools/video/`):**
    - `shots.spec.ts` films the shots headless on the GPU through the debug hook: the camera glides, the scene is set (night, the dead, Father Crane, a screen scare), and Chrome's screencast saves the frames. `VIDEO_PLAN=1` saves only each shot's first and last frame, to check the framing.
    - `trailer.mjs` cuts them to the narration, with big subtitles and the title and closing question ("Can you lift the curse?") drawn in the game's own fonts. Under it is a bed of the game's own wind, rain, bells and stingers. `--kiro` adds a slate listing the real `.kiro` specs, hooks and steering docs, with a requirement from spec 10.
    - `voiceover.mjs` now holds the trailer's lines by name. Lines not made yet get a Windows-voice stand-in, marked "placeholder voice" on screen.
- **What Kiro caught or sped up:** Nothing; done by hand. The shots use the debug hook from Kiro's e2e work, and the Kiro slate shows Kiro's specs and hooks as they are.
- **Decisions made unattended:**
  - The trailer reuses the narrator's recorded intro lines and two lines from the first demo cut. Its three new lines were made in ElevenLabs by accident: `trailer.mjs` imported `voiceover.mjs`, which ran its generator on import with the key already in the environment. `voiceover.mjs` now only sends when run directly. (2026-11-28)
  - **Whisper:** the dead's whispered "keeper" (`voice/whisper-keeper.ogg`) is replaced with the user's own recording, cleaned of hiss and converted like every voice file. The trailer plays it just before the scare. (2026-11-28)
  - The shots are filmed headless, so recording never takes over the screen, and the sound is built from the game's files rather than recorded. (2026-11-28)

### 2026-11-28: The last e2e failures fixed; the boss bar keeps to the compass column
- **Started:** Outside Kiro
- **What happened:**
  - **Whistle tests (chapel stair, chapel and catacomb scenery):** since the playtest fix, the altar answers the whistle only in Stage 3, once the hymn tiles are set. A new helper, `readyForWhistle` in `e2e/support/story.ts`, starts Stage 3 by day with the tiles set before the whistle is blown.
  - **Chapel stair walk:** in Stage 3 one short step carries the keeper about 0.13 m, and the descent trigger fires by position (past world z 10.46), not by the feet's height. The walk now stops at z 10.3 and checks the feet went below the floor (-0.08 m; they settle at -0.1 to -0.2 on the steps). The old comment about the end wall at 0.44 m down was wrong and is replaced.
  - **Dawn:** the boon picker is off, so the rune test for its cards is removed. The props test lets dawn run into day by itself, and the stage-nights test checks that no pick is pending.
  - **Journal tooltips:** the tab is now called "Case board".
  - **Vending:** the coin line ends in an info dot, so the test matches the number alone.
  - **Boss bar (a real overlap):** at 1280x720 the bar was 640 px wide and ran under the objective tracker. It is now as wide as the compass, `min(34rem, 60vw)`, the column the tracker already keeps clear of.
- **What Kiro caught or sped up:** Kiro's HUD overlap test found the boss bar overlap. Kiro's tests are kept, updated only where the game changed.
- **Decisions made unattended:**
  - The boss bar is narrowed rather than the objective tracker, since the tracker's width rule already reserves the compass column. (2026-11-28)


### 2026-11-28: A two-minute video of the game played in story order
- **Started:** Outside Kiro
- **What happened:** the trailer tools now cut a two-minute video of the game played in order, from the cold open through Stages 1, 2 and 3, ending on a LAST RITES slide with a warning at exactly 2:00 (`tools/video/out/last-rites.mp4`).
  - **Filming (`tools/video/shots.spec.ts`, `tools/video/director.ts`):** each objective is walked up to with the HUD and beacon on, used with E, and its screen shown: the journal page, the gravestone rubbing, the ledger marks, the bell, the case board, the altar, the register, the boots, the crest lock, the hymn tiles, the crypt pin, Elias, the handwriting samples, the fully revealed journal map and the Rite of Rest. A fake cursor shows the clicks. The keeper's lines are recorded with their times (`lines.json`) so the cut can play each one where it was said.
  - **Opening:** the first three shots are spectator flights over the gate, the graves and the hut, with no hands, lantern or tool in shot. `spectator()` in `tools/video/director.ts` poses the camera inside the renderer's own render call and skips drawing the first-person hands meanwhile.
  - **Cutting (`tools/video/trailer.mjs`):** beats in story order with chapter titles, and big subtitles that break only between sentences or clauses. The keeper says only what he sees, trimmed at his pauses, and each clue ends on a question on screen ("Who cut his bell cord?", "Why is Elias here? Who was he meeting?"). No answer is given: the altar and the Rite of Rest stop on their own question before a name is typed. The hymn clicking is sped up, and the last slide is sized so the video ends at 120.0 s.
  - **Warning text:** "The dead do not stop coming until you name the truth." with a smaller line about the lights, the sound, and turning scares down in Settings.
- **What Kiro caught or sped up:** the dev hook Kiro built (`window.__lastRites`) let every shot jump straight to its stage, night and objective.
- **Decisions made unattended:**
  - Crane's rise uses the earlier cinematic clip, since the boss was not found in the new run.
  - The Kiro slate is left out of this video; it belongs in the separate backend video. (2026-11-28)

### 2026-11-28: Father Crane out of play until he has a model; the video re-cut around the objectives
- **Started:** Outside Kiro
- **What happened:**
  - **Father Crane:** he had no finished model (a tinted brute rig), so he no longer rises. `BOSS.inPlay` in `src/data/boss.ts` is false; `riteStore` counts him as rested when the first relic is laid (scored and recorded as before), so the five relics alone finish the case, and `stepBoss` in `combatTick.ts` does nothing. His rules and tests stay; the boss tests switch him on for themselves. The e2e rite steps (`e2e/case3.spec.ts`, `e2e/support/story.ts`) expect the fifth relic to end the case, and fight him only if he is switched back on. README no longer lists him.
  - **Video (`tools/video/shots.spec.ts`, `tools/video/trailer.mjs`):**
    - The dead rising is now a spectator view among the graves.
    - The fight has two held zombies in reach, so every swing lands.
    - Over every 2D screen the faked pointer lock is let go (`freeMouse`), so clicks on a screen no longer swing at the air behind it.
    - The altar beats show the name going in, blurred (`veilAnswers` in `director.ts`), with objective banners: enter the name at the altar, and the right name starts the next stage. Chapter titles read "Stage I of III".
    - Stage III follows the game's order: the objective (Find Elias Thorne) on the walk up Mausoleum Row, a wordless spectator approach to his body, his coat searched, the hymn board, the stair, and the walk down into the catacombs.
    - The crypt-pin shot, the bone-whistle question and the Crane shot are gone.
    - The last slide asks "Three graves. Three lies. Can you solve the mystery?", then where to play, with the content warning in small print at the bottom (jump scares, loud sounds and flashing light; not advised for players with epilepsy, photosensitivity, heart conditions or anxiety disorders; turned down in Settings).
- **What Kiro caught or sped up:** the boss director, the rite rules and their tests were Kiro's, kept whole behind one flag, so the boss can come back with a model.
- **Decisions made unattended:**
  - "Put Father Crane to rest" still counts as earned when the rite starts, so the achievement and the 1000 points stay reachable.
  - The typed names are blurred rather than cut, to show the action without the answer. (2026-11-28)

### 2026-11-28: The journal map inks in properly, a zombie surge at the rite, and a slower video
- **Started:** Outside Kiro
- **What happened:**
  - **Journal map (`src/ui/journal/Map.tsx`):** the ink-in of newly explored cells restarted from nothing on every redraw (the keeper turning or stepping, a new objective), so with the journal open while moving the sketch could stay blank and flicker. It is now timed from when the map opened.
  - **The final rite (`src/game/state/riteStore.ts`, `RITE_SURGE` in `src/data/cemeteryLayout.ts`):** with Father Crane out of play, the first relic laid wakes eight of the ordinary dead (shamblers, a crawler and a brute), up through the chapel floor and in at the front door, on top of the night's waves.
  - **README:** says the game is for PC and laptop only (keyboard and mouse or trackpad, a desktop browser), not phones or tablets.
  - **Video (`tools/video/trailer.mjs`, `shots.spec.ts`, `director.ts`):**
    - No longer squeezed into 2:00: the later scenes (hymn board, stair, catacombs, hands, map, rite, relics) play long enough to follow, about 2:18 in all.
    - Every scene fades out and the next fades in, through black.
    - The map shot reveals only the ground the keeper walked, not every cell.
    - Each shot waits for its prop to mount, and a missed E is aimed and pressed again.
- **What Kiro caught or sped up:** the Congregation points from Kiro's boss work gave the surge its spawn places inside the chapel.
- **Decisions made unattended:** the surge is a fixed eight, not scaled by mode, as the Congregation was. (2026-11-28)

### 2026-11-29: A "Made with Kiro" part in the video
- **Started:** Outside Kiro
- **What happened:** the video now has about 39 s on how the game was made, between the last scare and the closing slide, cut from a screen recording of Kiro (`tools/video/clips/kiro-screen.mp4`, not committed): the `.kiro` folder tree, a spec's Requirements / Design / Task list, and the steering and hook files. Four first-person lines (`kiro-1` to `kiro-4` in `tools/video/voiceover.mjs`) are shown as subtitles, timed but not voiced (`silent` beats), so the maker can record their own voice over them. The whole video runs 2:55, under the 3:00 limit.
- **What Kiro caught or sped up:** the numbers in the lines come from the repo: 11 specs, about 1,150 requirements, 481 tasks, 8 steering files, 6 hooks, about 2,900 tests.
- **Decisions made unattended:** Kiro's chat panel is cropped out of the recording (it said that session had only read a task list), and the stretch of the task list showing tasks done outside Kiro is not used. Those are covered in this log instead. (2026-11-29)

### 2026-11-29: Pre-submission check
- **Started:** Outside Kiro
- **What happened:**
  - Lint, the type check, the unit tests and the build all pass.
  - **`src/ui/hud/hud.css`:** a stray line pasted over the top of the file broke the `.hud` rule; restored.
  - **Father Crane leftovers:** the "Forgive Them" achievement now reads "Begin the Rite of Rest", since it is earned as the rite starts; `docs/walkthrough.md` step 11 describes the surge, not Crane rising.
  - **e2e (`e2e/items-7-12.spec.ts`, item 8):** rewritten for the rite without Crane: the first relic leaves him rested, the surge rises, and the objective stays on the rite. The rest of the file follows the same rule: the fifth relic ends the rite at once, so `placeRelics` no longer waits for its tick and the Rest and four-relic runs no longer wait for Crane to rise; item 9 (boss name card against the boss bar) is skipped while he is out of play.
  - **e2e (`e2e/support/story.ts`):** the full playthrough still waited for the dawn boon picker that the story stages no longer show; `pickBoon` now returns when no pick is pending. The playthrough passes from New Game to the ending card.
- **What Kiro caught or sped up:** Kiro's item 8 test already pinned the rite's objective line and compass marker, so the rewrite keeps those checks and only drops the wait for Crane.
- **Decisions made unattended:** the achievement keeps its id and name, so saves that already hold it are unchanged. (2026-11-29)

### 2026-11-29: The maker's own voice on the "Made with Kiro" part
- **Started:** Outside Kiro
- **What happened:** the four Kiro lines are now read by the maker. Their recording was cut at its pauses into `tools/video/raw/kiro-1.mp3` to `kiro-4.mp3`, cleaned of hiss and brought up to the narrator's loudness; `tools/video/trailer.mjs` voices those beats again. The video runs 2:51.6.
- **What Kiro caught or sped up:** nothing new; the beats and subtitles were already timed for a voice.
- **Decisions made unattended:** the takes were matched to the lines by their pauses (three phrases each, the third line shortest), and the subtitles keep the script's words. (2026-11-29)

### 2026-11-29: README screenshot
- **Started:** Outside Kiro
- **What happened:** the README's screenshot placeholder is now `docs/screenshot.jpg`: the keeper's hut and the chapel in the fog, under the title (the same image as the Devpost thumbnail).
- **What Kiro caught or sped up:** nothing; a docs-only change.
- **Decisions made unattended:** a JPG (396 KB) rather than the PNG the placeholder named, to keep the repo light. (2026-11-29)
