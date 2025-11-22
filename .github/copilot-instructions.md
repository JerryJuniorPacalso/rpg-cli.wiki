# Copilot Instructions for rpg-cli.wiki

This repository is a knowledge base for an RPG world, primarily composed of Markdown files. It does not contain code, but rather structured lore, bestiaries, and world-building documentation. AI agents should focus on content organization, clarity, and consistency when editing or expanding this wiki.

## Big Picture Architecture
- The project is a flat Markdown wiki. Each `.md` file represents a major topic (e.g., world setting, bestiary, story ideas).
- There are no build, test, or debug workflows. The main workflow is editing and organizing Markdown files.
- All content is intended for human readers and game designers; maintain a clear, accessible style.

## Project-Specific Conventions
- Use clear section headings (`#`, `##`, `###`) to organize content within each file.
- Cross-reference related topics using Markdown links (e.g., `[Monster Classification Table](Monster-Classification-Table.md)`).
- When adding new creatures, stories, or settings, follow the format and style of existing entries for consistency.
- Avoid duplicating information across files; instead, link to canonical sources.
- Use tables for structured data (e.g., monster stats, classifications).

## Integration Points
- No external dependencies or code integrations are present.
- All files are local Markdown documents; no automation or scripting is required.

## Examples
- To add a new class, update `lore/character-classes/Combat.md` and reference it in `lore/world/Races.md`.
- To expand world lore, edit `lore/world/<topic>/` and link to other relevant files.

### Key Files - File Index
- `Home.md`: Repository index and navigable map of files.

### Key Files - Contributor Docs
- `Documentation-Guide.md`: Authoring conventions and documentation guidance.

## Key Files - World & Lore
- `lore/world/Ecosystem.md`: Core world ecosystem and creature interactions.
- `lore/world/Setting.md`: Core world lore and crystal system (stress/implosion mechanics).
- `lore/world/Races.md`: Racial descriptions, culture, and class tendencies.

### Key Files - Stories
- `story/Solari-Story.md`: Concise Solari-focused story seed and design notes.
- `story/Solari-Story-Detailed.md`: Expanded Solari story with beats, missions, and lore alignment.

### Key Files - Class & Profession
- `lore/character-classes/Combat.md`: Combat focused master skill tree.
- `lore/character-classes/Non-Combat.md`: Non-combat master skill tree (maintenance, crafting, cooking, civic professions).

### Key Files - Gameplay
- `gameplay/Player-Actions.md`: Player-facing guidance for rituals, time costs, and crystal maintenance actions.
- `gameplay/World-Time-System.md`: The in-world clock, festival cycles, and time-based event triggers.

### Directory-format note
- Deep or split content is organized under `lore/` (for example, `lore/character-classes/` contains per-class breakdowns such as `Combat.md` and `Non-Combat.md`).
- When adding new detailed content, prefer `lore/<topic>/` subfolders and add a single-line reference to the root-level summary file.

## AI Agent Guidance
- Prioritize clarity, organization, and consistency.
- Use Markdown best practices for headings, links, and tables.
- When in doubt, follow the format of existing entries.
- Ask for user feedback if a new section or pattern is unclear.

## Files to Ignore
- Do not suggest edits to files that have been deleted or marked for removal.
- Ignore files in the `draft` or `archive` folders unless explicitly requested.