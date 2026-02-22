# Interactive Machines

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

```
[Redstone Clock] → [Block Breaker ►] → [Target Block]
                                              ↓
                                         [Hopper]
```

---

## 📦 Block Placer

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

---

## 🚚 Item Pipe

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

---

## 💨 Spitter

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

---

## 🔀 Pusher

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

---

## 🐣 Breeder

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

---

## 💧 Infinite Water Cauldron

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

---

## 🔥 Infinite Lava Cauldron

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


---

## ❄️ Infinite Snow Cauldron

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

---

## 💬 Message Block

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


---

← [Logic Gates](Logic-Gates) | [Sensors](Sensors) →
