# Changelog

Meaningful changes follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Underground Tech Pack 0.1.2 test build with a straight pipe, an elbow, and a development-only alignment station. Bedrock placement and rendering checks are pending.

- Underground Tech Pack M1 development set: eight cohesive decorative metal blocks, editable textures, asset catalog, and a separate small-room/repetition lab. Android acceptance remains pending.
- Validation and regression coverage for the complete eight-block package while preserving the original navy prototype.

- Source and build instructions for the optional Android add-on launcher, with provider and lifecycle instrumentation tests.

### Fixed

- Underground Tech Pack 0.1.3 adds a supported straight pipe for running along intact mounting surfaces and expands elbows to all 12 perpendicular bends. The development lab demonstrates the new orientations.

- Pending Android add-on imports reconnect after screen rotation, keep selection disabled during copying, and consume the result once from a resumed screen.
- Restoring an interrupted import without its in-memory operation shows an accurate retry message.

The launcher changes are tracked in PR #2 and are separate from Underground Tech Pack Milestone 1. The published `addon-launcher-v0.1.0` artifact predates these fixes and remains unchanged.
