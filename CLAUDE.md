# Uncharted Horizons

A fork of Unciv (Kotlin/libGDX) that replaces the technology tree with a discovery-based research system: focus areas, breakthroughs, World Truths and an FTL endgame. The game code is still upstream Unciv; so far the work is design, done with Tamsin, whose design it is.

## The hardest design constraint: a science victory takes as long as base Civ V's

**A science victory must take as long as it does in base Civ V, for the same player on the same economy, and never longer. This is absolute.** The fork changes only the research system. Domination, cultural and diplomatic victories are unchanged and balanced against base Civ V's game length, so a longer science victory makes science unviable as a victory condition. (Tamsin, 15 October 2026, after it had been compromised more than once.)

- **Never trade it away.** No other goal outranks it: not the pace of discoveries, prices, the FTL puzzle's feel, incidental discoveries or any lever's elegance. Never offer "accept a longer science victory" as an option, and never call a measurement that runs longer "close enough". If a change you want lengthens the science victory, find what pays the turns back, or drop the change.
- **The reference** is base Civ V's science victory simulated on the same income. `design/simulator/power/base_race.py` runs Unciv's Gods & Kings tree to a launched spaceship, for a player who researches only what the ship needs and builds the Apollo Program and the six parts. On the simulator's economies (15 October 2026) that's **turn 305 on the good economy and 380 on the average one**. Re-run it whenever the simulated income or the ship's construction changes, and use its figures, not the era model's 320, which is base Civ V's whole-tree research time rather than its victory.
- **The check:** for every benchmark player, each of the 15 victory conditions (every FTL method in every world, taken on its own, not pooled) must have a median victory, with the ship's construction costed (`victory.py`), within the player's limit of the reference for its economy, either way: the expert and the novice against the good economy's, the average player against the average one's. The limits are **5 turns for the expert, 10 for the novice**, who plays a looser game with more randomness, and **5 for the average player** until Tamsin says otherwise (Tamsin, 27 November 2026; until then the check was one median per player pooled over all 15 conditions, within 5 turns). They are outer bounds: less deviation is better for every player. Parity means matching, so a science victory shorter than the limit allows is a problem too. `confirm_report.py <label>` prints every condition against its limit and ends in PASS or FAIL; report every victory measurement against the reference.

## The repository is the only memory

Each cloud session starts in a fresh container with a fresh clone of the repository. Anything not committed and pushed is lost when the session ends: tools, results, notes, parked tasks. Commit and push as you go.

**Work goes straight onto `master`.** It's a one-person project, nowhere near release, and Tamsin is happy to work directly on `master` for now, so no pull requests are needed. New sessions clone `master`, so work left only on another branch is invisible to them. If a session is set up on a `claude/*` branch, push its work to `master` as well: fast-forward it, or merge if `master` has moved.

## Where things are

