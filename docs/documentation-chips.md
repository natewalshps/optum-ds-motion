# Chips

**Source:** [Chips · Optum Design Standards](https://zeroheight.com/2a5f819ca/v/57640/p/366405-chips)

## Overview
Chips are compact interactive controls representing an input, attribute, or action. They use short labels and optional icons to help users identify, select, and manage discrete information.

## Variants
| Variant | Function |
|---|---|
| Selectable | Toggle a filter on or off to change visible content. |
| Dropdown | Open an interface to view values or make further selections. |
| Dismissible | Display a user-applied filter and allow its removal. |

## Selectable chip: usage
- **Use when:** Users need a quick, visually prominent way to filter content.
- **Avoid when:** Content does not require filtering or there is only one filter choice.
- Selectable chips generally appear together and can combine filters to narrow results.
- Use them instead of checkboxes when stronger visual emphasis is beneficial.

## Anatomy and formatting
- A compact, labeled interactive control; the page includes an anatomy diagram that was not available in the extracted text.
- **Left-align** selectable chips.
- Position them below a search field, in one row or a wrapped group.
- Use **16px spacing** between grouped chips.
- When paired with dropdown chips, separate the types clearly: **dropdown chips on the left**, selectable chips on the right.

## Behavior and states
- Selectable chips have **selected** and **unselected** variants, each with **rest** and **hover** states.
- Toggling a selectable chip changes the scope of displayed content.
- Dismissible chips remove user-applied selections.

## Content guidelines
- Use brief, context-specific labels.
- Provide surrounding explanatory copy when a short chip label cannot convey its meaning alone.

## Accessibility
- The chip's accessible name should reflect its label.
- Announce the selected/unselected state to screen readers.
- For multiple selections, announce how many choices are selected.
- Expose the control's role and state programmatically, rather than relying on appearance alone.
- Every enabled chip is focusable.
- If a removable chip has only a remove action, treat the chip and remove icon as one focus target.
- If it also has another action, such as selection, expose the chip action and remove icon as separate focus targets.
- Show a remove icon whenever the user can remove a selected input.

## Keyboard interactions
| Key | Source-described interaction |
|---|---|
| Tab | Moves focus to an enabled chip. |
| Space | The page's keyboard table repeats the focus description; it does not explicitly describe activation. |
| Backspace / Delete | Removes the currently focused input chip. |

## Do / Don't
**Do:** Use selectable chips as a visually prominent alternative to checkboxes for multiple filtering choices.

**Don't:** Use selectable chips for only one filter choice.
