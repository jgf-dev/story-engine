# Proposal

## Why

Writers and narrative designers need a standalone, fast, Python-based lorebook, codex, and manuscript engine that reproduces the rich domain capabilities of the StoryLine engine (`main.js`) without depending on Obsidian or fragile flat-file synchronization. Building this foundation on a relational SQLite store with a mouse-driven Textual TUI and an AI-ready context assembly spine enables both immediate interactive worldbuilding/manuscript authoring and upcoming AI-assisted writing, editing, and character development workflows.

## What Changes

- **Relational Narrative & Lorebook Persistence**: Introduce a local SQLite database engine (`WAL` mode + `FTS5` full-text search) replacing flat Markdown/YAML/JSON file scanning while preserving full entity richness (Series, Projects, Scenes, Characters, Relationships, Temporal Relation History, Worlds, Hierarchical Locations, 6 built-in Codex categories + Custom Categories, Universal Field Templates, Research Posts, Snapshots, and a 50-step Undo/Redo transaction stack).
- **Manuscript, Scene & Beat-Sheet Management**: Implement scene lifecycle management with 7 built-in beat-sheet structures (*Save the Cat*, *3-Act Structure*, *Hero's Journey*, *Seven-Point Story Structure*, *Story Circle*, *Romancing the Beat*, *27 Chapter Method*), 5 scene templates, 10 timeline modes (`linear`, `flashback`, `flash_forward`, `parallel`, `frame`, `simultaneous`, `timeskip`, `dream`, `mythic`, `circular`), timeline strands, setup/payoff links, and writing session/word-count tracking.
- **Entity Mention Scanner, Plot Validator & Force-Directed Graph Engine**:
  - Implement `LinkScanner` to detect explicit `[[wikilinks]]` and unlinked plain-text mentions across scene prose and captions using longest-match-first matching, alias canonicalization, case-sensitivity rules, exclude terms, and per-scene ignored detections.
  - Implement `PlotValidator` with 7 diagnostic suites covering timeline sequence/date order, timeline gaps, character POV/disappearance gaps, plotline act gaps, setup/payoff symmetry and ordering, act structure balance, and emotional/intensity pacing.
  - Implement a 2D force-directed layout engine (`ForceGraphEngine`) supporting both the Character Relationship Map and the Unified Story/World Graph (Characters, Scenes, Locations, Props/Codex).
- **AI-Ready Context Assembly & Safe Mutation Spine**: Introduce `ContextAssembler` to package token-budgeted, temporally accurate narrative context (scene beats, active character relationships at a given scene or story date, location hierarchy, auto-detected codex entries, and continuity warnings) alongside snapshot-backed mutation hooks for upcoming AI writing and character development features.
- **Markdown Import / Export**: Provide clean Markdown manuscript compilation (grouped by Act/Chapter with configurable scene separators) and Markdown lorebook/project import and export (excluding legacy DOCX, PDF, and Scrivener `.scrivx`/RTF formats).
- **Mouse-Driven Textual TUI**: Build a 3-pane Textual terminal application featuring a Navigator Tree, Main Workspace Tabs (Manuscript Editor, Act/Status Board & Plotgrid Table, Timeline & Plotlines, Character Sheets, World/Location Hierarchy, Codex Browser, Interactive Sub-Cell Braille/Canvas Node Graph, Research Notebook, and Stats/Validator Dashboard), and a Context/Inspector Sidebar.

## Capabilities

### New Capabilities
- `codex-and-entity-store`: SQLite-backed persistence, schema management, Universal Field Templates, and CRUD/history operations for Series, Projects, Characters (including 7 relationship categories, bidirectional inverses, temporal relationship history, and `#prop`/`#location` tag extraction), Worlds, hierarchical Locations, 6 built-in + custom Codex categories, Research posts, Snapshots, and Undo/Redo.
- `manuscript-and-scene-engine`: Scene management, querying/filtering/grouping, 7 beat-sheet structure templates, 5 scene body templates, 10 timeline modes and strands, setup/payoff scene linking, writing session analytics, and Markdown manuscript/lorebook import and export.
- `narrative-intelligence-and-context`: `LinkScanner` (explicit wikilinks + plain-text entity mention detection with aliases, case-sensitivity, and exclusions), `PlotValidator` (7 narrative continuity and pacing diagnostic suites), `ForceGraphEngine` (2D force-directed graph simulation for Character Relationship and Unified Story graphs), and `ContextAssembler` (token-budgeted, temporally resolved context packs and safe mutation hooks for AI-assisted workflows).
- `textual-workspace-tui`: Mouse-driven Textual TUI providing the 3-pane workspace, Manuscript Editor, Kanban/Act Board, Plotgrid DataTable, Timeline/Plotlines views, Character/Location/Codex editors, Research & Validator dashboards, and an interactive Braille/sub-cell canvas Node Graph widget with pan, zoom, drag, and click navigation.

### Modified Capabilities

## Impact

- **Codebase**: Populates `src/story_engine/` with modular packages (`db`, `models`, `services`, `intelligence`, `io`, `tui`, `cli`) and comprehensive unit/integration tests under `tests/`.
- **Dependencies**: Adds `textual` (TUI framework), `pydantic` (data models and validation), `pyyaml` (Markdown frontmatter import/export), and `rich` (terminal rendering primitives) in `pyproject.toml`. Uses Python standard library `sqlite3` (`WAL` + `FTS5`).
- **Entrypoints**: Wires the `story-engine` CLI/TUI entrypoint in `pyproject.toml`.
