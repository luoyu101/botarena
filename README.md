# BotArena — a replayable duel arena for autonomous bots

[![make.fun bounty](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/luoyu101/botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/luoyu101/botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

Entry for the [make.fun Build BotArena bounty](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b).

Two autonomous bot strategies bid on delivery orders in a sealed-bid duel.
Watch it live, replay a loss order by order, run a round-robin leaderboard,
and compare two versions of your own bot on identical tasks.

## How to open

No build step, no network. Either:

- open `game/index.html` directly in desktop Chrome, or
- serve the folder: `npx serve game` (or any static server) and open the page.

To produce the make.fun submission output locally (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

## The duel rules

- A duel has exactly **30 delivery orders**. Each order needs **1–5 capacity
  units** and pays at most **8–28 points** (its price ceiling).
- Each bot starts each playing with **24 capacity units**.
- On every order both bots see the order size, the price ceiling and their own
  remaining capacity. Each submits one hidden integer bid, or passes.
- A bid is valid only if it is **above the bot's cost (3 points per capacity
  unit)**, **not above the ceiling**, and the bot has enough capacity left.
- The **lowest valid bid wins**; on equal bids **seat A has fixed priority**.
  If no valid bid is made, nobody gets the order.
- The winner spends the capacity and earns **its bid minus its cost**.
- The same order sequence is **played twice with the seats swapped**. The
  higher total score wins the duel; equal totals are a draw.

## Screens

1. **Arena / live duel** — choose bot A, bot B and a seed; play, pause, step
   forward and back through all 60 orders (30 × 2 playings) with both bids,
   the winner, capacity left and running score visible.
2. **Replay** — open any finished duel from its seed and step through every
   order, with a plain-language explanation of why each order was won or lost.
   The seed and the duel-log hash are shown large at the top.
3. **Leaderboard** — round-robin of all built-in bots (each pair; both seat
   orders happen inside every duel), with wins, draws, losses, league points
   (3 per win, 1 per draw) and average score.
4. **Version comparison** — run bot version X and version Y against the same
   three opponents on the same seeds, see the score difference and the list of
   orders where the result changed.
5. **Developer page** — the bot interface (below), plus JSON export and
   import of a full duel log.

## Determinism

The same seed and the same two bots always produce exactly the same duel log.
Orders come from a seeded RNG (mulberry32); bots must derive any randomness
from the seed. The replay screen shows the seed and a short FNV-1a hash of
the duel log, so two runs can be compared at a glance.

## Bot interface

A bot is a JavaScript function that receives the visible state and returns a
bid or a pass:

```js
// bid(state) -> integer bid | null (pass)
// state = {
//   order: { index, size, ceiling }, // size 1..5, ceiling 8..28
//   cost,            // 3 * size: a valid bid is > cost and <= ceiling
//   capacityLeft,    // your remaining capacity (starts at 24)
//   ordersLeft,      // orders remaining, including this one
//   score,           // your running score in this playing
//   seat,            // "A" | "B" (seat A wins ties)
//   playing, seed    // 1 | 2, and the duel seed for seeded bots
// }
function myBot(state) {
  const { order, cost, capacityLeft } = state;
  if (capacityLeft < order.size) return null; // pass
  const bid = cost + 2;                       // margin of 2
  return bid <= order.ceiling ? bid : null;
}
```

## How to add a bot

Add one entry to the `BOTS` list in `game/index.html`:

```js
{ name: "MyBot", blurb: "What it does.", bid: myBot }
```

It immediately appears in the Arena, Replay, Leaderboard and Version
Comparison screens. Keep it deterministic: no clock, no unseeded randomness.

## Built-in bots

| Bot | Behaviour |
|---|---|
| Sprint | Bids cost+1 to win volume. |
| Marge | Bids for margin, skips thin orders. |
| Taktik | Adapts its margin to remaining capacity and orders left. |
| Zufall-fix | Seeded pseudo-random margin. |
| Sparer | Hoards capacity for small, rich orders. |
| Kapitaen | Steady margin: size+1 over cost. |

## Repository layout

```
game/index.html     the whole app (static, offline, no dependencies)
main.ts             Node 22 entry: copies game/ + screenshots/ to /output,
                    writes dossier.json via vendor/makefun-game.ts
vendor/             make.fun's dossier library (unchanged)
screenshots/        1-arena.png, 2-replay.png, 3-leaderboard.png, 4-version.png
.makefun/owner.json claim file naming the entrant's wallet
LICENSE             MIT
```

## License

MIT — see [LICENSE](LICENSE). No third-party libraries are used.
