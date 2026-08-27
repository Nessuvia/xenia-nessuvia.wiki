# Chat

The main tab. A chat is a character (or several) plus its message history, and the character
library lives inside this tab rather than in a tab of its own; see [[Characters]].

## Solo and group

A chat has a participant list. With one character it behaves the way a solo chat does anywhere
else. Add more and it becomes a group: replies go round-robin through the roster, and the roster
bar across the top is how you see who is in it.

Two knobs change how the round robin runs. **Respond with** pins one character so only they answer
your messages, until you clear it. **Self reply** keeps the rotation going after your message
instead of stopping at one reply, with a count for how many characters answer each of your turns.
That count is capped at the roster size, so nobody speaks twice in a row. Clicking a roster avatar always
triggers that character manually, whatever the settings say.

Turns are labelled with who said them in a genuine group. You can force labels on in a
one-character chat too, which is what a multiplayer session does: several people are speaking even
when one character replies.

## Messages

Every assistant message can be regenerated, and each regeneration is kept as a swipe on the same
message rather than replacing it. You can page between swipes, delete individual ones, and delete
the message. If the model returned reasoning, it is stored per swipe and shown as a separate
collapsible block. It is never fed back into history on later turns.

Editing a message rewrites what is stored. Everything else that changes how text looks, such as
find and replace or tag hiding, happens at render time only. The stored text is always
exactly what was typed or streamed.

**Rewrite** re-rolls a message with an instruction attached, so you can ask for a shorter version
or a different tone instead of rolling the dice again blind.

A **delete range** dialog removes a span of messages at once, rather than one at a time.

## The sidebar

Opening a chat takes the left rail over: the module links are replaced by that chat's settings until
you leave. Sections, all collapsible:

- **Author's Note**: the note and its depth.
- **Prompt Options**: which blocks in the active [[prompt stack|Prompts]] are switched on for this
  chat, plus any options and range inputs the stack's author exposed.
- **Parameters**: sampler overrides for this chat.
- **Palette**: the appearance for this chat.
- **Chat Settings**: title, chat width, and the rest of the per-chat knobs.
- **Find & Replace** and **Tags**: the display rules from [[Settings]], editable in place.
- **Group Settings**: self-reply and replies-per-message. Only in a group.
- **Prompt preview**: only when debug mode is on.

Bookmarked chats hang under the Chat link in the rail when no chat is open.

## Author's note

Each chat carries an author's note and a depth, in messages from the end. Where it lands is up to
the stack: the note reaches the model through an `authorNote` block, and if that block sets a depth
the note is injected that far from the end of history instead of sitting where the block sits.

## Bookmarks and tags

Chats can be bookmarked, which pins them to the sidebar. Characters carry free-text tags; the first
tag is the character's group heading in the picker's grouped view, and there is a tags page for
managing them in bulk.

## Slash commands

The composer takes a small set of commands, listed on [[Slash commands|Slash-commands]]. A `/` in
the first column opens the menu; `//` escapes it.

## Blips

When a reply finishes while you are on another screen, the character is marked in the sidebar and a
short tone plays. It is a reminder rather than an inbox: no count, no per-chat detail, just "this
one said something since you looked".

## Prompt inspector

Every generated swipe stores a snapshot of the request that produced it, and the inspector shows
it. That is the answer to "what did the model actually get", including which lorebook entries fired
and what fell out of the context window.
