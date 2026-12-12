# SHG-CHAR-DIMENSIONS-VALIDATION-001 — Character-by-Character Dimensional Validation Register

**Revision:** R0.1 — VALIDATION PLAN / DOCUMENTARY ONLY  
**Prepared:** 12 December 2026  
**Project:** THE SEVEN HELLGATES  
**Authority:** Project Lead / Creative Director retains final approval  
**Branch:** `docs/shg-gfx-001-r0.1-draft`  
**Status:** VALIDATION NOT PERFORMED — NO MODEL MEASUREMENTS CLAIMED  
**Budget:** $0  
**Gate status:** Gate 3 CLOSED — NOT AUTHORIZED · Gate 5 NOT GRANTED · Stage 1 OPEN  
**Controlling design register:** SHG-CHAR-DIMENSIONS-001 R0.2 OWNER-APPROVED DESIGN TARGETS

---

## 1. Purpose

This register defines how each character or creature is to be checked against the provisional design targets in SHG-CHAR-DIMENSIONS-001 R0.2.

It is a validation plan and evidence ledger. It does not claim that any model has been opened, measured, inspected, rescaled, imported, exported, or modified. No source model files were available as part of this documentary action.

**Important distinction:** owner approval of a provisional design target is not proof that an existing model matches it, and is not final production/canon approval.

## 2. Validation rules

### 2.1 Measurement basis

- Record all design measurements in metres (m).
- Height: lowest ground-contact point to highest permanent body/armour/silhouette point; exclude separately held weapons and temporary effects.
- Width: maximum left-to-right body envelope in the approved neutral/combat-ready pose.
- Depth: maximum front-to-back body envelope in the same pose.
- Record deployed appendages, wings, tentacles, spine fans, cloaks, and combat extensions separately from the core envelope.
- Record weapon length and maximum blade/head width separately.
- Floating entities require body height and hover clearance as separate measurements.
- Record source scene units, object scale, applied transforms, origin, and export/import settings. Do not silently convert unknown code units.
- Design-scale convention: 1 Blender Unit = 1 metre when the scene is configured for metric authoring. Unreal Engine uses 1 Unreal Unit = 1 centimetre. Verify the transfer boundary with a known-size test object before validating imported assets.

### 2.2 Evidence required for each model

A validation entry cannot pass without all applicable evidence:

1. Exact repository path and asset filename.
2. Asset format and version/commit or file hash.
3. Model identity confirmation (character name, variant, and whether it is the canonical candidate).
4. Scene unit settings and transform state.
5. Measured height, width, and depth in the defined pose.
6. Weapon and deployed-envelope measurements where applicable.
7. Measurement method/tool and date.
8. Screenshots or exported measurement report showing the bounding dimensions.
9. Reviewer result: PASS, FAIL, BLOCKED, or NOT PRESENT.
10. Owner disposition for any variance or identity conflict.

A filename alone is not proof of identity. A screenshot without measurable scale or a reproducible report is insufficient for a PASS.

### 2.3 Suggested tolerance for review

Use **±2%** of the approved target for initial dimensional comparison, provided the measurement pose and bounding-box definition are consistent. This is a proposed QA tolerance, not an approved production acceptance threshold. The Project Owner must approve or revise it before any final acceptance decision. Do not use tolerance to conceal a silhouette, rig, collision, or gameplay problem.

## 3. Validation status definitions

| Status | Meaning |
|---|---|
| NOT STARTED | No source model or evidence has been checked. |
| BLOCKED | Cannot validate because the model, identity, unit convention, or required decision is missing. |
| EVIDENCE INCOMPLETE | Some information exists, but required measurement evidence is missing. |
| PASS — OWNER REVIEW REQUIRED | Evidence meets the technical comparison criteria; owner has not yet accepted it. |
| FAIL | Measured result falls outside the approved review tolerance or conflicts with the target/identity. |
| OWNER ACCEPTED | Owner has accepted the measured result for the stated scope. This still does not itself authorize production edits. |

No entry in this initial register is marked PASS or OWNER ACCEPTED.

## 4. Master validation matrix

All entries begin as NOT STARTED unless a blocking dependency is explicitly noted. Target values below are design targets from R0.2, not measurements.

### 4.1 Named characters

