# UX/UI Background

Collection of Codex skills for designing decision-ready dashboards, polished product interfaces, and ethical onboarding or conversion flows.

## Included skills

| Skill | Use it for |
| --- | --- |
| `dashboard-orchestration` | Data-heavy dashboards: information hierarchy, visualization choices, progressive disclosure, states, and professional interaction details. |
| `ui-ux-foundations` | General UI/UX design and review: product reasoning, visual hierarchy, layout, typography, color systems, SaaS patterns, and design systems. |
| `ux-psychology` | Ethical onboarding, activation, conversion, retention, upgrade, and pricing flows. |

## Install with `npx` (all supported agents)

Install every skill globally for every supported agent detected by the
[`skills` CLI](https://github.com/vercel-labs/skills), including Codex, Claude
Code, Cursor, Gemini CLI, and GitHub Copilot:

```sh
npx skills@latest add codingwithyanis/ux-ui-background -g --all -y
```

To install globally for only Codex and Claude Code:

```sh
npx skills@latest add codingwithyanis/ux-ui-background -g \
  -a codex -a claude-code -y
```

`-g` installs into the user-level directory for each agent, making the skills
available from every local project. Omit `-g` to install at project scope.

If the repository is private, authenticate Git access on the target machine and
pass a standard Git SSH URL instead of the GitHub shorthand.

## Use locally with Codex

Copy the desired skill folders into your Codex skills directory:

```sh
cp -R dashboard-orchestration ui-ux-foundations ux-psychology ~/.codex/skills/
```

Then invoke a skill explicitly, for example:

```text
Use $dashboard-orchestration to redesign this operational dashboard.
```

## Source boundaries

- `dashboard-orchestration` and `ui-ux-foundations` distill the UI/UX guidance of Kole Jain, plus clearly labelled local rules in `ui-ux-foundations`.
- `ux-psychology` is based on UX Peak and includes explicit safeguards against deceptive or coercive patterns.

## Typography assets

`ui-ux-foundations/assets/fonts/` contains SF Pro Display and Axiforma archives. They are optional local font assets; use and redistribute them only when the target project is authorized to do so.

## Repository structure

```text
dashboard-orchestration/   Dashboard-specific skill
ui-ux-foundations/         General UI/UX skill, references, and font assets
ux-psychology/             UX psychology skill and references
```
