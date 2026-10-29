# Spec Delta

## Purpose

Provides prose entity mention detection, narrative continuity and pacing validation, 2D force-directed graph modeling, and token-budgeted context assembly for AI-assisted writing and editing.

## ADDED Requirements

### Requirement: Explicit and Plain-Text Entity Mention Scanner
The system SHALL scan scene bodies and captions for both explicit `[[wikilinks]]` and unlinked plain-text mentions of Characters, Locations, Worlds, and Codex entries using longest-match-first matching, canonical alias/nickname resolution, per-entry `case_sensitive` rules, `exclude_terms` suppression, and per-scene `ignored_detections`.

#### Scenario: Detect alias mention while respecting exclude terms and case sensitivity
- **WHEN** a Codex entry `"Saint"` has `case_sensitive: true` and `exclude_terms: "Dawnguard Saint"`, and a Character `"Kaelen"` has nickname `"Kael"`
- **THEN** scanning `"Kael met the Dawnguard Saint and a saint before speaking to the Saint"` detects `"Kaelen"` (via `"Kael"`) and `"Saint"` (only from the capitalized `"the Saint"` occurrence), ignoring `"Dawnguard Saint"` and lowercase `"a saint"`

#### Scenario: Suppress per-scene ignored detections
- **WHEN** a scene lists `"Sunblade"` in its `ignored_detections`
- **THEN** the scanner excludes `"Sunblade"` from the scene's unlinked mention suggestions

### Requirement: Narrative Continuity, Structure, and Pacing Validator
The system SHALL validate a project's scenes across 7 diagnostic suites (`Timeline`, `Timeline Gaps`, `Characters`, `Plotlines`, `Setup/Payoff`, `Structure`, and `Pacing`) and emit structured diagnostics with severity (`error`, `warning`, `info`), category, message, and affected scenes.

#### Scenario: Detect duplicate sequences, date inversions, and unflagged timeskips
- **WHEN** two scenes share the same sequence number, or a `linear` scene has an earlier `story_date` than its predecessor, or two consecutive `linear` scenes have a `story_date` gap of 7 or more days without a `timeskip` mode
- **THEN** the validator emits a `warning` for duplicate sequences and date inversions, and an `info` diagnostic for the unflagged multi-day gap

#### Scenario: Detect character disappearance and single-scene characters
- **WHEN** a project has at least 5 scenes and a character appears in Scene 1 and Scene 10 with a gap exceeding `max(5, floor(total_scenes * 0.4))` scenes
- **THEN** the validator emits a `warning` identifying the character and the scene span of their disappearance

#### Scenario: Detect plotline act gaps and broken setup/payoff links
- **WHEN** a plotline tag appears in Act 1 and Act 3 but has zero scenes in Act 2, or Scene A references a `payoff_scene` that either does not exist, lacks a reverse `setup_scenes` reference, or occurs earlier in reading order than Scene A
- **THEN** the validator emits a `warning` for the missing Act 2 plotline presence, an `error` for non-existent setup/payoff targets, and a `warning` for missing reverse links or inverted setup/payoff order

#### Scenario: Detect act imbalance, sharp intensity drops, and monotonous emotion runs
- **WHEN** one act has at least 3x as many scenes as another act, or two consecutive non-dream/mythic scenes drop in `intensity` by 6 or more points, or 5 consecutive scenes share the same `emotion`
- **THEN** the validator emits `info` diagnostics under `Structure` and `Pacing`

### Requirement: 2D Force-Directed Graph Engine
The system SHALL compute 2D force-directed node layouts (repulsion, spring edge attraction, center gravity, and collision separation) for both a Character Relationship Map (`ally`, `enemy`, `romantic`, `family`, `mentor`, `other`) and a Unified Story Graph (`character`, `scene`, `location`, `prop`/`codex` nodes with `appears-in`, `located-at`, `uses-prop`, `setup-payoff`, and relationship edges).

#### Scenario: Build and step force-directed graph with category filtering
- **WHEN** the graph engine builds a Unified Story Graph or Character Relationship Map and steps the physics simulation with specific edge or entity types hidden
- **THEN** the engine outputs bounded node positions `(x, y)`, node weights, and visible directed/undirected edges without overlapping nodes

### Requirement: AI Context Assembly and Safe Mutation Hooks
The system SHALL build structured, token-budgeted context packs for a target scene or entity (combining beat context, neighbor synopses, temporally resolved character profiles and relationships, hierarchical location context, auto-detected codex entries, research notes, and continuity warnings) and SHALL wrap AI-initiated mutations in automatic snapshots and undo records.

#### Scenario: Assemble temporally accurate context pack for a scene
- **WHEN** `ContextAssembler` is invoked for Scene `"02-04"` with a token/character budget
- **THEN** it returns a structured context object containing the scene's beat, POV character profile, participating characters with their relationships resolved specifically at Scene `"02-04"`, the location breadcrumb hierarchy (`World > Parent > Location`), codex entries mentioned in the scene, and prioritized truncation when the budget is exceeded

#### Scenario: Apply AI-proposed scene or character mutation with automatic rollback point
- **WHEN** an external or AI caller submits a structured scene revision or character update through the mutation hook
- **THEN** the system automatically records a pre-mutation snapshot and undo stack entry before persisting the changes
