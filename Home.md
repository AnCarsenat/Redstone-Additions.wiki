# Redstone Additions V3

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/icon.png" alt="Redstone Additions V3" width="128">

**Version:** 3.1.0+  
**Minecraft:** 1.21+  
**Author:** [AnCarsenat](https://github.com/AnCarsenat)

---

> **Redstone Additions** is a modular datapack that expands Minecraft's redstone capabilities with logic gates, interactive machines, sensors, wireless redstone, and powerful developer tools — all fully survival-friendly and compatible with vanilla gameplay.

---

## Features at a Glance

| Addon | Blocks | Description |
|-------|--------|-------------|
| [Logic Gates](Logic-Gates) | 8 blocks | Universal logic gates, clocks, signal modifiers |
| [Interactive Machines](Interactive-Machines) | 10 blocks | Block breakers, placers, item pipes, breeders, and more |
| [Sensors](Sensors) | 3 blocks | Entity detection, tag management |
| [Wireless Redstone](Wireless-Redstone) | 2 blocks + 1 tool | Transmit redstone signals across any distance |

**Total:** 23+ custom blocks and 3 tools

---

## Installation

### Step 1 — Download
Download the latest release from the [Modrinth download page](https://modrinth.com/datapack/redstone-additions-v3?version=1.21.11#download) or clone it from github with:
```bash
git clone https://github.com/AnCarsenat/Redstone-Additions-V3.git
```

### Step 2 — Install
Copy the `redstone_additions_v3.0.0` folder or  `redstone_additions_vX.X.X.zip` zip folder into your world's `datapacks` directory:
```
.minecraft/saves/<your_world>/datapacks/redstone_additions_v3.0.0/
```

### Step 3 — Activate
Run `/reload` in-game. You should see:

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/ui/load_message.png" alt="Load Message" width="400">

### Step 4 — Get Items
```mcfunction
/function ra:give_all_items
```

This gives you every custom block, tool, and some output blocks for testing.

---

## Quick Start Commands

| Command | Description |
|---------|-------------|
| `/function ra:give_all_items` | Get all items and tools |
| `/function ra_gates:items/give_all` | Get all logic gate items |
| `/function ra_interactive:items/give_all` | Get all interactive machines |
| `/function ra_sensors:items/give_all` | Get all sensors |
| `/function ra_wireless:items/give_all` | Get all wireless items |
| `/function ra:tools/wrench/give` | Get the Wrench tool |
| `/function ra:tools/creative_data_handler/give` | Get the Creative Data Handler |
| `/function ra:uninstall` | Uninstall the datapack |

---

## Tools

### 🔧 Wrench

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/tools/wrench.png" alt="Wrench" width="48">

**Item:** Blaze Rod (with enchantment glint)  
**Obtain:** `/function ra:tools/wrench/give`

The Wrench lets you interact with custom blocks modifying a certain property:
- **Shift + Right-Click** on a UNI Gate to cycle through logic gate modes (AND → OR → NOT → XOR → NAND → NOR → XNOR)
- The current mode is displayed in chat

---

### 🛠️ Creative Data Handler

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/tools/creative_data_handler.png" alt="Creative Data Handler" width="48">

**Item:** Blaze Rod (with enchantment glint)  
**Obtain:** `/function ra:tools/creative_data_handler/give`

A powerful creative-mode tool for inspecting and editing custom block properties:
- **Shift + Right-Click** on any custom block to open its property menu
- View all properties (channel, range, mode, delay, etc.)
- Click **[Modify]** to change individual values
- Click **[+Add]** to add new properties
- Click **[Edit All]** for bulk editing

**Supported Properties:**

| Property | Used By | Description |
|----------|---------|-------------|
| `channel` | Emitter, Receiver, Remote | Wireless channel (1–65535) |
| `cooldown` | Various blocks | Cooldown timer |
| `delay` | Delayer | Signal delay in ticks |
| `distance` | Entity Detector | Detection range |
| `enabled` | Emitter, Receiver | Whether block is active |
| `entity_type` | Entity Detector, Breeder | Entity type filter |
| `extend` | Extender | Signal extension time |
| `gate_type` | UNI Gate | Current logic gate mode |
| `inverted` | Various | Invert output signal |
| `message` | Message Block | Display text |
| `mode` | Receiver | Output mode (toggle/pulse) |
| `power` | Various | Power level output |
| `range` | Message Block, sensors | Operation range |
| `tag` | Tag Adder, Tag Remover | Entity tag to add/remove |

---

## How Custom Blocks Work

Redstone Additions uses a **bat-based placement system**:

1. Custom blocks are crafted as **Bat Spawn Eggs** with special data
2. When placed, the bat spawns and is immediately detected
3. The system replaces the bat with the correct **physical block** (dispenser, dropper, etc.) and an **invisible armor stand** marker
4. The armor stand tracks the block's state, facing direction, and properties
5. Every tick, the system checks each marker and runs block-specific logic

This allows custom blocks to work in **survival mode** with recipe book integration while maintaining full redstone compatibility.

---

## Architecture

The datapack is split into **modular namespaces**:

```
ra           — Core: placement system, tools, crafting
ra_lib       — Shared library: orientation, redstone detection, inventory
ra_gates     — Logic Gates addon
ra_interactive — Interactive Machines addon
ra_sensors   — Sensors addon
ra_wireless  — Wireless Redstone addon
ra_advancements — Advancement trees for all addons
```

Each addon is independent and hooks into the core via **function tags**.

---

## Wiki Pages

- **[Logic Gates](Logic-Gates)** — UNI Gate, Clock, Delayer, Extender, Shortener, Randomizer
- **[Interactive Machines](Interactive-Machines)** — Block Breaker, Block Placer, Item Pipe, Spitter, Pusher, Breeder, Infinite Cauldrons, Message Block
- **[Sensors](Sensors)** — Entity Detector, Tag Adder, Tag Remover
- **[Wireless Redstone](Wireless-Redstone)** — Emitter, Receiver, Redstone Remote
- **[Developer Guide](Developer-Guide)** — How to create custom blocks, library reference, API documentation

---

## Compatibility

- **Minecraft Version:** 1.21+
- **Server:** Fully compatible (singleplayer & multiplayer)
- **Other Datapacks:** Compatible with most datapacks
- **Mods:** No mods required (vanilla only)
- **Performance:** Recommended max ~1000 custom blocks per world

---

## Support & Links

- [GitHub Repository](https://github.com/AnCarsenat/Redstone-Additions-V3)
- [Report a Bug](https://github.com/AnCarsenat/Redstone-Additions-V3/issues)
- [Changelog](Changelog)

---

## License

**Copyright (c) 2026 AnCarsenat. All rights reserved.**

You may **use** this datapack on any world or server and **modify** it for private use. You may **not** redistribute, reupload, mirror, or repackage it — in whole or in part — on any platform without explicit written permission from the author. Linking to the official [Modrinth](https://modrinth.com/datapack/redstone-additions-v3) or [GitHub](https://github.com/AnCarsenat/Redstone-Additions-V3) download pages is always permitted and encouraged.

If you feature this datapack in videos, streams, or articles, please credit **AnCarsenat** and link to the official repository. See the full [LICENSE](https://github.com/AnCarsenat/Redstone-Additions-V3/blob/main/LICENSE) for complete terms.