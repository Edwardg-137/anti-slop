---
name: anti-slop-ui
description: Use when designing, implementing, reviewing or revising a working user interface, including web pages, app screens, components, forms and dashboards. For standalone artwork use the image skill.
license: MIT
---

# Interfaces

Start with the person using the screen, the task, the content they rely on and the outcome they need to recognize. Inspect the current screen, components, data and project conventions when available. Keep deliberate choices from the brief, including density or a shared visual system.

Read the relevant branches relative to this file. Combine them for tasks that cross concerns.

| Branch | When to load it |
| --- | --- |
| [Visual direction](references/visual-direction.md) | Creating a screen, establishing hierarchy, or investigating a repeated template |
| [Layout and responsive behavior](references/layout-and-responsive.md) | Changes to content, reading order, viewport or input device |
| [Flows and states](references/flows-and-states.md) | Navigation, data changes, forms, asynchronous work and recovery |
| [Accessibility](references/accessibility.md) | Building or changing controls, semantics, focus, color or interaction |
| [Design systems](references/design-systems.md) | Extending an existing product or sharing components across screens |
| [UI copy](references/ui-copy.md) | Labels, instructions, errors and confirmations |
| [Motion](references/motion.md) | Transitions, feedback and reduced motion |

## Create and edit

Choose a layout and interaction that let the person finish their task with realistic content. For an existing screen, identify the behavior and visual decisions to preserve. When asked to build or revise, implement the change through the project's normal entry points. Reuse its components and patterns.

For a dense stock table, staff may need to scan quantities across rows and correct one value quickly. Preserve column alignment and row identity through the edit. A customer choosing a compatible part may need a different view of the same data.

## Review and verify

Locate each material finding in a screen, state or interaction. Explain what happens, who it affects and how it interferes with the brief. Prioritize blocked tasks, incorrect actions and lost work. Give a specific correction and preserve successful choices. If the evidence supports the existing design, say so.

Run the primary task and a relevant failure or edge case when possible. Compare before and after at the requested sizes, including keyboard use. A screenshot supports visual findings. Check behavior in the implementation or running UI and state which paths you actually exercised.
