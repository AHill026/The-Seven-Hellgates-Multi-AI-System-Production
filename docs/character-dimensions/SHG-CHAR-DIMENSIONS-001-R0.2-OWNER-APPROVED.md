# SHG-CHAR-DIMENSIONS-001 — Character Dimension Proposal Register

**Revision:** R0.2 OWNER-APPROVED DESIGN TARGETS — DOCUMENTARY ONLY  
**Prepared:** 12 December 2026  
**Project:** THE SEVEN HELLGATES  
**Authority:** Project Lead / Creative Director retains final approval  
**Repository branch:** docs/shg-gfx-001-r0.1-draft  
**Status:** OWNER-APPROVED PROVISIONAL DESIGN TARGETS — NOT MEASURED / NOT CANONICAL / NOT APPROVED FOR PRODUCTION  
**Budget:** $0  
**Gate status:** Gate 3 CLOSED — NOT AUTHORIZED · Gate 5 NOT GRANTED · Stage 1 OPEN

---

## 1. Purpose and limits

This register proposes missing character dimensions so the Project Owner can review a complete, consistent scale proposal. It is based on the SHG-GFX-001 R0.1 Source Compilation and its recorded character specifications.

**Nothing in this register is an official or measured model dimension.** Existing source values are retained as source-reported proposals or code-recorded values. Newly supplied values are explicitly marked **NEW PROPOSAL**. The register does not resolve existing canon conflicts, establish a world-unit conversion, inspect or alter models, or authorize implementation.

No code, 3D asset, Blender file, model, texture, rig, animation, or production configuration is changed by this document.

## 2. Owner-approved measurement and scale convention (design documentation only)

For consistency, this register proposes the following convention:

- Canonical design-document dimensions: metres (m).
- Height: ground/contact plane to the highest part of the character's body, armour, crown, hood, or permanent silhouette. Excludes separately held weapons and temporary effects.
- Width: maximum left-to-right character envelope in the standard neutral/combat-ready pose. Weapon span is listed separately.
- Depth: maximum front-to-back character envelope in the same pose.
- Deployed envelope: separately records appendages or effects that expand substantially during combat.
- Floating characters: record body height and hover clearance separately.
- Weapons: record total length and maximum head/blade width where a new proposal is supplied.
- Blender authoring target, if/when Blender is used: Metric scene units, with 1 Blender unit representing 1 metre.
- Unreal Engine target, if/when Unreal is confirmed: 1 Unreal Unit (UU) represents 1 centimetre; therefore 1 metre of Blender-authored scale corresponds to 100 UU at a correctly configured import boundary.
- Do not assume Blender units and Unreal Units are numerically identical. Verify import/export scale with a measured test asset before applying conversions to production assets.
- Existing source dimensions in other "code units" remain unconverted until their coordinate system and conversion are verified.

The Project Owner has approved this as the documentation/design-scale convention. It does not establish that every existing project file uses these units, nor authorize changing scene settings, assets, code, or imports.

## 3. Named characters — realm bosses and named elite

| Character | Height | Width | Depth | Weapon / special envelope | Status |
|---|---:|---:|---:|---|---|
| The Hollow King | ~4.5 m | 1.45 m | 0.95 m | Prison Seal Greatsword: ~4.4 m total length; blade ~3.8 m | Height retained from source proposal; width/depth/weapon total NEW PROPOSAL |
| Abaddon, The Maw of Endless Hunger | ~5.0 m | 2.8 m core; up to 5.5 m deployed | 2.6 m core; up to 4.5 m deployed | Ring-maw and tentacles require separate rigged/deployed envelope; Monstrance: ~3.8-unit shaft is source-recorded in code units, not converted | Height retained from source proposal; envelope NEW PROPOSAL; source weapon unit unresolved |
| Fleshbound Regalia | ~3.5 m | 2.4 m | 1.8 m | Stone fists: ~0.9 m diameter each | Source-proposed dimensions; identity remains UNCONFIRMED |
| The Gilded Tyrant | ~4.2 m | 2.7 m | 2.5 m | Auric Crucible warhammer: ~3.6 m total length; head ~1.1 m wide | Height retained from source proposal; width/depth/weapon NEW PROPOSAL |
| Gilded Warden | ~3.2 m | 1.5 m | 1.3 m | Tower shield source value 0.7 × 1.1 code units; proposed metric target 0.8 × 1.2 m pending unit confirmation; halberd ~2.7 m total | Height retained from source proposal; other metric values NEW PROPOSAL; code-unit conflict remains |
| The Red Calamity | **~4.7 m** | **3.2 m** | **2.1 m** | Greatsword ~3.8 m total length; blade max width ~0.9 m | All dimensions NEW PROPOSAL |
| The Saint of Ash | **~4.4 m** | **3.0 m** including spine-fan silhouette | **1.4 m** | Censer chain/staff assembly ~2.2 m reach; censer sphere ~0.45 m diameter | All dimensions NEW PROPOSAL; leg structure remains unresolved |
| The Butcher of Ruin | **~4.8 m** | **3.6 m** | **2.7 m** | Cleaver ~2.7 m total length; blade max width ~1.5 m | All dimensions NEW PROPOSAL |
| The White-Eyed God | **NO BODY DIMENSIONS PROPOSED** | **NO BODY DIMENSIONS PROPOSED** | **NO BODY DIMENSIONS PROPOSED** | Existing eyes-only code placement is recorded as 5.6 units apart, height 6.0 units, staged 18 units back; eye scale recorded separately in source | Body/fightable status and identity relationship unresolved; retain eyes-only record, do not invent a body |

