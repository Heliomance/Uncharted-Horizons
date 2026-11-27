# The FTL endgame: where it stands, where it should be, and how to get there

27 November 2026, at v3.128. Tamsin: "We've done a few rounds of tweaks, it's time to take another top-level look at the situation as it is, where we want it to be, and how to get there without chasing down rabbit holes doing tweak after tweak."

All figures are from saved runs at v3.128: all 15 victory conditions, three benchmark players, 60 games a cell, rivals made under the same tree, none unfinished (`design/simulator/power/results/v3128_confirmation.txt`). They come from the corrected confirmation: the first one ran on a copy of the tree that still required Planetary Data Networks for Quantum Computing (section 3). The history of the rounds is in `ftl_history.md`.

## 1. Where we are

**Parity holds.** Victory medians are 303 / 306 / 380 (expert, novice, average), against base Civ V's 305 / 305 / 380.

**The investigation plays alike for every method.** The unified theory arrives at the same turn whatever the method (about 251 for the expert). Players become certain of their method within a few turns of each other (expert 272–280, average 344–355). Tunnelling is certain earliest, since in most games the others are ruled out before its own coherence test comes.

**The methods differ mainly in what comes after certainty: building the rest of the method.** Median turns from certainty to the build complete:

| | Warp | Wormhole | Tachyonic | Hyperspace | Plenum | Tunnelling |
|---|---|---|---|---|---|---|
| expert | 2–3 | 3–8 | 5–7 | 10–12 | 12–16 | 19 |
| novice | 3–6 | 3–6 | 5–7 | 9–11 | 13–16 | 19 |
| average | 5–9 | 6–10 | 6–10 | 10–16 | 15–16 | 19 |

