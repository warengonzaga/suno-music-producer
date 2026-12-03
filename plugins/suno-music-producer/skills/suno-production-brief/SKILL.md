---
name: suno-production-brief
description: Create or update a reusable song-specific Suno production brief when the user asks to document a song, save its production recipe, maintain a brief, or generate a song using its production brief.
---

# Suno Production Brief

## Find the approved material

Identify the song and version from the active project. Read its existing production brief and approved lyrics, Style, and production decisions. Use the user's latest explicit changes for the named song. Preserve approved lyric lines, section order, repetitions, and ad-libs. Mark missing or provisional choices clearly and ask only about gaps that block a usable brief. When approved sources conflict and the latest decision is unclear, surface the conflict before replacing anything.

## Capture the recipe

Use the project's format when it has one. Keep the Suno input fields distinct and copyable:

- **Title and track setup.** Include the song version, source clip and workspace when applicable, tempo and key when known, model, and the exact approved saved voice or vocal direction. Keep the saved voice selection distinct from vocal performance cues. A voice selection does not guarantee an exact percentage match. If the available Suno fields offer no voice-match percentage, explain that and keep other controls under their actual names.
- **Style.** Keep the approved song-wide prompt verbatim unless the user requests a change. Record arrangement, transitions, performance, and production cues in Style or the appropriate Lyrics headers. Keep notes that are useful for future edits outside the copyable fields.
- **Lyrics.** Include the complete approved lyrics with bracketed directions for vocal delivery or instrumental treatment, instrumentation, and energy or groove in every musical section. Repeat full directions for each recurrence. Add missing directions using approved production decisions while preserving the lyric lines and section order. Flag directions that still need approval.
- **Exclusions and controls.** Record the approved settings using the user's format and supported Suno fields. Use a separate Excluded Styles field only when preferred and supported. Check live schemas when available before claiming current support. If support cannot be checked, retain the approved intent and mark the setting for verification before generation.

## Save and maintain the brief

When the user asks to document or retain the recipe, update the existing brief for that song or save it in the requested destination or the project's established song documentation location. Use a song-specific Markdown filename when starting a file without an established naming convention. If no project destination is available, return the brief in chat and report where it can be saved once a destination is available.

Edit only the approved changes and any directly affected production directions. For a lyric edit, update the affected lines and any approved repetitions. For a Style edit, check section directions and exclusions for conflicts while preserving lyric wording. Compare the result with the previous brief and surface conflicts that would require changing another approved choice. Report what changed and where the brief was saved.

For subsequent generations of the same song, use the approved brief as the input to the [Suno Music Producer workflow](../suno-music-producer/SKILL.md). Creating, updating, or retrieving a brief never authorizes a generation. Generation requires a user request and the producer preflight.

## When generation is requested

If the user asks to generate or regenerate a song using its production brief, prepare or update the brief first, then hand off the exact approved Title, Style, Excluded Styles, Lyrics, source, workspace, voice, model, and controls to the Suno Music Producer workflow. The producer uses that brief as its canonical generation input and completes its live preflight before calling Suno. Do not generate when the user only asks to create, inspect, or update a brief.
