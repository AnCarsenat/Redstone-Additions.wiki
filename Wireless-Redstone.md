# Wireless Redstone

> The Wireless Redstone addon (`ra_wireless`) lets you transmit redstone signals across any distance using channels. No more messy redstone trails across your world!

**Namespace:** `ra_wireless`  
**Get all items:** `/function ra_wireless:items/give_all`

---

## Overview

| Block/Item | Appearance | Description |
|------------|------------|-------------|
| [Wireless Emitter](#-wireless-emitter) | End Stone Bricks | Transmits redstone signals wirelessly |
| [Wireless Receiver](#-wireless-receiver) | Purpur Block | Receives wireless signals and outputs redstone |
| [Redstone Remote](#-redstone-remote) | Red Dye (held item) | Handheld remote to pulse receivers |

---

## How Wireless Redstone Works

Wireless Redstone uses a **channel-based system**:

1. **Emitters** and **Receivers** are assigned a **channel number** (1–65535)
2. When an Emitter is **powered by redstone**, it broadcasts on its channel
3. All Receivers on the **same channel** activate and output redstone
4. Works across **any distance** within the same dimension

```
[Lever] → [Emitter (ch.1)] ════════ wireless ════════ [Receiver (ch.1)] → [Redstone Lamp]
                                                       [Receiver (ch.1)] → [Door]
                                                       [Receiver (ch.1)] → [Piston]
```

**Multiple receivers** can listen on the same channel, enabling one-to-many broadcasting.

---

## 📡 Wireless Emitter

Transmits a wireless redstone signal when powered. All receivers on the matching channel will activate.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | End Stone Bricks |
| **Item Model** | `minecraft:end_stone_bricks` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `channel` | Wireless channel (1–65535) | 1 |
| `enabled` | Whether the emitter is active | true |

Use the **Creative Data Handler** to set the channel.

### Behavior

- When powered by redstone → sends signal to all receivers on matching channel
- When unpowered → receivers on that channel deactivate
- Works across any distance in the same dimension
- Can be disabled via the `enabled` property

---

## 📻 Wireless Receiver

Receives wireless signals and outputs redstone. Activates when an emitter or remote on the matching channel transmits.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Purpur Block |
| **Item Model** | `minecraft:purpur_block` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `channel` | Wireless channel (1–65535) | 1 |
| `enabled` | Whether the receiver is active | true |
| `mode` | Output mode (`toggle` or `pulse`) | toggle |

Use the **Creative Data Handler** to set the channel and mode.

### Behavior

- Outputs redstone when receiving a signal on matching channel
- **Toggle mode:** Stays on as long as the emitter is powered
- **Pulse mode:** Outputs a 4-tick pulse when triggered
- Can be controlled by both Emitters and Remotes
- Can be disabled via the `enabled` property

---

## 🎮 Redstone Remote

A handheld item that sends a wireless pulse to all receivers on its channel. No emitter block needed!

### Properties

| Property | Value |
|----------|-------|
| **Item Type** | Warped Fungus on a Stick |
| **Item Model** | `minecraft:red_dye` |
| **Craftable** | ✅ Yes |

### Controls

| Action | Effect |
|--------|--------|
| **Right-Click** | Pulse all receivers on current channel (4-tick pulse) |
| **Shift + Right-Click** | Change channel (opens chat input) |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `channel` | Remote channel (1–65535) | 1 |

The current channel is displayed in the item's lore text.

### Behavior

- Sends a **4-tick pulse** to all receivers on the matching channel
- Works across any distance in the same dimension
- Portable — use anywhere without placing blocks
- Channel is shown in the item tooltip

---

## Examples

### Example 1: Simple Wireless Door

1. Place a **Wireless Emitter** near a lever
2. Place a **Wireless Receiver** next to an iron door
3. Both are on channel 1 (default)
4. Toggle the lever → the door opens/closes wirelessly!

### Example 2: Remote-Controlled Lighting

1. Place **Wireless Receivers** next to redstone lamps throughout your base
2. Set all receivers to the **same channel** (e.g., channel 5)
3. Craft a **Redstone Remote** and set it to channel 5
4. Right-click the remote anywhere → all lamps pulse on!

### Example 3: Multi-Channel Control

```
Channel 1: Lights
Channel 2: Doors  
Channel 3: Traps
Channel 4: Farm machinery

[Remote ch.1] → All lights
[Remote ch.2] → All doors
[Remote ch.3] → All traps
```

Use different channels to independently control different systems across your world.

---

## Technical Notes

- **Scoreboards used:** `ra.channel`, `ra.pulse_timer`
- **Cross-dimension:** Wireless signals only work within the same dimension
- **Performance:** Emitters scan all receivers each tick when powered — keep receiver count reasonable for best performance
- **Channel range:** 1 to 65535 (over 65,000 unique channels)

---

← [Sensors](Sensors) | [Developer Guide](Developer-Guide) →
