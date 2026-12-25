
# H2 manipulation motion library (Track 1): reach, grasp, carry and place at any height

Status: approved 2026-12-09; M0 and M1 done, M2 in progress (run 1 failed the gate on long holds, run 5's foot-stillness term fixes long holds, costs reach and walking-clip drift; M2 done (run 6 `h2_dh116_manip_still2` adopted 2026-12-10), M3 in progress: matcher, reach oracle and teleop integration built; teleop oracle fails (contact pushes + tracker runaway), user chose to keep operator steering; step 1 (approach shaping) gave no gain; step 2 h2_dh116_manip_push: holds / pickups fixed, oracle unchanged 5/48, walk drift up; not adopted); Track 1's acrobatics item moves to January. Branch `h2-port`. Replaces the single-can, single-ready-pose pickup as the main H2 manipulation work. The work belongs to Track 1 (motion tracking) of `docs/plan_4month_h1_h2.md`. Track 2 (VLA) then uses the result.

## Why change course

1. **The ready pose is a posture that humans don't use, and every fix since then has worked around it.** The teleop
   clutch and the scripted pickup both start from one ready pose: a deep, upright squat with the left arm out for
   balance, from the 23 cm neutral stance. It comes from the 9 scripted pickups (0 deg tilt, pelvis 0.68 m). Each later
   change moved the failure somewhere else: the stance step, the squat, hold, lift and cam fine-tunes, the palm target,
   the grip cap and the walk goal. The libraries grew by adding more mixes: `h2_dh116_hold` is
   reach + pick table/low + holds + scripted squats. Gains in one sweep showed up as losses in another (lift: pick
   sweep 143 -> 216, replay 23 -> 3 of 43).
2. **The human data supports the stance the user proposes.** These numbers are from the 1721 filtered BONES-SEED pick
   clips, measured at the frame of lowest wrist height (feet = ankle-to-ankle distance in the horizontal plane,
   stagger included):

   | wrist height at reach | clips | feet apart | knee (rad) | pelvis above ankle | torso tilt |
   | --- | --- | --- | --- | --- | --- |
   | 0.85-1.2 m (standing) | 986 | 0.34 m | 0.10 | 0.81 m | 4 deg |
   | **0.70-0.85 m (our 0.76 m table)** | 155 | **0.37 m** | **0.46** | 0.78 m | **28 deg** |
   | 0.55-0.70 m | 256 | 0.37 m | 1.42 | 0.58 m | 31 deg |
   | 0.40-0.55 m | 308 | 0.38 m | 1.55 | 0.54 m | 33 deg |

   To reach at table height, humans set their feet ~37 cm apart, bend the knees a little (0.46 rad) and lean ~28 deg.
   Deep knee bends start only below ~0.7 m wrist height. Our walk stops with the feet 30-31 cm apart, which
   `h2-pickup-head-look` called the root cause of the failed squats. That width is closer to the human reach stance
   than the 23 cm neutral is. With a wide-stance ready pose, the place where the walk stops becomes a good starting
   point instead of a fault.
3. **One pose and one object don't make a skill.** Table height, shelf tier, object position, which hand to use and
   the approach direction all change the posture needed. A library that covers those dimensions, with a benchmark
   cell for each, lets us see coverage and regressions directly. It also frees later VLA work from fixing basic
   motion.

## Target task family

- **Tables:** heights 0.55 / 0.65 / 0.76 / 0.90 m (0.90 m is counter height). Objects are scattered over the top,
  0.25-0.60 m in from the near edge.
- **4-tier shelf:** tiers at 0.40 / 0.75 / 1.10 / 1.45 m (the top tier is about shoulder height, 1.39 m). The lowest
  tier follows the DH116 rule against floor work: no wrist below ~0.30 m (`dexterous-hands-no-floor-work`).
- **Objects:** can, bottle, cup, small box, plus a basket on the floor or on a stool.
- **Task:** clear the table: walk around it, pick each object (right hand, left hand, or a hand swap), carry it, and
  place it in the basket. A second task moves items between shelf tiers.

## What the library must contain (skills = clip families, each with a benchmark cell)

| skill | parameters | source |
| --- | --- | --- |
| reach-and-grasp | target height (0.40-1.45 m) x forward 0.25-0.60 m x lateral +-0.3 m x hand | BONES-SEED pick/put clips, binned by wrist target |
| lift and hold | payload 0-0.5 kg, held 1-20 s | pick clips + the existing hold clips |
| place | same grid as reach, plus a basket below the table | BONES-SEED put/place clips (~12 h, almost none used) |
| step-and-reach | 1-2 steps sideways or forward into the reach stance | walk+pick clips (1.8 h, 179 used) |
| carry-walk / turn | object held at chest or waist, walk and turn | carry clips (1.1 h) + the generator's walk |
| shelf reach | the 4 tiers, including above shoulder height | fridge-shelf clips (0.4 h) + counter (1.2 h) + box (2.3 h) |

BONES-SEED coverage (non-mirror clips, keyword search over their descriptions): put/place-down 4592 clips
(12.3 h), box 1902 (2.3 h), tray/cup/bottle 789 (1.9 h), counter 593 (1.2 h), table 493 (1.5 h), carry 441 (1.1 h),
shelf 216 (0.4 h), high shelf only 72. Only 1360 of these clips are retargeted today. There are almost no basket or
wiping clips (4 and 16), so "place into the basket" has to come from the low place clips.

## Plan and gates

Each phase has a numeric check, as the 4-month plan requires. All checks run on the tracker alone (runner sweeps over
references), apart from the grasp itself, so grasp tuning and motion quality stay separate.

- **M0. Reach benchmark (about 2 days).** Build a fixed grid of reach targets: 4 heights x 3 forward x 3 lateral x 2
  hands, plus the 4 shelf tiers. Each target is started from 3 stances: neutral 23 cm, post-walk 31 cm, and 37 cm
  staggered. For each target, take the nearest human clip as the reference. Metrics: foot drift > 3 cm, palm error at
  the reach frame, fall, and joint error. Run the existing bundles (`head_live`, `pick_live`, `hold_live`) for a
  baseline. Gate: the benchmark reproduces the known weak spots (low tier stepping, lean-forward lift).
- **M1. Data (about 1 week).** Select and retarget the clip families above from `seed_metadata_v004.parquet`. Filter
  as `h2-pick-clips` does, but with the tilt limit raised to 45 deg. Label each clip with its reach target (wrist
  position at contact), stance width, hand, and phase (approach / reach / hold / place / retreat). Gate: retarget
  quality matches h2_pick (limb directions 1-2 deg, feet on floor >= 95 %, skate <= 2 cm/s).
- **M2. Tracker (about 1 week, 2-3 fine-tunes).** Train one library organized by skill and height, mixed by benchmark
  cell, with no further add-on mixes. Changes to training:
  - stance augmentation: start episodes from 23-40 cm stances and staggers;
  - a hand payload that is on only during the clip's hold and carry phases (0-0.5 kg). A random always-on hand load
    taught `h2_dh116_lift` to keep its weight back;
  - 20 s episodes with holds (from `hold`).

  Gate: reach-benchmark stepping < 5 % in every height band, no band worse than `hold_live`, and the existing
  standing and walking sweeps do not regress.
- **M3. Command layer (about 1 week).** Replace the fixed ready pose with motion matching keyed by the hand target:
  given a target (height, forward, lateral, hand), choose the nearest reach clip, warp its end pose so the palm lands
  on the target, and play it through the generator loop. Teleop's clutch then selects by target height instead of
  always squatting. The cVAE generator gets a reach mode later, as with the walk, where motion matching came first and
  was the baseline. Gate: in a teleop oracle, every table height and shelf tier reaches and lifts with feet drift
  < 3 cm.
- **M4. Task scenes (about 1 week).** Build randomized scenes: 4 table heights, the shelf, 3-6 objects, a basket.
  Run a scripted sequencer (walk -> step-and-reach -> grasp -> carry -> place). Track 2 reuses it as its planner
  baseline. Gate: objects cleared per minute, and falls per 100 objects.
  Status (2026-12-18): in progress, on tables only. 93 % cleared, about 1 object a minute, 0 falls in 214 attempts (see M4).
  Shelf scenes and mesh objects (drinks, cans, cups, cartons) added 2026-12-18: shelf 27/50 (0.40 m tier unreachable), mesh
  tables 36/52 (see M4).
  2026-12-23: final evaluation on unseen scenes: tables 94 %, shelf clear 84 %, 0 falls (marks met); tier to tier 67 % (mark of 80 % missed);
  see "Closing M4". Closed 2026-12-24 with tier to tier as a known gap.
  2026-12-20: grasp tuned (mesh tables 43/52), 0.40 m tier given up (user), left hand and two objects per trip work
  (59/64 and 55/64, 0 falls; see "Grasp tuning and the left hand").

## M0 results (2026-12-09)

Tools: `tools/build_h2_reach_bench.py` (grid, dwell selection, stance edit by leg IK) -> `logs/reach_bench/bench`
(700 test clips: 112/126 cells covered, 2 clips per cell, planted clips also at 23 / 31 / 37 cm, 21 stance edits
dropped as infeasible); `logs/reach_bench/run.sh` (runner sweep, pr-linkage ankles; `tools/h2_runner_sweep.py` now
reports the wrist error at the dwell when the bundle has `reach_cells.json`); `tools/h2_reach_bench_report.py`.
OK = no stop, no foot > 3 cm beyond the reference, reaching wrist within 5 cm of the reference's at the dwell (world).
Wrist heights: an object's support is ~8 cm lower (0.80 ~ our 0.76 m table, 0.50 ~ the lowest shelf tier).

| OK % by wrist height | 0.50 | 0.65 | 0.80 | 0.95 | 1.10 | 1.30 | 1.50 | all |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| head_live | 0 | 0 | 13 | 47 | 77 | 50 | 43 | 38 |
| pick_live | 48 | 64 | 72 | 68 | 87 | 82 | 74 | 73 |
| hold_live | 52 | 39 | 75 | 71 | 86 | 71 | 77 | 69 |

- **pick and hold were trained on these same clips** (the filtered pick set), so their numbers are in-distribution.
  head never saw them: at and below table height it steps (58-87 %) and misses by 7-23 cm. M1 must hold out clips by
  actor for a fair benchmark.
- **Stance width does not matter when the reference matches the feet.** Planted clips at 23 / 31 / 37 cm and recorded:
  pick 73 / 77 / 72 / 78 %, hold 69 / 71 / 71 / 71 %. The earlier post-walk failures (feet 31 cm) were a mismatch
  between where the robot's feet are and the reference's (a squat authored for the neutral stance), not the width
  itself. M3 must build the reach from the robot's measured stance.
- **Most failures are the hand, not the feet.** pick: 187 fails = 55 stepping + 132 wrist error > 5 cm only (median
  wrist error 3.4 cm on runs that don't step; pelvis drifts ~2 cm). Far reaches are weakest: forward 0.60 m OK 70 %
  (pick), 48 % (hold), 30 % (head).
- **Weak cells:** wrist 0.50-0.65 m (low shelf, low table) and forward 0.60 m. hold is worse than pick at 0.65 m
  (39 vs 64 %) and at 0.60 m forward: the long-hold fine-tune cost reach quality.
- **Data gaps:** with planted feet, humans almost never reach below 0.7 m (60 dwells, against 3000+ at 0.8-1.3 m);
  they step instead. Above 1.4 m only 8-11 test clips per hand. 14 cells are empty (1.50 m and far outward low).

## M1 results (2026-12-09)

- **Selection** (`tools/select_h2_manip_clips.py` -> `data/raw/bones_seed/selection_manip{.txt,_meta.csv}`): 11952
  clips (23.1 h, mirrors included) in the Object Manipulation / Object Interaction / Household categories, neutral
  style, no sitting, kneeling, doors, levers, chairs, instruments, throwing or running. By family (first match in
  reverse order of specificity): shelf 8016 (the "shelves (scaffolding)" set: low / medium / high, front / behind /
  right side, pick up / put down / move, one or two hands, 4 object sizes x light / heavy), box_crate 2070,
  fridge_cupboard 502, table_counter 442, pick 444 (h2_pick clips no other family claims), place 310, walk_pick 152,
  carry 16. 9232 were new: extracted from the archive (13 min), retargeted to `data/retarget/h2_manip` (5 min, 4
  failures), converted to `data/npz/h2_manip` (50 Hz).
- **Split by actor** (seeded; shelf performers and the others held out separately, 15 % of each group's time): 32
  test actors. Every later tracker trains on `split == train` only.
- **Filter and labels** (`tools/build_h2_manip_set.py` -> `data/npz/h2_manip/manifest_filtered.csv` + `labels.npz`):
  the h2_pick filter keeps 7698 clips, 14.8 h (h2_pick: 1721, 3.0 h). Train / test hours: shelf 6.13 / 1.22,
  box_crate 4.56 / 0.35, table_counter 0.83 / 0.17, place 0.41 / 0.10, pick 0.41 / 0.08, fridge_cupboard 0.28 / 0.19.
  Rejections: max joint speed 2505, pelvis < 0.50 m 1228, tilt 919, p99 speed 212, wrist < 0.30 m 25. Labels per
  clip: hand(s), dwells (frame and target in the start frame), stance width at start and first dwell, foot travel;
  per frame: phase idle / reach / hold (first to last dwell) / retreat.
- **Gate: passed.** `tools/check_h2_retarget.py` on 60 new clips (10 per family): limb directions 1.0-2.6 deg mean
  (p50 0.7-1.9; left forearm p95 9.5), feet on the floor 99 %, robot skate 2 cm/s median, 3 cm/s mean (the human
  source skates 4 cm/s).
- **Held-out reach benchmark** (`logs/reach_bench/bench_test`, `BENCH=bench_test logs/reach_bench/run.sh`): 582 test
  clips from test actors only, 102/126 cells (low cells sparse: the test actors rarely reach below 0.7 m with planted
  feet). 291 of them are h2_pick clips that pick and hold trained on; on the other 291, unseen by every tracker:

  | OK % (unseen clips) | head_live | pick_live | hold_live |
  | --- | --- | --- | --- |
  | all (291) | 32 | 42 | 46 |
  | shelf (149) | 32 | 54 | 48 |
  | table_counter (53) | 49 | 34 | 58 |
  | fridge_cupboard (53) | 2 | 6 | 19 |
  | place (32) | 53 | 66 | 66 |

  Against 69-73 % in-distribution in M0, the current trackers generalize poorly to new performers and tasks. This
  is the M2 baseline. Fridge / cupboard reaches step in about half the runs.

## M2 results (2026-12-10, in progress)

**Run 1, `h2_dh116_manip`.** Warm start from `h2_dh116_pick`, 6000 iterations (1.4 h), trained on
`data/library/h2_mix_dh116_manip.pt` (32.6 h). The library is the walking / standing base, the M1 train split by family,
stance-width copies of planted clips, and the long static holds (10.7 % of frames). A held-object load (up to 5 N down)
is applied only on the library's holding frames, and episodes are 20 s. Eval: `logs/h2_dh116_manip_eval.sh`, results
in `logs/manip_eval/`.

| OK % (held-out bench_test, unseen clips) | head | pick | hold | manip |
| --- | --- | --- | --- | --- |
| all (291) | 32 | 42 | 46 | **56** |
| shelf (149) | 32 | 54 | 48 | **64** |
| table_counter (53) | 49 | 34 | 58 | **68** |
| fridge_cupboard (53) | 2 | 6 | 19 | **23** |
| place (32) | 53 | 66 | 66 | 62 |
| wrist 1.30 m | 51 | 51 | 58 | **82** |
| wrist 0.80 m | 3 | 22 | 28 | 31 |

Results across all clips:
- bench_test: 64 % (hold 57 %).
- M0 bench (in-distribution): 74 % (pick 73 %, hold 69 %).
- By stance, planted clips: 23 cm 59 %, 31 cm 70 %, 37 cm 69 %.
- Wrist error: 3.5-3.9 cm.

| No-regression check (runs with foot drift > 3 cm) | pick | hold | manip |
| --- | --- | --- | --- |
| standing sweep (48) | 6 | 3 | **10** |
| scripted pickups (90) | 9 | 30 | 26 |
| teleop hold bench (58, long squat holds) | 52 | 25 | **50** |
| generator closed loop (200 runs): stops / falls | 0 | - | 0 (vel err and over-rated equal to pick) |

**Gate: failed.**
- Reach improved in every family except place.
- Stepping on planted clips is still above 5 % in the 0.95 m band (12 %) and the 1.50 m band (22 %). No tracker meets
  this gate in any band from 0.95 m up.
- Planted clips at 1.50 m score 43 % against hold's 52 %.
- The run lost `h2_dh116_hold`'s long-hold fix: the hold bench is back to pick's level, with a median drift of 10 cm.
- Standing regressed from 3 to 10 runs out of 48.

Probable cause: the run started from pick rather than hold, and holds were 10.7 % of frames against 14.5 % in the
hold library.

**Run 2, `h2_dh116_manip2`.** Same recipe, but the long holds are doubled (`--hold-copies 2`, 19.3 % of frames,
library `h2_mix_dh116_manip2.pt`, 36.1 h), and the warm start is `h2_dh116_hold`. Eval: `logs/h2_dh116_manip2_eval.sh`,
results in `logs/manip2_eval/`. **Worse on both counts:**
- Unseen clips: 49 % (table_counter 40).
- M0 bench: 66 %.
- Teleop hold bench: **57 of 58** runs drift, with a median of 15 cm.

Other checks:
- Standing: 6 of 48.
- Scripted pickups: 12 of 90 (the best so far).
- Generator: 0 stops.

Re-running the hold bench with the current code reproduces hold's 25 / 58 exactly, so the regression is not a
measurement artefact.

Median tracking error on the hold bench:

| Tracker | Foot drift | Arm error | Body error |
| --- | --- | --- | --- |
| hold | 2.7 cm | 0.16 | 0.083 |
| pick | 9.9 cm | 0.11 | 0.071 |
| manip | 10.3 cm | 0.13 | 0.078 |
| manip2 | 14.7 cm | 0.16 | 0.107 |

Hold stays put by giving up arm accuracy. More hold data and the hold warm start did not bring that back. The one
training change hold never had is the held-object load.

**Run 3, `h2_dh116_manip_noload`.** This is run 1 with `held_load` set to 0 and the warm start from pick, so it
differs from run 1 in one variable only. Results are in `logs/manip_noload_eval/`.

Reach results stay at run 1's level:

| Benchmark | Run 3 (no load) | Run 1 |
| --- | --- | --- |
| Unseen clips | 55 % | 56 % |
| All bench_test | 64 % | 64 % |
| M0 bench | 75 % | 74 % |
| Fridge | 30 % | 23 % |
| Table | 55 % | 68 % |

Hold bench and sweeps:
- Teleop hold bench: **48 of 58** runs drift, median 7 cm. Hold's own result is 25.
- Standing: 13 of 48.
- Scripted pickups: 30 of 90.
- Generator: 0 stops.

**The load is not the cause.** It neither helps nor hurts. The long-hold loss comes from the data mix.

**M2 status after three fine-tunes:** the reach gains (+10 points on unseen clips) are robust. The long-hold and standing
no-regression gate fails in all three runs.

**Run 4, `h2_dh116_manip_hb` (chosen by the user 2026-12-10).** The manipulation clips go on top of
`h2_dh116_hold`'s own library, with the warm start from hold. The library is `h2_mix_dh116_manip_hb.pt`, 32.7 h, built
with `--base h2_mix_dh116_hold.pt --hold-copies 0 --drop-test-actors --skip-in-pick`:
- hold's old pick clips are back, at 10.6 % of frames;
- hold clips are 9.5 % of frames;
- 514 clips from held-out actors are dropped.

Results are in `logs/manip_hb_eval/`.

Reach is the best of the four runs on unseen clips:

| Unseen clips | OK % |
| --- | --- |
| All | **57** |
| Fridge | **40** |
| Place | **72** |
| 1.50 m | **57** |
| 0.80 m | **50** |

Across all clips: bench_test 63 %, M0 bench 71 %.

No-regression checks, as drifting runs:

| Check | Run 4 | hold |
| --- | --- | --- |
| Teleop hold bench | 44 / 58 (median 5.9 cm) | 25 |
| Standing | 9 / 48 | 3 |
| Scripted pickups | 34 / 90 | 30 |

The generator check had 0 stops.

The old pick clips help a little: 44 against 48-57 drifting runs. They do not restore hold's steadiness.

| M2 summary | unseen OK % | M0 OK % | hold bench drift (of 58) | standing (of 48) | pickups (of 90) |
| --- | --- | --- | --- | --- | --- |
| hold (baseline) | 46 | 69 | 25 | 3 | 30 |
| run 1 manip | 56 | 74 | 50 | 10 | 26 |
| run 2 manip2 | 49 | 66 | 57 | 6 | 12 |
| run 3 manip_noload | 55 | 75 | 48 | 13 | 30 |
| run 4 manip_hb | **57** | 71 | 44 | 9 | 34 |

Conclusion after four fine-tunes:
- More and broader reach data reliably adds about 10 points of reach on unseen performers.
- Data mix, hold share, warm start and the held load do not keep hold's stillness in long squat holds; hold's stillness
  looks like a narrow property of that one run.
- A data-only M2 does not pass the no-regression gate. The remaining lever is the objective: keep planted feet still
  whenever the reference's feet are still.

**Run 5, `h2_dh116_manip_still` (chosen by the user 2026-12-10).** Run 4's recipe plus a new imagined-reward term,
`env.foot_still_penalty` = -2 (`TrackingRewardCfg.w_foot_still`):
- It applies on frames where a reference ankle-roll link moves slower than 0.1 m/s horizontally.
- The penalty is the robot foot's horizontal speed squared, times the weight.
- It is wired through `tracking_reward_terms` and `AnalyticHeads`.
- Test: `tests/realmimic/test_effort_penalty.py::test_foot_still_charges_only_planted_reference_feet`.

Warm start from hold. Results are in `logs/manip_still_eval/`.

| | hold | run 4 manip_hb | run 5 manip_still |
| --- | --- | --- | --- |
| Teleop hold bench, drift > 3 cm (of 58) | 25 | 44 | **4** (median 1.1 cm) |
| Scripted pickups (of 90) | 30 | 34 | **0** |
| Standing / walking sweep (of 48) | 3 | 9 | 13 |
| Unseen held-out reach OK % | 46 | 57 | 51 |
| M0 reach OK % | 69 | 71 | 63 |
| Step % on planted reach clips | 8-17 | 8-17 | **1-5** |
| Generator closed loop (200): stops, peak roll/pitch | - | 0, 0.34 | 0, 0.29 |

**The stillness objective works.** Long holds are steadier than hold's, and planted reach clips nearly meet the < 5 %
stepping gate for the first time.

It has two costs:
- **Reach.** The reach OK % falls because wrist error rises from about 3.7 cm to 4.5 cm with the feet held. The robot
  is not stepping in those failures.
- **Walking clips.** Walks, turns and walk-to-stop clips now drift in the standing sweep. The term charges a robot
  step that lags the reference while the reference foot is planted.

The generator closed loop is unchanged.

**Run 6, `h2_dh116_manip_still2` (approved by the user 2026-12-10).** Same as run 5, except:
- the term charges only while both reference feet are planted (`env.foot_still_both`);
- the weight is -1.

Warm start from hold. Results are in `logs/manip_still2_eval/`.

| | hold | run 4 manip_hb | run 5 still | run 6 still2 |
| --- | --- | --- | --- | --- |
| Teleop hold bench, drift > 3 cm (of 58) | 25 | 44 | **4** | 6 (median 1.0 cm) |
| Scripted pickups (of 90) | 30 | 34 | **0** | 15 |
| Standing / walking sweep (of 48) | **3** | 9 | 13 | 8 |
| Unseen held-out reach OK % | 46 | **57** | 51 | 52 |
| M0 reach OK % | 69 | **71** | 63 | 70 |
| All bench_test OK % | 57 | **63** | 56 | 57 |
| Generator (200): stops, peak roll/pitch | - | 0, 0.34 | 0, 0.29 | 0, 0.29 |

Planted reach clips at their native stance, by wrist height:
- Stepping is 0 % in every band except 0.95 m, where it is 9 % (3 of 33).
- Wrist error is 3.3-3.7 cm from 0.95 to 1.30 m, and 5-7 cm at 0.50-0.65 m and 1.50 m.

The worst hold-bench runs, which drift metres, are the same two teleop episodes for hold and run 6, so they are not new.

The 8 standing-sweep drifts are walk-to-stop and turn clips. The settle step after a stop lands in double support, so
it is charged.

Run 6 against hold:
- Better on long holds, pickups and unseen reach.
- Equal on M0 and the generator check.
- Worse only on the standing / walking sweep (8 against 3).

It gives back run 4's extra reach (52 % against 57 % unseen) in exchange for the stillness.

**M2 decision (user, 2026-12-10): adopt run 6, `h2_dh116_manip_still2`, as the M2 tracker.** Bundle:
`exports/h2_dh116_manip_still2_live`. Checkpoint: `logs/h2_dh116_manip_still2/ckpt_latest.pt`.

Two items stay open:
- The standing / walking sweep drifts in 8 of 48 runs against hold's 3. The failing clips are walk-to-stop and turn
  clips, whose settle step falls in double support. A possible fix is to exempt the term for a short window after a
  reference stop.
- Low and high reaches, at 0.50-0.65 m and 1.50 m wrist height, miss by 5-7 cm.

## M3 progress (2026-12-10)

**Matcher.** `src/realmimic/tasks/h2/reach_match.py` holds the index and the warp.

The index:
- `ReachIndex` holds the 46,664 labelled dwells of the M1 train split.
- Each dwell has a role: pick (9,509), place (6,426) or touch. Roles come from the clip name and the dwell's order in
  the clip.
- The query is the distance in the stance frame, plus a 0.15 m cost if the clip steps.

The warp:
- `ArmIK` (shoulder, elbow, waist yaw; damped least squares with a posture pull) puts the wrist on the target at the
  dwell frame.
- The joint offset is eased in from the start of the reach and held through the lift.
- `matched_reach` takes the best of 8 candidates whose warp lands within 1 cm.
- Frame check: labels and FK agree within 1 mm.

**Oracle.** `tools/h2_reach_oracle.py` builds the targets; `logs/reach_oracle/run.sh` plays them.
- Targets: the wrist at support + 0.08 m for the 4 table heights and the 4 shelf tiers.
- Forward 0.35 / 0.50 m, outward 0 / 0.2 m, both hands, and the 2 best matches each: 128 motions.
- Each motion is cut 2 s after the dwell, which includes the lift.
- A target is OK if the run did not stop, foot drift beyond the reference is <= 3 cm, the wrist is within 5 cm of the
  target, and the warp residual is <= 1 cm.

| OK % (16 runs each) | shelf 0.40 | table 0.55 | table 0.65 | shelf 0.75 | table 0.76 | table 0.90 | shelf 1.10 | shelf 1.45 | all | best match per target |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| still2 (M2) | 13 | 69 | 69 | 75 | 75 | 69 | 100 | 50 | 65 | 80 |
| hold | 13 | 56 | 44 | 56 | 50 | 69 | 94 | 38 | 52 | 70 |

**still2's feet.** No run stops. Feet drift past 3 cm only at shelf 0.40, in 2 of 16 runs; hold drifts at five of the
eight heights.

**What fails is the wrist.**
- Median error is 8.2 cm at shelf 0.40 (wrist 0.48 m) and 5.1 cm at shelf 1.45.
- It is 2.5-4.2 cm everywhere else.
- These are the same weak low and high reaches as in M2.

**Next steps:**
- Look at the low- and high-tier failures.
- Hook the matcher into teleop: the clutch selects the reach by target height, starting with a lead-in blend from the
  current pose.
- Run the teleop oracle gate.

### Teleop integration and oracle (2026-12-10, first pass: does not pass)

Built for the teleop integration:
- **`reach_match.ready_reach`.** It warps the matched reach so the wrist lands on its goal in the grasp orientation.
  The warp uses the full 7-joint arm plus the waist yaw. Then it sets the clip's stance to the robot's width, aligns the
  clip to the robot's stance frame, and blends it in from the robot's pose over 0.5 s.
- **Candidate filters.** Reaches whose wrist dips below the goal within 0.25 m of it are skipped, because the DH116
  fingers then catch the table edge. The candidate pool (`teleop.MATCH_POOL`) is one-handed pick-ups by object family,
  feet planted, with a pick word in the clip name.
- **`TeleopControl(matcher=...)` and the runner's `--match-reach`.** The ready motion is the matched reach to a palm
  goal 5 cm behind the real can's grasp. The pause pose then replaces the squat in the stance grid, so squat and return
  work unchanged.
- **`LegIK` and `edit_stance`.** They moved from `tools/build_h2_reach_bench.py` to `reach_match`; a bench clip
  rebuilds identically.
- **Oracle tools.**
  - `tools/build_h2_height_scenes.py` makes the 4 table heights and 4 shelf tiers (`logs/height_scenes`), plus
    `--can-stance 0.52 0.14`, which puts the can where people's pick wrists are (`logs/height_scenes_human`).
  - `tools/h2_teleop_oracle.py` is a scripted operator that knows the can's pose. It waits for the ready motion, drives
    the palm to the grasp, closes, lifts 12 cm and holds.
  - Results are in `logs/teleop_oracle`.

Oracle results, lifted with feet < 3 cm, 8 heights each:

| | original can spot | human can spot |
| --- | --- | --- |
| pickup squat (current teleop) | 2 / 8 (0.75 shelf, 0.76 table) | 0 / 8 |
| matched reach, first pool | 1 / 8 | 0 / 8 |
| matched reach, filtered pool | 1 / 8 (lifts 3) | 1 / 8 |

Where the feet move:
- **The ready motion itself** stays within 3 cm at mid heights. It steps 10-22 cm at shelf 0.40, 1.10 and 1.45.
- **The operator's approach afterwards** causes most of the large drifts: 0.3-1.9 m, sometimes a walk-away or a fall.
  The arm is driven by palm IK on a static body reference, the known teleop weakness: "the tracker steps away from an
  arm that moves on its own".
- **Offline**, playing whole human reach-and-lift clips kept the feet within 3 cm in 98 % of runs (M3 reach oracle above).

Proposed next step: in matched mode, make the whole pick a human motion. Play the reach to the grasp itself (the dwell
is the grasp, no operator approach), close the hand during the pause, then play the clip's own lift, warped the same
way. The operator triggers and grips but does not drive the arm. The squat mode stays as it is.

**Decision (user, 2026-12-10): keep operator steering after the matched reach, and fix the stepping it causes.**

Diagnosis, from logs/teleop_oracle (base2 / human2 = filtered pool; base3 / human3 = plus the support-collision check):
- **Contact comes first.** In 13 of 16 failing runs (matched and squat alike), robot-table or robot-can contact comes
  before the first step.
- **Then a runaway.** After a push the tracker often keeps walking with a static reference (table 0.90: 1.3 m
  backwards over 5 s, the arm tracking within 0.03 rad). It has no root-position goal, so nothing pulls it back. This
  is the known "trackers ignore small root xy".
- **The other 3 failures** are the lowest reaches (shelf 0.40, table 0.55) stepping during the matched reach itself,
  with no contact. This is the M2 weakness at low reaches.

**Support-collision check** (`TeleopControl.support_collision`, passed to `ready_reach(collides=...)`). Each finished
candidate is posed in the live scene, and any robot geom penetrating the support rejects it. With it, 0 of 30
candidates are clear at most heights. The right wrist-camera mount, under the wrist, clips the table top by 5-10 mm
mid-reach. A constant joint-offset warp moves the whole human path with the goal, and people clear a table edge by
only a few centimetres.

Oracle with the check: still 1 / 8 heights at each can spot.

Next steps, in order:
1. **Shape the path, not only the goal.** A per-frame arm warp that keeps the hand (camera mount and fingers
   included) a few centimetres above the support near the object, coming down onto it, plus the same clearance for the
   operator's approach. No training.
2. **Make the tracker hold its ground.** A fine-tune with pushes on the hands and body during holds and steered-arm
   references (the recorded teleop references, `tools/add_h2_teleop_ref_clips.py`), and possibly a root-xy goal
   observation, so a push leads at most to a recovery step, not a walk-away.
3. **The lowest tiers** (0.40 / 0.55) also depend on M2's open item: reaches with a 0.50-0.65 m wrist.

### Step 1, approach shaping (2026-12-10, user: "start with step 1"): no gain

What was built:
- **`reach_match.shape_approach`.** A per-frame arm IK raise keeps the wrist at least 6 cm (`teleop.MATCH_LIFT`) above
  its goal while it is over the support. Teleop passes the table-top box grown by 15 cm for the fingers
  (`TeleopControl.over_support`). The margin eases to 0 over the last 0.3 s, so the hand comes down onto the object.
  The joint change is Gaussian-smoothed.
- **Wrist IK** now puts position first, orientation in its null space, and posture last.
- The clearance check uses the same footprint.

Oracle results (`logs/teleop_oracle/base5`, `human5`, `base6`, `human6`):

| matched mode | original can spot | human can spot |
| --- | --- | --- |
| pass 1, filtered pool | 1 / 8 | 1 / 8 |
| + collision check | 1 / 8 | 1 / 8 |
| + footprint-aware lift (MATCH_BACK 0.05) | 1 / 8 | 0 / 8 |
| + MATCH_BACK 0.12 | 0 / 8 | 0 / 8 |

The squat baseline is deterministic: 2 / 8 and 0 / 8 again.

Findings:
- Few human reaches clear the robot's support at all: 0-1 of up to 30 candidates per height, and none for the 1.10 m
  and 1.45 m boards or the 0.90 m table.
- Where a clear one exists, the run still fails in the steered phase. At table 0.76 the open fingers end on the can
  with a 5 cm back-off, and pushing the can makes the robot walk back 20 cm. With a 12 cm back-off the longer steered
  approach steps or falls (3 falls).
- **The bottleneck is the tracker under operator steering and contact, not the reach path.** Step 2 (tracker
  robustness) comes next. MATCH_BACK is back at 0.05.

### Step 2, tracker robustness (2026-12-11, user: "start step 2"): run `h2_dh116_manip_push`

Preset `h2_dh116_manip_push`: still2 warm start, 6k iterations. It adds three things.
- **Contact pushes on both hands** (`env.hand_push`, `events.draw_hand_push`): up to 20 N horizontal in any direction
  plus -5..10 N vertical, on 30 % of the time per hand, re-drawn every 0.3-2 s.
- **Root velocity pushes** up to 0.3 m/s every 5-10 s.
- **Teleop references** (`data/library/h2_mix_dh116_manip_push.pt`, 9.9 % of frames): manip_hb plus the 97 recorded
  Quest episodes (0.95 h) and 80 teleop oracle runs (0.25 h). The oracle runs are matched and squat modes on 5 can
  positions x 8 heights, recorded with still2 (`h2_teleop_oracle.py` now saves `ref.npz`; scene sets
  `logs/height_scenes_ref/*`). Each reference is used 3 times.

Evaluation is `logs/h2_dh116_manip_push_eval.sh`:
- the M2 benchmarks, compared with still2;
- the teleop oracle on both can spots;
- a held-out can spot (0.50 / 0.26) for still2 and push.
The body-position input (root-xy goal) is left for a separate run.

Results (2026-12-11; `logs/manip_push_eval`, `logs/teleop_oracle/{push_base,push_human,heldout_*}`). The first
evaluation ran out of memory at the oracle step (14 parallel runs), so the oracle was rerun alone with 6
(`logs/manip_push_eval/oracle.sh`).

| check | still2 | push |
| --- | --- | --- |
| hold bench, drift > 3 cm (of 58) | 6 (worst 379 cm) | 5 (worst 5 cm) |
| pickups, drift > 3 cm (of 90) | 15 | 0 |
| standing set, drift > 3 cm (of 48) | 8 | 21 (all walk / turn / walk-to-stop clips) |
| unseen reach / M0 reach | 52 % / 70 % | 52 % / 67 % |
| generator loop (200) | 0 falls | 0 falls |

Oracle passes (lifted, feet < 3 cm), out of 8 heights each:

| spot | still2 matched | still2 squat | push matched | push squat |
| --- | --- | --- | --- | --- |
| original | 1 | 2 | 2 | 2 |
| human | 0 | 0 | 0 | 1 |
| held-out (0.50 / 0.26) | 0 | 2 | 0 | 0 |

The total is 5 of 48 for each tracker: step 2 did not fix the teleop.

Where the matched runs step:
- 6-8 of 8 per set, and most first steps (5-8) come during the matched ready motion itself, before the operator
  steers.
- A non-floor contact comes first in 4-7 runs. The reference clears the support, but the tracked robot does not.
- The earlier "contact first in 13 of 16" may have counted the floor.

Squat mode keeps the feet planted in 62-75 % of runs. It fails because the palm never reaches the can (10-30 cm
short), not because the robot steps. push is not adopted: it fixed holds and pickups but drifts on walking clips.

### Squat mode: why the hand stops short (2026-12-11)

**The oracle operator, not the teleop.**
- The plain scripted operator never touches squat or lean, so the robot always ends in the full pickup squat with no
  lean. That pose is tuned for the 0.76 m table.
- It also drives the palm in a straight line from the ready pose.
- Offline arm IK over the teleop's own squat x lean grid (`stance_choice` in `tools/h2_teleop_oracle.py`) reaches
  the grasp, collision-free, at every height except the 0.40 m shelf, which stays 9 cm short even at full squat and
  lean.

**The smart operator** (`h2_teleop_oracle.py run --operator smart`, still2):
- it picks the squat and lean from that grid: least lean first, then the least squat in `smart2`;
- it backs the hand out from under a board, rises 6 cm above the grasp, moves over it and comes down.

Passes (lifted, feet < 3 cm) out of 8:

| operator | original spot | human spot |
| --- | --- | --- |
| plain | 2 | 0 |
| smart: least lean, then full squat (`smart_*`) | 4 | 3 |
| smart2: least lean, then least squat (`smart2_*`) | 4 | 2 |

What is left:
- **Low tables (0.55, 0.65).** The palm stops 3-9 cm above the grasp, and the arm tracks its goal. The tracker leans
  about 55 % of the reference: pelvis pitch 25 deg for 45 deg, and 19 deg for 34 deg. The 0.40 m shelf is out of
  reach.
- **High shelves (1.10, 1.45).** Standing up, the hand reaches the can to about 1 cm. But the robot steps about 3 s
  into the approach while the arm rises, with no contact at 1.10 m; at 1.45 m the wrist camera brushes the board
  first. Table 0.90 (human spot) stepped during the lift.

### Scripted operator with a collision-free whole-body plan (2026-12-11, user request)

User: "The scripted operator should always plan a no-collision path to move the arm. The planner should build
whole-body IK including squat and lean."

**`src/realmimic/tasks/h2/arm_plan.py` (`ArmPlanner`)** plans in the teleop's own inputs: squat level, lean level,
palm target and orientation progress.
- **Whole-body IK.** Squat, lean and the 7 arm joints are solved together. The squat and lean columns are finite
  differences of `TeleopControl.stance`. Collision rows keep every robot geom 1.5 cm from the support and the object.
  The null space prefers little lean, the current squat and the ready arm posture.
- **Candidate stances.** The whole-body IK solutions from 6 seeds, plus the 9 x 9 squat x lean grid. Each candidate is
  judged with the arm the teleop's own palm IK gives there, because that IK's null space is not collision-aware: it
  cost 17 -> 4 mm of clearance at the 0.90 m table. A candidate must reach a pre-grasp 12 cm back along the fingers and
  allow a clear straight final move onto the grasp. The cheapest one wins (least lean, then least squat change).
- **Path.** RRT-Connect from the current inputs, with every state checked using the teleop's palm IK (3 cm / 14 deg
  tolerance: that IK settles 1-2.5 cm off), then shortcut-smoothed. Margins: 1.5 cm; 0.5 cm within 6 cm of the
  pre-grasp, since the grasp is low on the can.

**Oracle `--operator plan`.**
- It follows the path in step with the teleop: the squat buttons, the lean stick and the palm target, at 0.15 m/s.
- Then it homes in closed-loop for up to 2.5 s (the target moves by the palm's remaining miss), like an operator
  watching the hand.
- With no plan it does not reach.

Results (squat mode, still2, `logs/teleop_oracle/plan3_*`), passes out of 8:

| operator | original spot | human spot |
| --- | --- | --- |
| plain | 2 | 0 |
| smart (squat / lean set, edge routing) | 4 | 3 |
| plan + home-in | **5** | 1 |

Plan details:
- Plans exist for 13 of 16 runs, in 1-16 s. There is none for the 0.40 m shelf (out of reach) or the 1.45 m shelf at
  the human spot.
- Where the robot does not step, the planned motion touched nothing. The only contacts were the little finger on the
  table top during the closed-loop home-in at 0.55-0.76 m.
- The plan passes the 0.55 and 0.65 m tables at the original spot, which no operator did before.

What is left:
- **High shelves (1.10, 1.45).** The robot steps 2-4 s into the reach while the arm rises; the fingers hit the board
  only after the step.
- **Human spot, low tables.** The hand stays 4-9 cm short: the tracker leans about 55 % of the reference.
- **Human spot, 0.75 m shelf.** The hand reaches within 1.2 cm but the grasp did not lift.
- **Human spot, 0.90 m table.** The robot stepped at the close.

### Option 1, stand closer to the human-spot can (2026-12-11, user: "try option 1 and then option 3")

The aim is to end the walk with the human-spot can (0.52 / 0.14) at the comfortable spot.

**Ideal position.** `logs/height_scenes_human_step` builds the scenes with `--robot-shift 0.048 0.09`. The can then
sits at 0.472 / 0.23 and the table edge at 0.28 m. Result with still2 and the plan operator: **4/8** (shelf 0.75,
tables 0.65, 0.76, 0.90). There is no plan for the 0.40, 1.10 or 1.45 m shelves.

**Walking there.** With `--reposition`, the oracle walks to the comfort spot (`plan3_humanwalk`). Result: **0/8**.
- The generator side-stepped about 22 cm instead of 9 cm, turned, and ended with the feet 34 cm apart.
- The residual error was 2-5 cm, and the robot stepped later.
- This is the known short-step weakness of the walk generator.

### Option 3, tracker fine-tune `h2_dh116_manip_plan` (2026-12-11)

**Training.**
- Warm start from still2; 6k iterations, 1.4 h.
- Library `data/library/h2_mix_dh116_manip_plan.pt`: 17 078 clips, 12.3 % teleop.
  - 1.53 h of unique teleop reference.
  - Of that, 144 planned scripted-operator runs, 0.36 h, recorded with `logs/teleop_oracle/record_plan_refs.sh`, at
    heights up to 1.55 m.
- Hand pushes: 20 N horizontal, -5 to +10 N vertical, on 30 % of hands. No root pushes.

**M2 checks** (`logs/manip_plan_eval`):

| check | still2 | push | manip_plan |
| --- | --- | --- | --- |
| unseen reach (291 clips) | 52 % | 52 % | **56 %** |
| M0 reach (700 clips) | 70 % | 67 % | 71 % |
| hold bench, runs drifting > 3 cm (of 58); worst drift | 6; 379 cm | 5; 5 cm | 4; 5.1 cm |
| scripted pickups, runs drifting > 3 cm (of 90) | 15 | 0 | 0 |
| standing set, runs drifting > 3 cm (of 48); worst drift | 8; 15.7 cm | 21 | 11; 8.4 cm |
| generator loop (200 runs) | 0 stops | | 0 stops, peak roll / pitch 0.30 |

**Oracle (planned operator, squat mode), passes:**

| scene set | still2 | manip_plan |
| --- | --- | --- |
| original spot | 5/8 | 4/8 |
| original spot, robot 5.8 cm further back | | **6/8** |
| human spot | 1/8 | 4/8 |
| human spot, stepped closer (option 1) | 4/8 | 0/8 (no plan: hip in the table leg) |
| held-out spot 0.50 / 0.26 | 5/8 | 5/8 |
| held-out, high shelves 0.95 / 1.20 / 1.30 / 1.55 | 1/4 (stepped 117 cm and 12 cm) | 1/4 (no plan for 3) |
| same, robot 5.8 cm further back | | 1/4 (stepped 11 cm and 4 cm) |

**Standing posture.** manip_plan stands with the pelvis **6.3 cm ahead of the mid-ankle point**; still2 stands at
0.1 cm.
- The joints differ: hip pitch +0.05 against -0.02 rad, ankle pitch -0.12 against -0.08 rad.
- The generator's idle reference follows it in the closed loop: 7 cm against 2 cm. The generator and the neutral
  pose are the same files.
- `manip_push` had the same shift, at 5.1 cm.

**Cause (2026-12-14, user: "find the cause").** Neither the hand pushes nor the teleop clips cause it. The idle
pelvis position is barely constrained, so it wanders during training, centred on about 5 cm forward, which is what
the data shows. still2's upright stance was a late swing, not a property of the recipe.

Measurement: `logs/idle_offset.sh <ckpt> <tag>` exports the checkpoint, runs the planned oracle on the original
spot, and reads the pelvis offset at release. Three ablation fine-tunes from still2, 2000 iterations each
(`logs/idle_ablation.sh`, runs `logs/idle_abl_*`):

| run | at 1000 iterations | at 2000 |
| --- | --- | --- |
| A: plan library, no hand pushes | 6.3 cm | 1.6 cm |
| B: still2's library, hand pushes | 3.8 cm | 3.2 cm |
| C: still2's own recipe, nothing added (control) | 5.4 cm | 1.6 cm |
| manip_plan, full run (for reference) | 8.4 cm at 4000 | 6.3 cm at 6000 |

Earlier trackers, final checkpoint:

| tracker | offset |
| --- | --- |
| pick | 4.7 cm |
| hold | 5.3 cm |
| manip | 5.3 cm |
| manip2 | 4.2 cm |
| manip_noload | 5.2 cm |
| manip_hb | 4.2 cm |
| manip_still | 0.8 cm (4.0 at 4000) |
| manip_still2 | 0.1 cm (3.6 at 4000) |

Observations:
- Human mocap clips, standing still, have the pelvis 4.8 cm ahead (median, p90 8.6). The oracle reference clips have
  it 2.3 cm ahead.
- The control C drifts as much as A, and B drifts less than either. So the shift is noise between checkpoints of
  about 2-8 cm, not an effect of the added data or pushes.
- Every tracker before the foot-stillness runs stood 4-5 cm forward. 6 cm is therefore not a new hardware risk.
  still2 is the outlier.

Effects of the forward pelvis:
- The planner sees the robot about 6 cm closer to the support. At the stepped-closer human spot the left hip yaw link
  starts 2.4 cm inside a table leg, so nothing is planned.
- At the original spot there is no plan for the 0.55 m table or the 1.10 and 1.45 m shelves.
- Moved 5.8 cm back, the original spot gives 6/8. That is the best result so far.
- The oracle results therefore depend on where each checkpoint happens to stand. The shifted set (robot 5.8 cm
  back) is the fair comparison at the original spot.

**Feet during planned reaches.** At every reach of 1.10 m or below, the feet stayed within 0.5 cm. Every planned
reach at these heights lifted, except one at the 0.65 m table (2.3 cm short) and one at the 0.55 m table. still2
stepped 1-2 cm on the same runs.
- At 1.20-1.30 m with a longer reach, the robot still steps: 4-11 cm.
- So the fine-tune fixes stepping for reaches that stay close to the body, not for the long high ones.

**Status.** The forward pelvis no longer blocks manip_plan: every earlier tracker stood the same way. It is better
than still2 on unseen reach, pickups, the hold bench and feet during reaches; the standing set is slightly worse
(11 against 8 of 48). Adoption is the user's call.
- If an upright idle stance is wanted, a posture term (pelvis over the feet while idle) would pin it. No current
  reward does.
- The scripted operator could also pick its standing spot from the robot's actual pelvis, so the comparison does
  not depend on the checkpoint.

### Stance posture term, `h2_dh116_manip_posture` (2026-12-14, user: "add an idle posture reward and fine-tune manip_plan")

**Where the stance should be.** The generator's neutral pose itself has the pelvis 6.3 cm ahead of the ankles. Its
centre of mass is 5.7 cm ahead, which is 2 cm ahead of the foot centre: the sole spans -9.6 to +17 cm around the
ankle and is centred 3.7 cm ahead. So manip_plan's 6.3 cm tracks the neutral pose, and still2 (centre of mass 4 cm
behind the foot centre) stood 6 cm behind its reference. Every stance measured is deep inside the support; the
earlier "weight toward the toes" worry was wrong.

**Term.** `TrackingRewardCfg.w_stance_posture` (`env.stance_posture_penalty`), in
`src/supermimic/envs/mdp/rewards.py` (`pelvis_over_feet`, `stance_posture_error`):
- The penalty is the squared difference between the robot's pelvis offset over its mid-foot point and the
  reference's, each in its own pelvis heading frame (xy).
- It applies only on frames where both reference feet are planted (`foot_still_speed`), so it also covers the lean in
  planted reaches.
- It targets the reference's offset, not zero. The tracking kernels pull toward the reference, and the human clips
  stand about 5 cm forward, so a fixed zero target would fight them.
- Test: `test_stance_posture_charges_pelvis_offset_against_the_reference_when_planted`.

**Run.** Preset `h2_dh116_manip_posture`: manip_plan plus a weight of -20, warm start from manip_plan, 4k iterations,
1 h. Eval: `logs/h2_dh116_manip_posture_eval.sh`, `logs/manip_posture_eval`.

**Idle stance.**

| | manip_plan and the ablations, before | manip_posture |
| --- | --- | --- |
| robot offset across checkpoints | 1.6-8.4 cm | 5.2-7.1 cm (1k / 2k / 3k / 4k: 7.1 / 5.2 / 6.9 / 5.9) |
| robot minus its reference at release | still2 -2.1 cm, manip_plan -0.7 cm | **0.0 cm** (original and held-out spots) |

The spread left is the generator: in the closed loop it settles at a slightly different idle pose per checkpoint,
and the robot now matches it.

**M2 checks:**

| check | still2 | manip_plan | manip_posture |
| --- | --- | --- | --- |
| unseen reach | 52 % | 56 % | 55 % |
| M0 reach | 70 % | 71 % | **74 %** (best so far) |
| hold bench, runs drifting > 3 cm (of 58); worst | 6; 379 cm | 4; 5.1 cm | 3; 5.8 cm |
| pickups, runs drifting > 3 cm (of 90) | 15 | 0 | 1 (worst 3.4 cm) |
| standing set, runs drifting > 3 cm (of 48); worst | 8; 15.7 cm | 11; 8.4 cm | 13; 14.3 cm |
| generator loop (200 runs) | 0 stops | 0 stops | 0 stops, peak roll / pitch 0.33 |

**Oracle, planned operator, passes:**

| scene set | still2 | manip_plan | manip_posture |
| --- | --- | --- | --- |
| original spot | 5/8 | 4/8 | 5/8 |
| original, robot 5.8 cm back | | 6/8 | 6/8 (6/8 again with the oracle defaults, `logs/teleop_oracle/adopt_base`) |
| human spot | 1/8 | 4/8 | 3/8 |
| human, stepped closer | 4/8 | 0/8 | 0/8 (no plan: hips at the table leg) |
| held-out 0.50 / 0.26 | 5/8 | 5/8 | 4/8 |
| held-out, high shelves | 1/4 | 1/4 | 1/4 |

Notes:
- Feet stayed within 0.3 cm in every run that reached. The exception is the stepped-closer set, where the hip
  touches the table leg before any plan and the feet move 1.6-7.6 cm.
- The 0.65 m table failures (original, human and held-out spots) end 1.4-1.6 cm from the grasp without lifting.
  The 0.55 m table now lifts at the original, shifted and held-out spots.
- The planner still finds no plan for the 0.40 m shelf, the 1.45 m shelf, and the 1.10 m shelf at the human and
  held-out spots: the stance puts the hips about 6 cm closer than still2's.

**Adopted (2026-12-14, user: "adopt manip_posture and make the operator stand 6 cm back").**
- `exports/h2_dh116_manip_posture_live` is now the default bundle of:
  - the teleop runner (`deploy/h2/h2_teleop_runner.py`; it was `h2_dh116_pick_live`);
  - the teleop oracle and the reach oracle;
  - the matcher test.
  Its files are the same set as still2's.
- **Scripted operator.** `tools/h2_teleop_oracle.py run --stand-back` defaults to 0.058 m (`STAND_BACK`). Each scene
  is copied to `OUT/scenes/<name>`, moved as if the robot stood that much further back. With `--reposition`, the
  comfort spot and the edge limit move back by the same amount instead. `--stand-back 0` gives the scene's stance.
- `tools/build_h2_height_scenes.py` has `shift_scene()`, which moves the table, its approach site and the can. Its
  `--robot-shift` now works without `--can-stance` (it was silently ignored before).
- **Viewer.** `tools/show_h2_oracle_runs.py` plays the manip_posture oracle runs (44 runs in 6 sets) in one plain
  GLFW window drawn from the main thread, from their recorded poses. The MuJoCo passive viewer hung at random points
  here, both when it was reopened for each run and with one viewer for all runs. It shows the result, the operator's phase, squat and lean, and the palm-target
  marker. Filters: `--only fail`, `--scene shelf`. Oracle reports now record `scene_path`; it was backfilled for these
  runs.
- **Quest teleop stop.** `approach.PICK_DISTANCE` (0.36 m) is unchanged. It is measured from the pelvis, and the pelvis
  is what came too close. With the pelvis 6 cm ahead of the feet, the same stop already puts the feet 6 cm further
  back than still2's did.

### Height-keyed ready pose and an untwisted arm (2026-12-14, user: "the arm should almost fully stretch, but the planner twisted the arm")

**Why the arm twisted.** Every adopted run starts from the full pickup squat; the planner's goal cost (least lean, then
least change from the current squat) then kept squat 1.0 even at the 1.45 m shelf. Two things made the arm contort:
- **Distance.** The scene's grasp is a side grasp with the fingers forward. From the adopted spot the wrist at the grasp
  is 0.34 m from the shoulder (arm 0.54 m to the wrist): the elbow must bend about 100 deg at the grasp, and fully at the
  pre-grasp 12 cm back. Turning the grasp around the can does not help (elbow 90-115 deg at every angle).
- **The IK's start.** The arm IK has one redundant joint, so its start decides the solution. Started from the low ready
  posture it lands on the elbow lifted sideways: shoulder pitch -20, roll -125, yaw -100, elbow 129 deg. People's median
  for a wrist at 1.5 m (1,800 planted one-handed pick-ups of the M1 set) is pitch -112, roll -25, yaw -25, elbow 56.

**Built.**
- `arm_plan.HUMAN_ARM`: people's median shoulder and elbow angles by wrist height.
- `ArmPlanner.ready()`: the squat, lean and arm posture of the ready motion. Cost: lean + 0.5 x squat + 0.5 x the arm's
  RMS from people's posture. The ready motion goes straight to the pre-grasp or to a clear point short of it; else only
  the squat and lean move and the path planner moves the arm. A straight joint move from the hanging arm swings the hand
  out in an arc, under a high board and into it.
- `TeleopControl(ready_planner=...)`: the ready motion goes to the planned squat, lean and arm, and the palm IK then holds
  the planned posture. Without it (the default, live teleop) nothing changes.
- Oracle: `--ready plan` and `--overhead-reach 0.49` (for a can above the shoulder, stand back until the wrist at the
  grasp is 0.49 m from the shoulder; 14 cm more at shelf 1.45). Both default off.

**Result** (`logs/teleop_oracle/ready_plan`, manip_posture, original spot): **3/8** (adopted full-squat start: 6/8).

| scene | ready squat / lean | result |
| --- | --- | --- |
| shelf 0.40 | - | no plan (out of reach, as before) |
| shelf 0.75 | 0.75 / 0 | pass |
| shelf 1.10 | 0 / 0 | pass |
| shelf 1.45 | 0 / 0 | arm ends straight (pitch -103, roll -10, yaw 3, elbow 13 deg) but the robot steps from 3 s into the raise (27 cm by 5 s) and then walks off |
| table 0.55 | 0.875 / 1.0 | hand 1.7 cm off, no lift |
| table 0.65 | 0.875 / 0.5 | hand 1.7 cm off, no lift |
| table 0.76 | 0.75 / 0 | pass |
| table 0.90 | 0 / 0 | hand 3.1 cm short, no lift |

The planner now gives the posture asked for; the tracker does not hold it. manip_posture was fine-tuned on scripted runs
that all started from the full squat (`record_plan_refs.sh`), so standing reaches and partial squats are new to it.

**Fine-tune `h2_dh116_manip_ready`** (2026-12-14, user: "record the new ready-pose runs and start the fine-tune").
- Data: the planned operator with `--ready plan --overhead-reach 0.49` on the 6 training can positions x 12 heights x 2
  seeds (`logs/teleop_oracle/record_ready_refs.sh`, `logs/teleop_oracle_refs3`): 144 runs, 128 pieces, 0.48 h unique.
  Library `data/library/h2_mix_dh116_manip_ready.pt` = manip_plan's + these x 3 (3.7 % of frames).
- Training: manip_posture's recipe, warm start from manip_posture, 4k iterations (0.9 h).

Oracle (`logs/h2_dh116_manip_ready_eval.sh`, `logs/manip_ready_eval`), passes (lifted, feet < 3 cm):

| scene set | manip_posture, full squat (adopted) | manip_ready, new ready pose | manip_ready, full squat |
| --- | --- | --- | --- |
| original spot | 6/8 | 4/8 (lifts 5) | 6/8 |
| human spot | 3/8 | 3/8 (lifts 4) | 2/8 |
| held-out spot 0.50 / 0.26 | 4/8 | 3/8 (lifts 4) | 1/8 |
| held-out high shelves 0.95-1.55 | 1/4 | 2/4 (lifts 3) | 1/4 |
| all | 14/28 | 12/28 (lifts 16) | 10/28 |

- **High shelves now work.** With the new ready pose, shelf 1.10 and 1.45 lift at all three spots and 1.20 / 1.30 at the
  held-out spot. The robot no longer walks off at 1.45 (manip_posture: 126 cm), but its feet still move 3.1-4.9 cm
  there and 3.5 cm at 1.30, just over the gate. Only the 1.55 shelf walked off (88 cm).
- **Tables 0.76 / 0.90 and shelf 0.75 fail at the grasp.** The arm follows its goal within 2-5 deg, but when the hand
  closes the palm target is 9-10 cm below the palm: the hand rests on something and stops 1.8-3.1 cm above the grasp,
  and the fingers close on air. The same miss costs manip_ready's full-squat start at the held-out spot (1/8, where
  manip_posture had 4/8 with the hand 1.0 cm off).
