# Ask

A single scratchpad conversation, outside any chat. There is no card, no persona, no lorebook and
no prompt stack: the request is a system message, the transcript, and a suffix appended after each
message. All three are global settings, because there is one Ask conversation rather than a list of
them.

Ask turns are the same kind of record chat messages are, so everything the chat message UI does
works here: swipes, regenerate, rewrite, edit, delete, reasoning, and the prompt inspector.

Starting a new Ask erases the old one. It is a scratchpad, not a history.

## Answering as a character

Ask can be framed as a character. Pick one and its `{{char}}` tokens resolve against that card,
with a separate assistant prompt framing the answer. The shipped default tells the character it is
speaking through a language model and to answer in its own voice rather than sliding into a generic
assistant register; you can replace it. `{{user}}` has nothing to resolve against here, so it is
left in the text as-is.

Ask is an icon button on the sidebar rail rather than a listed module link.
