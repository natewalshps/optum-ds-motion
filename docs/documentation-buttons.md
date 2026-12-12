# Buttons

**Source:** Optum Design Standards, Components / Web components / Buttons (captured from open Edge tab).

## Overview and when to use
Buttons initiate actions such as submitting forms, canceling, confirming, opening dialogs, changing settings, and moving forward or backward through workflows. **Links navigate; buttons perform functions.** Use links or side navigation instead when the purpose is navigation rather than action.

## Variants and hierarchy
| Variant | Importance | Recommended use |
|---|---|---|
| Vibrant filled | Very high | Exceptional primary action requiring attention; no more than three per viewport. |
| Neutral filled | High | Default primary action. |
| Vibrant outlined | Medium | Secondary action paired with vibrant filled. |
| Neutral outlined | Medium | Default secondary action. |
| Ghost | Low | Tertiary action; never use alone. |
| Destructive | High | Potentially damaging actions, especially irreversible data loss. |

Use the fewest high-prominence buttons necessary to make priorities clear. Hierarchy depends on relative prominence, not a mandatory fixed order.

## Icon-only buttons
- **Small:** Dense tables, toolbars, secondary controls.
- **Medium:** Default for most interfaces.
- **Large:** Extra emphasis or larger touch target.
- **Extra-large:** Not supported for icon-only buttons.
- Provide tooltips or accessible labels to explain icon-only controls.

## Anatomy and formatting
- Center the label; optionally include a meaningful icon to its left or right.
- Use sentence case.
- **Small:** Tight vertical spaces.
- **Medium (default):** Standard page and standalone actions.
- **Large:** Exceptional marketing emphasis or a page with one action; avoid multiples.
- **Extra-large:** Rare high-emphasis marketing/banner treatments; never multiple on one page.
- Text must contrast at least **4.5:1** with the button; the source also specifies **4.5:1** against the surrounding background.
- Icons inherit label color.

## Alignment and grouping
- In full-page layouts, generally align primary actions to the left near the user's reading focus.
- Center with centered content; right-align in appropriate constrained layouts, such as notification banners or wizards.
- Button groups are horizontal by default; stack vertically when space is limited (highest priority at top).
- For left- or center-aligned groups, place the most important action at the left; for right-aligned groups, place it at the far right.
- Critical-action groups use a filled primary and outlined alternatives.
- In a group, buttons with icons should be higher priority than those without; if the primary has no icon, omit icons from lower-priority buttons.

### Documented acceptable groupings
- Vibrant filled + vibrant outlined
- Neutral filled + neutral outlined
- Vibrant filled + neutral outlined
- Neutral outlined + neutral outlined
- Vibrant outlined + vibrant outlined
- Neutral filled + ghost
- Neutral outlined + ghost
- Neutral filled + neutral outlined + ghost

The source has a heading for unacceptable groupings, but the browser text did not expose individual examples.

## Modifiers
### Icons
- Use **24px** icons in medium and large buttons, **18px** in small buttons.
- Icons must relate directly to the action and match the text color.
- Avoid decorative or excessive icons.

### Destructive
- Use for actions that remove content or cause potentially irreversible loss, such as Delete.

### Disabled
- Indicates a temporarily unavailable action, not a validation error.
- Explain why it is unavailable and what action or timing will enable it.
- Do not show an action that cannot be enabled by any means.

## Behavior and sizing
- **Focus:** Visible **3px** outline with **2px** padding.
- **Flexible width:** Width follows label length with padding on the 8px spacing scale.
- **Minimum width:** At least **2.5 times button height**.
- **Full width:** Appropriate for cards or containers at most one-third of the grid; preferred at **540px or narrower**. Mobile defaults to full width, but may be overridden. Icon and text remain centered together.
- **Text wrapping:** If unavoidable, wrap and grow height to fit.
- **Cursor:** Default arrow for hover/active; not-allowed when disabled.

## Writing guidelines
- Start with an action verb; a verb-plus-noun label can improve specificity.
- Keep labels predictable, active, brief, and **four words or fewer**.
- Use sentence case and minimal punctuation.
- Prefer specific labels such as **Save** or **Cancel** over vague text such as **Click here**.
- Use consistent names for the same action throughout the product.

## Dos and don'ts
**Do:** Use prominent primary actions, explain time-gated disabled actions, use large buttons for a single standout action, use full-width buttons in small containers, and use familiar purposeful icons.

**Don't:** Disable submit buttons because of form errors; repeat large buttons throughout a page; mix full-width and flexible-width buttons in the same group; crowd one area with secondary actions; use unrelated icons; exceed four words.

## Accessibility
- Use the native HTML `button` element.
- Maintain a visible focus indicator with the documented **4.5:1** contrast.
- When visual context is needed to understand a button, expose equivalent context to assistive technology, for example with `aria-describedby`.
- Make disabled actions discoverable by keyboard and screen reader when they can become enabled; communicate prerequisites nearby.
- For form errors, keep the submit button enabled and announce/display validation errors on activation.
- Changes to component markup or design may affect accessibility; consult the Design Standards team before substantial customization.

## Keyboard interactions
| Key | Expected interaction |
|---|---|
| Space or Enter | Activate the button. |

Focus normally remains on the button after activation. If it opens or closes a container, focus moves to the target or returns to the invoking control as appropriate.