- Shelf 0.40 is still out of reach (no plan).

No-regression checks (manip_posture -> manip_ready):
- Reach benchmarks, OK: held-out 66 -> 63 %, M0 74 -> 72 %.
- Hold bench, runs drifting > 3 cm: 3 -> 3 (worst 5.8 cm both); wrist overspeed trips 2 -> 4 runs.
- Scripted pickups: 1 -> 0 runs > 3 cm. Standing set: 13 -> 16 runs > 3 cm (worst 14.3 -> 17.8 cm). No stops.
- Generator closed loop (200 runs): 0 stops, peak roll / pitch 0.33 both, over rated 0.6 -> 0.7 %.

Not adopted: high shelves gained, the tables lost the grasp, and the walking-clip drift rose.

**Cause of the table grasp misses (2026-12-16, user: "find out the table grasp problem cause").** The arm is too short for
the chosen stance, and the little finger then lands on the table.
- At the start of the home-in the arm is straight (best IK: elbow 0 deg) and still 2.2-2.8 cm short; the shoulder would have
  to be 4-5 cm lower. The palm IK splits the miss: palm 1.5-2 cm high, fingers 7-11 deg down (level is commanded).
- The home-in pushes the hand down, the little finger (finger52 / 53) touches the table after about 0.6 s, and the target
  winds up to its 10 cm leash. Runs whose fingers point < 7 deg down never touch the table. Not the IK's posture pull: the
  miss is the same without it.
