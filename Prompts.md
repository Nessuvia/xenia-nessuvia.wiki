# Prompts

A prompt stack is an ordered list of blocks. Each block contributes one piece of the request, and
the stack is the whole request. This replaces the preset-with-fixed-slots arrangement you may be
used to: there is no fixed set of positions, only the order you put the blocks in.

One stack is globally active for chats, and a chat can override it with a stack of its own. A
multiplayer session always sets its own, so a session's stack cannot leak into ordinary chats.
Write mode has a separate globally active stack. Chat stacks and story stacks share a table but
never mix.

## Blocks

A block has a label, a role (`system`, `user` or `assistant`), and a source. The source is what
decides where its text comes from:

- **Text**: whatever you type, with `{{tokens}}` substituted. See [[Prompt tokens|Prompt-tokens]].
- **Character description / personality / scenario / example dialogue**: the card fields. The
  description resolves the active alternate description if there is one.
- **Character system prompt / post history**: the card's `system_prompt` and
  `post_history_instructions`. On these two the block's own text is the fallback used when the
  character has neither, and is what `{{original}}` resolves to.
- **Persona description**: the active persona's description.
- **Author's note**: the chat's note, skipped when empty. Chat stacks only.
- **World info**: the speaking character's matched lorebook entries, skipped when nothing matched.
- **Chat history**: mandatory, exactly one per chat stack.

Story stacks have their own sources: **cast**, **story context** (mandatory, exactly one),
**chapter guide**, and **story trailing**. See [[Write]].

## What a block can do

- **Disabled** contributes nothing, children included, while keeping its place in the stack.
- **Toggleable** exposes the block as an on/off checkbox in the chat's Prompt panel, so it can be
  switched per chat without opening the editor.
- **Info** is the tooltip shown on that control, where the stack author explains what the block is
  for.
- **Options** turn a text block into a set of named variants; two or more makes it a picker in the
  chat's Prompt panel.
- **Children** make a block a container. Text before, children newline-joined in the middle, and a
  closing text after, which is how you build a `<characters> … </characters>` wrapper. Children
  inherit the parent's role. Chat history cannot be nested.
- **Input** attaches a control to the block. Today that is a range: one thumb, or two for a span,
  with `{{blockVal}}` and `{{blockVal2}}` resolving to the values inside the block's own text.
- **Depth**, on an author's note block, injects it N messages from the end instead of at the
  block's position in the stack.

## Conditions

Text inside a block can branch on `[if name]` / `[elseif]` / `[else]` / `[endif]`, with `[if not
name]` for the negation. The available conditions are `narrator` (the speaker this turn is the
multiplayer Narrator) and `char1`…`char4` (that cast slot is filled).

A directive only counts when the whole trimmed line is one. Prose on the same line reads as literal
text, the same forgiveness an unknown `{{token}}` gets.

## Preview and budget

The stack editor previews the assembled prompt with token counts. History is trimmed to fit from
the oldest end, never reordered, and the preview names the messages that fell out rather than just
counting them. The budget comes from the connection's context limit, its reply reserve, and a
safety margin percentage, none of which are sent as request fields.

## A note on scope

Picking an option or flipping a toggle inside a chat's Prompt panel writes back to the shared
stack, so the next new chat inherits it. That is worth knowing before you tune a stack mid-chat.