### 3.1 Named-character notes

1. The Red Calamity, Saint of Ash, and Butcher of Ruin values above are proposed to place their silhouettes within the source's established 3.5–5 m boss band. Their individual heights were previously NOT ESTABLISHED.
2. The White-Eyed God remains an eyes-only design in the source. No body size should be canonized until the Project Owner decides whether it has a fightable body and resolves its relationship to Sovereign of Desire.
3. Fleshbound Regalia remains a proposed identity derived from the Fleshbound Brute. Its dimensions must not be treated as approved until the identity itself is confirmed.
4. The Hollow King weapon proposal assumes the Prison Seal Greatsword direction. The app-model scythe conflict remains open; no model adoption/replacement decision is made here.
5. The Gilded Tyrant weapon proposal follows the Project Owner's recorded Crucible-warhammer direction, but the exact weapon dimensions are newly proposed.

## 4. Roaming-enemy archetypes — 10

The source package states that archetype heights are determined by code but does not quote numeric overall heights. The following are **NEW PROPOSALS**, not extracted code values.

| Archetype | Proposed height | Proposed width | Proposed depth | Existing weapon / dimension record |
|---|---:|---:|---:|---|
| Butcher (Bone Butcher) | **2.15 m** | **1.35 m** | **0.95 m** | Cleaver 1.3 m source-recorded |
| Devourer (Flesh Devourer) | **1.95 m** | **1.05 m** | **0.90 m** | Bone saw 1.2 m source-recorded; chest maw ring 0.3 m across |
| Hellbrute (Hellbrute Mauler) | **2.35 m** | **1.65 m** | **1.25 m** | War-club shaft 1.8 m source-recorded |
| Hellspawn (Hellspawn Fiend) | **1.75 m** | **0.85 m** | **0.80 m** | Jagged cleaver 1.05 m source-recorded |
| Heretic (Ashen Heretic) | **2.05 m** | **0.90 m** | **0.80 m** | Censer staff 2.0 m source-recorded; sphere diameter unresolved |
| Ravager (Blood Ravager) | **1.95 m** | **1.15 m** | **0.95 m** | Twin hand-axe dimensions not established |
| Sentinel (Gilded Sentinel) | **2.05 m** | **1.25 m** | **0.95 m** | Shield 0.7 × 1.1 m and halberd shaft 2.0 m source-recorded |
| Shade (Abyssal Shade) | **2.10 m body envelope** | **1.10 m** | **0.70 m** | Scythe pole 2.1 m source-recorded; hover clearance proposed at 0.25 m |
| Sovereign Knight (Sovereign Void Knight) | **1.90 m** | **0.90 m** | **0.75 m** | Greatsword blade 1.5 m source-recorded; "same scale as Azrael" remains tied to baseline conflict |
| Stalker (Gilded Stalker) | **1.35 m crouched** | **0.90 m** | **1.30 m** | Twin dagger blades 0.55–0.60 m source-recorded; 1.80 m upright reference height proposed for comparison only |

### 4.1 Archetype scale dependency

Azrael is described as approximately 1.8 m in the archetype specifications, while the production-status review records the live procedural Azrael at approximately 2.11 m. These conflict. The archetype proposals above are design targets only; they do not authorize rescaling existing code or models.

**Owner decision recorded:** 2.11 m is selected as the provisional Azrael design-height baseline for future design comparisons. The legacy ~1.8 m reference is retained in the source history as a conflicting prior value, not as the governing provisional target. This decision does not authorize changing the live procedural character, existing archetypes, code, or models. The ten archetype dimensions are approved as provisional design targets, subject to measured-model validation and any later owner revision.

The 15 named mini-bosses remain scaled archetype instances in code. Their existing scale multipliers should not be changed by this register.

## 5. Gluttony ecosystem creatures — supplementary scale proposals

