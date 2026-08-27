# Appearance

Labelled **Palette** in the sidebar. Two tabs: Themes and Backgrounds.

## Palettes

A palette is one saved record holding every visual value the app has: surfaces, borders, text
shades, accent and danger colours, chat and story marker colours, typography, layout widths, corner
radius, the skin and its knobs, and the four background slots.

Colours are applied as CSS variables at runtime, so nothing in the app hardcodes a colour and a
palette reaches every screen at once. A handful of palettes ship bundled and are ordinary editable
rows; deleting one keeps it deleted. The built-in Default is also the fallback the app renders with
when no palette is active, which is what you see if you delete all of them.

### Chat and story markers

Emphasis, bold and quotes can each be given their own colour, separately for chat and for Write,
with a precedence order you can reorder when markers overlap. Characters and personas can override
these; a palette switch turns those overrides off for the whole app without erasing them.

### Typography

A font family, a size, and a unitless line height. Text is rendered pre-wrap, so a paragraph break
is a literal blank line and the line height sets paragraph spacing as well as line spacing.

There is also a webfont picker backed by Fontsource. While it is on, the chosen webfont overrides
the font family for the reading surfaces (chat, ask and write), and the rest of the app keeps the
family.

### Layout

Default chat and story widths as percentages, a sidebar width, and a corner radius. A chat or a
story with a width of its own overrides the palette's. A "full width on mobile" switch ignores both
at phone width.

## Skins

A skin is the structural half of a palette: it decides how surfaces are *painted* (translucency,
blur, borders, shadows) out of the colours the palette already supplies. It may not change radius,
padding or spacing, so a skin can look wrong but cannot break the layout.

`Default` means no skin. `Glass` ships with four sliders: tint, blur, edge and shadow. Slider
values are stored per palette, and values for a skin you are not currently using are kept, so
switching away and back keeps the tuning.

## Backgrounds

Four slots: a baseline for every page (`all`), and one each for chat, write and prompts. A slot can
show an uploaded image or an externally hosted URL, but not both, with a fit mode
(center, cover, contain, stretch, tile, none) and a switch for whether the layer starts at the
sidebar's edge or spans the window behind it.

A slot can also carry raw CSS and raw HTML. Both name the slot's image the same way, as `<img
src="image.jpg">` and `url(image.jpg)`, and both fall back to the baseline's when empty, which is
how one pair of boxes on `all` dresses all four slots while each slot supplies its own picture.

Both are validated whole rather than scrubbed: HTML is parsed against a structural allowlist, and
CSS is wrapped in `@scope` so it cannot reach outside the background layer. Anything off the
allowlist, or CSS that closes its own scope early, renders nothing rather than a half-applied
result.

The Backgrounds panel is the only editor in the app that does not autosave. The layer previews your
drafts live and **Apply** is the separate step that writes them, so an experiment that went wrong
is gone on reload instead of stored.

## Generating a palette

A palette can be asked for from the model, described in words. The prompt is editable, and clearing
it restores the default. The app learns how much request structure your endpoint accepts on the
first ask and starts there next time, and when a generation fails it shows what the endpoint
actually sent, which is how you tell a refusal from a truncation from a model that answered in
prose.