- Why the stance is too high: (1) `ArmPlanner.ready` takes the least squat that reaches within POS_TOL / ROT_TOL (3 cm /
  14 deg), so it picks stances that do not quite reach; (2) manip_ready stands 2.0 cm above its reference in the full
  squat (manip_posture -0.1 cm, medians of 24 runs), which costs its full-squat runs at the held-out spot. The 0.55 / 0.65
  tables are at the edge even for the adopted setup.
- Test (patched outside the repo; tables 0.76 / 0.90 and shelf 0.75, original + held-out spot, one run each), lifts:

| ready stance must reach within | manip_ready | manip_posture |
| --- | --- | --- |
| 3 cm / 14 deg (as built) | 1/6 | 2/3 (original spot only) |
| 1.5 cm / 4 deg | 3/6 | 4/6 |
| 1.5 cm / 4 deg, elbow bent >= 25 deg | 4/6 | **6/6** |

### Planner: room left in the arm (2026-12-16, user: "Improve the planner")

The planner did solve squat, lean and arm together, but never asked for room in the arm. Changes in `arm_plan.py`, used by
both the ready motion (`ready`) and the path planner (`plan`):
- **`REACH_TIERS`.** A stance must reach within 1.5 cm / 4 deg with the elbow bent >= 25 deg at the pre-grasp and the
  grasp; else 2 cm / 6 deg / 12 deg; else the old 3 cm / 14 deg, where the nearest stance wins instead of the cheapest.
