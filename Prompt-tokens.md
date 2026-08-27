# Prompt tokens

`{{tokens}}` are substituted in a prompt block's own text. Matching is case-insensitive. An unknown
token is left exactly as it is, so a message that happens to contain `{{something}}` is never eaten.

Chat and Write have separate token sets over separate data.

## Chat tokens

| Token | Resolves to |
| --- | --- |
| `{{char}}` | The speaking character's `name` (never the display name) |
| `{{user}}` | The active persona's name |
| `{{charDescription}}` | The active description variant |
| `{{charPersonality}}` | The card's personality |
| `{{charScenario}}` | The card's scenario |
| `{{charExampleDialogue}}` | The card's example dialogue |
| `{{personaDescription}}` | The active persona's description |
| `{{original}}` | Written in a card's system prompt or post-history: the block's own text |

`{{original}}` lets a card extend the stack's text instead of replacing it: a card system prompt of
`{{original}} Also be terse.` keeps the block's own content and adds to it. It is not substituted
into the block's own content, so a stack cannot reference itself.

Card fields are swapped once before they are pasted, so a card that writes `{{char}}` in its own
description reads correctly wherever the description lands. That single pass is deliberate: a
description containing `{{charDescription}}` leaves the token in place rather than expanding
forever.

### Multiplayer only

| Token | Resolves to |
| --- | --- |
| `{{char1}}`…`{{char4}}` | The name in that cast slot |
| `{{char1Desc}}`…`{{char4Desc}}` | That slot's description |
| `{{personas}}` | Everyone in the session, one `Name: description` per line |

These are absent outside a session. See [[Multiplayer]].

## Story tokens

Used by Write-mode stacks. Every one resolves to `''` when it has nothing behind it, rather than
being left in the text.

| Token | Resolves to |
| --- | --- |
| `{{storyTitle}}` | The Story's title |
| `{{premise}}` | The Story's premise |
| `{{ending}}` | The Story's intended ending |
| `{{castNames}}` | Enabled cast names, comma-separated |
| `{{chapterNumber}}` / `{{chapterCount}}` | Position of the current chapter, and the total |
| `{{chapterTitle}}` / `{{chapterSummary}}` | The current chapter's title and recap |
| `{{previousChapterSummary}}` | The previous chapter's recap |
| `{{nextChapterTitle}}` / `{{nextChapterBeats}}` | What comes after |
| `{{beat}}` | The current block's beat line |
| `{{beatTargetWords}}` | Its word target, blank when unset |
| `{{beatsDone}}` / `{{beatsRemaining}}` | The chapter's other beats, split by their checkbox |

### Empty lines are dropped

A line whose known tokens **all** resolve to empty is dropped whole, sentence and all. Without
that, `Aim for about {{beatTargetWords}} words.` would survive as an instruction with a hole in it
every time the field is unset. A line mixing an empty token with a filled one is kept.

A block whose every line does this drops out of the prompt entirely, which is what makes a beat
block safe to leave in a stack while you write free prose.

Story tokens are only ever applied to a prompt block's text. A `{{token}}` you type into the
manuscript stays manuscript.

## Conditions

Block text can branch:

```
[if narrator]
You are narrating. Do not speak as any character.
[else]
Reply as {{char}}.
[endif]
```

`[if not name]` negates. `[elseif name]` chains. The conditions available are:

- `narrator`: the speaker this turn is the multiplayer Narrator.
- `char1`…`char4`: that cast slot is filled.

A directive counts only when the whole trimmed line is one. Prose on the same line, a missing name
on `[if]`, or a name on `[else]` all read as literal text.
