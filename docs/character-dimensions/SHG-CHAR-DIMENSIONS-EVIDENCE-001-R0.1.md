# SHG-CHAR-DIMENSIONS-EVIDENCE-001 — Repository Asset Evidence Inventory

**Revision:** R0.1 — READ-ONLY REPOSITORY INSPECTION  
**Inspection date:** 12 December 2026  
**Repository:** `AHill026/The-Seven-Hellgates-Multi-AI-System-Production`  
**Inspected branch:** `docs/shg-gfx-001-r0.1-draft`  
**Status:** DOCUMENTARY FINDINGS ONLY — NO MODEL FILES OPENED OR MEASURED  
**Controlling target register:** SHG-CHAR-DIMENSIONS-001 R0.2 OWNER-APPROVED DESIGN TARGETS  
**Validation method:** GitHub repository directory and source-file inspection only  
**Budget:** $0  
**Gate status:** Gate 3 CLOSED — NOT AUTHORIZED · Gate 5 NOT GRANTED · Stage 1 OPEN

---

## 1. Executive finding

A read-only inspection of the repository's character-related source directories and public asset folders found:

- Procedural Three.js character construction code for Azrael, bosses, roaming enemies, and Gluttony creatures.
- A documented 72-bone Azrael skeleton specification.
- A GLB/GLTF loader implementation capable of loading an external model URL or a user-selected GLB file.
- Three PNG image files in `public/assets/aistudio/`.
- Decoder runtime files for Draco and Basis/KTX2.

**No actual character model file in GLB, GLTF, FBX, OBJ, or BLEND format was found in the inspected asset directories.** The PNG files are image assets, not measurable 3D models. The loader and decoder code are infrastructure, not model assets.

This is a scoped finding from the directories listed in §2, not a claim that every branch, archive, external storage location, or uninspected repository has been exhaustively searched.

**Result:** actual model measurement is BLOCKED for the inspected character assets. Existing procedural source code contains useful scale clues, but those clues are not equivalent to measured world-space bounding boxes.

## 2. Repository paths inspected

### 2.1 Public asset directories

- `public/assets/`
- `public/assets/aistudio/`
- `public/assets/audio/`
- `public/decoders/basis/`
- `public/decoders/draco/`

The `public/assets/aistudio/` directory contains:
- `9A990679-0710-4199-9589-E4BBC13C4939_8a6c30ca.png` — 3,798,130 bytes
- `IMG_9299_90d427f3.png` — 1,905,715 bytes
- `IMG_9340_cb3b8f56.png` — 2,622,624 bytes
- `IMG_9349_e487d18d.png` — 4,039,956 bytes
- TypeScript/JavaScript source files, including an Azrael model source copy and GLB loader source copy.

No GLB/GLTF/FBX/OBJ/BLEND model file appears in this inspected directory listing.

### 2.2 Character and game source directories

- `src/azrael/`
- `src/game/entities/`
- `src/game/entities/gilded-warden/`
- `src/game/ecosystem/entities/`
- `src/game/ecosystem/realms/`
- `src/game/arsenal/`
- `src/game/loaders/`
- `src/game/worlds/`
- `src/dev/`

### 2.3 Historical source directories inspected

- `.backups/phase2/`
- `.backups/phase3/`
- `.backups/phase4/`
- `.backups/phase5/`
- `.backups/phase6/`
- `.backups/phase7/`
- `.backups/stage1_pre/src/`
- `.backups/limbo_open_world/`

Historical backups were treated as documentary source only; no backup was restored or modified.

## 3. Source-file evidence and technical findings

The following hashes are Git blob SHAs returned by GitHub for the exact files on the inspected branch. They are identifiers for repository content, not SHA-256 file hashes.

| Source file | Git blob SHA | Finding | Measurement status |
|---|---|---|---|
| `src/azrael/SKELETON_SPEC.md` | `f9ef9298eb6fe5a6985681c7858dcefebdeaa88a` | Declares Y-up, right-handed, +Z forward, metres, and approximately 2.02 m heroic stature; specifies 72 bones | DOCUMENTED SCALE CLAIM — not full mesh bounds |
| `src/azrael/ProceduralAzraelRig.ts` | `7c90cf5bc90d32b89bbdf70257f82af10d2d92d0` | Builds a procedural skinned Azrael rig and geometry; skeleton landmarks reach approximately Y=1.88 m in the inspected spec, but full mesh extrema are not established by those landmarks | PROCEDURAL SOURCE — runtime bounds not measured |
| `src/game/entities/AzraelModel.ts` | `402b4cdb649729e0364289eaafdcf3398487849d` | Contains a separate procedural Azrael construction path and optional external GLB attachment support | PROCEDURAL SOURCE — runtime bounds not measured |
| `src/game/entities/BossModels.ts` | `8931295c048abef4b42ce256140d5dd8b806b074` | Builds named realm boss entities; applies a common group scale of 1.5 and delegates visual geometry to SovereignModelBuilders | SCALE MULTIPLIER FOUND — resulting bounds not measured |
| `src/game/entities/SovereignModelBuilders.ts` | `6438d834d4fa1fa969c42fe40ae6465fee9a32c6` | Builds boss visual rigs from procedural geometry; local offsets and component dimensions are distributed through builder functions | PROCEDURAL SOURCE — composite bounds not measured |
| `src/game/entities/EnemyModels.ts` | `0b0c902da337b1d7b108a7e48b52f19abd018a75` | Builds enemy archetypes from procedural primitives; examples include a 1.8 m club shaft and 2.1 m scythe pole | WEAPON COMPONENT DIMENSIONS FOUND — whole-character bounds not measured |
| `src/game/ecosystem/entities/AbaddonCreatures.ts` | `70b6dd9b724616402409106795cf1bea3ad254a8` | Contains procedural Gluttony creature builders; explicit group scale multipliers include 1.35, 1.75, and 2.35 on different classes | SCALE MULTIPLIERS FOUND — resulting bounds not measured |
| `src/game/loaders/GLBModelLoader.ts` | `3ec4716d18a7de4aaaed4071dfe74be42f5dee03` | Loads GLB/GLTF by URL, caches assets, clones rigs, and creates animation mixers; no default in-repository character model path is established by the loader itself | LOADER ONLY — not a model |
| `src/azrael/AzraelAssetLoader.ts` | inspected in repository | Supports procedural placeholder creation, external URL loading, and user-selected GLB file parsing | LOADER ONLY — no model file supplied |