- **Overhead** (grasp above 0.15 m below the standing shoulder): no elbow reserve, ranked by cost alone, so the arm may be
  nearly straight.
- **`measure_body`.** `plan` shifts its stances by the shoulder's measured offset from the commanded pose (manip_ready
  stands about 2 cm high, and up to 5 cm high in shallow squats).
- Tests: `tests/realmimic/test_h2_arm_plan.py`. Run: `logs/h2_planner_reach_eval.sh <tag> <bundle> "<ready modes>" <seed>`.

Passes of 28 (`logs/teleop_oracle/final*`), planner seeds 0 / 1:

| tracker, ready motion | old planner | new planner |
| --- | --- | --- |
| manip_posture, full squat (adopted) | 14 | 18 |
| manip_posture, planned ready pose | - | 18 / 19 |
| manip_ready, planned ready pose | 12 | **22 / 23** (25 lifted both times) |

- 0.55-0.95 m: manip_ready passes every run, 32 of 32.
- 1.10-1.30 m: 9 of 10 (the miss: feet 3.2 cm).
- 1.45 m: lifts every time; feet 3.4-4.9 cm in 3 of 6. 1.55 m: lifts both times, feet 22 cm once.
- 0.40 m: no plan at any spot; the hand cannot get there at full squat and lean.
- manip_posture walks off at 1.45 and 1.55 m with the planned ready pose.

