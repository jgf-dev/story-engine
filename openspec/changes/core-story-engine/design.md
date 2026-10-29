# Design

## Context

The legacy `main.js` bundle contains the StoryLine Obsidian plugin (~1.96 MB of TypeScript domain logic and Obsidian UI views plus ~1.13 MB of vendor libraries). Because it was built on top of Obsidian's flat-file vault, significant complexity in `main.js` is devoted to workarounds for lacking a relational database: recursive folder scanning, filename synchronization (`01-02 Title.md`), manual cascade renames across YAML frontmatter and prose (`CascadeRename`), and JSON sidecar files (`series.json`, `field-templates.json`, `.links.json`).

For the Python `story-engine`, we are replacing the flat-file vault with a local SQLite database (`WAL` mode + `FTS5`), replacing the Obsidian DOM views with a mouse-driven **Textual TUI** (including a sub-cell Unicode Braille/canvas node graph widget), and introducing an AI-ready **Context Assembly & Safe Mutation Spine** (`ContextAssembler`) so upcoming LLM-assisted writing, editing, and character development tasks can query and mutate narrative state cleanly.

## Goals / Non-Goals

**Goals:**
- Achieve full domain parity with the core narrative, worldbuilding, codex, relationship, link-scanning, and plot-validation logic reverse-engineered from `main.js`.
- Use a single hermetic SQLite database file per workspace (or series/project) with foreign-key integrity and `FTS5` search so renames and links are $O(1)$ relational updates.
- Provide a pure-Python, mouse-driven Textual TUI with a 3-pane workspace and an interactive sub-cell Braille/canvas node graph (`Character Relationship Map` and `Unified Story Graph`).
- Architect a clean, headless service layer and `ContextAssembler` so future AI agents/assistants can assemble temporally accurate context packs and apply snapshot-protected mutations without coupling to the TUI.

**Non-Goals:**
- Supporting DOCX, PDF, or Scrivener (`.scrivx` / RTF) import or export (Markdown import/export is sufficient).
- Reproducing pixel-coordinate freeform Corkboard image sticky notes (replaced by structured Kanban/Act/Status Boards and Plotgrid tables).
- Reproducing the 25-language custom syllable/stop-word dictionary arrays from `main.js` (focus on clean Unicode word/character/sentence/dialogue analytics with extensible locale hooks).

## Decisions

### 1. Package & Layer Topology (`src/story_engine/`)

```
+---------------------------------------------------------------------------+
|                         STORY-ENGINE LAYER TOPOLOGY                       |
+---------------------------------------------------------------------------+
|                                                                           |
|  [CLI & Entrypoint (`story_engine.cli`)]                                  |
|         |                                                                 |
|         +---> [Textual TUI (`story_engine.tui`)]                          |
|         |        |-- app.py (3-Pane Workspace, Mode Tabs, Keybindings)    |
|         |        |-- widgets/graph_canvas.py (Braille Force Graph)        |
|         |        |-- views/ (manuscript, board, plotgrid, timeline,       |
|         |        |           character, location, codex, research, stats) |
|         |        +-- inspector.py (Live Metadata & Mention Sidebar)       |
|         |                                                                 |
|         +---> [Intelligence & AI Spine (`story_engine.intelligence`)]     |
|         |        |-- scanner.py (LinkScanner: wikilinks + plain-text)     |
|         |        |-- validator.py (PlotValidator: 7 diagnostic suites)    |
|         |        |-- graph.py (ForceGraphEngine: 2D layout & hit-test)    |
|         |        +-- context.py (ContextAssembler & SafeMutationService)  |
|         |                                                                 |
|         +---> [Domain Services & I/O (`story_engine.services`, `.io`)]    |
|         |        |-- project_service.py (Series, Projects, BeatSheets)    |
|         |        |-- scene_service.py (Scenes, QueryService, Tracker)     |
|         |        |-- codex_service.py (Characters, Relations, Worlds,     |
|         |        |                     Locations, Codex, UniversalFields) |
|         |        |-- history_service.py (UndoManager, SnapshotManager)    |
|         |        +-- markdown_io.py (Manuscript Compile & MD Import/Exp)  |
|         |                                                                 |
|         +---> [Persistence & Models (`story_engine.db`, `.models`)]       |
|                  |-- database.py (SQLite WAL connection & migrations)     |
|                  +-- schema.sql / Pydantic v2 domain models               |
|                                                                           |
+---------------------------------------------------------------------------+
```

