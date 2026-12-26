# Corebound Isles — Submission Notes

Entry: make.fun bounty "Make the best open world game"
(`best-open-world-game-20261224-0000`), deadline 2026-12-27T00:00:00Z.
Entrant account: @hundredeyesm (signed in by CHAYNE personally).

## What is in this repository
- `game/index.html` — the complete game, one static file, offline, no network.
- `main.ts` — hand-in program (kit starter layout, header adapted to this game);
  copies `game/` + `screenshots/` to the output dir and writes `dossier.json`
  via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — the kit's library, byte-for-byte unchanged
  (sha256 matches the kit's `kit.json` entry; the whole kit was verified against
  `kit.json`: 24 files, no mismatches; kit tarball sha256
  9e19358ddff72820589b2ceccfccd39e3cdfbbdd305dd0090fc262ead3a4cffe matches the
  `x-kit-tarball-sha256` header served by make.fun).
- `screenshots/` — 4 real renders (opening / riding / collecting / win),
  1280 × 800 JPEG, each ≤ 256 KiB, within the gate's caps.
- `LICENSE` — MIT (OSI-approved).
- `README.md` — description, controls, run and hand-in instructions, badges.
- `kit/` — gdd.md, test-report.md, transcript.md, this file, and a second copy
  of the screenshots under `kit/screenshots/`.

## Local verification (actually run, 2026-12-27)
- `MAKEFUN_OUTPUT_DIR=out node main.ts` — exit 0; wrote `game/`, the 4
  screenshots and `dossier.json` (1,080,157 bytes, under the 1.5 MiB cap).
- Run twice into two directories: outputs byte-identical
  (dossier.json sha256 61ccf37b4009d4eb316f15f7eb4b264e09fc2f94c14bdfbf70050403207ded8e
  both times), as the grader's two runs require.
- Headless play verification and static offline audit: see kit/test-report.md.

## Must be done by CHAYNE / at submission time (not done by the agent)
1. **README badges**: the rank/reward badge URLs in README.md contain the
   literal segments `OWNER/REPO`. Replace them with this repository's real
   GitHub owner and name before pushing — RULES.txt refuses badge URLs left
   with template placeholders. (The competition badge itself is final.)
2. **Create the public GitHub repository** under CHAYNE's own GitHub account
   (it must be created after 2026-12-24T11:00Z — any repo created now
   qualifies), push this directory, and set the repo's About: website =
   a page on make.fun, topic `makefun` (the `repo_about` check).
3. **Claim file**: if the GitHub account used is not the GitHub login linked
   to the make.fun account, add `.makefun/owner.json` containing
   `{"wallet": "<base58 address>"}` naming a wallet linked to the account,
   in the submitted commit. If the repo owner is the linked GitHub login,
   no claim file is needed. (No wallet address was available to the agent,
   so no claim file is included.)
4. **Transcripts**: bundle the build sessions at submission time and upload
   `transcripts.tar.gz` with the commit link — see kit/transcript.md.
5. **Submit** the commit link in the make.fun submission form (already opened
   by CHAYNE) and confirm the receipt before 2026-12-27T00:00:00Z.

No login, push, submission, payment, staking or wallet signing was performed
by the agent in preparing this repository.