These are ambient ecosystem creatures, not realm bosses or roaming-character archetypes. Existing source dimensions are retained where present; missing dimensions are newly proposed.

| Creature | Height | Width | Length / depth | Status |
|---|---:|---:|---:|---|
| Bone Beetle | **0.35 m** | **0.70 m** | **0.55 m** | All dimensions NEW PROPOSAL |
| Carrion Leech | **0.25 m** | **0.35 m** | **1.20 m** | All dimensions NEW PROPOSAL |
| Devouring Matriarch | **2.40 m** | **2.00 m** | **2.20 m** | Overall envelope NEW PROPOSAL; 1.1 m sphere base retained from source |
| Flesh Crawler | 0.75 m | **0.80 m** | 2.20 m | Height/length retained from source; width NEW PROPOSAL |
| Fleshbound Brute (ecosystem) | 3.40 m | 2.40 m | **1.80 m** | Height/width retained from source; depth NEW PROPOSAL |
| Gut Reaver (ecosystem) | 2.50 m | **1.40 m** | **1.20 m** | Height retained from source; width/depth NEW PROPOSAL |
| Hungerborn | **1.65 m** | **0.90 m** | **1.20 m** | All dimensions NEW PROPOSAL |
| Mawling | 1.10 m | **0.90 m** | **0.85 m** | Height retained from source; width/depth NEW PROPOSAL |

## 6. Items intentionally left unresolved

The following are not silently settled by this proposal:

- Actual measured Azrael model height and reconciliation against the legacy ~1.8 m source reference.
- Verification that Blender/Unreal import/export settings conform to the approved design-unit convention.
- Whether any provisional target should become a final canonical production dimension after model validation.
- Whether White-Eyed God has a body / is fightable and how it relates to Sovereign of Desire.
- Fleshbound Regalia's identity and role.
- Hollow King scythe versus Prison Seal Greatsword adoption.
- Exact dimensions of relics that have no 3D models.
- Exact dimensions of models that are unavailable as GLB/FBX/OBJ.
- Scale validation of all 27 Blender models.
- Width/depth and weapon proposals outside the specifically approved Red Calamity, Saint of Ash, and Butcher of Ruin design targets remain pending owner review.
- Triangle-budget ladder and performance validation; this document does not alter any triangle budget.

## 7. Owner approval record — 12 December 2026

The Project Owner approved the following recommendations in chat. Approval is limited to provisional design targets and documentation standards; it is not model measurement, final canonization, or production authorization.

| Decision | Owner response |
|---|---|
| Measurement convention (metre-based design dimensions, defined height/width/depth, deployed envelopes, separate weapon dimensions) | APPROVED for design documentation |
| Blender/Unreal scale convention (Blender metric authoring at 1 BU = 1 m; Unreal at 1 UU = 1 cm, with verified 100:1 boundary) | APPROVED as conditional technical standard; engine/import settings still require verification |
| Azrael governing provisional design height | 2.11 m APPROVED as provisional design baseline; legacy ~1.8 m source conflict retained in history |
| Red Calamity proposed dimensions | APPROVED as provisional design targets: 4.7 m H × 3.2 m W × 2.1 m D |
| Saint of Ash proposed dimensions | APPROVED as provisional design targets: 4.4 m H × 3.0 m W (including spine-fan silhouette) × 1.4 m D |
| Butcher of Ruin proposed dimensions | APPROVED as provisional design targets: 4.8 m H × 3.6 m W × 2.7 m D |
| Ten roaming-enemy archetype dimensions in §4 | APPROVED as provisional design targets |
| Other named-character proposals in §3 not listed above | PENDING separate owner review |
| Gluttony ecosystem supplementary proposals in §5 | PENDING separate owner review |
| White-Eyed God body dimensions / fightable status | UNRESOLVED — no body dimensions approved |
| Production application, model/code edits, Blender execution, asset rescaling, deployment | NOT REQUESTED / NOT AUTHORIZED |

**Approval status:** PARTIALLY APPROVED — PROVISIONAL DESIGN TARGETS ONLY.  
**Measured-model status:** NOT VERIFIED.  
**Production status:** NOT AUTHORIZED.  
**Gate 3:** CLOSED.  
**Gate 5:** NOT GRANTED.

## 8. Source basis

Primary source: SHG-GFX-001 Source Compilation R0.1 Draft.md, especially §§1–3, §§6–8. This proposal preserves its source-recorded values and open issues. New values are design proposals authored for Project Owner review; they are not represented as sourced measurements, code facts, or measured model dimensions.

---
**End of SHG-CHAR-DIMENSIONS-001 R0.2 OWNER-APPROVED DESIGN TARGETS**