- **Rationale**: Keeping `models`, `db`, `services`, and `intelligence` completely free of Textual imports ensures that CLI scripts, unit tests, and upcoming AI writing agents can operate headlessly at full speed.

### 2. SQLite Relational Schema (`WAL` + `FTS5`) Over Flat Files

```
+---------------+       +---------------+       +---------------+
|    series     |1     *|   projects    |1     *|    scenes     |
|---------------|------>|---------------|------>|---------------|
| id (PK)       |       | id (PK)       |       | id (PK)       |
| name          |       | series_id (FK)|       | project_id(FK)|
| book_order    |       | title         |       | title, act,   |
+---------------+       | beat_sheet    |       | chapter, seq, |
        |1              +---------------+       | timeline_mode,|
        |                       |1              | pov_id (FK),  |
        | (shared series scope  | (or project   | body, ...     |
        |  when in a series)    |  scope)       +---------------+
        v*                      v*                      |*
+---------------------------------------+       +---------------+
|  entities (characters, worlds,        |       | scene_links   |
|            locations, codex_entries)  |<----->| (setup/payoff,|
|---------------------------------------|       |  participants,|
| id (PK), scope_id, entity_type,       |       |  locations,   |
| category, name, aliases,              |       |  codex_refs)  |
| case_sensitive, exclude_terms,        |       +---------------+
| parent_id (FK), world_id (FK),        |
| data_json (structured profile),       |       +---------------+
| universal_fields_json, notes          |       |  relationships|
+---------------------------------------+       |  & history    |
        |1                             ^1       |---------------|
        +------------------------------+------->| source_id (FK)|
                                                | target_id (FK)|
                                                | category,type,|
                                                | two_way,      |
                                                | from_scene_id,|
                                                | to_scene_id,  |
                                                | from_date, ...|
                                                +---------------+
```

