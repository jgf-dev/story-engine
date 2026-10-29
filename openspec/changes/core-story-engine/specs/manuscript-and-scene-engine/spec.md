# Spec Delta

## Purpose

Manages manuscript structure, scenes, beat-sheet frameworks, scene templates, timeline modes, setup/payoff links, writing session metrics, and Markdown import/export.

## ADDED Requirements

### Requirement: Scene Lifecycle and Narrative Metadata
The system SHALL manage scenes with narrative metadata (`title`, `subtitle`, `act`, `chapter`, `sequence`, `chronological_order`, `pov`, `characters`, `location`, `timeline`, `story_date`, `story_time`, `timeline_mode`, `timeline_strand`, `status`, `conflict`, `emotion`, `intensity`, `tags`, `setup_scenes`, `payoff_scenes`, `codex_links`, `beatsheet`, `arc_anchor`, `inactive`, `synopsis`, `notes`, `body`, `wordcount`, and `charcount`).

#### Scenario: Automatically compute word and character counts excluding comments and markup
- **WHEN** a scene body is created or updated with Markdown headings, wikilinks (`[[Character]]`), formatting markers, and optional inline comments (`%% comment %%`) or checklists
- **THEN** the system recalculates `wordcount` and `charcount` according to the active exclusion settings and updates the `modified` timestamp

#### Scenario: Sort scenes by reading order or chronological order
- **WHEN** a user queries scenes sorted by reading order versus chronological order
- **THEN** reading order sorts by `act` (`Prologue`/0 first, numeric acts 1..98, `Epilogue`/99 last), `chapter`, and `sequence`, while chronological order sorts by `chronological_order` and `story_date`/`story_time`

### Requirement: Built-in Beat Sheet Structures and Scene Templates
The system SHALL provide 7 built-in story structure beat sheets (*Save the Cat*, *3-Act Structure*, *Hero's Journey*, *Seven-Point Story Structure*, *Story Circle*, *Romancing the Beat*, and *27 Chapter Method*) and 5 built-in scene templates (*Blank*, *Action Scene*, *Dialogue Scene*, *Flashback*, and *Opening Chapter*).

#### Scenario: Initialize or map a project to a beat sheet structure
- **WHEN** a user selects the *Save the Cat* or *Hero's Journey* beat sheet for a project
- **THEN** the project's acts, chapters, and beat descriptions are populated from the selected template and scenes can be assigned to specific beats

#### Scenario: Create a scene from a scene template
- **WHEN** a user creates a new scene using the *Action Scene* template
- **THEN** the new scene is pre-populated with default fields (`emotion: "tense"`) and the structured Markdown headings (`## Goal`, `## Conflict`, `## Action`, `## Outcome`)

### Requirement: Scene Filtering, Grouping, and Setup/Payoff Linking
The system SHALL support filtering scenes by status, act, chapter, POV, participating character, location, timeline mode/strand, tag/plotline, and full-text query, and grouping scenes by act, chapter, status, POV, location, or timeline strand.

#### Scenario: Bidirectional setup and payoff scene tracking
- **WHEN** Scene A lists Scene B in `payoff_scenes`
- **THEN** the query service exposes the setup-to-payoff link between Scene A and Scene B for inspection and plot validation

### Requirement: Writing Session and Target Analytics
The system SHALL track live writing sessions (session start word count, net words written, session duration, words per minute) and daily/project word-count targets, including deadline pace calculation and prose metrics (dialogue percentage, sentence/paragraph counts, reading time).

#### Scenario: Track net words written and WPM during a writing session
- **WHEN** a user starts a session at 10,000 total project words and edits scenes until the total reaches 10,600 words after 20 minutes
- **THEN** the writing tracker records +600 session words, 30 WPM, and updates today's daily word history

### Requirement: Markdown Manuscript Compilation and Lorebook Import/Export
The system SHALL export compiled manuscripts to Markdown (ordered by Act and Chapter with configurable scene separators and optional frontmatter/synopsis inclusion) and SHALL support importing and exporting project scenes and codex/character/location entries as Markdown files with YAML frontmatter.

#### Scenario: Compile active scenes into a single Markdown manuscript
- **WHEN** a user exports the project manuscript to Markdown with scene separator `"* * *"` and `exclude_inactive=True`
- **THEN** the system outputs a single Markdown document containing all active scenes in reading order, grouped by Act and Chapter headings and separated by `"* * *"`

#### Scenario: Round-trip import and export of Markdown lorebook and scene files
- **WHEN** a directory of Markdown files with YAML frontmatter (`type: scene`, `type: character`, `type: location`, `type: world`, or codex types) is imported into the SQLite store and subsequently exported back to Markdown
- **THEN** all structured metadata fields, relationships, codex links, universal fields, and Markdown bodies are preserved without loss