## 4. High-priority discrepancy discovered: Azrael stature

The repository's current `src/azrael/SKELETON_SPEC.md` declares Azrael at approximately **2.02 m** heroic stature.

The owner-approved R0.2 design register selects **2.11 m** as the provisional Azrael design-height baseline. Historical material also records an approximately **1.8 m** reference.

These are three distinct values:

| Source | Value | Status |
|---|---:|---|
| Legacy archetype reference | ~1.80 m | Historical conflicting reference |
| Canonical skeleton specification | ~2.02 m | Existing documented source claim |
| Owner-approved dimension register R0.2 | 2.11 m | Provisional design target |

**Assessment:** do not silently change the skeleton spec or scale the rig. First establish the actual procedural mesh bounding box and determine whether 2.11 m is intended to supersede the 2.02 m spec, or whether the difference reflects permanent silhouette elements, model variant, or a source-document inconsistency.

The skeleton landmark at Y=1.88 m is not by itself the character's full height. It does not establish the highest mesh vertex, ground-contact minimum, cloak hem, hood/crown extent, or any non-deforming appendage bounds.

## 5. Boss model construction — scale warning

`src/game/entities/BossModels.ts` applies:

```ts
this.group.scale.set(1.5, 1.5, 1.5);
```

The same file describes a general 3.5–5 m boss scale band, while actual geometry is assembled in `SovereignModelBuilders.ts`.

A shared 1.5 multiplier does not prove each boss has the same final height. Each boss builder uses different local positions, mesh dimensions, animated appendages, and weapon geometry. Boss-specific final world-space bounds must be measured from the constructed scene graph in a controlled neutral pose.

## 6. Roaming enemy and ecosystem source observations

- `EnemyModels.ts` includes explicit component dimensions, such as a 1.8 m Hellbrute club shaft, a 2.1 m Shade scythe pole, and a 1.05 m Hellspawn cleaver blade.
- The source also contains separate archetype construction branches and articulated body groups. A torso origin or a weapon length is not a complete body bounding measurement.
- `AbaddonCreatures.ts` includes different class-level scale multipliers. A multiplier alone cannot be translated into final metres without measuring the unscaled source geometry and all parent transforms.
- These source observations can help reconcile the dimension register, but they do not validate the provisional overall dimensions.

## 7. Current evidence status

| Evidence category | Result |
|---|---|
| Character-specific GLB/GLTF model files in inspected public asset directories | NOT FOUND |
| FBX/OBJ/BLEND files in inspected public asset directories | NOT FOUND |
| PNG image references in AI Studio asset folder | FOUND — 4 files |
| Procedural Azrael model code | FOUND |
| Procedural boss model code | FOUND |
| Procedural enemy model code | FOUND |
| Procedural Gluttony creature code | FOUND |
| GLB/GLTF loader code | FOUND |
| Actual measured world-space bounds | NOT PERFORMED |
| Blender scale validation of 27 reported models | NOT PERFORMED |
| Runtime measurement / scene instantiation | NOT PERFORMED |
| Production asset changes | NONE |

## 8. Recommended next evidence intake

To proceed from source review to actual measurement, the project needs the original model assets or an approved, reproducible runtime measurement capture.

Preferred evidence package:
1. Canonical model files (GLB/GLTF, FBX, or BLEND) with filenames and variants.
2. A manifest mapping each file to its character/archetype/creature identity.
3. Exported scene-unit settings and transform metadata.
4. For models not exported yet, a reproducible Three.js runtime bounds report for the exact procedural constructor and neutral pose, generated in a separate review environment without editing project files.
5. Screenshots or reports showing measured bounding boxes and separate weapon/deployed envelopes.

For any supplied archive, first inventory its contents and hashes; do not extract into or overwrite the repository's protected working tree.

## 9. Governance

This inspection was read-only. It did not:
- execute Blender or modify any 3D model;
- run or deploy the game;
- change TypeScript source, assets, transforms, scale multipliers, or scene settings;
- modify the main branch or protected baselines;
- upload, delete, or overwrite any original asset;
- spend money or change permissions.

**Validation outcome:** no model dimensions certified.  
**Next state:** AWAITING CANONICAL MODEL FILES OR OWNER-AUTHORIZED RUNTIME BOUNDS EVIDENCE.  
**Gate 3:** CLOSED — NOT AUTHORIZED.  
**Gate 5:** NOT GRANTED.  
**Stage 1:** OPEN.  
**Budget:** $0.

---

**End of SHG-CHAR-DIMENSIONS-EVIDENCE-001 R0.1**