| ID | Character | Provisional target H × W × D (m) | Additional checks | Initial status |
|---|---|---|---|---|
| NC-01 | Azrael | 2.11 m height baseline; width/depth not established here | Confirm canonical model identity; resolve legacy ~1.8 m source reference; measure armour/wing envelope separately | BLOCKED — source conflict and exact model evidence required |
| NC-02 | The Hollow King | 4.5 × 1.45 × 0.95 | Confirm scythe vs Prison Seal Greatsword identity; weapon separately measured | BLOCKED — weapon canon conflict |
| NC-03 | Abaddon, The Maw of Endless Hunger | 5.0 × 2.8 × 2.6 core; deployed envelope up to 5.5 × 4.5 | Measure tentacles/ring-maw in defined poses; verify Monstrance shaft units | BLOCKED — source unit and rigged envelope evidence |
| NC-04 | Fleshbound Regalia | 3.5 × 2.4 × 1.8 | Confirm whether this is a distinct canonical character or derived Fleshbound Brute identity | BLOCKED — identity unconfirmed |
| NC-05 | The Gilded Tyrant | 4.2 × 2.7 × 2.5 | Measure Auric Crucible warhammer separately | NOT STARTED |
| NC-06 | Gilded Warden | 3.2 × 1.5 × 1.3 | Verify shield source code-unit conversion; measure halberd separately | BLOCKED — shield unit conversion |
| NC-07 | The Red Calamity | 4.7 × 3.2 × 2.1 | Greatsword ~3.8 m total; blade max width ~0.9 m | NOT STARTED — target owner-approved, model unmeasured |
| NC-08 | The Saint of Ash | 4.4 × 3.0 × 1.4 | Width includes spine-fan silhouette; censer assembly ~2.2 m reach; leg structure unresolved | BLOCKED — leg structure/model evidence |
| NC-09 | The Butcher of Ruin | 4.8 × 3.6 × 2.7 | Cleaver ~2.7 m total; blade max width ~1.5 m | NOT STARTED — target owner-approved, model unmeasured |
| NC-10 | The White-Eyed God | No body target approved | Confirm eyes-only vs fightable body; resolve relationship to Sovereign of Desire; retain source eye placement separately | BLOCKED — no body dimensions authorized |

### 4.2 Roaming-enemy archetypes

The ten targets below are owner-approved as provisional design targets. Measure the canonical base archetype before measuring scaled variants or named mini-boss instances.

| ID | Archetype | Provisional target H × W × D (m) | Additional checks | Initial status |
|---|---|---|---|---|
| EA-01 | Butcher / Bone Butcher | 2.15 × 1.35 × 0.95 | Cleaver separately: source record 1.3 m | NOT STARTED |
| EA-02 | Devourer / Flesh Devourer | 1.95 × 1.05 × 0.90 | Bone saw 1.2 m; chest maw ring 0.3 m | NOT STARTED |
| EA-03 | Hellbrute / Hellbrute Mauler | 2.35 × 1.65 × 1.25 | War-club shaft 1.8 m | NOT STARTED |
| EA-04 | Hellspawn / Hellspawn Fiend | 1.75 × 0.85 × 0.80 | Jagged cleaver 1.05 m | NOT STARTED |
| EA-05 | Heretic / Ashen Heretic | 2.05 × 0.90 × 0.80 | Censer staff 2.0 m; sphere diameter unknown | EVIDENCE INCOMPLETE — sphere size missing |
| EA-06 | Ravager / Blood Ravager | 1.95 × 1.15 × 0.95 | Measure both hand-axes; dimensions not established | EVIDENCE INCOMPLETE — weapon targets missing |
| EA-07 | Sentinel / Gilded Sentinel | 2.05 × 1.25 × 0.95 | Shield source 0.7 × 1.1 m and halberd shaft 2.0 m; verify unit basis | BLOCKED — source unit basis needs verification |
| EA-08 | Shade / Abyssal Shade | 2.10 × 1.10 × 0.70 body envelope | Hover clearance target 0.25 m; scythe pole 2.1 m | NOT STARTED |
| EA-09 | Sovereign Knight / Sovereign Void Knight | 1.90 × 0.90 × 0.75 | Compare scale relationship against 2.11 m Azrael baseline; greatsword blade 1.5 m | BLOCKED — source says same scale as Azrael; reconcile target |
| EA-10 | Stalker / Gilded Stalker | 1.35 m crouched × 0.90 × 1.30 | Also record upright reference height (provisional 1.80 m); dagger blades 0.55–0.60 m | NOT STARTED |

**Scaled variants:** the 15 named mini-bosses are recorded as scaled archetype instances. Validate each base archetype first, then separately record each mini-boss's source scale multiplier and resulting measured envelope. Do not change multipliers as part of validation.

### 4.3 Gluttony ecosystem creatures

