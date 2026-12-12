# Notifications

**Source:** Optum Design Standards > Web components > Notifications

## Overview
Notifications communicate important events, status changes, warnings, errors, and confirmations while helping users remain aware of their workflow.

## Component usage
- **Use when:** Communicating feedback tied to a user action or task, or providing relevant system information.
- **Avoid when:** Warning about possible data loss or an irreversible destructive action; use a modal instead.

## Variants
| Variant | Purpose | Placement |
|---|---|---|
| Inline | Feedback within a task flow, often near a related field or control. | Near the specific task. |
| Banner | System/product-level message not tied to a specific task. | Immediately beneath top navigation. |
| Toast | Brief, passive, timed feedback requiring no action. | In a low-obstruction screen position, such as a corner or bottom center. |
| Page | Critical, disruptive message that captures focus and requires action. | Over page content with an overlay. |

## Banner: semantic types
| Type | Color | Icon | Use |
|---|---|---|---|
| Information | Blue | Information/flag | Informative status. |
| Success | Green | Checkmark | Successful action or result. |
| Warning | Yellow | Warning | Situation needing attention soon. |
| Danger | Red | Error | Failure or urgent acknowledgment/action. |

Semantic icons reinforce meaning for users who cannot distinguish colors. Do not substitute unrelated icons.

## Banner: placement and grouping
- Place beneath top navigation and **push content down** rather than covering it.
- Do not auto-hide banner notifications.
- Show **no more than one banner at once**; a banner and an inline notification may coexist.
- Prioritize the most urgent message. After it is cleared, a less important one may appear.

## Banner: modifiers and responsive behavior
- Optional primary/secondary action buttons to resolve the issue.
- Optional close icon for dismissal; offer dismissal whenever appropriate.
- Optional bullets, useful for several related links.
- Wrap text in narrow widths; at small breakpoints, left-align action buttons.

## Content guidelines
- Keep messages concise, descriptive, and immediately understandable.
- State what happened and what the user should do next.
- Explain how to resolve errors; use inline links sparingly.
- Use semantic colors only for their intended meaning.

## Accessibility
- Short notification messages generally **do not require automatic keyboard focus**.
- For form-related errors, identify the associated field, explain the error clearly, and describe how to correct it, including format requirements.
- An inline link to the affected field may help users reach it.
- Use the designated icons alongside semantic colors to avoid color-only communication.

## Keyboard interaction
| Key | Behavior |
|---|---|
| Tab | Focuses interactive links or controls within the notification as the user tabs through the page. |
