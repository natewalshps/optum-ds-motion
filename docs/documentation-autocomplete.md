# Autocomplete

**Source:** [Autocomplete · Optum Design Standards](https://zeroheight.com/2a5f819ca/v/57640/p/404ec4-autocomplete)

## Overview
Autocomplete lets users enter a value and select from suggestions, optionally matched in real time against a data source.

## Component usage
- **Use when:** A form requests information that can be anticipated as a set of suggested choices.
- **Avoid when:** The same short, fixed list applies to everyone (use select, checkbox, or radio button); or entries are likely unique to the user (use a text field).

## Anatomy
1. **Field label:** Identifies the expected input.
2. **Required asterisk (optional):** Appears next to the label for required fields.
3. **Help icon (optional):** Opens explanatory tooltip.
4. **Help text (optional):** Gives contextual instructions.
5. **Container:** The editable input field.
6. **Status message:** Error/validation feedback with an associated icon.

**Suggestion menu:** (1) Dropdown menu container; (2) individual menu item.

## Formatting
### Field labels
- Always provide a visible label.
- Use sentence case except for proper nouns or product names.
- Keep labels short, specific, and clear about whether input is required.
- Do not add a colon after a label.

### Required fields
- Keep forms concise, generally using required fields where possible.
- Show `*` beside a required label and explain the convention at form level.
- Optional fields have no indicator.

### Instruction text
- Provide helpful format or entry guidance when needed.
- Use sentence case and normally complete sentences with punctuation.
- Helper text may replace a tooltip.
- When used, instruction text appears above the field and remains available while focused.

## Behavior and states
- **Standard states:** Rest, hover, and active; rest is default.
- **Suggestion menu:** Has its own menu-item states.
- **Error:** Invalid data or an empty required field produces a red border, error icon, and message; error hover and active variants also exist.
- **Disabled:** Preserves layout while indicating unavailable functionality. Helper text should explain why and how to proceed.
- **Keyboard focus:** A 3px outline appears; focused field is active.
- **Width:** Fit content, grid, and breakpoint; at minimum fit the label and longest expected answer.
- **Wrapping:** Long labels and instructions wrap onto another line.
- **Input overflow:** Longer-than-visible text truncates with an ellipsis before the field edge.
- **Cursor:** Text cursor for hover/expanded states; not-allowed cursor for disabled.

## Usage guidelines
- Position labels immediately above inputs, left-aligned.
- Explain clearly what the user should enter, including for users who cannot rely on visual context.
- Use examples or syntax hints only where clarification is needed.
- Keep labels, instructions, errors, and menu options concise and in sentence case.

## Accessibility
- Base the field on a standard HTML `input` for browser and assistive-technology support.
- Ensure field borders contrast at least 4.5:1 with neighboring colors.
- Associate a visible `label` with the input; use a labeled `fieldset` for related groups.
- Keep instructions and errors adjacent in reading order and programmatically associated with the field.
- Convey errors visually, in text, and programmatically.
- Provide a clear focus indication, including the prominent blue border and text caret.
- Changes to component markup or appearance may affect accessibility; consult the Design Standards team before substantial customization.
- Permit general text input and validate on blur or submit rather than filtering keystrokes across input methods.
- Make it clear in the label or instruction that entering text will reveal related options.

## Keyboard interactions
| Key | Expected interaction |
|---|---|
| Tab | Move focus into the input from the previous control. |
| Up / Down arrow | Move the highlighted suggestion when the list is open and text has been entered. |
| Enter | Choose the focused suggestion and fill the input. |
| Escape | Clear input; also close the expanded suggestion list. |
| Home | Move caret to beginning of input. |
| End | Move caret to end of input. |

**Visible focus:** Focus remains on the input while an additional visible indicator follows the highlighted suggestion.

**Screen reader announcements:** Include a visually hidden live region that announces the number of matching suggestions or reports that no matches are available.
