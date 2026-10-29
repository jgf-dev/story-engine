# Spec Delta

## Purpose

Provides relational persistence, schema customization, and entity lifecycle management for series, projects, characters, relationships, worlds, hierarchical locations, codex categories, universal fields, research posts, snapshots, and undo/redo history.

## ADDED Requirements

### Requirement: Series and Project Management
The system SHALL store and manage multi-book series and individual book projects, allowing projects within a series to share a common worldbuilding codex while maintaining book-specific scenes, metadata, and entity scoping.

#### Scenario: Create and link a project to a series
- **WHEN** a user creates a series and associates multiple book projects with that series
- **THEN** the system persists the series book order and exposes all characters, worlds, locations, and codex entries in the shared series scope to each member project

#### Scenario: Scope a codex or character entry to specific books
- **WHEN** an entity specifies a list of associated books within a series
- **THEN** book-filtered queries return only entities matching the active book or entities marked as series-wide

### Requirement: Character Profiles and Role Scoping
The system SHALL persist structured character profiles covering identity, physical appearance, personality, motivations, strengths, flaws, fears, beliefs, memories, secrets, character arc, habits, props, notes, and role assignments optionally scoped by book or plotline.

#### Scenario: Store character with plotline-scoped and book-scoped roles
- **WHEN** a character is saved with role `"Protagonist"` in Book 1 and role `"Mentor"` in Book 2 on plotline `"main-arc"`
- **THEN** querying the character's roles returns both structured role assignments as well as a deduplicated primary role summary

#### Scenario: Auto-extract inline prop and location tags from character fields
- **WHEN** a character's `residency` or `locations` fields contain `#GlassCastle` and profile fields (`props`, `habits`, `appearance`, `notes`, or custom fields) contain `#Sunblade`
- **THEN** the system extracts `GlassCastle` as an associated location tag and `Sunblade` as an associated prop tag unless overridden by explicit tag-type mappings

### Requirement: Character Relationship Graph and Temporal History
The system SHALL manage character relationships across 8 categories (`family`, `romantic`, `social`, `conflict`, `guidance`, `professional`, `story`, `custom`) with automatic bidirectional inverse resolution for two-way relationships and temporal relationship history anchored by either scene range (`from_scene`, `to_scene`) or story date range (`from_date`, `to_date`).

#### Scenario: Two-way inverse relationship resolution
- **WHEN** Character A defines a two-way relationship `{category: "guidance", type: "mentor", target: "Character B"}`
- **THEN** querying Character B's effective relationships automatically includes `{category: "guidance", type: "mentee", target: "Character A"}`

#### Scenario: Symmetric and asymmetric family and conflict relationships
- **WHEN** Character A defines `{category: "family", type: "parent", target: "Character B"}` and `{category: "conflict", type: "blackmailer", target: "Character C", two_way: false}`
- **THEN** Character B receives the inverse `child` relationship toward Character A, while Character C does not receive a symmetric blackmailer relationship unless explicitly defined

#### Scenario: Temporal relationship state at a specific scene or story date
- **WHEN** Character A and Character B have a relationship history entry `{category: "social", type: "ally", from_scene: "01-01", to_scene: "02-05"}` and `{category: "conflict", type: "enemy", from_scene: "02-06"}`
- **THEN** querying active relationships at scene `"01-03"` returns `ally` and querying at scene `"03-01"` returns `enemy`

### Requirement: Worlds and Hierarchical Locations
The system SHALL persist top-level Worlds (with geography, culture, politics, magic/technology, beliefs, economy, and history) and Locations linked to a World and an optional parent Location, supporting arbitrary parent-child nesting with cycle-safe breadcrumb path generation.

#### Scenario: Resolve hierarchical location display path with cycle protection
- **WHEN** Location `"Throne Room"` has parent `"Royal Palace"` which has parent `"Capital City"` in World `"Aethelgard"`
- **THEN** the system resolves the full display path as `"Capital City > Royal Palace > Throne Room"` and halts traversal safely if a circular parent reference is encountered

### Requirement: Built-in and Custom Codex Categories
The system SHALL provide 6 built-in codex categories (`items`, `creatures`, `lore`, `organizations`, `culture`, `systems`) with category-specific structured fields, allow users to define custom codex categories with custom icons and fields, and attach linking and matching rules (`entry_type`, `aliases`, `case_sensitive`, `exclude_terms`) to every codex, character, world, and location entry.

#### Scenario: Manage built-in and custom codex entries with entity references
- **WHEN** a user creates an `items` entry with `owner` referencing a Character and a custom `"Spells"` codex category entry
- **THEN** the system validates and stores the category-specific fields, resolves entity references, and indexes the entry's name and aliases for search and mention scanning

### Requirement: Universal Field Templates
The system SHALL allow users to define, reorder, and persist Universal Field Templates (`text`, `textarea`, `dropdown`, `multi-select`, `checkbox`, `number`) scoped to any entity category and section, including dynamic option lists sourced from other entity collections.

#### Scenario: Apply universal field template with default value and ordering
- **WHEN** a user adds a `dropdown` universal field `"Magical Affinity"` to the Character `"Identity"` section and reorders it relative to built-in fields
- **THEN** all character records expose the custom field in the merged section order and persist values against the template's unique identifier

### Requirement: Research Posts and Open Question Tracking
The system SHALL store project research posts categorized by type (including `note` and `question`), tags, source URLs, and resolution status, and SHALL support keyword auto-suggestion and open-question counting.

#### Scenario: Track unresolved research questions and auto-suggest relevant posts
- **WHEN** a project has 3 research posts of type `question` (2 unresolved, 1 resolved) and a scene contains keywords matching a research post's title or tags
- **THEN** the open question count reports `2` and auto-suggestion returns matching research posts ranked by keyword match score

### Requirement: Undo/Redo Stack and Snapshots
The system SHALL maintain a bounded 50-step Undo/Redo stack for entity and scene mutations (`create`, `update`, `delete`) and support named point-in-time scene snapshots with word-count delta tracking and restoration.

#### Scenario: Undo and redo a scene or entity update
- **WHEN** a user updates a scene's metadata or prose, invokes `undo`, and then invokes `redo`
- **THEN** `undo` restores the exact prior field values and `redo` reapplies the updated values while maintaining a maximum stack depth of 50 operations

#### Scenario: Save and restore a scene snapshot
- **WHEN** a user or automated assistant creates a snapshot labeled `"Before AI Rewrite"` on a scene and later restores that snapshot
- **THEN** the system preserves the snapshot's timestamp, word count, and body, and restoring it reverts the scene body while recording an undoable update
