# Samplers

Samplers are data, not code. Each one is a row in a library holding a JSON key, a label, a control
kind, a range, a default, and which connection types it applies to. A sampler nobody has heard of
yet can be added without waiting for a release.

## The library

Built-ins are seeded rows. They are editable like any other, and once deleted they stay deleted.
What ships:

`temperature`, `max_tokens`, `top_p`, `top_k`, `min_p`, `typical_p`, `tfs`, `stop`, `seed`,
`frequency_penalty`, `presence_penalty`, `repetition_penalty`, `repetition_penalty_range`,
`dry_multiplier`, `dry_base`, `dry_allowed_length`, `dry_penalty_last_n`, `xtc_threshold`,
`xtc_probability`, `mirostat`, `mirostat_tau`, `mirostat_eta`.

Some are marked chat-only (the OpenAI penalties), some text-only (`repetition_penalty` and the
mirostat set), and the rest apply to both.

## Adding one

A def needs the JSON key the endpoint expects, a label, and a control kind: number, slider, text,
bool, select, string list, or a raw JSON blob. Numeric kinds take a min, max and step; select takes
its options; every kind takes a default and an optional one-line hint.

The key is the identity. A connection references a sampler by key rather than by row id, so the
reference survives export, import, and a re-seed on another device.

A param with nothing to send, such as an empty list or a blank JSON blob, is left out of the
request body entirely rather than sent as a null a picky backend would reject.

## Per connection

A connection carries the samplers you added to it, in the order you arranged them. **Add
recommended** fills that list for the connection's type:

- **chat**: temperature, top_p, max_tokens, frequency_penalty, presence_penalty, stop
- **text**: temperature, top_p, min_p, top_k, repetition_penalty, max_tokens, stop

A sampler that is not on the connection's list is not sent at all.

## Overrides

Characters, chats and stories can override sampler values. Overrides change what a sampler is set
to, never which samplers get sent, and a key the connection does not carry is ignored. They resolve
narrowest-first: chat over character over connection.

Context limit and safety margin can be overridden at the same levels.