**Adopted (2026-12-16, user: "adopt manip_ready as the default and start M4").** `exports/h2_dh116_manip_ready_live` is the
default of the teleop runner, the oracles and the ready-pose viewer; the oracle's `--ready` default is now `plan` (with
`--overhead-reach` 0.49). Live teleop still starts from the full squat: there manip_ready passes 18/28, as manip_posture does.

## M4: table clearing with a scripted sequencer (started 2026-12-16)

Tools: `tools/build_h2_task_scenes.py` (randomized scenes: table 0.55 / 0.65 / 0.76 / 0.90 / 1.20 m, 3-6 cans, bottles, cups and
boxes, an open basket with its rim at 0.70-0.90 m on a stand left or right of the table, robot 0.9-1.2 m back) and
`tools/h2_task_sequencer.py` (`run`, `summary`); `tools/show_h2_task_runs.py` plays the runs. The sequencer knows all object poses and acts only through the teleop's
operator inputs. Per object: walk, planned ready pose and path (M3), close, lift, rise to the carry posture, walk, reach
over the basket, open.

**Status (2026-12-18).** With all changes below, on 40 scenes not tuned on: **162/174 objects cleared (93 %), 0 falls in 214
attempts**, about one object a minute. Tables only; the shelf is not started.

| table | scenes | cleared | per minute | falls |
| --- | --- | --- | --- | --- |
| 0.55 m | 24 (`low_test2_carry`, `low_test3_carry`) | 99/108 (92 %) | 0.96 | 0 in 136 attempts |
| 0.65 m | 8 (unseen + unseen2, 2026-12-16 code, not rerun) | 34/34 | - | 0 |
| 0.76 m | 4 (`midhigh_carry`) | 15/15 | 1.20 | 0 in 15 |
| 0.90 m | 4 (`midhigh_carry`) | 15/16 | 0.98 | 0 in 21 |
| 1.20 m | 8 (`midhigh_carry`) | 33/35 (94 %) | 0.96 | 0 in 42 |

