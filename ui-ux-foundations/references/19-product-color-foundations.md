# Product Color Foundations

Source video: [Why the 60-30-10 Rule is RUINING Your UI Designs](https://www.youtube.com/watch?v=66oOi9OLMCw). Source segments: 00:00–02:07.

## Core idea

The 60-30-10 rule can create a balanced starting point, but it does not describe the number of roles an interactive product needs. Kole replaces a three-color proportion with four layers of product color. The first layer is a neutral foundation containing several backgrounds, strokes, text levels, and interaction colors.

## Why 60-30-10 is insufficient here

- A product interface can be overwhelmingly neutral and still work; Kole cites Vercel as an example whose interface is mostly black and white with very little red.
- A landing page can work with roughly three to five neutrals.
- A product interface generally needs about four background layers, at least one stroke and often two, plus roughly three text variants.
- Those roles do not yet include charts, hover states, or other interaction colors.

These counts describe the complexity Kole demonstrates. They are practical ranges, not requirements to manufacture unused tokens.

## Building the neutral foundation

- The application frame can act as a slightly darker anchor. Kole cites a sidebar with a very small blue contribution as an example.
- Because a frame or sidebar covers a large area, a subtle difference can be enough, especially in light mode.
- Light mode supports several surface relationships: dark background with lighter cards, light background with darker cards, or closely related monochromatic layers.
- Darker cards can reuse the sidebar tone; lighter cards can use pure white.
- Keeping the page background slightly below pure white preserves pure white as an available card surface.
- When cards appear washed out, a subtle shadow may not be enough. Kole rejects a thin black border in the example and uses a near-white neutral—roughly 85% white—to define the edge without overpowering it.

## Buttons and text

- In the demonstrated neutral button hierarchy, importance increases with darkness: ghost controls sit at the light end, while a black button with white text represents the strongest action.
- Multi-purpose buttons commonly sit in a very light neutral range, around 90–95% white in Kole's example.
- Important headings receive the darkest text neutral, around 11% white in the demonstrated scale.
- Most body text sits slightly lighter, around 15–20% white, while subtext sits around 30–40% white.

The percentages describe positions in Kole's neutral scale. Preserve the ordering—heading, body, then subtext—when exact values do not transfer to the current palette.

## Apply it

Inventory the roles the product actually needs before selecting proportions: page frame, content background, raised or inset surfaces, strokes, text hierarchy, buttons, charts, and interaction states. Build the neutral foundation around those roles. Use small tone changes for large surfaces and stronger contrast for smaller, more important controls.

## Review questions

- Is a simple 60-30-10 split hiding product roles that need distinct colors?
- Are frame, content, and card layers distinguishable without excessive contrast?
- Are strokes defining edges quietly rather than outlining every component in black?
- Does button darkness reflect importance in the neutral hierarchy shown by Kole?
- Are heading, body, and supporting text assigned distinct neutral levels?
