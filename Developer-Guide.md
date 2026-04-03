# Developer Guide

This guide documents the Redstone Additions runtime architecture used in `v4.0.0`.

It focuses on how the datapack works and how to extend it safely. Copy-paste implementation examples are intentionally split into a dedicated page in the next documentation pass.

## Entry Points

Core entrypoints are in namespace `ra`:

- `ra:load`
- `ra:tick`
- `ra:give_all_items`
- `ra:uninstall`

`minecraft:load` points to `ra:load`.

## Module Layout

| Namespace | Purpose |
|---|---|
| `ra` | Core orchestration, placement dispatch, tools |
| `ra_lib` | Shared utility functions |
| `ra_lib_multiblock` | Shared multiblock lifecycle |
| `ra_interactive` | Machine blocks |
| `ra_gates` | Logic/timing blocks |
| `ra_sensors` | Entity and tag sensors |
| `ra_wireless` | Channel-based wireless signaling |
| `ra_chunk_loader` | Force-load block |
| `ra_multiblock` | Base tiers and assembled multiblocks |
| `ra_advancements` | Advancement hooks |
| `ra_example` | Example namespace for experimentation |

## Placement Lifecycle

Custom block items are bat spawn eggs with tags such as:

- `ra.spawned`
- `ra.place.<block_id>`

Lifecycle:

1. `ra:placement/detect_bats` detects newly spawned tagged bats.
2. `ra:placement/process_bat` runs placement handlers from `ra:placement_handlers`.
3. Block handler calls `ra_lib:placement/place`.
4. A real block is placed plus an invisible marker entity holding runtime state.

## Marker State Model

Marker data follows this convention:

- `data.properties.*`: configurable values (CDH editable)
- `data.data.*`: runtime working state
- `data.status.*`: user-facing status values (Goggles)

Common tags:

- `ra.custom_block`
- `ra.custom_block.<id>`
- `ra.broken`
- `ra.new`
- `ra.checkRed` (where gate-style signal checks are needed)

## Tooling Internals

### Wrench

- Item from `ra:tools/wrench/give`
- Used for gate mode cycling and multiblock interactions.

### Creative Data Handler (CDH)

- Item from `ra:tools/creative_data_handler/give`
- Captures target marker UUID in `storage ra:cdh`.
- Works through `ra:tools/creative_data_handler/found_block` and menu functions.

### Goggles

- Item from `ra:tools/goggles/give`
- Tick hook in main loop: `ra:tools/goggles/tick`.
- Renders block and multiblock status overlays.

## Signal and Scoreboard Model

Common scoreboards used by modules:

- `ra.cooldown`
- `ra.facing`
- `ra.power`
- `ra.power.north|south|east|west|up|down`
- `ra.act_red`
- `ra.inac_red`
- `ra.pulse_timer`
- `ra.temp`

Note: modules are mixed between `ra_lib:redstone/detect` and `ra_gates:check_signals` depending on block design.

## Multiblock Architecture

Multiblock flow is split between two namespaces:

- `ra_lib_multiblock`: generic assembly, marker setup, validation, disassembly
- `ra_multiblock`: concrete structures (blast forge, upgrade platform, drills, base blocks)

Base tier blocks currently shipped in `ra_multiblock`:

- copper_base
- iron_base
- gold_base
- diamond_base
- netherite_base

Key data sources:

- `storage ra:multiblock`
- `ra_multiblock/drill_dir.json`

## Namespace Extension Checklist

When adding a new block family namespace:

1. Create `load.mcfunction` and `tick.mcfunction`.
2. Add block folder(s) under `function/blocks/<name>/`.
3. Add placement handler entries to `ra:placement_handlers`.
4. Add item give hooks in namespace and core give-all where relevant.
5. Add recipe and advancement entries.
6. Add CDH and Goggles support for new properties and status.

Use `GUIDELINES.md` in repo root as the canonical checklist.

## Validation and Debugging

Recommended checks after changes:

1. `/reload` and inspect log for missing function references.
2. Place each new block once and verify marker tags.
3. Break each placed block and verify no orphan marker remains.
4. Confirm recipe outputs include correct custom data and placement tags.
5. Test CDH edit path and Goggles status rendering.

Useful debug selectors:

- `@e[tag=ra.custom_block,distance=..10]`
- `@e[tag=ra.multiblock,distance=..20]`
- `@a[tag=ra.debug]`

## Common Pitfalls

- Inconsistent block ID between give item, placement tag, and on-break drop.
- Missing `handle_placement` registration in `ra:placement_handlers`.
- Forgetting break cleanup, resulting in orphan marker entities.
- Assuming numeric wireless channels; current runtime is string-channel based.
- Forgetting compatibility migration for renamed property keys.

---

Related pages:

- [Block Reference](Block-Reference)
- [Recipe Reference](Recipe-Reference)
- [Multiblocks](Multiblocks)
- [Extension Examples](Extension-Examples)
