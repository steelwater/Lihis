# Canon Policy

Adapted from [Terminal Lore's canon policy](https://github.com/steelwater/terminal-lore/blob/main/docs/canon-policy.md).

## Status Values

- `canon` — accepted source-of-truth lore.
- `draft` — usable but evolving or awaiting approval.
- `apocrypha` — alternate or abandoned ideas.
- `contradiction` — known continuity conflict that needs resolution.

## Entry Metadata

```yaml
---
id: unique-entry-id
title: Entry Title
type: concept | entity | faction | location | event | artifact | continuity
status: canon | draft | apocrypha | contradiction
tags: []
related: []
---
```

Continuity belongs in `lore/`; sequential fiction belongs in `story/`; in-universe recovered artifacts belong in `book-of-memories/`; fictional websites and other interactive worldbuilding belong in `world/`. Maintain matching indexes in `data/`. Do not invent missing dates or convert an unresolved explanation into canon. Keep real historical research separate from alternate-history inference and fictional evidence.

## Lihis Event Names

LIHIS 00 is the initiating temporal displacement. Future event codenames use a number and a name associated with a person, family, place or cultural aspect. Example labels do not establish events. Only LIHIS 00 is currently numbered and canonical.

## Parent Universe

Lihis maintains its own timeline. The Final Log in Terminal Lore records the direct connection through LIHIS 00; do not automatically transplant all Lihis events into the parent continuity.

## Development Workflow

Track unanswered research and story-development questions as individual GitHub issues, not as a separate lore document. A question is not an assertion of canon. When an answer is approved, update the relevant lore, story and indexes as needed and close the issue with a link to the change. Chapters and fictional website copy can be draft even when their underlying facts are canon. Preserve the pre-Lihis website as its own edition; do not overwrite it with post-Lihis services.
