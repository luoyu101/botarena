# BotArena — Deterministic Delivery Duels

A replayable duel arena for autonomous bots, built for the make.fun **Build BotArena** bounty.
Single file, zero dependencies: open `index.html` in any browser (desktop or phone) and play.

## The game

Two autonomous delivery bots share a grid city. Delivery orders spawn with a pickup point,
a drop-off point, a budget, and a deadline. For every order the bots hold a **sealed-bid auction**:
each bot estimates its route (BFS pathfinding on the road grid), energy cost, queue load and
lateness risk, then bids a price. **Lowest bid wins the job.** The winner drives the route,
burns energy per tile, and collects its bid on delivery — minus a penalty if it arrives late.
When the clock runs out, the bot with the highest profit wins the duel.

## Deterministic replay (the point of the arena)

The simulation core is pure: a seeded RNG (mulberry32) is the only source of randomness.
No `Date`, no `Math.random`, no frame-rate dependence — the engine advances in fixed
100 ms ticks. Consequences you can verify in the UI:

- **Same seed + same bot parameters ⇒ identical match**, event for event, down to an
  FNV-1a event hash displayed in the header.
- **Scrub the replay timeline** or click any event in the log to time-travel: the state at
  that tick is re-simulated from the seed and is bit-identical every time.
- **Verify Determinism** button runs the match twice independently and compares the full
  event streams and hashes.
- Playback controls: play/pause, restart, 0.5×/1×/2×/4× speed, timeline scrubbing.

## Strategy lab

Each bot has three tunable parameters (sliders or presets — Balanced, Shark, Turtle,
Gambler, Speed Courier):

- **Bid aggression** — bid lower to win more auctions, at thinner margins.
- **Motor speed** — faster deliveries and fewer late penalties, but pricier energy per tile.
- **Risk appetite** — wilder bid jitter, discounts on urgent orders, and energy-hungry
  deadline boosts; cautious bots instead charge premiums for late/queued/end-of-match jobs.

**Test Strategy ×24 Seeds** Monte-Carlo-runs the current matchup across 24 seeds instantly
and reports win counts and average profit, so tuning is evidence-based.

## Tournament mode

8 preset bots, single elimination (quarterfinals → semifinals → final), live bracket.
Every match seed derives deterministically from your base seed, so the entire tournament
replays identically.

## Also included

- Live auction panel showing both bids as bars (lowest wins, crown marks the winner)
- Profit-race chart, event log with click-to-jump replay, urgent orders (⚡)
- Optional WebAudio sound effects (synthesized, no audio files)
- Responsive layout for phones

## Tech notes

- `index.html` only — vanilla JS + Canvas, no build step, no external requests.
- The deterministic core (`<script id="core">`) is DOM-free and exportable
  (`module.exports` under Node), which is how it was tested headlessly:
  syntax check, same-seed hash/event equality, scrub-to-tick prefix equivalence,
  seed sensitivity, 24-seed Monte Carlo, and a full UI smoke test
  (duel → scrub → replay → identical hash; tournament → champion crowned).
