# Sensors

> The Sensors addon (`ra_sensors`) adds blocks that detect entities and manage entity tags using redstone signals. Perfect for adventure maps, security systems, and automated farms.

**Namespace:** `ra_sensors`  
**Get all items:** `/function ra_sensors:items/give_all`

---

## Overview

| Block | Appearance | Description |
|-------|------------|-------------|
| [Entity Detector](#-entity-detector) | Sculk Sensor | Detects entities in range, outputs redstone |
| [Tag Adder](#-tag-adder) | Green Glazed Terracotta | Adds tags to entities when powered |
| [Tag Remover](#-tag-remover) | Red Glazed Terracotta | Removes tags from entities when powered |

---

## 👁️ Entity Detector

Detects entities within a configurable range and outputs a redstone signal when entities are present.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Sculk Sensor |
| **Item Model** | `minecraft:sculk_sensor` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `distance` | Detection range in blocks | 5 |
| `entity_type` | Entity type to detect (e.g., `minecraft:player`) | All entities |

Use the **Creative Data Handler** to configure detection range and entity type filter.

### Behavior

- Outputs redstone when an entity is within range
- Removes redstone output when no entities are detected
- Can filter for specific entity types
- Works as a proximity sensor for security systems, automatic doors, etc.

### Setup Example

```
                 ┌──── range ────┐
[Redstone Lamp] ← [Entity Detector] ··· (player enters range) ··· → Lamp turns ON
```

---

## 🏷️ Tag Adder

Adds a custom tag to entities in range when powered by redstone. Essential for adventure maps and command-based systems.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Green Glazed Terracotta |
| **Item Model** | `minecraft:green_glazed_terracotta` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `tag` | The tag to add to entities | — |
| `entity_type` | Entity type filter | All entities |

Use the **Creative Data Handler** to configure the tag name or entity filter.

### Behavior

- **Rising edge trigger** — activates when power turns ON (not while held)
- Adds the specified tag to all matching entities within range
- Works with any entity type (players, mobs, items, etc.)
- Tagged entities can then be targeted with commands or other blocks

### Use Case: Zone Tagging

```
[Lever ON] → [Tag Adder (tag="in_zone")] ··· (entities nearby) ··· → Entities get "in_zone" tag
```

---

## 🚫 Tag Remover

Removes a custom tag from entities in range when powered by redstone. The counterpart to the Tag Adder.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Red Glazed Terracotta |
| **Item Model** | `minecraft:red_glazed_terracotta` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `tag` | The tag to remove from entities | — |
| `entity_type` | Entity type filter | All entities |

Use the **Creative Data Handler** to configure the tag name or entity filter.

### Behavior

- **Rising edge trigger** — activates when power turns ON
- Removes the specified tag from all matching entities within range
- Works with any entity type

### Use Case: Zone System

Combine **Tag Adder** and **Tag Remover** to create zone-based systems:

```
                    ┌── Zone Entry ──┐
[Pressure Plate] → [Tag Adder "in_zone"]
                    
                    ┌── Zone Exit ──┐  
[Pressure Plate] → [Tag Remover "in_zone"]
```

---

## Sensor Tips

- **Entity Types:** Use the Creative Data Handler to filter specific entity types. Example: set `entity_type` to `minecraft:player` to only detect players.
- **Combining Sensors:** Chain an Entity Detector with Tag Adder/Remover for complex entity management systems.
- **Adventure Maps:** Use Tag Adder/Remover with command blocks for checkpoint systems, quest progress, and access control.

---

← [Interactive Machines](Interactive-Machines) | [Wireless Redstone](Wireless-Redstone) →