From the field, Warp sits at −4 to −0.5, Wormhole −4.5 to +5.5, Tachyonic −6 to −0.5, Hyperspace −1 to +5, Tunnelling +3.5 to +4 (its earlier certainty offsets its long tail) and Plenum +5 to +9. The spread (the furthest method's distance from its field, averaged over worlds and players) is 6.4, from 12.3 at v3.127.

**How much of that is real.** At 60 games a cell:
- One method's distance from its field carries about ±1.3 turns of measurement error.
- With no real difference between methods, the spread would measure about 2.0 (2.5 at the 95th percentile). No design can get below that floor at this sample size.
- In the simulator, one game's victory varies by about 7 turns (standard deviation) for the same method and player. So a method 5 turns slower than another wins about 31% of head-to-head races, 3 turns slower 39%, 2 turns 42%. Real games vary far more, from maps, wars and rivals, so the same gaps would matter less in play. I don't know by how much.

## 2. Where we want to be

Tamsin's own goals, as they stand in the document and the digest:

1. **Parity with base Civ V's science victory, within 5 turns either way.** Absolute. Met.
2. **No method gives an advantage beyond ordinary game-to-game randomness** (W15 rule 5; digest §9). This had never been given a number, which is one reason the rounds hadn't stopped.
   - **Settled the same day** (Tamsin): each of the 15 victory conditions, every method in every world on its own, within the player's limit of base Civ V's science victory (305 / 380). The limits are 5 turns for the expert and 10 for the novice, who plays a looser game with more randomness. The average player's limit is 7. They are outer bounds: "lower variance is still better for both novice and expert". This replaces both the pooled parity check and the spread as the target. The spread stays a diagnostic.
   - At v3.128 seven conditions are outside the limits (`confirm_report.py` now prints every one):
     - the expert's atomic Warp (−8) and Tachyonic (−5.5), both quick: the atomic world runs about 4 turns quick for the expert;
     - the average player's atomic Tunnelling (+6.5), Plenum (+7 and +5.5), and Substance Warp (−6) and Wormhole (−6.5).
   - The novice is within 10 everywhere, though its atomic Wormhole is at +9.5.
3. **The investigation plays well and alike for every method** (W12, W17): the theory, steady narrowing, certainty. Met, as above.
4. **The benchmark players approximate real players** (Tamsin: rivals are "an approximation of what the real game would have"; the players decide on what the screens show). One question remains open: should the expert and the rivals fund work they can see before ideas they can't (`VISPREF`)?

(No target has been set for the Space era's other content, the non-FTL breakthroughs a player holds at the launch: about 20 at v3.127.)

## 3. Why the rounds haven't converged

- **No definition of done.** Without a tolerance, every residual looked like the next thing to fix.
- **The yardstick kept moving, and moved the numbers most.** The spread was 3–5 at round two and v3.120. v3.122's era timing took it to 13.2. Designing brought it down to 10.1 by v3.125. The switch to players who see only the screens took it to 17.8. The endgame rule brought it to 12.3, and v3.128 to 6.4. The two largest moves were changes to the measurement, not the design, and each reshuffled which method was slow.
- **Levers doing two jobs.** Era and Space prices and the Space era's chance a turn have been used both for parity and for balance. Each balance fix moved parity, and each parity fix moved the balance.
- **Fixes aimed at symptoms, one row at a time.** A price here, a prerequisite there, each judged by its own measurement, so their interactions were found late.
- **Measuring something other than the design.** The run patch rewrote six rows to cells from v3.112. Nothing showed until v3.128 changed one of them, Quantum Computing. Its first confirmation then measured the old row and pointed at a cause, the merge, that wasn't there. The patch now warns whenever a run's copy differs from the document.
- **Some differences chased were near the noise** (±1.3 per method, a spread floor of 2.0).

## 4. The structural cause of what remains

The tails line up with one feature of each method's build: **whether a build row waits on another Space-era build row that is not one of the method's tests.**
- The tests, and what they need, get done during the investigation, because every player chases them. So a build row that hangs directly off a test is ready when certainty comes.
- A build row behind a non-test row only becomes discoverable once that row is discovered. Its idea then has to occur (10% a turn), and then it has to be studied, all after certainty.

| Method | Its build waits on | Layers beyond the tests | Tail (expert) |
|---|---|---|---|
| Warp | Exotic Matter Engineering ← exotic-matter test; Superconducting Energy Storage ← nothing from the Space era | 0 | 2–3 |
| Wormhole (atomic) | Transformation Media ← exotic-matter test + Casimir (that test's own prerequisite) | 0 | 3 |
| Tachyonic (atomic) | Storage Rings, Orbital Assembly ← nothing from the Space era | 0 | 6 |
| Wormhole / Tachyonic (elemental) | Transformation Media ← Aetheric Vacuum; Boundary Ring ← Re-Tempering Reactor (both ×1, available early) | 1, cheap | 7–8 |
| Hyperspace | Higher-Dimensional Geometry ← Optimisation Theory (×2.5) | 1, dear | 10–12 |
| Plenum | Current Sail (×2.5) ← Reusable Launch Vehicle + Aerospace Industry; Current Rigging ← Aerospace Industry | 1, then a dear row | 12–16 |
| Tunnelling | Macroscopic Quantum Control ← Quantum Computing (×2) ← Quantum Entanglement Mastery | 2, dear | 19 (but certain earliest) |

This also explains the persistent pattern since round two: Tunnelling and Plenum slow, Warp quick.

## 5. How to get there: one pass, then stop

**Step 1: fix the yardstick** (decisions, no measuring):
- the definition of done: settled, as in section 2. Confirm at 120 games a cell, which cuts each condition's measurement error from about ±1.3 to ±0.9 turns;
- the benchmark players (decide `VISPREF` once, then change the player model only for a demonstrated bug);
- one lever for parity only: the prototype's price. It comes after the race, so it moves every method's victory alike and leaves the balance alone (measured on 17 October: 5× → 10× the Space price added 5 turns to every method). Era prices, the Space price and the 10% chance stay where they are. A uniform lever can centre a player's conditions but not narrow them. The expert's run from −8 to +4, 12 turns, which is more than its 10-turn band, so the balance work is needed whatever the lever.

**Step 2: one structural decision, on design grounds.** Adopt a rule for the shape of every method's engineering, for example: *a build row may wait only on the unified theory, the method's own tests and what they need, and rows a player can have from the start of the Space era at ×1.* Add it to W15 and to the battery, so it holds from then on. Then decide, in one sitting, how the methods it flags meet it in a way that makes sense for their physics and lane. At v3.128 that is mainly Plenum, with Hyperspace at the edge. Tunnelling breaks the rule but is inside the tolerance; whether to bring it into line anyway is part of the same sitting. Shapes still vary in fields, tests, instruments and power, so W15's rule 4 holds.

**Step 3: one price pass, done mechanically, only if needed.** Use only each method's last engineering row's multiplier, within ×1–×4, to bring anything still outside the tolerance inside it. Iterate by formula, not by judgement. Then set the prototype's price for parity, and run one confirmation at 120 games a cell.

**Step 4: stop.** Record the result, freeze FTL balance until playtesting, and leave anything inside the tolerance to play. Turn to the rest of the design: the non-FTL Space-era fields, the research interface, the Competing Solutions audit and the other parked work.

**What we stop doing:**
- changing the discovery model's chances or windows to balance methods;
- row-by-row tweaks outside the pass;
- new player heuristics without a demonstrated fault.

## 6. Decisions for Tamsin

1. ~~The definition of done.~~ Settled: each condition within 5 turns of base Civ V's for the expert, 10 for the novice. The average player's limit: 7.
2. The benchmark players: visible work first, yes or no? (It changes the tails, so it comes before step 2.) Measured the same day (`results/expert_tactics_20261127.txt`): visible work first, a weighting by the chance an unseen idea has occurred, or both, each beat the current rule by about 2 turns and don't differ from each other. Hedging, Endeavour use and the theory beeline make no difference. Loosening the premium cap gains up to 2.4 turns more, but only because the simulator's income ignores what a beeline costs the economy.
3. The prototype's price as the only parity lever?
4. The rule for the shape of each method's engineering (or another rule). Then how Plenum, and perhaps Hyperspace and Tunnelling, meet it.
