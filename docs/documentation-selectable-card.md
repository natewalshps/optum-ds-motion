# Selectable card

**Source:** Optum Design Standards, Web components / Card / Selectable card (captured from Edge).

## Overview
A selectable card presents one topic in a compact container and functions as a **radio button or checkbox**. Unlike a general content card, it is an input control. Refer to the main Card section for shared card guidelines.

## When to use
- Present related choices in a clear, scannable layout.
- Let users select one or more card-based options.
- Organize related information in a common page area.

**Avoid:** Menu lists or decorative card borders around unrelated content.

## Anatomy
- **Container:** Defines the card's visual boundary.
- **Heading:** Describes the option.
- **Content:** Brief supporting description.
- **Selection control:** Checkbox or radio button, giving the card its input behavior.
- **Optional elements:** Image, subheading, buttons, or links.

## States and behavior
- Visual states communicate the card's current status without drastically changing its design.
- Clicking anywhere on the card selects or deselects its control, subject to radio-button or checkbox behavior.
- The **whole card receives a visible focus border**, although the actual keyboard focus is on the underlying input control.
- The source also contains a bottom-bar focus statement referring to a *clickable card*; it does not clearly establish a selectable-card-specific bottom-bar rule.

## Content guidelines
- Provide concise information that explains the choice and its consequences.
- Use headings of approximately **5–7 words** where practical.
- Use sentence case for headings, subheadings, and body text.
- If including action labels, use **1–4 words** and an action-oriented phrase.
- Give informational images descriptive alternative text.

## Accessibility
- **One tab stop per card.** Do not require separate keyboard stops for the card and its selection control.
- Screen readers should announce the card's **title**, **input type** (radio button or checkbox), and **checked/unchecked state**.
- Provide a visible focus indicator around the **entire card**.
- Activate the control with **Space or Enter** when focused, as described in the source.
- For radio-button groups, use standard radio-group arrow-key navigation; for checkboxes, use standard Tab navigation.
- Card boundaries must meet **3:1** contrast; important non-text content should meet **4.5:1** against adjacent colors, per source guidance.
- Follow brand text contrast requirements and consult the Design Standards team before substantial customization.

## Keyboard interactions
| Key or action | Expected interaction |
|---|---|
| Tab | Move between checkbox-style selectable cards or into/out of a radio group. |
| Up / Down arrow | Move between choices in a radio-button group. |
| Space | Select or deselect the focused control as appropriate. |
| Enter | Activate the focused control, as described in the source. |
| Click anywhere on card | Activate the associated selection control. |