- `design/tech_tree.md`: the design document, and the single source of truth. The GitHub wiki is generated from it.
- `design/notes/deferred_tasks.md`: parked work. Add to it and mark items done there, not in any list outside the repository.
- `design/notes/ftl_decisions_digest.md`: every settled FTL-endgame decision. Read it before touching §4.
- `design/notes/ftl_history.md`: what changed in the FTL puzzle and its costs, when, why, and what each round measured. Add each new round to it.
- `design/notes/ftl_review_20261127.md`: the top-level review of the FTL balance work (27 November 2026): where it stands, the definition of done proposed, and the one-pass plan to finish it. Read it before starting another balance round.
- `design/notes/discovery_workshop_report.md`: the candidate discovery model that every measurement since 1 October uses.
- `design/verification-battery/`, `design/simulator/`, `design/wiki/`: the tools. `design/README.md` explains each.
- `docs/Modders/` (`uniques.md`, `Unique-parameters.md`) and `android/assets/jsons/Civ V - Gods & Kings/`: Unciv's unique templates and rulesets, which every effect in the document must be written against.
- `~/.claude/projects/-home-user-Uncharted-Horizons/previous-chats/` (outside the repository): the transcripts of the design conversation on claude.ai, 13 February to 14 October 2026, with a README, a summary of its last stretch and `search_transcripts.py` (run it with `python3 -I`; `--who human` finds Tamsin's own words). Search them before saying what was or wasn't decided. They stay out of this public repository. **If the folder doesn't exist, for any reason (a new session, or a fresh machine under this one), ask Tamsin for the zip** and unpack it there.

## Changing the design document

1. Edit `design/tech_tree.md` and add a changelog entry with the next version number. The wiki takes its version from the newest entry, and refuses to publish an older one.
2. Run the battery: `python3 design/verification-battery/battery.py design/tech_tree.md`. A change is done only when the battery is clean apart from known, recorded failures. Compare its tier tally before and after.
3. Run `python3 design/wiki/build_wiki.py --check`. It fails on a broken link, or on a section it has no page for.
4. Commit and push to `master`. The *Publish design wiki* workflow updates the wiki within a minute or two; check its run in the Actions tab if a change doesn't appear.

Follow the document's own rules, in §7.0 (*Notation in the Prerequisites column*, *Filter discipline*) and §1.2.

## Simulator

- **Which tree it measures.** The design document itself, `design/tech_tree.md`, as it stands in the checkout. Runs patch a private temporary copy (`scratch_run.sh`) and never touch the document.
- **Standard run:** `bash design/simulator/power/runcell.sh <world> <method> <suffix>`: 60 games by the expert player on the finalised design. The agreed levers and `WROWX=4`, the discovery model's safety net (`REDISCOVER=0.1 W16=0`, v3.120), `ENDUNOCC=1` (the simulated players never Endeavour on ideas under study, which the design allows since v3.121), v3.123's eras and prices (`DEVENDS`, `WINTURNS`, `ERAPRICE=Ancient:1.5`, the Modern and Atomic prices at ×1), v3.124's Space price (`SPACEPRICE=1.05`) and Competing Solutions' margins and lock-outs (`COMPETE=1`), v3.127's Space era as the endgame (`SPACEOCC=0.1`: no Space-era window closes, a STANDARD idea's chance 10% a turn) and players who decide on what the screens show (`VISIBLE=1`), with rivals made under them and v3.128's tree (`POOLTAG=128`), are defaults (`design/simulator/power/defaults.py`), so pass `VAR=value` after the suffix only to try a variant (`LEVERS=` switches every lever off). A variant that changes prices or eras needs rivals made under it: `make_pool.sh <world> <tag> VAR=value ...`, then `POOLTAG=<tag>`. `runnov.sh` and `runavg.sh` take the same arguments for the novice and average players. A cell plays its games on every core: about 7 seconds for the expert on four. `compare_settings.sh` runs every player and method of a world under a setting (about a minute) and `victory_table.py` compares settings; `confirm_report.py <label>` gives the parity check on all 15 conditions from three worlds' `compare_settings.sh` runs (`SAVE_T=1` for the late pace). Size a check to the question, and say what it will run before a large batch. The conventions and switches are in `design/simulator/docs/WORKSPACE.md`.
- **Paths.** The scripts use absolute paths under `/home/user/Uncharted-Horizons/design/simulator`. Anywhere else, run `python3 design/simulator/relocate.py` first.
- **Results** go in `design/simulator/power/results/`. Report how many games failed to finish whenever you report engineering or victory times.

## Setup

`.claude/hooks/session-start.sh` installs `json5` in cloud sessions.

The tree viewer's browser tests (`design/simulator/power/test_*.py`) also need `pip install playwright==1.56.0`, the version that matches the Chromium preinstalled at `/opt/pw-browsers`. They load the design document; `test_stored.py` also reads `/tmp/layout_v3.109.json`, so copy `design/simulator/power/layout_v3.109.json` there first.
