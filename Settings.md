# Settings

Four tabs: Connections, Text, Multiplayer, Misc.

## Connections

A connection is one endpoint you can talk to. Name, endpoint URL, API key, model, and what the
endpoint speaks:

- **chat** posts a `messages` array to `/chat/completions`.
- **text** posts a flattened `prompt` string to `/completions`.

Any OpenAI-compatible endpoint works, hosted or on localhost, with your own key. The model list is
fetched from the endpoint, and a connection can carry extra query parameters for that request, such
as NanoGPT's `model_scope:subscription`, as free `key:value` text. Picking a model from
the fetched list records whether it does vision; a model name you type by hand counts as no vision.

Several connections can exist; one is active. A **Test** button probes the endpoint as a one-shot
diagnostic.

**Context limit** and **safety margin** are budget inputs, not request fields, and neither is ever
sent. They decide how much history fits. See [[Prompts]].

Each connection carries its own sampler list, in the order you arrange it, and **Add recommended**
fills it with a sensible set for the connection's type. A sampler that is not on the list is not
sent at all. See [[Samplers]].

A `text` connection also carries an **instruct template**: the prefixes and suffixes that turn a
message list into one string, plus stop sequences and a trailing-space trim. It defaults to ChatML.
The template lives on the connection because which one works is a property of the model behind the
endpoint.

The connection editor autosaves as you type.

## Text

Display-only rules. None of them rewrite what is stored.

**Tag rules** pull a literal open/close pair such as `<think>…</think>` or `[header]…[endheader]`
out of model output, and either hide the block or collapse it behind a summary label. Literal
rather than regex, so there are no escaping rules and untrusted model text cannot hand the app a
pathological pattern. A rule can also carry a depth: how many messages from the newest that tag's
block stays in the prompt sent to the model. That is a send-path filter only; the stored text and
the on-screen block are untouched.

**Find & Replace** rewrites text at render time. A row is a literal find by default, or a raw JS
pattern with flags and `$1` capture references when you switch regex on, and can target user
messages, assistant messages or both.

There is also a switch for whether the reasoning block is shown on assistant messages. It is visual
only: the reasoning stays stored and is still sent per its tag rule.

## Multiplayer

Which relay new sessions default to, and the endpoint when you run your own. The value here is only
a default: the Multiplayer tab picks the relay per session without writing back. A **Test** button
subscribes to an empty channel, which exercises the endpoint, the certificate, the origin list and
anonymous subscribe permission in one go. See [[Self-hosted relay|Self-hosted-relay]].

## Misc

- **Debug mode**: replies come from a local generator. Requests are not sent.
- **Sidebar title**: follows the active persona by default; switch it off for a fixed title.
- **Splash**: skip the logo reveal on load.
- **Write** and **Multiplayer**: turn either feature off entirely, hiding its tab and route.
- **Plugins**: modules that stay off until enabled here.
- **Reset**: clears everything, and asks you to type a phrase first. Export before you do. See
  [[Backup and restore|Backup-and-restore]].
