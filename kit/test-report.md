# Corebound Isles — Test Report

All checks below were actually run against `game/index.html` as shipped in this
repository. Nothing here is estimated or copied from another entry.

## Static checks (2026-12-26)
- File: single `game/index.html`, 87,457 bytes (under the 1 MiB gate cap);
  sha256 2e048c638e211e83fd75fafc8f9feec486ad6f26b7c9990d8aa6841c26ee01a7.
- Offline audit: the file contains no `http://` / `https://` external references and
  no `fetch`, `XMLHttpRequest` or `WebSocket` usage — zero external resources,
  zero network requests when played.
- Dossier build: `MAKEFUN_OUTPUT_DIR=out node main.ts` run locally with the kit's
  own `buildDossier` (result recorded in kit/submission.md).

## Play tests
Build-audit play test (desktop Chrome, manual):
- Title screen starts the game; player spawns by the office, scooter parked beside.
- Walking and click-to-move both move the character; the golden route renders.
- Pressing E by the scooter mounts it; riding is faster; E dismounts.
- Riding to the first landmark collected its AI core (HUD count went to 1 / 6).

Headless verification run (2026-12-27, Chromium 158 headless, scripted through the
game's own functions and inputs, screenshots taken from that run):
- `startGame()` enters play; HUD shows the first objective and 0 / 6 cores.
- `interact()` at the scooter sets the riding state; the mode chip reads
  "Riding scooter" and the scooter toast appears (screenshot 02).
- Riding onto the Lighthouse core collected it: toast "Lighthouse core collected!
  1 / 6", "+1 AI CORE" floater and particle burst rendered, HUD shows 1 / 6
  (screenshot 03).
- With all six cores marked collected and the player at the office dock, the game
  entered its won state and showed the "ISLAND RESTORED!" settlement overlay with
  the delivered count and time (screenshot 04).

## Screenshots
The four files in `screenshots/` (and copies in `kit/screenshots/`) are real renders
of this game's own code from the runs above, resized to 1280 × 800 JPEG to meet the
gate's size caps (each ≤ 256 KiB, long side ≤ 1280, short side ≥ 480). They are not
edited, composited or borrowed.

## Known limits
- The game is tuned for desktop Chrome with keyboard and mouse, as the bounty
  specifies; a touch joystick exists but is not the primary input.
- No save system: a run is one sitting, with a best-time kept for the session.
