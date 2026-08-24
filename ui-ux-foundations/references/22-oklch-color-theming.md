# OKLCH Color Theming

Source video: [Why the 60-30-10 Rule is RUINING Your UI Designs](https://www.youtube.com/watch?v=66oOi9OLMCw). Source segments: 05:33–06:05.

## Core idea

The fourth layer is theming. Kole uses OKLCH to transform a neutral system into coordinated red, green, blue, or other themed variants without guessing each replacement color independently.

## Process from the video

For each neutral color:

1. convert the existing hex value into OKLCH;
2. decrease lightness by `0.03`;
3. increase chroma by `0.02`;
4. select the hue needed for the desired theme.

Kole presents this as a repeatable starting process for producing themed output. He notes that it works especially well for dark mode.

## Apply it

Keep the original neutral roles and transform their OKLCH coordinates systematically. Change hue consistently across the set while applying the demonstrated lightness and chroma adjustments. Review the resulting hierarchy rather than independently guessing a replacement for every neutral.

The `0.03` and `0.02` adjustments come from Kole's demonstration. Preserve them as an initial recipe, not as proof that every source palette or theme will need identical changes.

## Review questions

- Were neutral roles preserved during theming?
- Were the source colors converted and adjusted systematically instead of guessed one by one?
- Does the chosen hue produce a coherent themed output across all layers?
- Has the result been reviewed in both light and dark contexts where applicable?
- Are Kole's numerical adjustments being treated as starting values rather than universal constants?
