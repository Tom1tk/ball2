# Ball2 — Progress Journal

Append-only build log. **Newest entry first.** This is the operational record of what has
actually happened on each ticket: the transition, what was verified, and any gotchas the
next worker needs. It complements — it does **not** replace:
- `BALL2_TASKS.md` — where each ticket *stands* (status).
- `BALL2_SPEC.md` section 10 Changelog — *design / decision* changes.

## How to log (mandatory for every ticket transition)
On every **start / done / handoff / block** of a ticket, prepend one entry to the Log below,
in the **same commit** as the work, with these fields:
- **heading:** `### YYYY-MM-DD - B2-XXX - <short title> - <STARTED|DONE|BLOCKED|HANDOFF>`
- **by:** agent name / Tom
- **did:** one or two lines
- **verify:** the exact harness summary (e.g. `Tests: 1 Passed: 1 Failed: 0`), or `n/a` for Lane C
- **commit:** SHA, or `uncommitted`
- **notes:** gotchas, follow-ups, what the next worker needs

Keep entries short. Also flip the ticket `status` in `BALL2_TASKS.md` in the same commit.
The seeded entries below are live examples of the format.

---

## Log
### 2026-12-11 - docs - sync spec/tasks/progress with main - DONE
- by: agent
- did: brought the docs in line with `main` at `160d675`. Spec §2 rewritten to the as-built state; §3.3 records the current lock-on defaults and the `int.MinValue` marker; §8 statuses all DONE, with the open gaps listed; §10 changelog entry. TASKS: do-now line, B2-011 follow-up log, checklist defaults, Lane C marked done. Entries below added for the June work that had none.
- verify: docs only; no code or tests changed.
- commit: (uncommitted)
- notes: no tickets are `READY`. Open human items: CI runner (B2-004) and the B2-008/B2-011 manual checklist sign-off.

### 2026-06-19 - B2-008/B2-011 - Lane C prefab wiring + polish - DONE
- by: Tom
- did: `CombatAdapter` + `LockOnAdapter` added and wired on `PlayerBall.prefab` / `EnemyBall.prefab`; `Test2.unity` scene + NavMesh set up (`cfea176`). Lock icon pushed toward the camera from the enemy's surface; `EnemyAI.aiEnabled` toggle (`73e4fd5`). Noisy debug logs commented out (`160d675`).
- verify: in-engine play testing; no automated checks.
- commit: cfea176, 73e4fd5, 160d675
- notes: the B2-008 and B2-011 manual checklists have not been formally signed off.

### 2026-06-18 - B2-011 - lock-on fixes from in-engine testing - DONE
- by: Tom (with agent)
- did: candidates via `FindObjectsByType<EnemyAI>` instead of a tag lookup, and `[System.Serializable]` on the configs (`b52a65a`); `LockOnInput.CandidateCount` fixes a ghost target at the origin (`4577da6`); unit-length tolerance ±0.01 (`dd4273c`); no-lock marker `-1` → `int.MinValue`, since scene objects have negative instance IDs (`65874f7`); defaults widened to Range/BreakRange 30, AcquisitionAngleDeg 45, DodgeToleranceDeg 90 (`4cfca82`, `946ccfa`); world-space `SpriteRenderer` icon replaces the `OnGUI` box (`390286e`).
- verify: affected EditMode tests updated to pass explicit configs (37 tests total; not re-run during the docs sync); lock-on checked by hand in play mode.
- commit: b52a65a … 390286e
- notes: the spec §3.3 and the B2-010 entry below give the original defaults; the current ones are listed in spec §3.3.

### 2026-06-17 - B2-008 - wire combat resolver to collisions - DONE
- by: agent (B2-008/B2-011)
- did: wrote `Assets/Scripts/Gameplay/CombatAdapter.cs` (collision-callback → `ContactInput` → `CombatResolver.Resolve` → `health.takeDmg(float)` + `rb.AddForce(impulse, Impulse)`; lower-`GetInstanceID()` dedup; wall = `MassB = +inf` via "no Rigidbody on other collider"). `HealthScript.takeDmg()` → `takeDmg(float damage)`. Removed legacy `BallMovement.OnCollisionEnter` body. Wall combo emerges naturally from sequential events.
- verify: batchmode compile exit 0; existing 23 EditMode tests still green (no Core/Gameplay test changes).
- commit: dc9aa6a
- notes: Lane C — Tom adds `CombatAdapter` to `PlayerBall.prefab` + `EnemyBall.prefab` and wires `Body`/`Health` fields. PR includes manual verification checklist (head-on crack both, boost-into-wall double-hit, glancing taps, knockback feel).

### 2026-06-17 - B2-011 - lock-on reticle + boost-toward-target - DONE
- by: agent (B2-008/B2-011)
- did: wrote `Assets/Scripts/Gameplay/LockOnAdapter.cs` (gathers enemies by tag → `LockOnInput` → `LockOnResolver.Resolve`; exposes `HasLock`/`TrackingPosition`; `OnGUI` hover icon from `IconShouldShow` + `IconTargetId`; commit-on-charge via `BoostChargeStarted` set from `BallMovement.boostPress`). Modified `BallMovement.boostRelease()`: if `lockOn.HasLock`, aim at `TrackingPosition`, else `cameraTransform.forward` (unchanged no-lock path).
- verify: batchmode compile exit 0; existing 23 EditMode tests still green.
- commit: dc9aa6a
- notes: Lane C — Tom adds `LockOnAdapter` to `PlayerBall.prefab`; wires `Aim Source` (camera transform) + `Aim Camera` (`Main Camera`). PR includes manual checklist (icon shows only on valid lock, short range, dodge breaks lock, no target-switch mid-charge, no-lock boost unchanged, soft tracking visible on strafing enemy).

