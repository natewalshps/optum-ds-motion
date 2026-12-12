# Loading indicator

**Source:** Optum Design Standards > Components > Web components > Loading indicator

## Overview
Loading indicators show that a background operation is underway and the interface or a portion of it is not ready. They are **indeterminate**: they do not communicate how much progress has been made. The guidance recommends them for processes taking **more than five seconds**, while also describing inline use for brief noninstant actions.

## When to use
- An operation is not immediate and its completion time is unknown.
- Retrieving or refreshing small amounts of data, such as status information.
- An inline action, component, or whole application is temporarily processing.

**Avoid:** Showing multiple independent inline loaders at once except on initial load/refresh, or using an indeterminate indicator when measurable progress is available.

## Indeterminate versus determinate
| Component | Use case |
|---|---|
| Indeterminate loading indicator | Unknown completion time; shows activity without progress percentage. |
| Determinate progress bar | Known, measurable progress toward a goal, such as downloading a file of known size. |

## Variants
| Variant | Purpose |
|---|---|
| **Inline** | Appears on the surface where an action or content is loading; sizes small, medium, large. |
| **Component** | Large centered spinner and label over a translucent white overlay covering the component. |
| **Global** | Large spinner and label in a modal-style container for page/application loading. |

## Anatomy and formatting
- Animated spinner, with optional text label.
- May appear directly inline, on a component overlay, or within a modal.
- Sizes: **small, medium, large**. Small works in tight spaces or in place of an icon; large suits forms or tables.
- Prefer a visible label. Omit only when the context is clear and space is constrained, such as a small button or card.
- Place label **below the spinner**; limit it to **three words**.
- Center the indicator horizontally and vertically within its container or viewport.

## Animation and copy
- Rotate **clockwise continuously** until content becomes available.
- Use short, meaningful, accurate labels describing the pending action.
- Avoid unnecessary jargon and technical terms.

## Accessibility and status announcements
The source recommends the following markup/state treatment:

**While loading:**
- Surround the spinner and loading label with an element using `role="alert"`.
- Set spinner icon `aria-hidden="true"` and `focusable="false"`.
- On a wrapper around the content being loaded, set `aria-live="polite"` and `aria-busy="true"`.
- Set the loading content element's `aria-hidden="true"`.

**After loading:**
- Set the wrapper's `aria-busy="false"`.
- Set the loaded content element's `aria-hidden="false"`.
- Ensure assistive-technology users can understand that loading has ended, rather than relying solely on the spinner disappearing.

## Do / Don't
**Do:** Use indeterminate loading when completion is unknown and the operation takes noticeable time; combine text and animation when possible.

**Don't:** Use an indeterminate spinner for measurable progress or create unnecessary simultaneous inline loading indicators.
