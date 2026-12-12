# Checkbox

**Source:** Optum Design Standards > Components > Web components > Checkbox  

## Overview
Checkboxes allow users to select multiple options, confirm acceptance before submitting, or manage nested selections. They can also be used for filters.

## When to use
- Multiple selections within a list, group, or category.
- Filtering data.
- Acceptance of terms and conditions or other confirmations.
- Parent-child bulk selection and individual selection.

**Avoid:** Mutually exclusive choices (use radio buttons) and instant on/off settings (use toggle switches).

## Anatomy
- Interactive square checkbox input with an associated text label.
- For grouped controls, a `fieldset` and `legend` provide the group name and context.

## Formatting
- Use sentence-case, concise, descriptive labels; avoid inline links inside clickable labels.
- Use a descriptive group legend and short instruction text where needed.
- Consider a select component for groups with more than ten items.
- Required groups show an asterisk and explanatory instruction; optional groups have no marker.
- Hint text should be one or two concise complete sentences, usually ending with a period. Formatting examples need not end with a period.

## States and behavior
- **Unselected:** Default state; avoid preselecting choices.
- **Selected:** Option chosen.
- **Indeterminate (mixed):** Some, but not all, nested child options are selected.
- **Rest / hover:** Visual interaction states.
- **Error:** For missing required or invalid selections, show a highlighted group with one icon and message below; a standalone checkbox may also show an error.
- **Disabled:** May be checked or unchecked, cannot be changed, and remains focusable per the source; its label must remain legible.
- **Focus:** 3px outline around the focused checkbox.
- **Overflow:** Wrap long legends, hints, and labels.
- **Cursor:** Default arrow on hover; not-allowed when disabled.

### Nested selection rules
- Selecting a parent selects every child.
- Clearing a parent clears every child.
- Selecting only some children puts the parent in the indeterminate state.
- If any children remain selected after one is cleared, the parent is indeterminate.

## Content guidelines
- Group related options logically and consistently.
- Keep legends and labels scannable, preferably three words or fewer except for necessary legal acceptance wording.
- Write positive labels describing what selecting the option accomplishes.
- Avoid using a checked state to mean disabling a feature.
- Avoid default preselected choices.

## Accessibility
- Use native HTML `input type="checkbox"`.
- Associate labels, help text, and error text programmatically with controls.
- Wrap groups in `fieldset` with descriptive `legend`.
- Mark required controls using `aria-required` where appropriate, communicate the requirement visibly, and provide validation messages.
- Announce or warn users when selecting a checkbox changes context.
- Ensure individual and grouped error states are understandable to screen-reader users.
- Consult the Design Standards team before substantial changes to markup or design.

## Keyboard interaction
| Key | Action |
|---|---|
| Space | Toggle selected/unselected. If initially indeterminate, first press selects it. |

## Do / Don't
**Do:** Use for multiple selections, clear group labels, and indeterminate parent states when child selection is mixed.

**Don't:** Use for mutually exclusive choices, leave a parent unselected while children are selected, or group unrelated options without explanation.