Failed attempts (most are retried and then succeed): at 0.55 m, 28 of 37 are "no stance reaches the grasp clear of the
support", 6 the fingers pushing the object away; at 1.20 m, 6 of 9 are closes that do not lift the object. Time: walking 60 %
(walk 52 %, stopping 8 %), stand-ups 14 %, ready pose 6 %.

The history follows.

| scenes | cleared | per minute | falls |
| --- | --- | --- | --- |
| v1, 8 scenes, tuned on | 38/40 | 1.11 | 0 in 43 attempts |
| unseen, 16 scenes | 58/67 (87 %) | 1.03 | 0 in 75 attempts |
| unseen2, 16 more scenes, after two sequencer changes | 56/65 (86 %) | 0.96 | 0 in 83 attempts |

unseen2 by table: 0.55 m 14/18, 0.65 m 12/16, 0.76 m 15/15, 0.90 m 15/16.

What it took:
- **Carry arm hidden from the tracker** (`TeleopControl.carry_arm`, `carry_hide`). With the carry arm in the walking
  reference the robot stands still at a 0.3 m/s command; shown the walk's own arm in reference and state it walks as usual.
- **Walk commands >= 0.26 m/s.** 0.2 m/s stalls 65-100 % of the time in most directions. Stalled walks are pushed harder.
- **MuJoCo noslip (3 iterations), in the sequencer only.** Without it a held object creeps out of the closed hand in 15-30 s
  with nothing touching it. The M3 results were made without it (they hold for 2 s).
- 0.56 m from the edge for sideways walks; upright before walking; the empty hand is carried high.

**Low (0.55 m) and high (1.20 m) tables (2026-12-16, user: "add the low table scene with fix and a high table scene").**
A reach map (standing distance, sideways offset, grasp height, with the measured body offset: at 0.55 m the body stands 2.6 cm
above its commanded squat) gave the settings:
- Below 0.70 m: the object 0.16 m right of the robot's middle instead of 0.21, gripped about 1 cm higher. Standing closer does
  not help. 2.5 cm higher reached best but cans and boxes slipped out (6/14).
- Above 1.05 m: the object 0.62 m ahead instead of 0.50 (nearer, the elbow folds past 100 deg), the object and the empty hand
  carried above the tabletop, sideways walks 0.68 m from the edge.

| scenes | before | now |
| --- | --- | --- |
| 0.55 m, six development scenes | 22/28 | 26/28 |
| 0.55 m, the 8 scenes of unseen + unseen2 | 27/34 | 31/34, 1 fall |
| 0.65 m, the 8 scenes of unseen + unseen2 | 29/34 | 34/34 |
| 0.55 m, 20 new scenes | - | 78/87 (90 %), 0 falls |
| 1.20 m, 8 new scenes | - | 31/35 (89 %), 0 falls |

The fall: the walk stopped with the left foot 27 cm ahead, no ready pose was found, and the teleop's fallback (full squat) fell
backward. The sequencer now stays standing in that case; the twelve later scenes (12 of the 20) have it, the other rows were run
before it. A foot stagger above 18 cm halves the lifts at 0.55 m (36 % against 70-90 %), but stepping back and in again
cleared no more (45/53 against 47/53) and was dropped.

**Walk stop and the squat guard (2026-12-18, user: "start on those two").**
- The runner's stance step at the stop levels the feet (median stagger 10 -> 1 cm) but leaves the shoulder 3 cm further back
  and higher: 41/53 cleared against 47/53, 30 % slower. Not adopted (the runner and generator are unchanged).
- The stagger at the stop follows the stagger when the sticks are released (r 0.76, 442 stops). The sequencer now releases
  them while the feet pass each other (near the goal or up to 0.6 s after it). Two sets of 12 scenes at 0.55 m: 99/108
  cleared against 97/108, 1.03 against 0.93 objects a minute; the stagger fell on one set (10 -> 7 cm median), not the other.
- `TeleopControl` (live teleop too) no longer makes the automatic full squat when the feet are more than 15 cm staggered and
  there is no planned ready pose (`STAGGER_SQUAT`); the operator can still squat with X. Of 43 such squats in the M4 runs one
  fell. Live teleop has no planner, so this applies to every live squat from staggered feet.
- Falls are now about 0.6 % of the 0.55 m attempts (5 in 819). Three of them: after a failed grasp, rising from the full
  squat and lean and returning to walking, the robot tips backward with the feet level. Not caused by the stagger; open.

**Stand-up falls (2026-12-18, user: "look into the stand-up falls").** Compared over every recorded stand-up (about 2000):
1. Standing up empty-handed from the full lean (after a failed grasp) straightened the lean and the squat together; in 13 of 15
   such rises the pelvis was pitching back faster than 8 deg/s when the return to walking began. The sequencer now straightens
   the lean first (as a lift does) and starts the return once the centre of mass is over the feet and the body is not swinging
   back: 0 of 17 swung back.
2. Large arm moves in the return: in 12 of 465 stand-ups the 1.5 s return swung an arm joint 1-2.7 rad, and 4 of those tipped
   past 8 deg (one fell); none of the 453 others did. Two causes: the rise timed out with the hand still far out (the teleop's
   return now lasts longer for a far arm, `teleop.RETURN_ARM_SPEED`, live teleop too), and the carry posture was solved from
   another start than the arm's and came out as another arm shape for the same palm pose (elbow bent the other way, wrist rolled
   1.3 rad); it is now solved from the arm as it is and the nearest solution taken.

| same 24 scenes at 0.55 m | cleared | per minute | falls | stand-ups tipping past -8 deg |
| --- | --- | --- | --- | --- |
| before | 99/108 | 1.03 | 2 | 3 |
| lean first, wait for balance | 101/108 | 1.01 | 1 | 1 |
| + slower return for a far arm | 102/108 | 1.02 | 1 | 2 |
| + carry posture from the current arm | 99/108 | 0.96 | 0 | 0 |

The scene that fell in every earlier variant (table0.55_s75) clears 3/3. 0.76 / 0.90 / 1.20 m with all changes: 15/15, 15/16,
33/35 (before 15/15, 15/16, 31/35), no falls. Falls are rare (5 in 819 low-table attempts before), so 0 in 136 does not prove
them gone; the warning signs (backward swing at the return, large return arm moves with tipping) are.

Open:
- **Low tables.** What is left at 0.55 m: no stance reaches (3-3.5 cm short at the full squat and lean, or the legs cannot
  take the lean from staggered feet). A deeper squat or a better reach model would be needed.
- **High tables.** At 1.20 m the hand closes but does not lift the object (6 of 42 attempts).
- **Walking is 60 % of the time.** Commands below 0.26 m/s mostly stall, so the approach cannot simply slow down.
- **Reduced scope so far:** objects 7-20 cm in from the edge (the plan asks 25-60 cm, out of reach from this stance), right hand
  only, basket beside the table (no turn), no shelf scenes, no basket on the floor, known object poses, fallen objects skipped.
- **Grip.** Held objects stay in the hand only with MuJoCo noslip on, which only the sequencer uses. Whether the real DH116
  holds an object through a carry is untested.
- **Live teleop.** The squat guard and the slower return for a far arm are in `TeleopControl` but have not been tried with the
  Quest. The runner copy in ~/topstar_h2/python still has the old default bundle.

Next, in the plan's order: shelf scenes; then reach at 0.55 m; a live Quest check of the teleop changes; objects further in.

## Open questions and risks

- **Stepping toward the object.** The generator still makes short steps poorly and the tracker ignores small root xy
  (`h2-short-step-correction`). Step-and-reach therefore depends on this blocker. M3 can start with reaches that need
  no step and accept some walk-endpoint error by choosing which clip to play.
- **What this displaces.** Decided 2026-12-09: this work takes December; Track 1's acrobatics item (flips, rolls,
  jumps) moves to January.
- **Shelf and table sizes.** The values above are placeholders. Real shelf and basket dimensions should replace them
  if known.
- **Top-tier reaches are scarce.** BONES-SEED has only 72 high-shelf clips, so reaches above the shoulder may need
  augmentation (raise the arm, keep the legs) or teleop references.
- **The grasp is still scripted fingers.** This plan makes the body put the palm where it should be, reliably. Finger
  closure and retention (the main failure in every grid) remain a separate problem.

