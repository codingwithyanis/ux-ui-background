# Functional Color Ramps

Source video: [Why the 60-30-10 Rule is RUINING Your UI Designs](https://www.youtube.com/watch?v=66oOi9OLMCw). Source segments: 02:07–02:36 and 03:20–04:22.

## Core idea

The second layer adds a functional accent. Kole treats a brand color as a scale from light to dark, not as one hex value. The scale supplies distinct values for primary use, links, hover states, and dark-mode translation.

## Light-mode accent scale

- A product may remain neutral, but a functional accent can create a recognizable identity, as in the blue-purple and green examples Kole cites.
- Think of the accent as a complete ramp.
- The main light-mode color commonly uses the 500 or 600 level.
- A hover state can move to 700.
- A link can use 400 or 500.
- Kole uses UI Colors to generate the demonstrated ramp.

The numbered levels express relative positions in a ramp. Use them as Kole's starting relationships rather than as a requirement to adopt a particular token-naming system.

## Translate the ramp into dark mode

- Dark colors appear more similar to one another, so a direct reflection of the light palette causes background layers to lose distinction.
- Kole's rule of thumb is to increase the distance between dark neutrals. Where light colors differ by roughly 2% white, he uses about 4–6% in dark mode.
- The dark-mode primary brand color can move to a lighter 300 or 400 level.
- Its hover state can use 400 or 500.
- Text needs to be dimmed and borders brightened relative to the initial translation.
- Dark mode is less flexible about elevation: raised surfaces become lighter. A raised card therefore needs a lighter surface or a defining border.

## Apply it

Create one accent ramp with roles for the base accent, links, and hover states. Translate those roles deliberately for dark mode rather than inverting the light colors. Expand the spacing between dark neutrals and use lighter surfaces to communicate elevation.

## Review questions

- Is the accent represented as a usable scale rather than one isolated value?
- Are links, default accents, and hover states assigned deliberate ramp positions?
- Does the dark palette preserve visible separation between backgrounds?
- Has the dark-mode accent moved to a suitably lighter portion of the ramp?
- Do raised dark surfaces become lighter or gain a defining border?
