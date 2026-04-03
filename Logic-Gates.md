# Logic Gates

The `ra_gates` module adds six compact blocks for logic and timing.

- Namespace: `ra_gates`
- Give all: `/function ra_gates:items/give_all`

## Block Summary

| Block | Item model | Recipe | Main property |
|---|---|---|---|
| UNI Gate | `minecraft:smooth_stone_slab` | Yes | `gate_type` |
| Clock | `minecraft:daylight_detector` | Yes | `cooldown` |
| Delayer | `minecraft:chiseled_stone_bricks` | Yes | `delay` |
| Extender | `minecraft:mossy_cobblestone` | Yes | `extend` |
| Randomizer | `minecraft:bookshelf` | Yes | `chance` |
| Shortener | `minecraft:mossy_stone_bricks` | Yes | `pulse` |

## Shared Signal Model

All gate markers are read by `ra_gates:check_signals`, which computes:

- `ra.act_red`: active adjacent inputs
- `ra.inac_red`: inactive adjacent inputs

Detection is based on redstone wire, redstone torches, and levers around the gate marker.

## UNI Gate

UNI Gate is a single block that switches between seven boolean modes.

- Default mode: `and`
- Mode storage: `data.properties.gate_type`
- Mode cycle via Wrench: `and -> or -> not -> xor -> nand -> nor -> xnor`

Output behavior:

- True output fills a 3x3x3 shell from iron blocks to redstone blocks.
- False output restores redstone blocks back to iron blocks.

## Clock

Clock toggles a 3x3x3 iron/redstone output shell on an internal timer.

- Default property key: `cooldown`
- Backward-compat migration in CDH exists for old `delay` values.

## Delayer

Delayer waits a configurable number of ticks before output.

- Property key: `delay`
- Default set in process: `20` ticks
- Resets when input power drops

## Extender

Extender keeps output active for extra ticks after input turns off.

- Property key: `extend`
- Default set in process: `20` ticks

## Randomizer

Randomizer rolls on rising edge and conditionally outputs signal.

- Property key: `chance`
- Default set in process: `50`
- Effective clamp: `0..100`

## Shortener

Shortener converts an input into a fixed-width pulse.

- Property key: `pulse`
- Default set in process: `2` ticks

---

← [Home](Home) | [Interactive Machines](Interactive-Machines) →
