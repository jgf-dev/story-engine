# Spec Delta

## Purpose

Provides a mouse-driven Textual terminal user interface (TUI) featuring a 3-pane workspace, manuscript and entity editors, planning boards/grids/timelines, validator and analytics dashboards, and an interactive sub-cell Braille/canvas node graph.

## ADDED Requirements

### Requirement: 3-Pane Mouse-Driven Workspace and Navigation
The system SHALL provide a Textual TUI with a top project/series status bar (showing active project, series, live word count, and Undo/Redo controls), a collapsible left Navigator Tree (Acts/Chapters/Scenes, Characters, Worlds/Locations, Codex Categories, Research), a tabbed Main Workspace Pane, and a collapsible right Inspector/Context Sidebar.

#### Scenario: Navigate and switch workspace modes via mouse or keyboard
- **WHEN** a user clicks an entity or scene in the left Navigator Tree or clicks a top-level workspace tab (`Manuscript`, `Board/Grid`, `Timeline`, `Characters`, `Locations`, `Codex`, `Node Graph`, `Research`, `Stats & Validator`)
- **THEN** the Main Workspace Pane switches to the corresponding view and the right Inspector Sidebar updates to reflect the selected item's metadata, links, and detected mentions

### Requirement: Manuscript Editor and Inspector Sidebar
The system SHALL provide a Manuscript Editor view supporting live scene prose editing, automatic quote replacement (optional), snapshot creation/restoration, and an Inspector Sidebar displaying scene metadata (`act`, `chapter`, `sequence`, `status`, `pov`, `location`, `timeline_mode`, `story_date`, `emotion`, `intensity`, `conflict`), `synopsis`, `notes`, setup/payoff links, and live `LinkScanner` detected mentions with one-click link/ignore actions.

#### Scenario: Edit scene prose and link an unlinked entity mention from the inspector
- **WHEN** a user edits a scene body containing the plain-text name of a Codex entry and clicks `"Link"` or `"Ignore"` next to that detected mention in the Inspector Sidebar
- **THEN** clicking `"Link"` associates the entity with the scene (or inserts a wikilink) and clicking `"Ignore"` adds the term to the scene's `ignored_detections`

### Requirement: Board, Plotgrid, Timeline, and Plotlines Views
The system SHALL provide interactive planning views for organizing scenes across a column-based Board view (by Act, Chapter, or Status), a 2D matrix Plotgrid view (rows of scenes vs. columns of plotlines, POV, location, status, and intensity), and a Timeline & Plotlines view supporting reading/chronological order, `timeline_mode` badges, and parallel `timeline_strand` lanes.

#### Scenario: Reorder or reassign a scene in Board or Plotgrid view
- **WHEN** a user changes a scene's Act, Status, or Sequence from the Board or Plotgrid view
- **THEN** the scene's metadata is persisted via the Undo-tracked service layer and all open planning views refresh immediately

### Requirement: Character, Location, Codex, and Universal Field Editors
The system SHALL provide structured form and sheet views for editing Characters (including interactive relationship and temporal history editors), Worlds and hierarchical Locations, Codex entries across built-in and custom categories, and Universal Field Templates.

#### Scenario: Add a bidirectional relationship on a Character Sheet
- **WHEN** a user adds a relationship `{category: "conflict", type: "rival", target: "Vane"}` in the Character Sheet view
- **THEN** the relationship is saved and navigating to `"Vane"` in the Character Sheet view displays the reciprocal `"rival"` relationship

### Requirement: Interactive Sub-Cell Braille/Canvas Node Graph Widget
The system SHALL provide an interactive Node Graph view rendered on a sub-cell Unicode Braille (`U+2800..U+28FF`) / half-block terminal canvas with crisp overlaid text labels, supporting both the **Character Relationship Map** and the **Unified Story Graph** (`character`, `scene`, `location`, `prop`/`codex` nodes).

#### Scenario: Pan, zoom, drag nodes, and toggle edge/entity legend filters with the mouse
- **WHEN** a user drags a node with the mouse, drags the canvas background to pan, scrolls the mouse wheel to zoom, or clicks a legend filter pill (e.g., `ally`, `enemy`, `romantic`, `family`, `scene`, `location`)
- **THEN** the Braille/canvas rasterizer updates edge lines and node positions smoothly in real time and hides/shows the toggled categories

#### Scenario: Double-click or select a graph node to inspect or open the entity
- **WHEN** a user clicks or double-clicks a Character, Scene, Location, or Codex node on the Node Graph canvas
- **THEN** single-clicking highlights the node's immediate neighborhood and loads its summary in the Inspector Sidebar, while double-clicking opens that entity or scene in its dedicated editor view

### Requirement: Research Notebook and Statistics/Validator Dashboard
The system SHALL provide a Research view (filterable by type, tag, and open questions, with live scene keyword auto-suggestions) and a Statistics & Validator Dashboard displaying session WPM, daily word progress, act/POV/status breakdowns, emotion/intensity pacing sparklines, and clickable `PlotValidator` diagnostics that jump to the affected scene.

#### Scenario: Click a PlotValidator warning to jump to the affected scene
- **WHEN** the Statistics & Validator Dashboard lists a setup/payoff or timeline warning and the user clicks that diagnostic row
- **THEN** the TUI navigates directly to the affected scene in the Manuscript or Timeline view
