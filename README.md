# GIANT

**Rise from Lagos ward councillor.** GIANT is a free Nigerian politics and city-building game, built solo: concept, game design, simulation, art direction, 2D and 3D, and the online features.

▶️ **Play it free in your browser:** [giant.isaacomueti.com](https://giant.isaacomueti.com) · Case study: [isaacomueti.com/case-study/giant](https://isaacomueti.com/case-study/giant)

> This repository holds the early (Phase 0) foundation of the game: the simulation core, the isometric ward map and the design document. The live game has grown well beyond it (see below).

## The game

You are the newly elected councillor of Ward 7, Mushin, Lagos, and the next election is 120 days away. Every decision moves your approval, the ward treasury and your "heat". Fix the light, water and roads, deal with godfathers, market women and rival councillors, and decide how clean you want to stay.

In the live game:
- A deterministic simulation of a Lagos ward: economy, approval, heat, food prices, safety and light
- Missions and story events set in real Lagos places (every person, party and company is fictional)
- Rival councillors competing for the same voters, leading up to an election
- The whole game is played through an in-game phone, with an isometric map of the ward and a 3D "walk the ward" mode
- Online rooms with live text chat and peer-to-peer voice chat, cloud saves and a public Hall of Fame
- Plays in the browser on phone or computer, with Windows and Mac desktop builds

## What's in this repo

A typed pnpm monorepo that keeps the game rules completely separate from the UI:

```
apps/web/           React 19 + Vite + Tailwind front end, PixiJS isometric ward map, HUD and build menu
packages/sim/       Deterministic simulation: tick loop, economy, approval, heat, events, seeded RNG
packages/content/   Game data and balance values, kept separate from the code
docs/GDD.md         Game design document: vision, pillars, career path and systems
```

Engineering choices:
- **Deterministic simulation:** a seeded RNG and pure tick functions, so the same inputs always produce the same ward. That makes it testable and lets an automated checker tune the balance.
- **Unit-tested core:** Vitest tests for the tick loop, economy, approval, buildings, RNG, money formatting and isometric maths.
- **Strict tooling:** TypeScript, ESLint and Prettier across every package.

## Run it locally

Requires Node 22+ and pnpm.

```sh
pnpm install
pnpm dev        # start the web app
pnpm test       # run the simulation tests
pnpm typecheck
```

## Tech

React 19 · TypeScript · Vite · Tailwind CSS · PixiJS · Vitest. The live game also uses Three.js, Supabase (accounts, cloud saves, realtime rooms), WebRTC and Electron.

---

Built by **[Isaac Omueti](https://isaacomueti.com)**, a founding engineer and full-stack product engineer. Open to founding-engineer roles, contracts and MVP builds: [dev@isaacomueti.com](mailto:dev@isaacomueti.com)
