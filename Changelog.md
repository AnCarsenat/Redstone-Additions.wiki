# Changelog

## V3.1.0 (Current)
- Version bump with refinements

## V3.0.1 (January 2026)

### New Features
- **Wireless Redstone system** (`ra_wireless` namespace)
  - Wireless Emitter: Transmit signals across any distance
  - Wireless Receiver: Receive signals on matching channels
  - Redstone Remote: Handheld remote to pulse receivers
- Remote now **pulses** receivers (4-tick duration) instead of toggling

### Improvements
- **Creative Data Handler** major overhaul:
  - Can now edit all block properties interactively
  - Added **[Modify]** buttons to each property in the menu
  - Added **[Edit All]** button for bulk editing
  - Added **[+Add]** button for adding new properties
  - Now supports all properties: `channel`, `distance`, `extend`, `pulse`, `entity_type`, and more

### Bug Fixes
- Fixed JSON text event syntax (`hover_event`/`click_event` with underscores)
- Fixed tool lore formatting (no longer resets to italic)

### Advancements
- Added missing advancements for all blocks:
  - `ra_wireless`: emitter, receiver, remote
  - `ra_gates`: beamer, delayer, extender, randomizer, shortener
  - `ra_interactive`: item_pipe, message_block, pusher, spitter, infinite cauldrons
  - `ra_sensors`: entity_detector

---

## V3.0.0 (January 2026)

### Major Changes
- **Complete rewrite** from Redstone Additions V1
- Added **20+ custom blocks** across 4 addon categories
- New **UNI Gate** system with 7 logic gate modes in one block
- New **Wrench** tool for cycling block modes
- New **Creative Data Handler** for inspecting/editing block properties

### Architecture
- Modular namespace system (`ra`, `ra_lib`, `ra_gates`, `ra_interactive`, `ra_sensors`)
- Bat-based placement system with recipe book integration
- Shared library (`ra_lib`) for orientation, placement, redstone detection, and inventory

### Bug Fixes
- Fixed all block duplication bugs in survival mode
- Simplified break detection (removed `ra_lib` removal system)

### Removals
- Removed individual gate recipes (UNI Gate is the universal solution)
- Removed `player_detector` and `tag_checker` (unfinished blocks)
- Renamed "Conveyor" to "Item Pipe"

---

← [Home](Home)