### Shelf scenes and mesh objects (2026-12-18)

User: "build shelf scenes, and get assets for bottled drinks, cans and cups from benchmark repos in place of the primitives".

**Assets.** RoboCasa's Objaverse object set (CC-BY 4.0 per model; robocasa.ai, `download_kitchen_assets.py --type objs_objaverse`)
has MJCF models with convex-decomposed collision meshes in the categories we need. Only those folders were read out of the
2.2 GB archive (HTTP range requests on the zip) into `data/assets/robocasa/objaverse/` (9 categories, 119 models, 400 MB).
Other sources checked: Google Scanned Objects in MJCF (kevinzakka/mujoco_scanned_objects: few drinks), the NVIDIA /
Lightwheel kitchen MJCF set (glass cup, juice, basket, tiered shelf; no cans or drink bottles), LIBERO (one wine bottle).
`tools/h2_object_assets.py catalog` measures each model (height, grip radius about the vertical axis at the grip height,
widest radius), scales RoboCasa's undersized drinks to real ones (bottles x1.3 to 18-22 cm and 2.7-3.9 cm radius, cans x1.1
to 11-12 cm), keeps what the DH116 wraps like the can (grip radius 2.2-4.5 cm, no handle: all mugs are out) and stands
on a flat board (5 dropped), and writes `data/assets/h2_objects.json`: 11 cans, 52 bottles, 20 cups, 5 cartons.
`... sheet` renders them (`logs/object_assets.png`).

**Scenes.** `tools/build_h2_task_scenes.py` now uses the mesh objects by default (`--primitives` for the old ones,
`--proxy` for meshes that collide as one fitted cylinder or box). Each object body is world-aligned with its origin on the
axis at the grip height (the meshes turn inside it: the grasp reads the body's wrap site; a turned body sent the palm in
from random sides); the manifest gives `radius`, `bottom`, `top`, `support`, `support_geom`, `support_height`.
`--furniture shelf`: a 4-tier shelf (board tops 0.40 / 0.75 / 1.10 / 1.45 m, 0.36 m deep, 0.90 m wide, side and back
panels), 3-6 objects over random tiers, basket beside it; task `clear_shelf`, and every object also has a `goal` spot on
another tier for the tier-to-tier task (not run yet).

Code: the teleop puts the palm back by (radius - 0.033 m) so it meets a wider or narrower object as it meets the can, and treats every solid geom of the object as the object (contact check); the sequencer takes the support (geom, height) per object and, from under a shelf board, pulls the object back until it is 5 cm out past the edge before rising.

**Results** (sequencer, manip_ready_live, 300 s per scene):

| scenes | cleared | per minute | falls |
| --- | --- | --- | --- |
| `shelf_v1`, 12 shelf scenes | 27/50 | 0.62 | 0 in 91 attempts |
| `mesh_v1`, 10 tables (0.55-1.20 m x 2), mesh collision | 36/52 (69 %) | 0.87 | 2 in 65 |
| `mesh_proxy_v1`, the same scenes, proxy collision | 36/52 (69 %) | 0.81 | 0 in 67 |

- Shelf by tier: 0.40 m 0/13 (the planner finds no reach every time, as in M3), 0.75 m 5/7, 1.10 m 14/14, 1.45 m 8/16  (13 "no stance reaches", mostly objects within 12 cm of a side panel or 16-18 cm deep; 3 closes that do not lift).
- Mesh tables against primitives (93 % on 40 other scenes): both falls are the known rise after a failed grasp from the  full squat and lean (one with a carry IK 15 cm off and a 1.6 rad arm swing); mesh collision dropped 3 carried objects, the  proxies 1 but pushed 11 objects away while closing (mesh 2). Same total either way, so the collision shape is not the main  cost: the object set is (cartons tip over, bottles are taller, cups wider), and 4 of 10 scenes hit the time limit.

