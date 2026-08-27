# Xenia Nessuvia

A character app that runs in the browser. Chat with character cards, write longer stories, and host
a session guests join from a link. Everything is stored in your browser and there are no accounts.

If you are coming from SillyTavern: cards, lorebooks, personas and samplers all work the way you
expect, and character cards import from PNG. The parts that differ are the prompt editor (blocks
in a stack, not a preset with fixed slots), the sampler list (params are data you can add to, not a
fixed set of sliders), Write mode, and multiplayer with real guests rather than group chat.

There is no backend. The app talks to your model endpoint, and to a multiplayer relay while a
session is open. Nothing else leaves the tab.

## Features

- [[Chat]]: talk to one character or several
- [[Characters]]: cards, lorebooks, avatars, per-character overrides
- [[Personas]]: who you are in a chat
- [[Prompts]]: prompt stacks: the blocks that build a request
- [[Write]]: chapters, beats and prose, with the model writing alongside you
- [[Ask]]: a scratchpad conversation outside any chat
- [[Multiplayer]]: host a chat guests join from a link
- [[Appearance]]: palettes, skins, fonts, page backgrounds
- [[Settings]]: connections, samplers, text rules

## Reference

- [[Prompt tokens|Prompt-tokens]]: `{{tokens}}` and `[if]` conditions
- [[Slash commands|Slash-commands]]: what the composer's `/` menu offers
- [[Samplers]]: the param library
- [[Backup and restore|Backup-and-restore]]: export, import, and what gets stripped

## Guides

- [[Self-hosted relay|Self-hosted-relay]]
