# Multiblocks

This page documents the multiblock stack currently shipped in source:

- Runtime library: `ra_lib_multiblock`
- Implementations: `ra_multiblock`

## Base Tiers

`ra_multiblock:blocks/give_all` gives these base items:

- copper_base
- iron_base
- gold_base
- diamond_base
- netherite_base

Each base has a dedicated recipe in `data/ra_multiblock/recipe`.

## Lifecycle

1. Place a base block item.
2. Use Wrench interaction flow to trigger assembly checks.
3. Validation hooks run through `ra_lib_multiblock` and type-specific validators.
4. If valid, a multiblock marker is created and configured.
5. Tick dispatch processes the active multiblock each tick.
6. Structure failure or break event disassembles and cleans up.

## Implemented Structures

### Blast Forge

Location: `data/ra_multiblock/function/blast_forge`

Includes:

- directional validation and check dispatch
- process logic
- fuel consumption and heat behavior
- recipe matching (`smelting`, `recycling`)

### Upgrade Platform

Location: `data/ra_multiblock/function/upgrade_platform`

Includes:

- structure validate/check
- tick dispatch
- upgrade recipe execution (`tier_upgrades`)

### Drill (Rock Metallic)

Location: `data/ra_multiblock/function/drills/rock_metallic`

Includes directional and recipe scaffolding similar to blast forge style.

## Data and Direction Sources

Key assets:

- `storage ra:multiblock`
- `data/ra_multiblock/drill_dir.json`

Marker entities store typed data with properties, IO metadata, and status fields.

## Debug Checklist

1. Confirm base marker exists at the expected position.
2. Confirm only one active multiblock marker occupies the assembly center.
3. Verify validation functions return success before marker setup.
4. Inspect marker `data.type`, `data.facing`, and property fields.
5. If immediate disassembly occurs, inspect periodic structure check path.

---

← [Chunk Loader](Chunk-Loader) | [Block Reference](Block-Reference) →
