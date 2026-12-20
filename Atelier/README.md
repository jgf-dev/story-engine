# Atelier

**A guided studio. Choose creative preferences instead of hunting a giant prompt catalog.**

Atelier is a SillyTavern Chat Completion preset for people who would rather set stakes, romance, violence, humor, pacing, POV, and world logic than engineer a wall of modules. Preference headers stay on; individual dials stay off until you pick one.

**Current release:** `Atelier 2.1.json`  
**96 prompts** · **29 enabled by default** · **33 embedded regex scripts** · **2 prompt-order profiles**

## What Atelier is built around

### Preference surface

Interview-style headers ask one question at a time (stakes, explicitness, violence, romance, humor, length, sensory density, mood, POV, agency, dialogue vs prose, world depth, character change, world logic, text look). Enable **one option under each header** that the current story needs. Leaving a header unanswered is valid: the shipped core still runs.

### First-person player voice (2.1)

The 2.1 rewrite moves core framing from third-person system instructions to a first-person register: the player tells the author what they actually want. `🎭 The Premise` is the always-on contract for that voice.

### Living world, not a setup scene

`🧬 Living World` is always-on CORE. It absorbed the old `🎬 Story Initialization` beat: group-scene focus, narrator rhythm, subtext, and persistent grudges/threads. `🎲 RP Logic` is the shipped world-logic default — it borrows physics per scene (anime / video game / romance / grounded) instead of locking a single genre. `✨ Genre Logic` still exists; it is no longer the default selection.

### Prose contract

`✍️ The Prose Contract` (renamed from “No Slop”) is a short set of “what the writing owes me” tests, not a 28k ban-list.

## Shipped defaults

Leave these on for the first session:

- Core: Premise, Variable Init, Writing Style Library, Character Anchor, Dynamic Progression, Living World, Databank, Atelier Core Pack, Prose Contract
- Preferences: `🎲 RP Logic` (the default world-logic selection) and all preference **headers** (the questions). Do not enable every answer under a header.

Optional and off by default: Unrestricted Content, Settings Reminder, Chain of Thought, Scene Scratchpad, and every other preference dial (for example `🔥 I Live For Smut`, `📚 Write Me A Novel`, `👤 Your POV`).

## Preference dials

Enable at most one option per question:

| Question | Options |
| --- | --- |
| How high are the stakes? | More Stakes · Stakes? Meh. · Less Stakes |
| How explicit do you want it? | I Live For Smut · I'm Here For Smut · Smut? Skip It |
| How graphic should violence be? | Give Me The Blood · Violence Is Fine · Keep It Clean |
| How much romance? | Slow Burn Forever · Romance Welcome · Skip The Romance |
| Should it make you laugh? | Make Me Laugh · Occasional Laughs · Dead Serious Only |
| How long should responses be? | Write Me A Novel · Medium And Steady · Keep It Punchy |
| How vivid do you want it? | Drown Me In Sensation · Some Grounding · Don't Bog Me Down |
| What's the mood? | Grimdark All The Way · Heavy and Real · Balanced Tone · Warm And Soft |
| Whose eyes are we in? | Your POV · Their POV · Author POV |
| Who drives the story? | I Take The Wheel · Collaborative · Take Me For A Ride |
| Dialogue or prose? | All Banter All Day · Mix It Up · Show Don't Tell |
| How deep into the world? | Tell Me Everything · Some Texture · Just The Scene |
| Do characters change? | Watch Me Grow · Growth Happens · Set In Stone |
| What logic does the world run on? | Literary · Grounded · Genre Logic · Anime · Video Game (**RP Logic is the shipped default, separate from these dials**) |
| How should the text look? | Character Colours · Immersive Formatting · Plain Text |
| How does the world treat you? | Make Me Believe It · Honest World · Wind At Your Back |

[NemoPresetExt](https://github.com/NemoVonNirgend/NemoPresetExt) is recommended so headers, tooltips, and mutual exclusion are browsable.

## Quick start

1. Download `Atelier 2.1.json`.
2. Import it as a Chat Completion preset in SillyTavern or a compatible frontend.
3. Keep the shipped enabled stack for the first session.
4. Pick **one** answer under a preference header only when that axis matters.
5. Do not strip `extensions.regex_scripts` when editing or sharing the JSON. Atelier ships 33 regex scripts used for display and cleanup.

Sampling in the JSON: `temperature` 1, `openai_max_context` 2,000,000, `openai_max_tokens` 64,000. Provider limits still apply.

## 2.1 notes

From `Archived Prompts/CHANGELOG.md`:

- Added always-on `🧬 Living World` and default `🎲 RP Logic`.
- Premise rewritten in first-person player voice.
- `✍️ No Slop` → `✍️ The Prose Contract` (ban-list → self-tests).
- Removed `🎬 Story Initialization` (absorbed into Living World + Premise).

## Repository layout

```text
Atelier/
├── Atelier 2.1.json      # Importable preset
├── README.md
├── Prompts/              # Current preset split into readable prompt files
├── Archive/              # Older complete preset releases
└── Archived Prompts/     # Extracted prompts, INDEX, CHANGELOG
```

Import the JSON to play. Use `Prompts/` and `Archived Prompts/` to read, search, and diff. Version history for 1.2 → 2.0 → 2.1 lives in `Archived Prompts/CHANGELOG.md`.

## Best suited for

Atelier is strongest when you want guided creative controls rather than Engine-scale catalogs or Magpie-scale ensemble machinery. Start here if the question is “what kind of story do I want?” rather than “which of 400 prompts should I toggle?”
