# Semantic and Chart Colors

Source video: [Why the 60-30-10 Rule is RUINING Your UI Designs](https://www.youtube.com/watch?v=66oOi9OLMCw). Source segments: 04:22–05:33.

## Core idea

The third layer is semantic communication. When color must express status, risk, or distinct data series, it can intentionally go beyond the neutral and brand systems. Meaning takes priority over keeping every component inside one brand ramp.

## Semantic communication

- A neutral black-and-white brand still needs colors that distinguish successful, failed, and in-progress states.
- A purple brand does not make a purple destructive action appropriate; Kole treats red as the expected color for destructive behavior.
- Product interfaces therefore always need some semantic colors in addition to their brand color.

## Chart palettes

- A fully neutral chart lacks useful color differentiation in Kole's example.
- Using only the brand ramp makes series look too similar.
- Multi-series charts can require a broader spectrum.
- Different hues with comparable numeric brightness can still appear uneven; Kole uses bright green versus bright blue to illustrate the problem.
- OKLCH supplies colors based on perceived lightness, allowing different hues to appear more evenly balanced.
- In his chart-palette process, Kole fixes lightness and chroma, then increments hue by roughly 25–30 degrees to select successive colors.
- He uses oklch.com for this process.

## Apply it

Define status and destructive colors by the meaning users need to recognize. For a chart with several distinct series, move beyond one brand ramp when it does not produce enough differentiation. Use OKLCH to hold perceived lightness and chroma steady while varying hue.

Treat the 25–30-degree hue interval as a starting point from the demonstration. Adjust the number of series and palette as required while preserving the goal of distinguishable, perceptually balanced colors.

## Review questions

- Can users distinguish success, failure, progress, warning, and destructive behavior where those states exist?
- Has brand consistency been allowed to override an important semantic meaning?
- Are chart series distinct enough to interpret?
- Do different chart hues feel comparably bright rather than accidentally uneven?
- Is the OKLCH process preserving lightness and chroma while distributing hue?
