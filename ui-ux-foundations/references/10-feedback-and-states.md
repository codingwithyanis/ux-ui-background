# Feedback and States

Source segment: 08:23–09:05.

## Core idea

Whenever a user does something, the interface should respond. States communicate that a control can be used, is being used, cannot be used, is processing, or has produced a result.

## Explanations from the video

- A button needs at least default, hover, active/pressed, and disabled states.
- Some buttons also need a loading state with a spinner.
- Inputs need a visible focus state.
- Inputs need error states with a red border and a message when something is wrong.
- Warning states may communicate optional or non-blocking issues.
- Data fetching needs a loading response.
- Completed actions need success feedback.
- Scroll and swipe can also receive micro-animated responses.

## Apply it

List every action and input in the interface, then define the states that Kole identifies where relevant. Make the response visible at the moment of interaction or outcome.

Do not stop at the default appearance. A control without the states needed by its actual behavior leaves the interaction unexplained.

## Review questions

- Does every button have default, hover, pressed, and disabled treatments?
- Is loading represented when an action or data request takes time?
- Do inputs visibly communicate focus, errors, and applicable warnings?
- Does successful completion produce feedback?
- Can the user tell that each interaction was received?
