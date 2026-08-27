# Personas

Who you are in a chat. A persona is a name, an avatar and a description; the name fills `{{user}}`
and the description reaches the model through a `personaDescription` block in the stack.

One persona is active globally. Switching it changes who your next messages are sent as, but does
not rewrite past ones. Each user message stamps the persona id **and a copy of the name** at send
time, so deleting a persona later leaves old turns still showing who said them.

Like characters, a persona stores its avatar as the original image plus a crop rectangle, and can
carry its own chat text colours (text, emphasis, bold, quotes), with blank fields falling through
to the palette.

The sidebar title follows the active persona by default, as "{name}'s Tavern". [[Settings]] has a
switch to turn that off and a box for a fixed title instead.

Multiplayer guests write their own persona when they join, which is a separate thing from this
list; see [[Multiplayer]].