These are supplementary ecosystem targets, not part of the ten roaming archetypes.

| ID | Creature | Provisional target H × W × L/D (m) | Additional checks | Initial status |
|---|---|---|---|---|
| GE-01 | Bone Beetle | 0.35 × 0.70 × 0.55 | Confirm orientation and ground-contact points | NOT STARTED |
| GE-02 | Carrion Leech | 0.25 × 0.35 × 1.20 | Measure length along body axis; record curled and extended poses if animated | NOT STARTED |
| GE-03 | Devouring Matriarch | 2.40 × 2.00 × 2.20 envelope | Source sphere base 1.1 m; distinguish base from full creature envelope | NOT STARTED |
| GE-04 | Flesh Crawler | 0.75 × 0.80 × 2.20 | Height/length source-reported; width is provisional | NOT STARTED |
| GE-05 | Fleshbound Brute (ecosystem) | 3.40 × 2.40 × 1.80 | Depth is provisional; keep separate from Fleshbound Regalia identity | NOT STARTED |
| GE-06 | Gut Reaver (ecosystem) | 2.50 × 1.40 × 1.20 | Width/depth provisional | NOT STARTED |
| GE-07 | Hungerborn | 1.65 × 0.90 × 1.20 | All three values provisional | NOT STARTED |
| GE-08 | Mawling | 1.10 × 0.90 × 0.85 | Width/depth provisional | NOT STARTED |

## 5. Required validation sequence

This is a future documentary QA sequence only. No execution is authorized by this register.

1. Locate the exact candidate model and record its repository path, revision, and hash.
2. Confirm the model's canonical identity and variant with the Project Owner.
3. Confirm scene units, object scale, applied transforms, origin, and axis convention.
4. Verify the Blender-to-Unreal scale boundary using a separate known-size test asset; do not use a production character as the test object.
5. Measure the character's height, width, and depth using the definitions in §2.
6. Measure weapons, deployed appendages, hover clearance, and other special envelopes separately.
7. Compare actual measurements with the R0.2 provisional targets and the proposed ±2% review tolerance.
8. Record discrepancies without modifying the model.
9. Submit evidence and a variance report for owner review.
10. Only after separate explicit authorization may any later work propose or perform asset changes. Validation itself never implies permission to edit.

## 6. Per-asset evidence record template

Copy this template for each model checked:

- Validation ID:
- Character / archetype / creature:
- Canonical identity confirmed by:
- Asset filename:
- Repository path:
- Branch / commit:
- File format:
- File size:
- SHA-256:
- Scene unit system:
- Unit scale:
- Object scale (X/Y/Z):
- Applied transforms (yes/no):
- Origin / axis convention:
- Measurement pose:
- Target height / width / depth (m):
- Measured height / width / depth (m):
- Difference (%) per dimension:
- Weapon measurements:
- Core envelope:
- Deployed envelope / hover clearance:
- Evidence screenshot/report paths:
- Measurement tool and version:
- Reviewer and date:
- Result (NOT STARTED / BLOCKED / EVIDENCE INCOMPLETE / PASS — OWNER REVIEW REQUIRED / FAIL):
- Variance notes:
- Owner disposition:

## 7. Known global blockers

- No model-level measurement evidence has been reviewed for this register.
- The source compilation reports 27 Blender models without completed scale validation; exact file-to-character mapping must be established.
- Azrael's legacy ~1.8 m reference conflicts with the owner-approved provisional 2.11 m baseline.
- White-Eyed God body/fightable status is unresolved.
- Fleshbound Regalia identity is unresolved.
- Hollow King scythe versus Prison Seal Greatsword conflict remains open.
- Existing code-unit measurements must not be converted without evidence of their coordinate system.
- Gilded Warden/Sentinel shield measurements require unit-basis verification.
- Triangle-budget and performance validation are outside this register's scope.

## 8. Approval and governance

This register records a proposed validation method and current known targets. It does not approve unreviewed dimensions, certify any model, close source issues, or authorize production work.

- Gate 3: CLOSED — NOT AUTHORIZED.
- Gate 5: NOT GRANTED.
- Stage 1: OPEN.
- Budget: $0.
- Main branch: must remain untouched.
- Protected baselines: must remain untouched.
- No Blender execution, model inspection requiring production tooling, code edits, asset edits, rescaling, integration, deployment, permissions changes, or spending is authorized by this document.

**Current validation result:** 0 assets measured in this register; 0 PASS; 0 OWNER ACCEPTED.

---

**End of SHG-CHAR-DIMENSIONS-VALIDATION-001 R0.1**
