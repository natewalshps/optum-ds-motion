# Inline notification

**Source:** Optum Design Standards > Web components > Notifications > Inline

## Overview
Inline notifications communicate status, warnings, errors, or confirmations connected to a specific task or element on the current page. They provide feedback without interrupting the workflow.

## When to use
- Communicate feedback resulting from a user's action during a task.
- Show status near a related page element.
- Supplement field-level validation messages within forms.

**Avoid:** Warnings about losing work or irreversible/destructive actions. Use a modal for those situations.

## Notification variants in context
| Variant | Purpose and placement |
|---|---|
| Inline | Task-related feedback near the relevant element. |
| Banner | System/product-level notice below top navigation. |
| Toast | Short, passive, timed notice in a low-obstruction screen location. |
| Page | Critical, disruptive message over content with an overlay. |

## Anatomy
The source includes an Inline notification anatomy illustration, but its individual numbered parts are not available in the extracted text.

## Semantic types
| Type | Color | Icon | Purpose |
|---|---|---|---|
| Information | Blue | Information/flag | Informative status. |
| Success | Green | Checkmark | Successful action or result. |
| Warning | Yellow | Warning | Situation requiring attention soon. |
| Danger | Red | Error | Failure or urgent issue. |

Use only the designated semantic icons and colors, which help communicate meaning beyond color alone.

## Placement and layout
- Place near the task or content to which the message relates.
- **Push surrounding content** rather than covering it; do not auto-hide.
- For form errors, place the inline error notification **at the top of the form**.
- For form success, place the notification **near the submit button**.
- Width is **100% of its containing region**; height follows content, and text wraps as needed.

## Grouping and priority
- Show **one inline notification at a time** within a section; prioritize the most urgent status.
- A banner and an inline notification may coexist, but avoid multiple inline notices competing in the same area.
- Once the user clears the urgent message, a lower-priority message may be shown if necessary.
- For multiple form errors, use **one overarching error summary** at the top of the page, with jump links to affected fields.

## Modifiers
- **Action buttons:** Optional one or two buttons to help resolve an issue.
- **Title:** Optional.
- **Error summary:** Jump links to individual errors when several occur.
- **Dismiss button:** Optional close control, recommended when appropriate.

## Copy guidelines
- Keep messages brief, clear, and scannable.
- Explain what happened and what the user should do next.
- Use inline links sparingly.
- Do not substitute alternative icons for the semantic set.

## Accessibility
- Do not automatically move keyboard focus to a short notification message.
- For form feedback, name the affected field, explain the error in plain language, and provide correction steps or format requirements.
- Where useful, include a link to the affected field.
- Preserve meaningful semantic iconography and accessible interactive controls.

## Keyboard interaction
| Key | Behavior |
|---|---|
| Tab | Focuses links or other interactive elements in the notification as part of normal page navigation. |
