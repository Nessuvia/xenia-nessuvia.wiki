# Write

Long-form prose, structured as Story → Chapter → Block. It is not a chat with the roleplay stripped
out: there are no turns, and the model writes into the document rather than replying to you.

Write can be switched off entirely in [[Settings]], which hides the tab and its route.

## Story

A Story is a title, a 3:4 cover, a cast, and its chapters. Stories sit on a shelf sorted by last
edit; a setting controls whether clicking a cover opens the editor directly or a preview panel
first.

Three text fields belong to the Story rather than any chapter:

- **Premise**: the opening situation, edited on the Plot Layout tab before Chapter 1.
- **Ending**: the intended ending, after the last chapter.
- **Direction**: a standing instruction to the model, read on every generation and sent as the
  final user turn. This is the box you type "keep it in past tense" into.

Premise and Ending reach the model only through the `{{premise}}` and `{{ending}}` tokens, if the
story stack places them. Direction always goes.

The **cast** is characters and personas attached to the Story, each with its own on/off state. The
enabled ones are sent as full cards through a `cast` block, and their names are separately
available as a token.

Reading width is per Story, and sampler overrides are per Story too, because with several
characters attached there is no sensible per-character winner.

## Chapters and blocks

A Chapter has a title, a **summary** (a recap of what it turned out to contain, not what it is
meant to contain), and its prose as an ordered list of blocks.

A block is one stretch of prose. If its **beat** is empty it is a free stretch, drawn as plain
prose. If the beat has text, it is a planned section, drawn as a labelled dashed box with a word
target and a done checkbox you tick yourself, since generating a beat does not tick it. Converting
between the two is writing or clearing that one field.

Each block chooses how much of the surrounding prose its generation sees: **before**, **after**,
**both** (the default), or **none**. `none` is how you draft a flashback or an opening without it
being coloured by what sits around it.

Blocks keep swipes the same way chat messages do: alternates in the order they were generated,
with the chosen one mirrored into the block's content.

## The chapter guide

The model is told about chapters other than the one you are in through a guide. Each chapter
chooses what it contributes: **off**, **beats**, **summary**, or **both** (the default). An
unwritten chapter has no summary yet so it sends beats; a written one sends both, and when the
guide runs out of room the trim demotes chapters to summary alone. A chapter's own prose still
scrolls in as story context regardless of this setting.

## Plot Layout

A strip view of the whole Story: premise, the chapters in order, and the ending. Premise and Ending
can be collapsed to thin markers when you are working in the middle. This is where the Story-level
text fields are edited.

## Prompt stack

Write uses its own kind of prompt stack, with its own bound sources and its own `{{tokens}}`. See
[[Prompts]] and [[Prompt tokens|Prompt-tokens]].

## Generating

_Not written yet._ The controls that ask the model to write a beat, continue, or fill a free
stretch are not documented here yet.
