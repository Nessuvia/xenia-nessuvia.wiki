# Slash commands

The chat composer takes a small set of commands. A `/` in the very first column opens the menu;
`//` escapes it, so `//me` sends a message that starts with a slash.

An unknown command name is not an error. It sends verbatim, so a message that happens to open with
a slash is never eaten.

## Commands

**`/sendas <character> <text>`**: post a message as a character in this chat.

**`/noreply <text>`**: post your message without a reply.

## The menu

While you are typing the command name, the popup lists commands filtered by prefix. Once the name
is complete and the command takes a character, the list becomes the chat's roster, filtered the
same way. Accepting an item writes it back into the draft.

Character names can contain spaces, so the match is greedy and longest-first, meaning "Annabelle"
wins over "Anna". It also respects a word boundary, so "Anna" does not swallow the front of a longer
name.
