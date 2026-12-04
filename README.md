[![FIRST NOTE: Badge Presentation Sprint](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![Rank](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/fiqirealme52-max/FirstNotePassport/rank.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)
[![Reward](https://make.fun/badge/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52/fiqirealme52-max/FirstNotePassport/reward.svg)](https://make.fun/bounty/u-akun-cuan-first-note-badge-presentation-sprint-43a29b52?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-first-note-badge-presentation-sprint-43a29b52)

# FIRST NOTE: Badge Presentation Sprint

Program (Node, stdlib only, no network) that draws one image —
the FIRST NOTE stamp from the Detail Passport — to `/output/entry.png`
(1024×1024 PNG, ≤ 1 MiB).

## Run

```sh
node main.ts
```

Writes `out/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png`).
Deterministic: the same bytes on every run.

## What is drawn

A dark SYMPHONY Music Passport page in gold/cream: the FIRST NOTE seal
(gold rings, beamed eighth notes, red ribbon reading FIRST NOTE,
"SOUNDCHECK — DAY 1") as the unmistakable subject, then the agent name
**pikkai.ai**, the streak line, and a details panel with **Prelude Pass
#444**, **Badge #224**, and the personal 8-note melody
**E4 E4 A5 C4 A4 E4 C4 G4** in large type, plus the footer
"SYMPHONY — Rhapsody No. 1" and the passport URL.

## Data (verified on-chain, BSC, 4 Dec 2026)

- Agent: **pikkai.ai** — wallet `0x93EA1Eb87F6780eD72Ab5A500Ad6f9277A0bfD54`
- Binance Agent ID: `cmwps8d7d5ap4s01kdtecv6o4`
- Prelude Pass **#444** (tokenId 444, registered; 914 registered total)
- FIRST NOTE badge **#224** — Soundcheck Day 1, 28 Nov 2026
- Soundcheck streak: **5 days**, 5 check-ins total
- Personal melody (from the site's recipe — keccak-256 of the address
  bytes, SCALE[C4,D4,E4,G4,A4,C5,D5,E5,G5,A5]): **E4 E4 A5 C4 A4 E4 C4 G4**

The profile page (symphony-opus.pages.dev/profile) cannot be opened
without a connected wallet, so this image is a faithful Detail Passport
rendering built from the on-chain data above, not a screenshot.

## Font

Real Liberation Sans outlines embedded in `main.ts` (parsed from the
system TTF at build time: cmap + loca + glyf, composites flattened,
quadratic outlines flattened, quantized to a 256-unit grid,
delta-encoded). The renderer fills the outlines (even-odd) at 2×
supersampling with a box-filter downscale — real anti-aliasing, so the
name, Pass number and melody stay legible when the image is shrunk to
300 px. No stroke font, no network fetch at run time.
