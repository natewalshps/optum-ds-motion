# Clickable card

**Source:** Optum Design Standards, Web components / Card / Clickable card (captured from Edge).

## Overview
A clickable card is a simplified card that acts as a single link or button. The card surface responds to hover and focus. Link-style clickable cards underline their titles on hover/focus; button-style cards do not.

## When to use
- Organize a short, digestible group of related information.
- Provide an entry point to deeper content or a task.
- Present related items together on a page.

**Avoid:** Menu lists or decorative borders around unrelated content.

## Variants
| Variant | Intended use |
|---|---|
| Basic | General-purpose clickable card. |
| Payment | Displays bank icons. |
| Promo | Highlights special content; use sparingly. |

## Anatomy and interactive area
- The **entire card is interactive**, except an optional **bottom bar**.
- Hover and focus styling applies to the card; the bottom bar, when present, is outside the card's focus area.
- Clickable cards in a group should have similar content and styling.

## Behaviors and states
- Default presentation uses a **shadowed border** to signal interactivity.
- **Hover:** Add shading across the card.
- **Focus:** Highlight the card border.
- **Link version:** Also underline the title on hover and keyboard focus.
- **Button version:** Do not underline the title.
- Preserve recognizable states without drastically altering the component.

## Semantics
- Use a **button** when activating the card opens a modal or drawer or invokes an API/action.
- Use a **link** when activating the card navigates to another page.
- Follow ordinary button and link accessibility and interaction conventions.

## Content guidelines
- Explain what will happen when the card is activated.
- Keep headings around **5–7 words**, focused on user value.
- Use sentence case for headings, subheadings, and body text.
- Keep CTA text **1–4 words**, using an action verb phrase.
- Make the information hierarchy clear; use concise content.

## Accessibility
- Card boundaries should meet **3:1** contrast against adjacent colors.
- Important non-text content should meet **4.5:1** contrast against adjacent colors, per the source.
- Meet brand text/background contrast requirements.
- Provide meaningful alternative text for informative images.
- Hide decorative images from assistive technology using `alt=""` or `aria-hidden="true"` for decorative SVGs.
- Preserve correct link/button semantics and keyboard behavior.
- Consult the Design Standards team before substantial accessibility-affecting customizations.