### 2026-06-17 - B2-007 - momentum-differential combat resolver - DONE
- by: agent (B2-007)
- did: pure deterministic `CombatResolver.Resolve` (ball-ball + ball-wall) in `Assets/Scripts/Core/Combat/CombatResolver.cs`; 14 EditMode tests in `CombatResolverTests.cs` covering every acceptance criterion.
- verify: `./Tools/run-tests.sh EditMode` → `Tests: 15  Passed: 15  Failed: 0  Skipped: 0  (0.0829902s)` exit 0. Green first cycle.
- commit: e234db4
- notes: conventions are binding on callers — `Normal` points B→A, `RelativeVelocity = vA−vB`, closing speed `vn = -dot(Rel,Normal)`. Wall = `MassB = +inf` (NaN-guarded branch; symmetric `MassA=+inf` also handled). Damage ball-ball ∝ opponent's inverse-mass share of `vn`; equal-mass equal-speed is symmetric. Perfect hit = `vn ≥ PerfectHitMinSpeed` AND angle(Rel,−Normal) ≤ `PerfectHitMaxAngleDeg`. All tuning in `CombatConfig` (defaults are M2 placeholders). **B2-008 (wire to collisions) is now unblocked.**



### 2026-06-17 - B2-010 - lock-on resolver - DONE
- by: agent (B2-010)
- did: implemented `Assets/Scripts/Core/Combat/LockOnResolver.cs` (pure/deterministic `LockOnResolver.Resolve` + `LockOnConfig`); 22 EditMode tests in `Assets/Tests/EditMode/LockOnResolverTests.cs` covering all 6 acceptance criteria (no-lock/normal boost, acquisition+icon, soft tracking respects TrackingStrength, break on range/dodge, commit-on-charge, determinism).
- verify: `Tests: 23  Passed: 23  Failed: 0  Skipped: 0  (0.0786671s)` exit 0 (1 canary + 22 lock-on).
- commit: b693325
- notes: API surface — `LockOnCandidate`/`LockState`/`LockOnInput`/`LockOnResult` readonly structs + `LockOnConfig` (Q12 public fields). `LockState.None` = targetId -1. Acquisition = in Range + within AcquisitionAngleDeg of aim ray, best = smallest angle then nearest. Tracking = lerp by TrackingStrength (soft, no snap). Break = beyond BreakRange OR aim > DodgeToleranceDeg. Commit-on-charge = no target switch while BoostChargeStarted (break still drops lock; no re-acquire to a different enemy mid-charge). B2-011 (Lane B) renders the icon + applies the boost impulse — it reads `LockOnResult.IconTargetId`/`IconShouldShow` and `NewLock.TrackingPosition`. Did NOT touch the asmdef or B2-007's files.
### 2026-06-17 - B2-004 - CI on PRs (yml authoring) - DONE (human prereq pending)
- by: agent (B2-004)
- did: added `.github/workflows/ci.yml` — primary self-hosted `unity`-labelled job runs `./Tools/run-tests.sh EditMode`, uploads `test-results-EditMode.xml` as artifact (always, even on failure); commented-out `game-ci/unity-test-runner@v4` alternative included.
- verify: n/a — CI cannot be exercised without a registered runner. YAML parsed + structurally validated locally (triggers, runs-on `[self-hosted, unity]`, chmod, run-tests EditMode, UNITY_BIN set, `if: always()` upload, game-ci job fully commented).
- commit: 43da29b
- notes: **HUMAN PREREQUISITE (Lane C, Tom):** register a self-hosted runner labelled `unity` on a box with Unity 6000.4.10f1 + licence, OR uncomment the game-ci job and add `UNITY_LICENSE`/`UNITY_EMAIL`/`UNITY_PASSWORD` secrets. Until then PRs will show the check as pending/no-runner. `UNITY_BIN` is pinned in the workflow but matches the path `run-tests.sh` auto-detects.
### 2026-06-17 - B2-002 / B2-003 - headless harness + canary - DONE
- by: agent
- did: added `Tools/run-tests.sh`; `CoreInfo.cs` + `CanaryTests.cs`; canary proves the full compile to test to parse to exit path.
- verify: EditMode canary green — `Tests: 1 Passed: 1 Failed: 0`.
- commit: 2ac27b6
- notes: the harness is now the Lane A termination signal. **B2-007 (combat resolver) and B2-010 (lock-on) are unblocked.**

### 2026-06-17 - B2-001 - assembly split - DONE (merged PR #1)
- by: agent
- did: created `Ball2.Core` / `Ball2.Gameplay` / `Tests.EditMode` / `Tests.PlayMode` asmdefs; moved 9 MonoBehaviours + `Controls` into Gameplay; batchmode compiles clean.
- verify: batchmode compile returns 0.
- commit: 4590fa0
- notes: `Ball2.Core` is MonoBehaviour-free — keep it that way (review rule, not enforced by asmdef).

### 2026-06-17 - docs - v1.0 spec bundle landed - DONE
- by: Tom
- did: added `BALL2_SPEC.md`, `BALL2_TASKS.md`, `AGENTS.md` under `Assets/Docs`, and `Tools/run-tests.sh`.
- verify: n/a
- commit: bc6ba71
- notes: baseline for the loop protocol. (NB: the committed `BALL2_SPEC.md` lost its `/` `:` `*` characters on the way in — replace with the clean copy.)