- **Why hybrid relational columns + `JSON` columns (`data_json`, `universal_fields_json`)?**
  - Core relational keys (`id`, `project_id`, `series_id`, `entity_type`, `category`, `name`, `parent_id`, `world_id`, `act`, `chapter`, `sequence`, `chronological_order`, `story_date`, `status`, `pov_id`) are first-class indexed SQLite columns for fast sorting, filtering, and foreign-key cascades (`ON UPDATE CASCADE ON DELETE SET NULL`).
  - Category-specific profile fields (e.g., Character's 25+ profile fields, Codex category fields, and dynamic Universal Fields) live in validated Pydantic models serialized to JSON columns, avoiding 60-column sparse tables while keeping schema evolution effortless.
  - An `FTS5` virtual table indexes scene `title`/`synopsis`/`body`/`notes` and entity `name`/`aliases`/`notes` for instant full-text search and research auto-suggestion.
  - All database connections use context managers, enable `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON`, and run `PRAGMA wal_checkpoint(TRUNCATE)` on clean shutdown.

### 3. High-Speed `LinkScanner` with Precompiled Lookup Tables

In `main.js`, `LinkScanner` (`Eh`) rebuilds lookup sets and runs longest-match-first scanning across scene text. In Python:
- We maintain an in-memory lookup index invalidated only when an entity's `name`, `nickname`, `aliases`, `case_sensitive`, or `exclude_terms` changes.
- To avoid catastrophic regex backtracking (ReDoS), candidate terms are sorted longest-first, escaped with `re.escape`, and matched using word-boundary/token-boundary scanning in a single pass after stripping excluded phrases (`exclude_terms`).
- Explicit `[[Target|Alias]]` wikilinks are extracted first, followed by plain-text mentions, partitioned into `characters`, `locations`, `codex`, and `other`, minus the scene's `ignored_detections` set ($O(1)$ set lookup).

### 4. Interactive Sub-Cell Braille / Canvas Node Graph in Textual

To port `main.js`'s two SVG force-directed graphs (`Fp` Character Relationship Map and `Bp` Unified Story Graph) into the terminal:
- **Physics & Layout (`ForceGraphEngine`)**: Pure-Python 2D simulation in continuous virtual coordinates `(0.0..width, 0.0..height)`:
  - Coulomb repulsion between all node pairs: $F_r = k_r / d^2$
  - Hooke spring attraction along edges: $F_a = k_a \cdot (d - L_0)$
  - Weak centering gravity toward `(width / 2, height / 2)`
  - Overlap separation based on node radius (`10 + min(weight * 1.5, 12)`)
- **Sub-Cell Rasterizer (`BrailleGraphCanvas`)**:
  - Each terminal cell `(col, row)` maps to a $2 \times 4$ grid of Braille dots (`U+2800` base + 8-bit dot mask), giving $2W \times 4H$ sub-cell pixel resolution (e.g., a $100 \times 40$ terminal pane yields a $200 \times 160$ pixel canvas).
  - Edges are drawn using Bresenham's line algorithm in sub-cell coordinates, with dash patterns for `enemy` / `mentor` / `other` and directional arrowheads near the target node perimeter.
  - Nodes are drawn with distinct sub-cell geometric outlines (`circle` for Characters, `rect` for Scenes, `diamond` for Locations, `hexagon` for Props/Codex) colored by category using Rich `Style` attributes per cell.
  - **Crisp Label Overlay**: After rasterizing the Braille bitmatrix into cell lines, each node's text label (`[Role] Name`) is stamped directly onto the character cell row at the node's screen coordinate so labels remain 100% legible terminal text.
  - **Mouse Event Handling**: `on_mouse_down`, `on_mouse_move`, `on_mouse_up`, and `on_mouse_scroll_down`/`up` translate terminal cell `(x, y)` coordinates through `(pan_x, pan_y, zoom)` into virtual graph coordinates for node hit-testing, node dragging, viewport panning, zooming, legend toggling, and double-click navigation.

### 5. AI-Ready `ContextAssembler` & `SafeMutationService`

To prepare for upcoming AI-assisted writing, editing, and character development without coupling AI logic to the UI or raw SQL:
- `ContextAssembler.build_scene_context(scene_id, token_budget=4000)` returns a deterministic `SceneContextPack` Pydantic model containing:
  1. **Scene Beat & Metadata**: Title, Act/Chapter, beat description (from active Beat Sheet), POV, status, emotion, intensity, conflict, synopsis.
  2. **Neighborhood Continuity**: Synopses of the immediate preceding and succeeding scenes, plus linked `setup_scenes` and `payoff_scenes`.
  3. **Temporally Resolved Cast**: Full or summarized profiles of the POV character and participating characters, with their relationships evaluated *specifically at `scene_id` / `story_date`* (via `RelationHistory` filtering).
  4. **World & Location Hierarchy**: The scene's location plus its ancestor chain (`Location -> Parent Location -> World` atmosphere, rules, magic/tech systems).
  5. **Auto-Detected Codex Lore**: Entries detected by `LinkScanner` in the scene's body/synopsis/notes.
  6. **Active Warnings & Open Questions**: Any `PlotValidator` diagnostics or unresolved `Research` questions matching the scene.
- **Budget Priority & Truncation**: Sections are ranked by priority (`Scene Beat` > `Temporally Resolved Cast` > `Location Hierarchy` > `Detected Codex` > `Neighborhood Continuity` > `Research`) so `ContextAssembler` trims lower-priority sections cleanly to stay within `token_budget`.
- `SafeMutationService`: Any batch or AI-proposed modification to a scene, character, or codex entry automatically creates a named `Snapshot` (e.g., `pre-mutation`) and records an `UndoEntry` in a single transaction.

## Risks / Trade-offs

- **[Risk] Braille/Canvas rendering performance during live mouse drag or physics ticks in large graphs** -> **Mitigation**: Run only ~40-60 simulation ticks on graph load (or until kinetic energy drops below threshold), cache static node/edge lists, and rasterize only the visible viewport `(cols x rows)` using fast integer bitmask operations in Python.
- **[Risk] Temporal relationship resolution ambiguity when a project mixes `scene`-anchored and `date`-anchored history entries** -> **Mitigation**: Match the exact precedence rule from `main.js`: `scene`-anchored history entries evaluate against the scene's reading-order index, `date`-anchored entries evaluate against parsed `story_date`, and undated baseline relationships apply whenever no temporal override covers the target point.
- **[Risk] Markdown import/export fidelity with Obsidian-style vaults** -> **Mitigation**: Preserve YAML frontmatter key compatibility (`type: scene`, `type: character`, `type: location`, `type: world`, codex category IDs, `universalFields`, and `[[wikilinks]]`) in `markdown_io.py` so users can import existing StoryLine vaults or export back to Markdown cleanly.
