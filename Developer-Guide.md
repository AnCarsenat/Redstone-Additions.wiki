# Developer Guide

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/banners/banner.png" alt="Developer Guide" width="700">

> This guide explains how to create your own custom blocks for Redstone Additions V3 using the `ra_lib` library system. Whether you want to add new machines, sensors, or entirely new block types — this is your reference.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [The Bat Placement System](#the-bat-placement-system)
3. [Creating a Custom Block (Step by Step)](#creating-a-custom-block)
4. [Library Reference (ra_lib)](#library-reference)
5. [Scoreboards & Tags Reference](#scoreboards--tags-reference)
6. [Storage Reference](#storage-reference)
7. [Common Patterns](#common-patterns)
8. [Critical Rules & Bug Prevention](#critical-rules--bug-prevention)
9. [Full Example: Custom Block](#full-example-custom-laser)
10. [Multiblock Deep Dive](#multiblock-deep-dive)

---

## Architecture Overview

Redstone Additions is built on a **modular namespace system**:

```mermaid
graph TD
    MC["Minecraft<br/>tags/function/load.json"] --> RA["ra (core)<br/>placement, tools, crafting"]
    RA --> LIB["ra_lib<br/>shared library"]
    RA --> ADV["ra_advancements<br/>advancement trees"]
    RA --> G["ra_gates"]
    RA --> I["ra_interactive"]
    RA --> S["ra_sensors"]
    RA --> W["ra_wireless"]
    G -.->|uses| LIB
    I -.->|uses| LIB
    S -.->|uses| LIB
    W -.->|uses| LIB
```

**Key Concepts:**
- Each addon is a **separate namespace** (e.g., `ra_gates`, `ra_interactive`)
- All addons hook into the core via **function tags** (`#ra:register_placement`, `#ra:tick_blocks`)
- The **ra_lib** namespace provides shared utilities (orientation, placement, redstone detection, inventory)
- **Zero coupling** between addon implementations — blocks are fully independent

---

## The Bat Placement System

Custom blocks use **bat spawn eggs** as their item representation:

```mermaid
flowchart LR
    A["Player places<br/>bat spawn egg"] --> B["System detects bat<br/>with tags"]
    B --> C["Physical block placed<br/>+ armor stand marker"]
    C --> D["Every tick:<br/>marker runs block logic"]
    D --> E{"Block broken?"}
    E -- No --> D
    E -- Yes --> F["Drop custom item<br/>& kill marker"]
```

**Detailed flow:**

1. Player uses a bat spawn egg that has custom `entity_data` with tags like `ra.spawned` and `ra.place.<block_type>`
2. The bat entity spawns at the target position
3. Every tick, `ra:placement/detect_bats` detects bats with `ra.spawned` tag
4. `ra:placement/process_bat` routes the bat to the correct placement handler via `#ra:register_placement` function tag
5. The placement handler calls `ra_lib:placement/place` which:
   - Calculates facing from the nearest player's rotation
   - Places the physical block (dispenser, dropper, etc.)
   - Summons an invisible armor stand marker
   - Sets appropriate tags and scores
6. The bat is killed
7. The armor stand now acts as the block's "brain," ticked every game tick

### Why Bats?

- Bat spawn eggs show up in the **recipe book** → survival crafting works
- Bats are small, don't cause damage, and can be immediately killed
- Spawn eggs are stackable and tradeable
- The `entity_data` component allows custom tags on the spawned entity

---

## Creating a Custom Block

### File Structure

Create these files in your namespace:

```
your_namespace/
├── function/
│   ├── load.mcfunction               # Register block + load message
│   ├── tick.mcfunction                # Tick all your blocks
│   ├── blocks/
│   │   └── your_block/
│   │       ├── handle_placement.mcfunction  # Placement handler
│   │       ├── tick.mcfunction              # Per-tick logic
│   │       ├── on_break.mcfunction          # Break/cleanup handler
│   │       ├── give.mcfunction              # Give item command
│   │       └── process.mcfunction           # (optional) Main logic
│   └── items/
│       └── give_all.mcfunction        # Give all items
├── recipe/
│   └── your_block.json                # Crafting recipe
└── tags/
    └── function/
        ├── ra_register_placement.json # Hook into placement system
        └── ra_tick_blocks.json        # Hook into tick system
```

### Step 1: Create the Give Function

This function gives the player the custom block item.

**`your_ns/function/blocks/your_block/give.mcfunction`**
```mcfunction
give @s bat_spawn_egg[\
  item_model="minecraft:dispenser",\
  item_name='{"text":"My Custom Block","color":"gold","italic":false}',\
  lore=['{"text":"Description here","color":"gray","italic":false}'],\
  custom_data={your_ns:{your_block:1b}},\
  entity_data={\
    id:"minecraft:bat",\
    Tags:["ra.spawned","ra.place.your_block"],\
    Silent:1b,\
    NoAI:1b,\
    Invulnerable:1b\
  }\
]
```

**Key fields:**
| Field | Purpose |
|-------|---------|
| `item_model` | Controls visual appearance (any vanilla block/item) |
| `item_name` | Display name with formatting |
| `custom_data` | Your namespace data for identification |
| `entity_data.Tags` | Must include `ra.spawned` and `ra.place.<your_tag>` |

### Step 2: Create the Placement Handler

This function is called when a bat with your tag is detected.

**`your_ns/function/blocks/your_block/handle_placement.mcfunction`**
```mcfunction
# Context: as bat, at bat position

# Only process bats that carry our block
execute unless entity @s[tag=ra.place.your_block] run return 0

# Place the block using the library
function ra_lib:placement/place {block_id:"minecraft:dispenser",block_tag:"your_block",dir_type:2}

# return 1 tells the system this bat was handled
return 1
```

**`dir_type` values:**
| Value | Facing | Use Case |
|-------|--------|----------|
| `0` | No facing | Static blocks (cauldrons, etc.) |
| `1` | Horizontal only (N/S/E/W) | Conveyors, horizontal machines |
| `2` | Full 6-directional (N/S/E/W/Up/Down) | Block breakers, dispensers |

### Step 3: Register Placement Handler

Create the function tag to hook into the placement system.

**`your_ns/tags/function/ra_register_placement.json`**
```json
{
  "values": [
    "your_ns:blocks/your_block/handle_placement"
  ]
}
```

> **Important:** This file must be at `data/your_ns/tags/function/ra_register_placement.json` — the tag name `ra_register_placement` must match exactly.

### Step 4: Create the Tick Function

This runs every game tick for all instances of your block.

**`your_ns/function/blocks/your_block/tick.mcfunction`**
```mcfunction
# ====== BREAK DETECTION ======
# Check if the physical block was broken (now air)
execute as @e[tag=ra.custom_block.your_block] at @s if block ~ ~ ~ #minecraft:air run tag @s add ra.broken
execute as @e[tag=ra.broken,tag=ra.custom_block.your_block] at @s run function your_ns:blocks/your_block/on_break

# ====== COOLDOWN ======
execute as @e[tag=ra.custom_block.your_block,scores={ra.cooldown=1..}] run scoreboard players remove @s ra.cooldown 1

# ====== REDSTONE DETECTION (optional) ======
execute as @e[tag=ra.custom_block.your_block] at @s run function ra_lib:redstone/detect

# ====== MAIN LOGIC ======
execute as @e[tag=ra.custom_block.your_block,tag=ra.powered] at @s run function your_ns:blocks/your_block/process
```

### Step 5: Create the Break Handler

Handles cleanup when the block is broken.

**`your_ns/function/blocks/your_block/on_break.mcfunction`**
```mcfunction
# Context: as armor stand, at block position

# ⚠️ CRITICAL: Kill vanilla drop FIRST (before killing armor stand!)
kill @e[type=item,nbt={Item:{id:"minecraft:dispenser"}},distance=..2,limit=1,sort=nearest]

# Drop custom item
summon item ~ ~ ~ {Item:{id:"minecraft:bat_spawn_egg",count:1,components:{\
  "minecraft:item_model":"minecraft:dispenser",\
  "minecraft:item_name":'{"text":"My Custom Block","color":"gold","italic":false}',\
  "minecraft:custom_data":{your_ns:{your_block:1b}},\
  "minecraft:entity_data":{\
    id:"minecraft:bat",\
    Tags:["ra.spawned","ra.place.your_block"],\
    Silent:1b,\
    NoAI:1b,\
    Invulnerable:1b\
  }\
}}}

# Effects
playsound minecraft:block.stone.break block @a[distance=..16] ~ ~ ~ 1 1
particle minecraft:cloud ~ ~ ~ 0.2 0.2 0.2 0.02 5

# ⚠️ Kill armor stand LAST
kill @s
```

### Step 6: Register the Tick Function

**`your_ns/tags/function/ra_tick_blocks.json`**
```json
{
  "values": [
    "your_ns:tick"
  ]
}
```

And in your main tick:

**`your_ns/function/tick.mcfunction`**
```mcfunction
function your_ns:blocks/your_block/tick
```

### Step 7: Create a Crafting Recipe (Optional)

**`your_ns/recipe/your_block.json`**
```json
{
  "type": "minecraft:crafting_shaped",
  "category": "redstone",
  "pattern": ["CCC", "CDR", "CCC"],
  "key": {
    "C": "minecraft:cobblestone",
    "D": "minecraft:dispenser",
    "R": "minecraft:redstone"
  },
  "result": {
    "id": "minecraft:bat_spawn_egg",
    "count": 1,
    "components": {
      "minecraft:item_model": "minecraft:dispenser",
      "minecraft:item_name": "My Custom Block",
      "minecraft:custom_data": { "your_ns": { "your_block": true } },
      "minecraft:entity_data": {
        "id": "minecraft:bat",
        "Tags": ["ra.spawned", "ra.place.your_block"],
        "Silent": true, "NoAI": true, "Invulnerable": true
      }
    }
  },
  "show_notification": true
}
```

---

## Library Reference

### `ra_lib:orientation/get_facing`

Calculates block facing from the nearest player's rotation.

**Macro Parameters:** `{dir_type: N}`

| `dir_type` | Result |
|------------|--------|
| `0` | No facing (score = 0) |
| `1` | Horizontal only: 2=North, 3=South, 4=West, 5=East |
| `2` | Full 6-way: 0=Down, 1=Up, 2=North, 3=South, 4=West, 5=East |

**Output:**
- Score `@s ra.facing` — numeric facing value (0–5)
- Storage `ra:temp Rotation` — armor stand rotation array `[Yaw, Pitch]`

**Facing Table:**

| Value | Direction | Rotation |
|-------|-----------|----------|
| 0 | Down | `[0f, 90f]` |
| 1 | Up | `[0f, -90f]` |
| 2 | North | `[180f, 0f]` |
| 3 | South | `[0f, 0f]` |
| 4 | West | `[90f, 0f]` |
| 5 | East | `[-90f, 0f]` |

---

### `ra_lib:placement/place`

Places a custom block with an invisible armor stand marker.

**Macro Parameters:** `{block_id: "...", block_tag: "...", dir_type: N}`

| Parameter | Description |
|-----------|-------------|
| `block_id` | Minecraft block ID to place (e.g., `"minecraft:dispenser"`) |
| `block_tag` | Tag suffix → armor stand gets `ra.custom_block.<block_tag>` |
| `dir_type` | Facing mode (0/1/2 — see above) |

**Creates:**
- Physical Minecraft block with correct facing
- Invisible, invulnerable armor stand with tags:
  - `ra.custom_block`
  - `ra.custom_block.<block_tag>`
  - `ra.new` (temporary, for one tick)
- Score `@s ra.facing` on the armor stand
- Kills the bat entity

---

### `ra_lib:redstone/detect`

Detects redstone power from all 6 directions around the current position.

**Context:** Must run `as <armor_stand> at @s`

**Output Scores:**
| Score | Description |
|-------|-------------|
| `ra.power` | Maximum power level (0–15) |
| `ra.power.north` | Power from north |
| `ra.power.south` | Power from south |
| `ra.power.east` | Power from east |
| `ra.power.west` | Power from west |
| `ra.power.up` | Power from above |
| `ra.power.down` | Power from below |

**Output Tags:**
| Tag | Condition |
|-----|-----------|
| `ra.powered` | Any power > 0 |
| `ra.powered.strong` | Power level = 15 |
| `ra.powered.north/south/east/west/up/down` | Powered from specific direction |

---

### `ra_lib:inventory/insert`

Inserts an item into the container at the armor stand's position.

**Storage Input:** `ra:inventory {id: "...", count: N}`

---

### `ra_lib:inventory/remove`

Removes an item from the container at the armor stand's position.

---

### `ra_lib:inventory/clear`

Clears all items from the container at the armor stand's position.

---

## Scoreboards & Tags Reference

### Scoreboards

| Scoreboard | Purpose | Set By |
|------------|---------|--------|
| `ra.temp` | Temporary calculations | Various |
| `ra.facing` | Block facing direction (0–5) | `ra_lib:orientation/get_facing` |
| `ra.cooldown` | Block cooldown timer | Your tick function |
| `ra.power` | Max redstone power level | `ra_lib:redstone/detect` |
| `ra.power.north` | North-side power | `ra_lib:redstone/detect` |
| `ra.power.south` | South-side power | `ra_lib:redstone/detect` |
| `ra.power.east` | East-side power | `ra_lib:redstone/detect` |
| `ra.power.west` | West-side power | `ra_lib:redstone/detect` |
| `ra.power.up` | Top-side power | `ra_lib:redstone/detect` |
| `ra.power.down` | Bottom-side power | `ra_lib:redstone/detect` |
| `ra.act_red` | Active redstone input count | `ra_gates:check_signals` |
| `ra.inac_red` | Inactive redstone input count | `ra_gates:check_signals` |
| `ra.inv.slot` | Inventory slot index | `ra_lib:inventory/*` |
| `ra.inv.count` | Inventory item count | `ra_lib:inventory/*` |
| `ra.channel` | Wireless channel | Wireless addon |
| `ra.pulse_timer` | Wireless pulse countdown | Wireless addon |

### Entity Tags

| Tag | Purpose |
|-----|---------|
| `ra.custom_block` | All custom block armor stands |
| `ra.custom_block.<type>` | Specific block type (e.g., `ra.custom_block.block_breaker`) |
| `ra.spawned` | Bat spawned by custom item |
| `ra.place.<type>` | Bat carrying specific block type |
| `ra.placer` | Player who placed the block |
| `ra.broken` | Armor stand whose block was destroyed |
| `ra.powered` | Has any redstone power |
| `ra.powered.strong` | Power level is 15 |
| `ra.powered.<direction>` | Powered from specific direction |
| `ra.new` | Newly spawned marker (removed after 1 tick) |
| `ra.out_success` | Gate output is TRUE |
| `ra.checkRed` | Has gate-style redstone checking enabled |

---

## Storage Reference

| Storage Path | Purpose |
|-------------|---------|
| `ra:temp` | Temporary data (Rotation, facing calcs) |
| `ra:inventory` | Inventory operation data |
| `ra:cdh` | Creative Data Handler data |
| `ra:block` | Block definition during placement |

### Block Definition (during placement)

```mcfunction
data modify storage ra:block set value {
  block_tag: "your_block",       # → tag: ra.custom_block.your_block
  block_id: "minecraft:dispenser", # physical block to place
  dir_type: 2                      # 0=none, 1=horizontal, 2=full
}
```

---

## Common Patterns

### Pattern 1: Redstone-Powered Block

```mcfunction
# tick.mcfunction
# Break detection
execute as @e[tag=ra.custom_block.my_block] at @s if block ~ ~ ~ #minecraft:air run tag @s add ra.broken
execute as @e[tag=ra.broken,tag=ra.custom_block.my_block] at @s run function my_ns:blocks/my_block/on_break

# Detect redstone
execute as @e[tag=ra.custom_block.my_block] at @s run function ra_lib:redstone/detect

# Run logic only when powered
execute as @e[tag=ra.custom_block.my_block,tag=ra.powered] at @s run function my_ns:blocks/my_block/process
```

### Pattern 2: Cooldown-Based Block

```mcfunction
# tick.mcfunction
# Decrease cooldown
execute as @e[tag=ra.custom_block.my_block,scores={ra.cooldown=1..}] run scoreboard players remove @s ra.cooldown 1

# Only act when powered AND cooldown is 0
execute as @e[tag=ra.custom_block.my_block,tag=ra.powered,scores={ra.cooldown=0}] at @s run function my_ns:blocks/my_block/process

# process.mcfunction
# Set cooldown after action
scoreboard players set @s ra.cooldown 20
# ... your logic ...
```

### Pattern 3: Directional Action

Two methods for acting in the block's facing direction:

**Method A — Armor Stand Rotation (Recommended):**
```mcfunction
# Uses the armor stand's rotation to determine "forward"
execute positioned ^ ^ ^1 run setblock ~ ~ ~ stone

# Works because the armor stand is rotated to match block facing
```

**Method B — Score-Based:**
```mcfunction
# Uses ra.facing score for explicit direction checks
execute if score @s ra.facing matches 0 positioned ~ ~-1 ~ run setblock ~ ~ ~ stone  # Down
execute if score @s ra.facing matches 1 positioned ~ ~1 ~  run setblock ~ ~ ~ stone  # Up
execute if score @s ra.facing matches 2 positioned ~ ~ ~-1 run setblock ~ ~ ~ stone  # North
execute if score @s ra.facing matches 3 positioned ~ ~ ~1  run setblock ~ ~ ~ stone  # South
execute if score @s ra.facing matches 4 positioned ~-1 ~ ~ run setblock ~ ~ ~ stone  # West
execute if score @s ra.facing matches 5 positioned ~1 ~ ~  run setblock ~ ~ ~ stone  # East
```

### Pattern 4: Dispenser Trigger Detection

For blocks based on dispensers, detect the `triggered` block state:

```mcfunction
execute as @e[tag=ra.custom_block.my_block] at @s if block ~ ~ ~ dispenser[triggered=true] run function my_ns:blocks/my_block/process
```

---

## Critical Rules & Bug Prevention

### ⚠️ Rule 1: Kill Vanilla Drops Before Armor Stand

When handling block breaks, you **MUST** kill the vanilla block drop **before** killing the armor stand. Failure to do so causes **item duplication** in survival.

```mcfunction
# ❌ WRONG — causes duplication!
kill @s
kill @e[type=item,nbt={Item:{id:"minecraft:dispenser"}},distance=..2,limit=1,sort=nearest]

# ✅ CORRECT — kill drop first
kill @e[type=item,nbt={Item:{id:"minecraft:dispenser"}},distance=..2,limit=1,sort=nearest]
kill @s
```

### ⚠️ Rule 2: Match Item Data Exactly

The item data in `give.mcfunction`, `on_break.mcfunction`, and `recipe.json` **must all match**. If the entity_data tags differ between these files, the block won't be detected correctly.

### ⚠️ Rule 3: Always Include Break Detection

Every tick function **must** check if the physical block still exists:

```mcfunction
execute as @e[tag=ra.custom_block.my_block] at @s if block ~ ~ ~ #minecraft:air run tag @s add ra.broken
```

Without this, orphaned armor stands will accumulate and degrade performance.

### ⚠️ Rule 4: Use Targeted Selectors

Always use the most specific selector possible:

```mcfunction
# ❌ Slow — checks all entities
execute as @e[tag=ra.custom_block] run ...

# ✅ Fast — checks only your block type
execute as @e[tag=ra.custom_block.my_block] run ...
```

---

## Full Example: Custom Laser

Here's a complete example of a block that fires a beam when powered.

### File Structure

```
my_addon/
├── function/
│   ├── load.mcfunction
│   ├── tick.mcfunction
│   └── blocks/
│       └── laser/
│           ├── give.mcfunction
│           ├── handle_placement.mcfunction
│           ├── tick.mcfunction
│           ├── on_break.mcfunction
│           └── fire.mcfunction
├── recipe/
│   └── laser.json
└── tags/
    └── function/
        └── ra_register_placement.json
```

### `load.mcfunction`
```mcfunction
tellraw @a [{"text":"[","color":"dark_gray"},{"text":"RA","color":"gold","bold":true},{"text":"] ","color":"dark_gray"},{"text":"Laser addon loaded!","color":"aqua"}]
```

### `blocks/laser/give.mcfunction`
```mcfunction
give @s bat_spawn_egg[\
  item_model="minecraft:end_rod",\
  item_name='{"text":"Laser","color":"red","italic":false}',\
  lore=['{"text":"Fires a beam when powered","color":"gray","italic":false}'],\
  custom_data={my_addon:{laser:1b}},\
  entity_data={\
    id:"minecraft:bat",\
    Tags:["ra.spawned","ra.place.laser"],\
    Silent:1b,NoAI:1b,Invulnerable:1b\
  }\
]
```

### `blocks/laser/handle_placement.mcfunction`
```mcfunction
execute unless entity @s[tag=ra.place.laser] run return 0
function ra_lib:placement/place {block_id:"minecraft:end_rod",block_tag:"laser",dir_type:2}
return 1
```

### `blocks/laser/tick.mcfunction`
```mcfunction
# Break detection
execute as @e[tag=ra.custom_block.laser] at @s if block ~ ~ ~ #minecraft:air run tag @s add ra.broken
execute as @e[tag=ra.broken,tag=ra.custom_block.laser] at @s run function my_addon:blocks/laser/on_break

# Cooldown
execute as @e[tag=ra.custom_block.laser,scores={ra.cooldown=1..}] run scoreboard players remove @s ra.cooldown 1

# Detect redstone
execute as @e[tag=ra.custom_block.laser] at @s run function ra_lib:redstone/detect

# Fire when powered and off cooldown
execute as @e[tag=ra.custom_block.laser,tag=ra.powered,scores={ra.cooldown=0}] at @s run function my_addon:blocks/laser/fire
```

### `blocks/laser/fire.mcfunction`
```mcfunction
# Set cooldown (10 ticks = 0.5 seconds)
scoreboard players set @s ra.cooldown 10

# Fire beam effect in facing direction
execute positioned ^ ^ ^1 run particle minecraft:end_rod ~ ~ ~ 0 0 0 0.1 5
execute positioned ^ ^ ^2 run particle minecraft:end_rod ~ ~ ~ 0 0 0 0.1 5
execute positioned ^ ^ ^3 run particle minecraft:end_rod ~ ~ ~ 0 0 0 0.1 5

# Damage entities in beam path
execute positioned ^ ^ ^1 run damage @e[distance=..1,type=!armor_stand] 4 minecraft:magic
execute positioned ^ ^ ^2 run damage @e[distance=..1,type=!armor_stand] 4 minecraft:magic
execute positioned ^ ^ ^3 run damage @e[distance=..1,type=!armor_stand] 4 minecraft:magic

# Sound
playsound minecraft:block.beacon.activate block @a[distance=..16] ~ ~ ~ 0.5 2.0
```

### `blocks/laser/on_break.mcfunction`
```mcfunction
# Kill vanilla drop FIRST
kill @e[type=item,nbt={Item:{id:"minecraft:end_rod"}},distance=..2,limit=1,sort=nearest]

# Drop custom item
summon item ~ ~ ~ {Item:{id:"minecraft:bat_spawn_egg",count:1,components:{\
  "minecraft:item_model":"minecraft:end_rod",\
  "minecraft:item_name":'{"text":"Laser","color":"red","italic":false}',\
  "minecraft:custom_data":{my_addon:{laser:1b}},\
  "minecraft:entity_data":{id:"minecraft:bat",Tags:["ra.spawned","ra.place.laser"],Silent:1b,NoAI:1b,Invulnerable:1b}\
}}}

playsound minecraft:block.stone.break block @a[distance=..16] ~ ~ ~ 1 1
particle minecraft:cloud ~ ~ ~ 0.2 0.2 0.2 0.02 5
kill @s
```

### `tags/function/ra_register_placement.json`
```json
{
  "values": [
    "my_addon:blocks/laser/handle_placement"
  ]
}
```

---

## Multiblock Deep Dive

This section explains exactly how RA multiblocks work in v4, where failures usually happen, and what to verify when debugging.

### 1) Entity Model

RA uses two different marker types:

- Custom single-block machines: `armor_stand` with `ra.custom_block.*`
- Assembled multiblocks: `marker` entity with `ra.multiblock`

Multiblock marker data shape:

```snbt
{
  data: {
   type: "blast_forge" | "upgrade_platform" | ...,
   facing: "north" | "south" | "east" | "west" | "none",
   properties: { enabled: 1b, speed: 1 },
   inputs: { ... },
   outputs: { ... },
   controls: { ... }
  }
}
```

### 2) Assembly Lifecycle

1. Player places a multiblock base (still a normal custom block marker).
2. Wrench interaction reaches `ra:tools/wrench/handle_multiblock_base`.
3. Tier-specific function sets `storage ra:multiblock type`.
4. `ra_lib_multiblock:try_assemble` runs:
  - Guards against duplicate marker at same base.
  - Calls `#ra_lib_multiblock:validate`.
  - Creates marker only if `#mb_result ra.multiblock = 1`.
5. `ra_lib_multiblock:create_marker` summons a `marker` at centered block position.
6. `ra_lib_multiblock:setup_marker` copies storage into entity `data.*` and runs `#ra_lib_multiblock:setup_type`.

### 3) Validation Model

- Assembly-time validation: `#ra_lib_multiblock:validate`
- Periodic integrity check: `#ra_lib_multiblock:check_structure` via `ra_lib_multiblock:validate_all`
- Runtime tick dispatch: `#ra_lib_multiblock:tick`
- Disassembly hook: `#ra_lib_multiblock:on_break`

If a periodic check returns `0`, `ra_lib_multiblock:disassemble` is executed and marker is removed.

### 4) Directional Multiblocks

Blast forge uses precomputed direction templates in storage:

- `ra:multiblock bf_dir.north`
- `ra:multiblock bf_dir.south`
- `ra:multiblock bf_dir.east`
- `ra:multiblock bf_dir.west`

Each template contains:

- Absolute offset macros for required blocks (`furnace`, `in1`, `out1`, `b1`, `f1` ...)
- IO metadata compounds (`io_inputs`, `io_outputs`, `io_controls`)

`check_blocks` is the single source of truth: both assembly and integrity checks use it, so validation logic stays consistent.

### 5) Why "Multiblock Not Working" Happens

Most common causes:

- Wrench raycast misses the base marker entity even though player is looking at the base block.
- Legacy base markers are missing modern tier tags and only have `data.properties.tier`.
- Structure is valid visually but one required block offset does not match expected block/tag.
- A marker is already present in the same block and assembly is correctly rejected.

### 6) Current Fixes Implemented

The wrench flow now has two reliability paths:

- Entity path: interact with detected base marker (`ra.multiblock_base` and `ra.custom_block.multiblock_base`).
- Block fallback path: if no marker is detected, `ra:tools/wrench/try_multiblock` checks looked-at block type directly (`waxed_copper_block`, `iron_block`, `gold_block`, `diamond_block`, `netherite_block`) and attempts assembly.

Compatibility also includes legacy markers by reading `data.properties.tier` when tier tags are absent.

### 7) Practical Debug Checklist

1. Confirm base marker exists at base position:
  - `@e[tag=ra.multiblock_base,distance=..2]`
2. Confirm no assembled marker already overlaps:
  - `@e[tag=ra.multiblock,distance=..1]`
3. Verify `storage ra:multiblock` gets `type` before assembly.
4. Enable debug tag (`ra.debug`) to read structure validation output.
5. Verify marker has `data.type`, `data.facing`, `data.properties.enabled` after creation.
6. If assembly works but instantly disassembles, inspect periodic `check_structure` path for that type.

---

## Example Namespace

The two showcase multiblocks now live under `ra_example` instead of the generic multiblock namespace.

- `ra_example:blocks/copper_base` provides the Blast Forge base item and placement flow.
- `ra_example:blocks/netherite_base` provides the Upgrade Platform base item and placement flow.
- `ra_example:blast_forge/*` and `ra_example:upgrade_platform/*` are the public hooks used by the multiblock library.

This keeps the shared library (`ra_lib_multiblock`) separate from the example content, which makes it clearer where new multiblocks should be added.

## Block Displays And Models

Multiblock bases can now carry an attached `block_display` visual.

- `ra_multiblock:blocks/base_handle_placement` places the physical block and the armor stand, then optionally summons a `block_display`.
- `ra_multiblock:load` now supplies `display_block` and `display_scale` for each tier.
- `ra_multiblock:blocks/base_on_break` cleans the display up with the armor stand.

In practice, this gives each base a second visual layer that can act like a custom model without changing the real block logic. If you want a different model, change the `display_block` entry in tier data.

## Upgrade Chances

The upgrade platform now has a failure roll per recipe. A failed roll consumes the input item and produces nothing.

Current progression curve:

| Input | Output | Success |
|------|------|------|
| Copper ingot | Iron ingot | 50% |
| Iron ingot | Gold ingot | 33% |
| Gold ingot | Diamond | 5% |
| Diamond | Netherite scrap | 10% |
| Raw copper | Raw iron | 50% |
| Raw iron | Raw gold | 33% |
| Coal | Lapis lazuli | 50% |
| Lapis lazuli | Redstone | 33% |
| Redstone | Emerald | 10% |
| Emerald | Amethyst shard | 5% |

The implementation rolls `$1..100$` per item, compares it to the configured threshold, and only spawns the result when the roll succeeds.

## Progression Guide

The new example advancements live under `data/ra_advancements/advancement/ra_example*`.

- The root guide explains the example multiblock path.
- The first step unlocks when the player obtains the example Blast Forge base item.
- The next step unlocks the Upgrade Platform base item.
- The final guide entry gives a compact end-to-end path for the showcase structures.

The criteria match the example item custom data, so they stay tied to the moved `ra_example` items instead of generic bat spawn eggs.

---

## Quick Start Checklist

When adding a new custom block, make sure you have:

- [ ] **Give function** — with correct `entity_data.Tags` (`ra.spawned`, `ra.place.<tag>`)
- [ ] **Placement handler** — checks bat tag, calls `ra_lib:placement/place`
- [ ] **Placement tag** — registered in `tags/function/ra_register_placement.json`
- [ ] **Tick function** — with break detection, cooldown, redstone detection, and logic
- [ ] **Tick tag** — registered in `tags/function/ra_tick_blocks.json` (or called from main tick)
- [ ] **Break handler** — kills vanilla drop FIRST, drops custom item, kills armor stand LAST
- [ ] **Recipe** (optional) — result must match give function data exactly
- [ ] **Load function** — called from main load to register scoreboards/send messages
- [ ] **Consistent item data** — give, on_break, and recipe all produce identical items

---

← [Wireless Redstone](Wireless-Redstone) | [Home](Home) →
