# Logic Gates

The `ra_gates` namespace provides compact logic and timing blocks for vanilla redstone builds.

- Namespace: `ra_gates`
- Give all: `/function ra_gates:items/give_all`
- Runtime architecture: [How It Works](How-It-Works)

## Block Summary

| Block | Item model | Recipe | Main property |
|---|---|---|---|
| UNI Gate | `minecraft:smooth_stone_slab` | Yes | `gate_type` |
| Clock | `minecraft:daylight_detector` | Yes | `cooldown` |
| Delayer | `minecraft:quartz_block` | Yes | `delay` |
| Extender | `minecraft:quartz_block` | Yes | `extend` |
| Randomizer | `minecraft:bookshelf` | Yes | `chance` |
| Shortener | `minecraft:quartz_block` | Yes | `pulse` |

## Shared Signal Pipeline

Most gate processing uses `ra_gates:check_signals` to populate:

- `ra.act_red`: active adjacent signal count
- `ra.inac_red`: inactive adjacent signal count

Each gate then resolves output behavior from those values and local properties.

## Per-Block Behavior

## UNI Gate

- Seven modes: `and`, `or`, `not`, `xor`, `nand`, `nor`, `xnor`
- Mode value in `data.properties.gate_type`
- Wrench cycles through available modes

## Clock

- Periodic pulse generator
- Property: `data.properties.cooldown`
- Includes migration compatibility for older `delay` key usage

## Delayer

- Delays rising signal by configurable ticks
- Property: `data.properties.delay`
- Default value: 20 ticks

## Extender

- Extends output after input turns off
- Property: `data.properties.extend`
- Default value: 20 ticks

## Randomizer

- Random chance output on rising edge
- Property: `data.properties.chance`
- Effective range: 0 to 100

## Shortener

- Converts input into fixed-width pulse
- Property: `data.properties.pulse`
- Default value: 2 ticks

## Debug and Tuning

1. Use CDH to tune gate properties live.
2. Use goggles to inspect runtime state while the circuit is active.
3. If behavior appears inconsistent, check for orphan markers near replaced gates.

---

← [Home](Home) | [Interactive Machines](Interactive-Machines) →
