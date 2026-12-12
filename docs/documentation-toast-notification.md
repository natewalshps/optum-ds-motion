# Toast notification

**Source:** Optum Design Standards > Web components > Notifications > Toast

## Overview
Toast notifications are short, passive, non-modal, time-limited messages about an application or task. They do not require users to act and should not interrupt the current workflow. The information they confirm must also be discoverable elsewhere on the page.

## When to use
- Brief, temporary feedback about a user action or application state.
- Confirmation or information that users can find again in the updated interface.

**Do not use for:** Errors, warnings, destructive or irreversible consequences, information that cannot be found elsewhere, or content users may need to reference later. Use a modal for consequential warnings.

## Variants in context
| Notification | Purpose |
|---|---|
| Inline | Task-related status near the relevant element. |
| Banner | Product-level notice under top navigation. |
| Toast | Passive, timed information or success message. |
| Page | Critical, modal-like interruption requiring attention. |

## Anatomy
The source includes a Toast notification anatomy illustration, but individual numbered elements were not available in the extracted text.

## Semantic types
| Type | Color | Icon | Purpose |
|---|---|---|---|
| Information | Blue | Information/flag | Informative feedback. |
| Success | Green | Checkmark | Successful action or result. |

**Do not use warning (yellow) or danger (red) toast variants.** Icons reinforce meaning beyond color.

## Placement
- Default: **top right**.
- Other corners or bottom center can be used to avoid obscuring important content.
- Keep placement consistent within a product or product suite.
- On mobile, default to the **bottom of the screen**, with a configurable top placement when necessary.

## Sizing and responsive behavior
- Width normally follows content plus padding.
- Maximum width: **30% of viewport on large desktop**, **40% on tablet**.
- On mobile: **100% of viewport width**.
- Fixed width is allowed and can prevent distracting size changes between consecutive toasts.

## Timing and grouping
- Toasts automatically hide and can be manually dismissed.
- Default duration: **five seconds**; adjust to give users with different reading speeds adequate time.
- **Never stack toasts.** Queue simultaneous or closely timed messages and show the next after the previous one hides or is dismissed.
- A banner and a toast may coexist.

## Content guidelines
- Keep text concise, specific, and easy to scan.
- Ensure the message's information is available elsewhere in the interface.
- Avoid important or unique content that would disappear with the toast.
- Use semantic colors only for their intended meanings.

## Accessibility
- Announce the message to screen readers using an `aria-live="polite"` region.
- **Do not automatically move focus** to the toast or take focus from the user's current task.
- Avoid blocking other interactions while visible.
- If a close button exists, it should be reachable by normal keyboard navigation.
- Reference relevant form-control labels where useful.

## Keyboard interactions
| Key | Behavior |
|---|---|
| Tab | Focuses the close control, if present, when reached in normal tab order. |
| Enter / Space | Activates the focused dismiss button, removing the notification. |

**Source note:** The keyboard table refers to dismissing an “Inline Message,” although it appears on the Toast page. The behavior above is presented for the toast's optional close control.
