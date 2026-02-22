# Interactive Machines

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/banners/banner.png" alt="Interactive Machines" width="700">

> The Interactive Machines addon (`ra_interactive`) adds survival-craftable machines that automate tasks like breaking blocks, placing blocks, transferring items, breeding animals, and more.

**Namespace:** `ra_interactive`  
**Get all items:** `/function ra_interactive:items/give_all`

---

## Overview

| Block | Appearance | Base Block | Description |
|-------|------------|------------|-------------|
| [Block Breaker](#-block-breaker) | Dispenser | Dispenser | Auto-mine blocks |
| [Block Placer](#-block-placer) | Dispenser | Dispenser | Auto-place blocks |
| [Item Pipe](#-item-pipe) | Dispenser | Dispenser | Transfer items between containers |
| [Spitter](#-spitter) | Dropper | Dropper | Launch items as entities |
| [Pusher](#-pusher) | Magenta Glazed Terracotta | Magenta Glazed Terracotta | Push entities upward |
| [Breeder](#-breeder) | Dispenser | Dispenser | Automatic animal breeding |
| [Infinite Water Cauldron](#-infinite-water-cauldron) | Cauldron | Water Cauldron | Never-emptying water source |
| [Infinite Lava Cauldron](#-infinite-lava-cauldron) | Cauldron | Lava Cauldron | Never-emptying lava source |
| [Infinite Snow Cauldron](#-infinite-snow-cauldron) | Cauldron | Powder Snow Cauldron | Never-emptying snow source |
| [Message Block](#-message-block) | Note Block | Note Block | Display custom messages |

---

## 🔨 Block Breaker

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/block_breaker.png" alt="Block Breaker" width="160">

Automatically breaks the block in front of it when powered by redstone.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Dispenser (directional) |
| **Item Model** | `minecraft:dispenser` |
| **Craftable** | ✅ Yes |
| **Cooldown** | 20 ticks (1 second) |

### Behavior

- Breaks the block in the direction the dispenser is **facing**
- Drops items like a player would (with `destroy` mode)
- Has a 1-second cooldown between uses
- Cannot break blocks tagged as `#ra:unbreakable`
- Plays stone break sound and particles

### Setup Example

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/examples/block_breaker_setup.png" alt="Block Breaker Setup" width="480">

```
[Redstone Clock] → [Block Breaker ►] → [Target Block]
                                              ↓
                                         [Hopper]
```

### Crafting Recipe

```
┌─────────┬─────────┬─────────┐
│  C/B    │  C/B    │  C/B    │
├─────────┼─────────┼─────────┤
│  C/B    │ Dispenser│ Pickaxe │
├─────────┼─────────┼─────────┤
│  C/B    │  C/B    │  C/B    │
└─────────┴─────────┴─────────┘

C/B = Cobblestone or Blackstone
Pickaxe = Stone Pickaxe
Result: 1× Block Breaker
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/block_breaker.png" alt="Block Breaker Recipe" width="300">

---

## 📦 Block Placer

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/block_placer.png" alt="Block Placer" width="160">

Places blocks from its inventory in front of it when powered.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Dispenser (directional) |
| **Item Model** | `minecraft:dispenser` |
| **Craftable** | ✅ Yes |
| **Cooldown** | 20 ticks (1 second) |

### Behavior

- Places blocks from its internal inventory
- Works with any placeable item
- Directional — places in the direction the dispenser faces
- Has a 1-second cooldown between placements

### Crafting Recipe

```
┌─────────┬─────────┬──────────────┐
│  C/B    │  C/B    │    C/B       │
├─────────┼─────────┼──────────────┤
│  Bow    │Dispenser│Redstone Block│
├─────────┼─────────┼──────────────┤
│  C/B    │  C/B    │    C/B       │
└─────────┴─────────┴──────────────┘

C/B = Cobblestone or Blackstone
Result: 1× Block Placer
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/block_placer.png" alt="Block Placer Recipe" width="300">

---

## 🚚 Item Pipe

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/item_pipe.png" alt="Item Pipe" width="160">

Transfers items between containers. Functions like an enhanced hopper that works in any direction.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Dispenser (directional) |
| **Item Model** | `minecraft:dispenser` |
| **Craftable** | ✅ Yes (makes 8) |

### Behavior

- Transfers one item per redstone pulse
- Directional — moves items in the facing direction
- Works with: chests, barrels, hoppers, furnaces, and other machines
- Great for building item sorting systems

### Crafting Recipe

```
┌─────────┬─────────┬─────────┐
│  C/B    │  C/B    │  C/B    │
├─────────┼─────────┼─────────┤
│Redstone │ Copper  │  Iron   │
├─────────┼─────────┼─────────┤
│  C/B    │  C/B    │  C/B    │
└─────────┴─────────┴─────────┘

C/B = Cobblestone or Blackstone
Copper = Copper Ingot
Iron = Iron Ingot
Result: 8× Item Pipe
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/item_pipe.png" alt="Item Pipe Recipe" width="300">

---

## 💨 Spitter

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/spitter.png" alt="Spitter" width="160">

Launches items from its inventory as dropped item entities when powered.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Dropper (directional) |
| **Item Model** | `minecraft:dropper` |
| **Craftable** | ✅ Yes |

### Behavior

- Spits out items as entities (like a dropper, but custom)
- Has cooldown between uses
- Can be used for item cannons and display systems

### Crafting Recipe

```
┌─────────┬─────────┬─────────┐
│  C/B    │  C/B    │  C/B    │
├─────────┼─────────┼─────────┤
│Redstone │ Dropper │Redstone │
├─────────┼─────────┼─────────┤
│  C/B    │  C/B    │  C/B    │
└─────────┴─────────┴─────────┘

C/B = Cobblestone or Blackstone
Result: 1× Spitter
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/spitter.png" alt="Spitter Recipe" width="300">

---

## 🔀 Pusher

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/pusher.png" alt="Pusher" width="160">

Pushes entities above it upward. Perfect for elevators and launchers.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Magenta Glazed Terracotta |
| **Item Model** | `minecraft:magenta_glazed_terracotta` |
| **Craftable** | ✅ Yes |

### Behavior

- Applies upward velocity to entities standing on top
- **Continuous operation** — no redstone trigger needed
- Great for building elevators, launchers, and mob transport

### Crafting Recipe

```
┌─────────┬──────────────┬─────────┐
│  C/B    │    C/B       │  C/B    │
├─────────┼──────────────┼─────────┤
│ Piston  │Redstone Block│ Piston  │
├─────────┼──────────────┼─────────┤
│  C/B    │    C/B       │  C/B    │
└─────────┴──────────────┴─────────┘

C/B = Cobblestone or Blackstone
Result: 1× Pusher
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/pusher.png" alt="Pusher Recipe" width="300">

---

## 🐣 Breeder

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/breeder.png" alt="Breeder" width="160">

Automatically breeds animals in front of it when powered.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Dispenser (directional) |
| **Item Model** | `minecraft:dispenser` |
| **Craftable** | ✅ Yes |

### Behavior

- Breeds animals in front when powered by redstone
- Uses food items from its internal inventory
- Automatically detects breedable mobs in range
- Requires appropriate food for each animal type

### Crafting Recipe

```
┌─────────┬─────────┬─────────┐
│Cobble   │Cobble   │Cobble   │
├─────────┼─────────┼─────────┤
│ Apple   │Dispenser│ Copper  │
├─────────┼─────────┼─────────┤
│Cobble   │Cobble   │Cobble   │
└─────────┴─────────┴─────────┘

Copper = Copper Ingot
Result: 1× Breeder
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/breeder.png" alt="Breeder Recipe" width="300">

---

## 💧 Infinite Water Cauldron

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/infinite_water_cauldron.png" alt="Infinite Water Cauldron" width="160">

A cauldron that never runs out of water.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Water Cauldron (level 3) |
| **Item Model** | `minecraft:cauldron` |
| **Craftable** | ✅ Yes |

### Behavior

- Always contains water at level 3
- Can be used infinitely without depleting
- No water source block needed

### Crafting Recipe

```
┌─────────┬────────────┬─────────┐
│  Iron   │   Iron     │  Iron   │
├─────────┼────────────┼─────────┤
│  Water  │  Cauldron  │  Water  │
├─────────┼────────────┼─────────┤
│  Iron   │   Iron     │  Iron   │
└─────────┴────────────┴─────────┘

Iron = Iron Ingot
Water = Water Bucket
Result: 1× Infinite Water Cauldron
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/infinite_water_cauldron.png" alt="Infinite Water Cauldron Recipe" width="300">

---

## 🔥 Infinite Lava Cauldron

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/infinite_lava_cauldron.png" alt="Infinite Lava Cauldron" width="160">

A cauldron that never runs out of lava.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Lava Cauldron |
| **Item Model** | `minecraft:cauldron` |
| **Craftable** | ✅ Yes |

### Behavior

- Always contains lava
- Infinite lava source
- Great for fueling furnaces or destroying items

### Crafting Recipe

```
┌──────────┬──────────┬──────────┐
│ Obsidian │ Obsidian │ Obsidian │
├──────────┼──────────┼──────────┤
│   Lava   │ Cauldron │   Lava   │
├──────────┼──────────┼──────────┤
│ Obsidian │ Obsidian │ Obsidian │
└──────────┴──────────┴──────────┘

Lava = Lava Bucket
Result: 1× Infinite Lava Cauldron
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/infinite_lava_cauldron.png" alt="Infinite Lava Cauldron Recipe" width="300">

---

## ❄️ Infinite Snow Cauldron

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/infinite_snow_cauldron.png" alt="Infinite Snow Cauldron" width="160">

A cauldron that never runs out of powder snow.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Powder Snow Cauldron |
| **Item Model** | `minecraft:cauldron` |
| **Craftable** | ✅ Yes |

### Behavior

- Always contains powder snow
- Infinite powder snow source

### Crafting Recipe

```
┌────────────┬──────────────┬────────────┐
│ Snow Block │  Snow Block  │ Snow Block │
├────────────┼──────────────┼────────────┤
│Powder Snow │   Cauldron   │Powder Snow │
├────────────┼──────────────┼────────────┤
│ Snow Block │  Snow Block  │ Snow Block │
└────────────┴──────────────┴────────────┘

Powder Snow = Powder Snow Bucket
Result: 1× Infinite Snow Cauldron
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/infinite_snow_cauldron.png" alt="Infinite Snow Cauldron Recipe" width="300">

---

## 💬 Message Block

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/message_block.png" alt="Message Block" width="160">

Displays a custom text message to nearby players when powered by redstone.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Note Block |
| **Item Model** | `minecraft:note_block` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `message` | Text to display | "Hello World!" |
| `range` | Display range in blocks | 16 |

Use the **Creative Data Handler** to change the message and range.

### Behavior

- Shows message to all players within range when powered
- Triggered by redstone signal
- Fully customizable text

### Crafting Recipe

```
┌─────────┬────────────┬─────────┐
│ Cobble  │  Cobble    │ Cobble  │
├─────────┼────────────┼─────────┤
│  Book   │ Note Block │Redstone │
├─────────┼────────────┼─────────┤
│ Cobble  │  Cobble    │ Cobble  │
└─────────┴────────────┴─────────┘

Result: 1× Message Block
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/message_block.png" alt="Message Block Recipe" width="300">

---

← [Logic Gates](Logic-Gates) | [Sensors](Sensors) →
