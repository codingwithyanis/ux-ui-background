---
name: dashboard-orchestration
description: Design or review decision-ready dashboards and data-heavy interfaces, especially when information hierarchy, visualization choice, and interaction orchestration matter beyond visual styling.
---

# Dashboard Orchestration

Create dashboards that help a specific person notice, understand, and act. Treat visual polish as the consequence of clear information architecture and well-considered interaction states—not as the objective by itself.

The standard is professional restraint: the result must feel deliberate in what it foregrounds, what it defers, and what it supports quietly. Do not manufacture a generic analytics layout just because the request contains the word “dashboard”.

## Start with the decision

Before choosing components, identify the dashboard’s primary user, the decisions they need to make, and the timeframe and granularity of the data. Design the default view around the few signals and actions that advance that work.

Separate the work into a useful path:

1. orient: understand current health, priority, and scope;
2. compare: detect meaningful differences, trends, or exceptions;
3. inspect: reach the records and context behind a signal;
4. act: complete the relevant next step without losing context.

If this cannot be inferred from the request, ask only for the missing product or data context that changes the design. Do not substitute decorative KPIs for a decision model.

## Let the data determine the representation

Choose the smallest representation that makes the intended reading effortless.

- Use a table for scanning many structured records, comparing exact values, sorting, filtering, or acting on a row.
- Use a chart when the point is a pattern, distribution, change, or comparison that should be understood faster than a list of values.
- Use a timeline or chronological view when sequence, duration, deadlines, or handoffs are central.
- Use a compact summary only for a metric whose value and context are immediately clear; pair it with its timeframe, comparison, or status when needed.

Avoid forcing temporal data into date-heavy table columns when a timeline or trend exposes the story better. Conversely, do not replace an operational table with a chart when users need exact values or row-level action.

In a table, make the reading mechanics intentional:

- Align numeric values consistently to the right; align text for scanning.
- Use compact status/category treatments only when the category aids recognition or comparison; do not turn every label into a chip.
- Constrain long text to preserve column rhythm, while keeping the full value accessible on demand.
- Visually de-emphasize inactive or unavailable records without hiding their status or making active items ambiguous.
- Make sorting, filters, density, pagination, selection, and row actions explicit when the task needs them; do not include them as ornamental table furniture.

## Establish hierarchy and density

Use space, grouping, type scale, alignment, and contrast to show what matters now. The first viewport should answer the primary question before exposing supporting detail.

Keep density appropriate to the task: operational users may need a compact, highly scannable view; exploratory or executive views often benefit from more room for synthesis. Whitespace is a prioritization tool, not a requirement to make every dashboard sparse.

Use colour as data-bearing signal: status, urgency, category, change, or exception. Reserve saturated or high-contrast colour for meaningful distinctions, use neutral treatment for secondary/inactive content, and never make colour the only way to understand a state.

## Apply progressive disclosure deliberately

Place every action on an explicitness spectrum based on frequency and task criticality.

- Primary or frequent actions should be visible at the point they are needed.
- Contextual or occasional actions can live in a row menu, popover, detail panel, or other local reveal.
- Rare, destructive, or advanced actions should remain discoverable and carry appropriate confirmation or explanation.

Do not place an action permanently on screen merely because it exists. Equally, do not hide a core workflow behind a vague overflow menu. Hover can reveal useful affordances on pointer devices, but it must not be the only way to discover or use a necessary control; account for touch and keyboard access.

Progressively introduce product complexity as well: show the essential path first, then use contextual guidance, tooltips, or checklists when users need help with unfamiliar features. Do not use onboarding to explain an unclear information architecture.

## Design the invisible UI

Finish the parts that make a dashboard dependable in use:

- Add concise tooltips for icon-only or potentially ambiguous controls; do not tooltip obvious, already-labelled actions.
- Provide feedback for copy, save, filter, export, asynchronous updates, and other consequential actions.
- Surface comments, annotations, alerts, ownership, permissions, and stale-data cues when they affect interpretation or collaboration.
- Define loading, empty, error, no-access, disabled, and zero-data states in proportion to what the feature exposes.
- Preserve context when moving from an overview into a record or detail view, and make the route back clear.

When implementing, respect the existing design system and interaction patterns. Deliver responsive layouts, sensible focus behavior, keyboard-operable essential controls, and labels that communicate meaning without relying on visual decoration.

## Completion check

Before handing over a dashboard design or implementation, review it as a critical product designer:

- Can the intended user identify what requires attention and why in a few seconds?
- Does each visualization earn its place from the data and decision it supports?
- Are primary actions obvious, while secondary actions remain available without dominating the view?
- Would tables still scan cleanly with realistic long values, inactive rows, and many records?
- Does each use of colour convey meaning, with a non-colour cue where necessary?
- Are the important non-happy-path states and low-visibility interactions accounted for?

Fix concrete failures from this review. Do not add arbitrary animation, gradients, cards, chips, charts, or controls solely to make the interface look more elaborate.
