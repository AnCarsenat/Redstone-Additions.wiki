# Logic Gates

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/banners/banner.png" alt="Logic Gates" width="700">

> The Logic Gates addon (`ra_gates`) adds programmable redstone logic gates and signal modifiers. All gates use compact **3×3×3 multiblock structures** that detect redstone input from all 6 directions.

**Namespace:** `ra_gates`  
**Get all items:** `/function ra_gates:items/give_all`

---

## Overview

| Block | Appearance | Craftable | Description |
|-------|------------|-----------|-------------|
| [UNI Gate](#-uni-gate) | Smooth Stone Slab | ✅ Yes | Universal gate — one block, seven modes |
| [Clock](#-clock) | Daylight Detector | Creative only | Programmable redstone clock |
| [Delayer](#-delayer) | Chiseled Stone Bricks | ✅ Yes | Delays redstone signals |
| [Extender](#-extender) | Mossy Cobblestone | ✅ Yes | Extends redstone pulse duration |
| [Shortener](#-shortener) | Mossy Stone Bricks | ✅ Yes | Shortens redstone pulse duration |
| [Randomizer](#-randomizer) | Bookshelf | ✅ Yes | Random redstone output |

---

## 🔵 UNI Gate

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/uni_gate.png" alt="UNI Gate" width="160">

**The centerpiece of Redstone Additions.** A single programmable block that can function as any of the 7 classic logic gate types.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Smooth Stone Slab |
| **Item Model** | `minecraft:smooth_stone_slab` |
| **Craftable** | ✅ Yes |
| **Default Mode** | AND |

### How It Works

1. **Place** a UNI Gate
2. **Build** a 3×3×3 cube of iron blocks around it (the UNI Gate goes in the center)
3. **Connect** redstone inputs from any of the 6 sides
4. **Cycle modes** by holding the **Wrench** and pressing **Shift + Right-Click**
5. The gate evaluates inputs and **transforms iron blocks to redstone blocks** when the output is TRUE

### Gate Modes

| Mode | Symbol | Output is TRUE when... |
|------|--------|----------------------|
| **AND** | `∧` | ALL inputs are powered |
| **OR** | `∨` | ANY input is powered |
| **NOT** | `¬` | NO inputs are powered |
| **XOR** | `⊕` | EXACTLY ONE input is powered |
| **NAND** | `⊼` | NOT all inputs are powered |
| **NOR** | `⊽` | NO inputs are powered |
| **XNOR** | `⊙` | NOT exactly one input is powered |

**Mode Cycle:** AND → OR → NOT → XOR → NAND → NOR → XNOR → AND → ...

### Crafting Recipe

```
┌─────┬─────┬─────┐
│  S  │  S  │  S  │
├─────┼─────┼─────┤
│  S  │  R  │  S  │
├─────┼─────┼─────┤
│  S  │  S  │  S  │
└─────┴─────┴─────┘

S = Smooth Stone Slab
R = Redstone Dust
Result: 1× UNI Gate
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/uni_gate.png" alt="UNI Gate Recipe" width="300">

### Multiblock Structure

```
Layer 1 (bottom):    Layer 2 (middle):     Layer 3 (top):
┌───┬───┬───┐        ┌───┬───┬───┐        ┌───┬───┬───┐
│ I │ I │ I │        │ I │ I │ I │        │ I │ I │ I │
├───┼───┼───┤        ├───┼───┼───┤        ├───┼───┼───┤
│ I │ I │ I │        │ I │ U │ I │        │ I │ I │ I │
├───┼───┼───┤        ├───┼───┼───┤        ├───┼───┼───┤
│ I │ I │ I │        │ I │ I │ I │        │ I │ I │ I │
└───┴───┴───┘        └───┴───┴───┘        └───┴───┴───┘

I = Iron Block
U = UNI Gate (center)
```

When the gate output is **TRUE**, surrounding iron blocks transform into **redstone blocks**. When **FALSE**, they revert to iron blocks.

### Example: Two-Input AND Gate

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/examples/and_gate_setup.png" alt="AND Gate Example" width="480">

```
        [Lever A]
            │
[Lever B]──[UNI Gate (AND)]── Iron→Redstone output
            │
      (iron blocks)
```

The output redstone block only appears when **both** Lever A and Lever B are ON.

---

## ⏰ Clock

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/clock.png" alt="Clock" width="160">

A programmable redstone clock that pulses at a configurable interval.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Daylight Detector |
| **Item Model** | `minecraft:daylight_detector` |
| **Craftable** | ❌ Creative only |
| **Default Interval** | 20 ticks (1 second) |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `interval` | Ticks between pulses | 20 |

Use the **Creative Data Handler** to adjust the interval.

---

## ⏳ Delayer

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/delayer.png" alt="Delayer" width="160">

Delays a redstone signal by a configurable number of ticks before outputting it.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Chiseled Stone Bricks |
| **Item Model** | `minecraft:chiseled_stone_bricks` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `delay` | Delay in ticks before output | 10 |

### Crafting Recipe

```
┌─────┬─────┬─────┐
│  S  │  C  │  S  │
├─────┼─────┼─────┤
│  C  │  R  │  C  │
├─────┼─────┼─────┤
│  S  │  C  │  S  │
└─────┴─────┴─────┘

S = Stone Bricks
C = Chiseled Stone Bricks
R = Redstone Dust
Result: 1× Delayer
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/delayer.png" alt="Delayer Recipe" width="300">

---

## 📏 Extender

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/extender.png" alt="Extender" width="160">

Extends the duration of a redstone pulse by a configurable amount of ticks.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Mossy Cobblestone |
| **Item Model** | `minecraft:mossy_cobblestone` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `extend` | Extra ticks to add to pulse | 10 |

### Crafting Recipe

```
┌─────┬─────┬─────┐
│  C  │  M  │  C  │
├─────┼─────┼─────┤
│  M  │  R  │  M  │
├─────┼─────┼─────┤
│  C  │  M  │  C  │
└─────┴─────┴─────┘

C = Cobblestone
M = Mossy Cobblestone
R = Redstone Dust
Result: 1× Extender
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/extender.png" alt="Extender Recipe" width="300">

---

## ✂️ Shortener

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/shortener.png" alt="Shortener" width="160">

Shortens a redstone pulse to a configurable duration.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Mossy Stone Bricks |
| **Item Model** | `minecraft:mossy_stone_bricks` |
| **Craftable** | ✅ Yes |

### Editable Properties

| Property | Description | Default |
|----------|-------------|---------|
| `pulse` | Output pulse duration in ticks | 4 |

### Crafting Recipe

```
┌─────┬─────┬─────┐
│  S  │  M  │  S  │
├─────┼─────┼─────┤
│  M  │  R  │  M  │
├─────┼─────┼─────┤
│  S  │  M  │  S  │
└─────┴─────┴─────┘

S = Stone Bricks
M = Mossy Stone Bricks
R = Redstone Dust
Result: 1× Shortener
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/shortener.png" alt="Shortener Recipe" width="300">

---

## 🎲 Randomizer

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/blocks/randomizer.png" alt="Randomizer" width="160">

Outputs a random redstone signal when powered. Great for randomized contraptions, games, and unpredictable mechanics.

### Properties

| Property | Value |
|----------|-------|
| **Base Block** | Bookshelf |
| **Item Model** | `minecraft:bookshelf` |
| **Craftable** | ✅ Yes |

### Crafting Recipe

```
┌─────┬─────┬─────┐
│  P  │  B  │  P  │
├─────┼─────┼─────┤
│  B  │  R  │  B  │
├─────┼─────┼─────┤
│  P  │  B  │  P  │
└─────┴─────┴─────┘

P = Paper
B = Bookshelf
R = Redstone Dust
Result: 1× Randomizer
```

<img src="https://raw.githubusercontent.com/AnCarsenat/Redstone-Additions-V3/main/docs/images/recipes/randomizer.png" alt="Randomizer Recipe" width="300">

---

## Individual Logic Gates (Creative Only)

> **Note:** Individual gate blocks are **not craftable** in survival. Use the **UNI Gate** instead and cycle through modes with the Wrench. Individual gates are available via:
> ```mcfunction
> /function ra_gates:items/give_all
> ```

| Gate | Output |
|------|--------|
| AND Gate | TRUE when **all** inputs are powered |
| OR Gate | TRUE when **any** input is powered |
| NOT Gate | TRUE when **no** inputs are powered |
| XOR Gate | TRUE when **exactly one** input is powered |
| NAND Gate | TRUE when **not all** inputs are powered |
| NOR Gate | TRUE when **no** inputs are powered |
| XNOR Gate | TRUE when **not exactly one** input is powered |

All individual gates use the same 3×3×3 iron block multiblock structure and Smooth Stone Slab appearance as the UNI Gate.

---

## Redstone Detection

All gates in this addon detect redstone from **all 6 directions** (North, South, East, West, Up, Down). They detect:

- **Redstone Dust** (wire) — checks power level
- **Redstone Torches** — checks lit state
- **Levers** — checks powered state

The system counts active (`ra.act_red`) and inactive (`ra.inac_red`) inputs to evaluate gate logic.

---

← [Home](Home) | [Interactive Machines](Interactive-Machines) →
