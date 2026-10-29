# Tasks

## 1. Project Dependencies & Package Scaffolding

- [ ] 1.1 Add runtime dependencies (`textual`, `pydantic`, `pyyaml`, `rich`) and dev dependencies (`pytest`, `pytest-asyncio`, `ruff`) to `pyproject.toml`, create the `src/story_engine/` package layout (`db/`, `models/`, `services/`, `intelligence/`, `io/`, `tui/`, `cli/`), and verify `uv sync` and `uv run story-engine --help` succeed.

## 2. SQLite Storage Engine & Core Domain Models

- [ ] 2.1 Implement Pydantic v2 domain models in `src/story_engine/models/` for Series, Project, BeatSheet (all 7 built-in structures), SceneTemplate (all 5 built-in templates), Scene (with 10 timeline modes, status definitions, word/char count calculation), Character (with roles, 8 relationship categories, bidirectional inverse maps, temporal `RelationHistory`, and `#prop`/`#location` tag extraction), World, Location, CodexCategory (6 built-in + custom categories), CodexEntry, UniversalFieldTemplate, ResearchPost, Snapshot, and UndoAction, and verify with unit tests in `tests/test_models.py`.
- [ ] 2.2 Implement the SQLite database manager in `src/story_engine/db/database.py` with `WAL` mode, foreign key enforcement, `FTS5` full-text search virtual tables, context-managed cursors, and clean `wal_checkpoint` shutdown, and verify schema creation and FTS5 triggers in `tests/test_database.py`.

## 3. Codex, Entity, Series & History Services

- [ ] 3.1 Implement `ProjectService` and `SeriesService` in `src/story_engine/services/project_service.py` covering multi-book series creation, shared vs. book-scoped codex filtering, and beat-sheet initialization, and verify with unit tests in `tests/test_project_service.py`.
- [ ] 3.2 Implement `CodexService` in `src/story_engine/services/codex_service.py` covering CRUD and queries for Characters (including automatic two-way inverse relationship resolution, temporal relationship evaluation by scene or date, and `#prop`/`#location` extraction), Worlds, cycle-safe hierarchical Locations, 6 built-in + custom Codex categories, Universal Field Templates (with section order merging), and Research posts (with open-question counts and keyword auto-suggestion), and verify with unit tests in `tests/test_codex_service.py`.
- [ ] 3.3 Implement `HistoryService` (`UndoManager` with a 50-step stack and `SnapshotManager` with word-count deltas and restoration) in `src/story_engine/services/history_service.py` and verify undo/redo and snapshot rollback in `tests/test_history_service.py`.

## 4. Manuscript, Scene Service & Markdown Import/Export

- [ ] 4.1 Implement `SceneService`, `QueryService`, and `WritingTracker` in `src/story_engine/services/scene_service.py` covering scene CRUD, reading-order vs. chronological sorting (`Prologue`=0, `Epilogue`=99), filtering/grouping, setup/payoff bidirectional queries, and session/daily word-count tracking, and verify with unit tests in `tests/test_scene_service.py`.
- [ ] 4.2 Implement `MarkdownIO` in `src/story_engine/io/markdown_io.py` for compiling active scenes into a single Markdown manuscript (with Act/Chapter headings and configurable separators) and round-trip importing/exporting StoryLine-compatible Markdown + YAML frontmatter directories, and verify with unit tests in `tests/test_markdown_io.py`.

## 5. Narrative Intelligence, Force Graph & AI Context Spine

- [ ] 5.1 Implement `LinkScanner` in `src/story_engine/intelligence/scanner.py` supporting explicit `[[wikilinks]]` and longest-match-first plain-text entity mention detection with canonical aliases/nicknames, `case_sensitive` enforcement, `exclude_terms` suppression, and per-scene `ignored_detections`, and verify with unit tests (including ReDoS/malformed input checks) in `tests/test_link_scanner.py`.
- [ ] 5.2 Implement `PlotValidator` in `src/story_engine/intelligence/validator.py` with all 7 diagnostic suites (`Timeline`, `Timeline Gaps`, `Characters`, `Plotlines`, `Setup/Payoff`, `Structure`, `Pacing`) and verify each diagnostic rule in `tests/test_plot_validator.py`.
- [ ] 5.3 Implement `ForceGraphEngine` in `src/story_engine/intelligence/graph.py` supporting 2D force-directed physics (repulsion, spring attraction, center gravity, collision separation), category/entity filtering, and viewport hit-testing for both the Character Relationship Map and the Unified Story Graph, and verify layout convergence and hit-testing in `tests/test_force_graph.py`.
- [ ] 5.4 Implement `ContextAssembler` and `SafeMutationService` in `src/story_engine/intelligence/context.py` to build token-budgeted, temporally resolved scene/entity context packs and execute snapshot-backed mutations for AI workflows, and verify with unit tests in `tests/test_context_assembler.py`.

## 6. Textual TUI & Interactive Braille Node Graph

- [ ] 6.1 Implement the sub-cell Unicode Braille (`U+2800..U+28FF`) / canvas graph widget in `src/story_engine/tui/widgets/graph_canvas.py` with Bresenham line/dash rasterization, distinct node shapes (`circle`, `rect`, `diamond`, `hexagon`), crisp overlaid text labels, mouse pan/zoom/node-drag, legend toggles, and click/double-click selection, and verify rendering and mouse interactions in `tests/test_tui_graph_canvas.py`.
- [ ] 6.2 Implement the 3-pane Textual application shell (`src/story_engine/tui/app.py`), left Navigator Tree, right Inspector/Context Sidebar, and Manuscript Editor view (`src/story_engine/tui/views/manuscript.py`) with live mention linking/ignoring and Undo/Redo bindings, and verify via Textual `Pilot` tests in `tests/test_tui_manuscript.py`.
- [ ] 6.3 Implement the planning and worldbuilding TUI views (`Board`, `Plotgrid`, `Timeline & Plotlines`, `Character Sheet`, `Worlds & Locations`, `Codex Browser`, `Research Notebook`, and `Stats & Validator Dashboard`) under `src/story_engine/tui/views/`, and verify tab switching, editing, and validator click-to-scene navigation via Textual `Pilot` tests in `tests/test_tui_views.py`.

## 7. CLI Entrypoint, Documentation & Full Verification

- [ ] 7.1 Wire the CLI commands (`story-engine` to launch the TUI, plus headless subcommands `import`, `export`, `compile`, `validate`, and `context`) in `src/story_engine/cli/main.py`, document usage and architecture in `README.md` and `CHANGELOG.md`, and verify `uv run ruff check .`, `uv run ruff format --check .`, and `uv run pytest` pass with zero warnings or errors.
