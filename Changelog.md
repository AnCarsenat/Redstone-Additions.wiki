# Changelog

This page mirrors key datapack milestones from the main project changelog.

## 4.0.1 (2026-04-03)

### Added

- New wiki architecture deep-dive page with full runtime flow and lifecycle diagrams.

### Changed

- Recipe and progression cleanup across multiple modules.
- Unified Delayer/Extender/Shortener recipe path around quartz block progression.
- Selector hardening for load and upgrade routes.
- Normalized Creative Data Handler tellraw formatting.
- Major documentation rewrite for readability and contributor onboarding.

### Fixed

- Fixed remote advancement criteria mismatch.
- Fixed Blast Forge text clipping and display alignment issues.
- Fixed clock display item positioning.

## 4.0.0 (2026-02-24)

### Added

- Goggles tool with nearby status rendering for custom blocks and multiblocks.
- Blast Forge heat system with fuel tiers and heat-scaled processing speed.
- Clock crafting recipe.
- Uninstall confirmation flow (`/function ra:uninstall` -> confirm/cancel).
- Formal project conventions in `GUIDELINES.md`.

### Changed

- Naming and registration consistency improvements across modules.
- Cleanup of debug/test give output in core give-all flow.

### Fixed

- Removed references to non-implemented beamer content.
- Disabled stale conveyor recipe file.
- Removed stray namespace-local `pack.mcmeta` file.
- Fixed duplicated/misaligned objective setup and version references.

## 3.3.0 (2026-02-23)

- Macro-based multiblock directional architecture.
- Marker data initialization reliability improvements.
- Blast Forge structure and recipe updates.

## 3.2.0 (2026-02-23)

- Multiblock data model normalization (`inputs`, `outputs`, `properties`, `controls`).
- Blast Forge IO and structure refactor.

## 3.1.0 (2026-02-23)

- Introduced `ra_lib_multiblock` and `ra_multiblock` module foundations.
- Added multiblock bases and initial wrench assembly support.
- Switched wireless channels from numeric to string identifiers.

## 3.0.0 (Initial)

- Initial release of core modules, tools, and custom block families.

---

← [Home](Home)
