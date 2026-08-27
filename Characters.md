# Characters

Characters do not have a tab of their own. The library, the picker and the editor all live inside
the [[Chat]] tab.

## The card

The familiar fields are all here: name, description, personality, scenario, first message, example
dialogue, alternate greetings, plus the card's `system_prompt` and `post_history_instructions` (the
UJB/jailbreak). Creator notes, creator and character version are stored as metadata and are never
sent to the model.

Two fields go beyond the card spec:

- **Display name.** What lists, the character page and chats show. `{{char}}` and the payload sent
  to the model always use `name`, so a display name changes what you see and nothing the model
  sees.
- **Alternate descriptions.** Named variants of the description field. One is active at a time, and
  the active one is what the description block and `{{charDescription}}` resolve to.

The original parsed card is kept untouched alongside the fields, so re-exporting does not lose the
parts this app does not use.

## Importing

PNG character cards import directly, and there is a URL import for fetching a card by link. Import
also brings a card's `character_book` in as a lorebook.

## Lorebook

Lorebook entries belong to a character. Each entry has trigger keys matched case-insensitively, an
insertion order among matches, an always-on flag (the card's `constant`), and an optional scan
depth, meaning how many trailing messages to search for its keys. An entry with no depth of its own falls
back to the book's, then to the default.

Entries reach the model through a `worldInfo` block in the stack, and the block is skipped when
nothing matched. The book carries a token budget, from the card's `token_budget`, capping the whole
injected block.

Card fields this release does not act on (`secondary_keys`, `selective`, `priority`, `probability`
and `position`) are preserved on the entry so import and re-export round-trip them.

## Avatars and gallery

An avatar is stored as the original uploaded image plus a crop rectangle, not as a cropped copy.
The crop is applied when it is drawn, so you can re-frame it later and the gallery can still show
the whole picture. The crop dialog is where you set it.

The gallery holds externally hosted image URLs. Nothing is downloaded or stored locally.

## Per-character overrides

A character can override sampler values and context settings from the connection, and can carry
its own text colours for the chat (text, emphasis, bold and quotes), with any left blank falling
through to the palette. Overrides layer chat over character over connection, so the narrowest one
set wins.
