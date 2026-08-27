# Multiplayer

Host a chat that other people join from a link. This is not group chat with extra characters. The
other participants are real people in other browsers, taking turns.

Multiplayer can be switched off entirely in [[Settings]], which hides the tab and its route.

## How it works

The host's browser owns everything. It holds the model connection and the API key, builds every
prompt, and streams every reply. Guests send text and receive events; they never talk to a model.
Between them sits a relay that only passes frames along and stores nothing. That relay is Supabase
Realtime by default, or a Centrifugo instance you run yourself (see
[[Self-hosted relay|Self-hosted-relay]]). API keys never reach the relay.

A guest opening the invite link lands on a join page outside the app shell, so they never load the
sidebar or the rest of the app.

## Joining and admission

A guest arrives, writes a persona of name, description and optional avatar, and is held until the host
admits or rejects them. Persona name, description and avatar size are all capped, because they
arrive from a stranger.

A guest can rewrite their persona mid-session. The host validates it exactly as it validated the
first one and holds it until that guest's turn has passed, so a persona never changes under a line
that has already been said. The host can lock persona editing for the room; a locked room holds
even against a patched client, because the host ignores the event rather than the guest hiding the
control.

The host can kick a guest, reorder the turn order, and end the session.

## Turns and the roster

Participants take turns in an order the host controls. Removing whoever holds the turn passes it to
the next person rather than skipping them.

The character roster is capped at four. A guest can direct their message at a particular character,
or leave it undirected, in which case the **Narrator** answers.

The Narrator sits outside the roster and is not one of the four. Prompt stacks can branch on it
with `[if narrator]`, which is the one place the Narrator's instructions are written; see
[[Prompts]].

## What guests see

Guests get a stripped view of each message: role, content, persona name, speaker name, timestamp.
Swipes, reasoning and the stored request snapshots never leave the host.

They also get the host's look, so the room paints the same for everybody: the chat text colours,
the font, and the `chat` background slot. An uploaded background image is not sent; only a URL
background travels, so a host using an uploaded image shows guests no image. Guest-side rendering
of the host's background HTML and CSS goes through the same sanitizer a local background does.

Replies stream to guests roughly five times a second, and each stream event carries the full text
so far rather than a delta, so a dropped event heals itself.

## Session state

A session gets its own prompt stack, so a session's stack cannot leak into your ordinary chats.
Message labels are forced on: several people are speaking even when one character replies.

The opening state event carries a recent window of the transcript, not the whole thing, with later
messages appended as they happen.

Guests reject a protocol version mismatch outright, so host and guests must be on the same build
generation.

## Starting a session

_Not written yet._ How a session is opened from the Multiplayer tab, and how it relates to an
existing chat, is not documented here yet.
