# Corebound Isles — Game Design Document

## Concept
A small, complete open-world island game that runs from a single static HTML file in a
desktop browser, fully offline. The island's six landmarks have lost their AI cores;
the player crosses the island on foot or by scooter, follows a golden route to each
landmark, collects its core, and delivers all six to the CHAYNE Office tower to
restore the island.

## World
- One hand-laid-out island (about 2400 × 1760 world units) with coastline, beaches,
  fields, trees, houses and roads.
- Six landmarks, each with its own building art and labelled on the map:
  Lighthouse, Harbor, Market, Observatory, Shrine, Windmill.
- The CHAYNE Office tower at the island's centre is the delivery point; its dock
  glows when all cores are carried.
- Eight wandering NPCs with speech bubbles for life and hints.
- A road graph connects all landmarks; the golden dotted route is computed over
  that graph (Dijkstra) from the player to the current objective.

## Player and traversal
- Walk with WASD / arrow keys, click-to-move, or the on-screen joystick on touch;
  Shift runs.
- A scooter parked near the spawn: press E nearby to mount. Riding is much faster,
  the camera leads further ahead, and E dismounts. The world can be crossed either
  way, as the bounty requires.
- Collision: the player stays on the island and is blocked by landmark buildings
  and the office tower.

## Quest loop
1. HUD names the nearest uncollected landmark core and the golden route leads to it.
2. Stepping within range of a core collects it: particle burst, "+1 AI CORE"
   floater, sound, toast naming the next target; the core pips fill (n / 6).
3. With all six cores, the route leads back to the office dock; stepping into the
   dock wins: confetti, the "ISLAND RESTORED!" screen, run time and best time.

## Presentation and UI
- Canvas 2D, flat-shaded original art drawn in code (no external assets at all).
- Quest HUD (objective, sub-text, core pips, core count), timer chip, mode chip
  (On foot / Riding scooter), context prompt line, toasts, live minimap that mirrors
  the road graph, landmarks, cores and the player.
- Title screen with the island view behind it; win overlay with Play Again.
- WebAudio bleeps composed in code (mount, collect arpeggio by core count, win);
  sound starts only after a user gesture and can be muted.

## Technical shape
- `game/index.html` is the entire game: layout data, road graph, state, update loop,
  and one draw function per landmark/building type. No scripts, styles, images or
  fonts are loaded from anywhere; there are no network requests.
- Deterministic seeded decoration (mulberry32) so the island looks the same
  every run.

## Originality
Original name, world, art, code and sounds; no commercial game's names, characters,
art, music or levels are used.