Open: the 0.40 m tier (needs a deeper reach than the tracker gives, or the plan's floor-work rule lets it go); objects near the shelf's side panels; the tier-to-tier task in the sequencer (place on a board with another board above); grasp tuning per object (thin bottles, cartons), and whether to keep mesh or proxy collision for training scenes.

### Grasp tuning and the left hand (2026-12-20)

User: treat the 0.40 m tier as out of reach; tune the grasp for thin bottles and cartons; plan for the left hand; does the robot fall when it reaches left while holding a can in the right hand?

**0.40 m tier.** Out of scope: the scene builder leaves tiers below 0.50 m empty, the sequencer skips objects on them.

**Grasp.** `tools/h2_grasp_bench.py` runs the hand alone on a stiff carriage, 88 objects x 6 palm errors. The lift used to
start after 1.5 s with the hand 51 % closed. Now: close 2.5 s, palm 8 mm deeper and 6 mm to the side, thumb pre-shape 0.65,
lower grip on low tables. Lift-and-hold, before -> after: thin bottles 73 -> 100 %, all bottles 78 -> 99, cartons 97 -> 100,
cans 91 -> 97, cups 77 -> 95. Weakest: cup_5 (50 %), can_0 (67 %).

**Left hand.** The teleop, planner and sequencer mirror the right hand (`--use-hands right|left|both`). Two things had to change in what the tracker sees, both now the default:
- *Mirrored tracker.* As it was, the robot walked off and fell in 16 of 16 left-hand scenes with the right hand empty. The  commands were correct mirrors; the library has 5.9 h of planted teleop reaches with the right hand and 0.03 h with the left.
  During a left reach the runner now gives the network the mirror image and mirrors its action back (`Policy.mirrored`,  `TeleopControl.mirror_left`). No retraining.
- *Holding arm hidden.* With the mirror alone, 9 of the 11 finished two-handed scenes fell (5 more were killed for memory). The  arm holding an object is now hidden from the tracker during the other arm's reach, as it already was while walking.

| run (300 s per scene) | cleared | per minute | falls |
| --- | --- | --- | --- |
| `mesh_v1`, right hand, old grasp | 36/52 | 0.87 | 2 in 65 attempts |
| `mesh_v1_tuned`, right hand | 43/52 | 0.95 | 0 in 58 |
| `hands_right`, 16 new tables | 59/64 | 1.01 | 0 in 77 |
| `hands_left_mirror`, same tables | 59/64 | 1.09 | 0 in 67 |
| `hands_both_mirror_hidden`, same tables, two per trip | 55/64 | 1.08 | 0 in 72 |
| `shelf_v2`, 11 new shelves, tiers 0.75 m and up | 29/44 | 0.76 | 0 in 72 |

- Two objects per trip is no faster yet: the waiting object is sometimes dropped (2) and the second pick fails more often.
- Left hand at 1.20 m: 11/16 (right 15/16).
- Shelf by tier: 0.75 m 14/19, 1.10 m 10/14, 1.45 m 5/11. `shelf_v1` without its 0.40 m tier was 27/37 on other scenes, so  the tuned grasp did not raise the shelf total. The losses are reach: 38 of 42 failed picks are "no stance reaches" or "no path".
- One scene run holds about 3 GB; use at most 6 at once on the 30 GB machine (12 plus a sweep took it down on 2026-12-18).

**Left-hand plan.**
1. Choose the hand per object (the side it lies on, distance to a shelf panel). This targets the main loss, "no stance reaches".
2. Make two objects per trip pay: less walking between the two picks, and a firmer waiting grip.
3. Retrain with mirrored copies of the right-hand teleop, plan and hold clips only if 1-2 or the robot show the need. The
   tracker would then need no mirror switch at the start and end of a reach.
4. On the robot, try the left reach supported first: the mirror has only been tested in simulation, where left and right are exact mirrors.

**Moving between tiers**: built on 2026-12-21, below.

### Hand choice, moving between tiers, two per trip (2026-12-21)

All in simulation, `tools/h2_task_sequencer.py`, 0 falls in every run below. All use the thumb turned fully across the palm (`GRASP_THUMB` 1.0): on the hand-only bench the held object's median tilt falls from 30 to 7 degrees, 98 % of lifts still hold.

| run | cleared | per minute | attempts | earlier (2026-12-20) |
| --- | --- | --- | --- | --- |
| `mesh_v1_v2`, right hand | 44/52 | 0.97 | 63 | 43/52, 0.95 |
| `shelf_v2_right2`, right hand | 31/44 | 0.81 | 69 | 29/44, 0.76 |
| `shelf_v2_auto`, hand per object | 33/44 | 0.83 | 60 | |
| `hands_auto_v2`, hand per object | 59/64 | 1.06 | 70 | right 59/64, 1.01 |
| `hands_both_v2`, two per trip | 58/64 | 1.14 | 77 | 55/64, 1.08 |
| `shelf_v2_move`, tier to tier (400 s) | 14/44 moved | | 65 | new |

**1. Hand per object** (`--use-hands auto`). Shelves 33 against 31 with the same code: 5 objects only auto got, 3 only the right
hand got, so the gain is within the noise. By tier (auto / right): 0.75 m 15/15 of 19, 1.10 m 13/11 of 14, 1.45 m 5/5 of 11.
"No stance reaches" falls from 28 to 5 attempts but "no path" rises from 2 to 14: the blockage moves, it does not go away.

**2. Tier to tier** (`--task move`). 34 cycles got as far as the set-down. 15 were set down upright within 3.3 cm of the goal; one
of these was knocked over later, when the robot lifted a neighbour. The rest: 15 found no stance or path to the goal, 2 the robot
stepped away, 1 missed its spot, 1 was cut off by the time limit. By goal tier: 1.45 m 9 of 18, 1.10 m 3 of 7, 0.75 m 3 of 9.
An object with no way to its goal goes to the basket. (The run's own log says 15 cleared: it counted a carton still in the closed
hand at the time limit. `finished()` now requires the hand to have let go.)

**3. Two per trip** (`--use-hands both`). 1.14 a minute against 1.06 for one per trip with the same code, 58 against 59 cleared. On
the 8 tables both cleared completely it took 201 s against 216 s on average, but was faster on only 4 of 8: a small gain at most.
One waiting object was dropped (2 before).

`--use-hands right` stays the default. Next: check the goal is reachable before picking, and choose the hand for pick and goal
together (15 of the 19 failed set-downs); then the pick paths on the 1.45 m tier (5/11).

### Reach check before the pick (2026-12-22)

User: check goal reach before picking and choose the hand for both.

**Check.** `ArmPlanner.reachable` runs the planner's own stance search (no path) and stops at the first stance that works. The
sequencer runs it from where the robot will stand (the stance grid built once at the start, moved there), for the grasp and, for
`--task move`, the set-down. Choosing (object, hand) adds 10 m of walking for a pick it finds no stance for, and up to 10 m by the
share of 8 grips the goal fails for. It is on with `--use-hands auto|both` and `--task move`.

What the replays of the 2026-12-21 run showed:
- From the grip each object really had at its set-down, the check found 9 of the 11 set-downs that failed with "no stance", and   passed all 15 that were placed. Where the robot really stood (5-8 cm off) made no difference, nor the fingers or the other objects.
- Before the pick, from one typical grip, it found only 2 of those 11: which set-downs fail depends on how that object settles in the  hand (up to 2 cm lower, 30 deg tilt; on average 1 cm, 7.5 deg). Hence the 8 grips (`GRIP_SETTLE`); on a finer set of 18, 7 of the  11 fell short of some, 1 of the 15 placed.
- Most of those failures were a planner bug: the pre-set-down pose lay 12 cm back along the fingers, and the palm is pitched up to  12 deg to stand the object up, so the held object was lowered up to 2.5 cm, into the board it was held 2 cm above. Set-downs now  back off level (`ArmPlanner(back=...)`). With that, the exact goal is reachable for 6 of the 11 and a spot within 2 cm for 2 more.
- Before the set-down the sequencer also tries spots within 3 cm of the goal (`choose_spot`); in the run below the goal itself  was reachable each time it found one (33 of 36), so this did nothing yet. (The first version's grid left the goal out and moved  every spot 7 mm: fixed, run again.)
- `distances` checks bounding spheres for all pairs at once (same pairs, same order): a check takes 0.2-1.4 s when it reaches,  4-8 s when not. Wall time for the 11 move scenes: 103 min against 85.

| run (400 s per shelf) | moved | set-downs placed | falls |
| --- | --- | --- | --- |
| `shelf_v2_move` (2026-12-21) | 14/44 | 15 of 34 | 0 in 65 attempts |
| `shelf_v2_move2` (spot grid bug) | 23/44 | 24 of 34 | 0 in 59 |
| `shelf_v2_move3` | 22/44 | 24 of 36 | 0 in 54 |
| `shelf_v2_auto2`, clear | 34/44 | | 0 in 54 (33/44 before) |
| `hands_both_v3`, two per trip | 58/64, 1.16 / min | | 0 in 74 (58/64, 1.14 before) |

Set-down failures in `shelf_v2_move3`: 5 no stance, 3 no path, 2 tipped or missed, 1 dropped, 1 stepped away; 2 placed objects were knocked over later. Pick failures: 9 no stance, 6 not lifted, 3 no path (before 11, 6, 10). The pick check also rejects some picks the robot does make (2 cartons), which only puts them later. Next: the 1.45 m tier picks, and objects knocked over by the next reach.

### The 1.45 m tier and knocked-over objects (2026-12-23)

User: work on next steps (the 1.45 m tier picks; objects knocked over by the next reach).

Replays of the failed 1.45 m picks (raw episodes, contacts and the arm IK's own palm against the measured one):
- *Board edge.* At full stretch the tracker holds the palm 2-3 cm below its target (the IK itself is on target). Short objects were
  gripped 4-6.5 cm above the board and the wrist camera mount, about 5 cm below the palm, met the board's front edge: cups got no  stance (the final move hit the board), a can was stopped 10 cm short in every run. Now the palm goes at least 8.5 cm above a high  board, as far as 2 cm below the object's top allows (`HIGH_PALM_MIN`, `TOP_SHORT`). Grasp bench with the task's settings: 13 cups
  and cartons 2 cm higher held 89 -> 93 %, 11 cans 3 cm higher 98 -> 98 %.
- *Sag.* While the plan moves the palm level and the palm keeps up across (within 1.5 cm), the sequencer raises the path by the  palm's remaining drop below its target (3 /s, at most 4 cm; `SAG_*`). Without the across condition it wound up on a straight arm  that could not reach.
- *Out of reach.* The planner ranked overhead grasps (all of the 1.45 m tier) by cost alone, so deep objects got the straight arm  with no lean, 3 cm short in the plan and 9 cm short in the run. An overhead miss now counts beyond 1 cm (`OVERHEAD_MISS_FREE`): those  picks lean 0.125-0.375 and lift.
- *Elbow trap* (seen once, not changed): the teleop's one-step palm IK folded the elbow to its limit on the way up and the palm stalled  8 cm off the path; the retry worked.
- *After a set-down.* The open DH116 fingers still curl round a carton's corner or under a bottle leaning on them, and backing out  dragged the object off the board. The hand now moves 2.5 cm more off the object's side before backing out (`WITHDRAW_ASIDE`). In  the run below this did not visibly help: a bottle leaning 11-25 deg on the fingers still followed the hand.

| run (shelf_v2, 11 shelves) | result | before (`move3` / `auto2`) | falls |
| --- | --- | --- | --- |
| `shelf_v2_move4`, move | 26/44 moved, 28 set-downs placed | 22/44, 24 | 0 in 54 |
| 1.45 m tier picks in it | 6 placed of 13, 0 not lifted | 3 of 15, 3 not lifted | |
| `shelf_v2_auto3`, clear | 36/44 | 34/44 | 0 in 54 |
| `hands_both_v4`, two per trip (tables to 1.20 m) | 59/64, 1.17 / min | 58/64, 1.16 | 0 in 76 |

Placed objects knocked over later: 2 in both move runs. Set-downs that fell over or missed: 4 (2 before; 3 tipped while lowering, 1 dragged off by the withdrawing hand). Remaining pick failures (move4): 7 no stance (4 on the 1.45 m tier), 5 no path, 2 not lifted.

### The empty arm comes down after a change of hands (2026-12-23)

User: after switching hands, lower the previous hand that reached the high tier when it holds nothing.

Cause: after every reach the arm returns to a carry posture (`carry_arm`), which nothing cleared for an empty hand: after a change of hands the motors held it at the last board's height (palm at 1.0-1.7 m 10 s later in all 20 changes of shelf_v2_move4`).

Now (`Sequencer.lower_first`, `arm_down_room`, `do_arm_down`;  TeleopControl.lower_other`): once the body is still (0.6 s, at most 5 s), the arm's way down is swept for clearance (5 cm from the scene and the objects, and off the robot itself). Clear: it comes down there at 0.7 rad/s, hidden from the tracker, then hangs as an ordinary walking arm. Not clear: the robot first backs off to 0.90 m from the
edge. A hand that holds something stays up. Only a change of hands does this; an empty arm that is used again stays up between reaches.
- At 0.78 m (`BACK_OFF`) a stop 7 cm short put the wrist camera through the 1.45 m board on the sweep, and the arm stayed up.
- Without the wait for a still body, 1 of 68 lowerings touched: just stood up, the robot rocked 15 cm forward (it does so without the  lowering too) and the hand came down on the top board.

| set | arm down, still body first | without the wait | arm left up |
| --- | --- | --- | --- |
| move (11 shelves) | `move6` 34/44, 0.68 / min | `move5` 30/44, 0.65 | `move4` 26/44, 0.56 |
| clear (11 shelves) | `auto5` 35/44, 0.87 | `auto4` 35/44, 0.87 | `auto3` 36/44, 0.90 |
| two per trip (tables) | `hands_both_v6` 59/64, 1.02 | `v5` 58/64, 1.03 | `v4` 59/64, 1.17 |
| lowered / touched anything | 67 of 67 / 0 | 68 of 68 / 1 | |

0 falls in all of them. The two-handed tables are 13 % slower (14-15 of 38-39 lowerings back off first).

### Closing M4: final evaluation (2026-12-23)

User: "Work to close M4" (after the proposal: pass marks of 90 % cleared on tables, 80 % on shelves, at most 1 fall per 100 objects; the plan items not built move to a later list).

**Protocol** (written just after the runs started, before any result). Code frozen (sha256 of sequencer + teleop + arm_plan `151f148bfbb8`, `logs/task_runs/m4_final.sh`). Scenes built for this and never run before: `m4_final_tables` (15: 0.55 / 0.65 / 0.76 / 0.90 / 1.20 m x 3, 69 objects) and `m4_final_shelves` (12, 49 objects), seeds 300 up, mesh objects. One run each with `--use-hands auto`: tables clear and shelves clear (default time limit), shelves tier to tier (400 s). No scene or object is left out; bottles whose collision model tips too early (`beer_12` at 7-9 deg against 13 by its shape, `bottled_water_12` at any lean) are also reported apart.

**Results** (code unchanged through the runs).

| set | result | mark | per minute | falls |
| --- | --- | --- | --- | --- |
| `m4_final_tables`, clear | **65/69 (94 %)** | 90 %: met | 1.08 | 0 in 70 attempts |
| `m4_final_clear`, shelves, clear | **41/49 (84 %)** | 80 %: met | 0.90 | 0 in 56 |
| `m4_final_move`, shelves, tier to tier | **33/49 (67 %)** | 80 %: **missed** | 0.62 | 0 in 54 |

- Falls: 0 in 180 attempts, mark (1 per 100 objects) met; 0 in 180 still allows a true rate up to about 1.7 % (95 %).
- Clear by height (placed at least once): tables 0.55 m 12/12, 0.65 m 11/15, 0.76 m 13/13, 0.90 m 15/15, 1.20 m 13/14; shelf 0.75 m 21/22, 1.10 m
  10/11, 1.45 m 10/16.
- Move by kind: cups 12/13, cans 15/19, bottles 5/10, cartons 2/7. Its failed attempts: 9 picks (4 not lifted, 4 no stance, 1 no path), 1 stepped
  away, 7 set-downs (3 fell or missed, 3 no stance, 1 no path), 1 dropped in the carry, 1 cut off by the time limit.
- The move task was 35/44 (80 %) on the shelves it was tuned on: part of that did not carry over.
- The models that tip too early (`beer_12`, `bottled_water_12`) are not in these scenes, so there is nothing to report apart.
- One run each: differences of a few objects are run-to-run variation.

**Set-down work before it.** `tools/h2_setdown_bench.py` (hand alone: grasp, lift, lower, open, back out; 88-94 % standing depending on the objects).
- Kept: no more pressing once the lean grows 2 deg past its best (`SET_WORSE`; a can went from 1 to 20 deg), one new plan when the palm ends more  than 4 cm off (`SET_MISS`; a bottle was set down 9.6 cm off).
- Tried, no gain, not built: thumb opening first, pulling the palm back against the lean. A wider sideways move before backing out (4.5 cm) drags  objects over (90 -> 61 %).
- Fall found on the way (`set_fix1`, shelf_s111): a pick with no path, the arm lowered shortly before; the give-up raised the empty hand straight up  in front of the shelf and the robot tipped backward (no contact in the replay). An upright reach with no path now goes back the way it came.  `shelf_v2_move7`: 35/44, 0 falls, that branch used 6 times.

**Later list** (plan items not built): objects 25-60 cm in from the edge; walking round the table; basket on the floor; real shelf and basket sizes; step-and-reach and the generator's short steps; the generator's reach mode; a Quest check of the live teleop changes.

**M4 closed (2026-12-24, user: "close M4 and move on to explore the unbuilt generator").** Known gap: tier to tier 67 % on unseen shelves
(mark 80 %), mostly cartons and bottles. Next: the generator's short steps, so that the robot reaches its stance without walking again.

### Short moves by computed footsteps (2026-12-24)

User: explore the generator for short moves with small steps, so that no time goes into reaching the stance; then "long strides for the whole approach". Result: the footfalls are computed (`deploy/h2/h2_footsteps.py`), nothing is trained, and the `manip_ready` tracker follows them.
Switch: `h2_task_sequencer.py --footsteps / --no-footsteps`, **on by default since 2026-12-24 (user)** for the scripted tasks; `--no-footsteps` reproduces the M4 run of table0.76_s300 exactly. Teleop is unchanged (operator steering).

**How.** `go:` one slow exact step (up to 15 cm); `quick:` long strides (35 cm forward, 25 cm sideways, 0.41 s each) through several points (back off, sideways, in) up to 2 m, aimed 4 cm or more short, then a `go:`. 0.9 m forward 2.3 s, 0.9 m sideways 3.6 s, 0.8 m with back-off 5.2 s.
- The tracker's drift is compensated (`QUICK_*`, `GO_MAKES`): 8 cm + 13 cm per m sideways toward the hand's side. Fitted in simulation for this  tracker; fit again for another tracker or on the robot.
- Limits: ankle roll 0.24 rad (feet may tilt up to 0.15 rad in the widest steps).
- The pelvis ends 2 cm behind the ankles (`STEP_OVER`). At the neutral pose's +4 cm, reaches at 0.55 m found no grasp 6 times of 17.

**A lurch found on the way.** At the end of an arm motion the robot moved 15-30 cm on its own on tables (M4 runs too). Two causes: the reference went back to the generator's wider stance, and the mirrored view of a left-hand reach switched off in one tick (leg targets up to 43 deg). With `--footsteps` the arm motion's stance is kept until the next step (`TeleopControl.keep_stance`) and the mirror switches only in a step: 3 cm.

**Final comparison** (code `a2f157488db7` frozen, `logs/task_runs/steps_final.sh`; scenes of seeds 500 up, never run before; one run each).

| task | walking | footsteps | per minute | falls |
| --- | --- | --- | --- | --- |
| tables, clear (10 scenes) | 41/47 (87 %) | **45/47 (96 %)** | 0.99 -> **1.38** | 0, 0 |
| shelves, clear (6) | 23/29 (79 %) | **28/29 (97 %)** | 0.92 -> **1.30** | 0, 0 |
| shelves, tier to tier (6) | 14/29 (48 %) | 16/29 (55 %) | 0.43 -> **0.64** | 1, 0 |

- Part of the gain in cleared objects is the time limit: it cut off 8 of the 16 walking clear runs and 1 with footsteps.
- Tier to tier: 2 objects more is within run-to-run variation; set-downs still fail (missed spot, stepped away, no stance).
- Three tier-to-tier runs were first stopped by the script's 20 min wall limit and were run again to the end with the same code.
- Fastest leg joint 10.8 rad/s against 8.9 walking (shelves).
- Not tried on the robot. The leg solution is computed in Python when the step starts; its time on the robot computer is not measured.

