# Card (Basic card)

**Source:** [Card · Optum Design Standards](https://zeroheight.com/2a5f819ca/v/57640/p/503f85-card/b/345dd5)

## Overview
Cards are flexible content containers that visually group a small amount of related information, often serving as entry points to deeper content or tasks. They may combine headings, concise text, images, videos, and actions. Groups of cards can present collections of similar content.

## Component usage
- **Use when:** Organizing related information into scannable blocks; providing a short introduction to detailed content or a task; arranging one or more related sets of information on a page.
- **Do not use when:** Presenting a menu list, or merely adding a decorative border around unrelated content.

## Variants
The Card documentation identifies four types (each has its own file; see the master file):
- Basic card
- Action card
- Clickable card
- Selectable card

## Anatomy
1. **Media (optional):** Brand-approved photograph, illustration, or embedded video supporting the topic.
2. **Heading:** Short, engaging summary in sentence case.
3. **Subheading (optional):** Supporting context.
4. **Content text:** Concise, relevant information.
5. **Call to action (optional):** One or two buttons or links.
6. **Reaction icon:** Can switch between filled and unfilled states to categorize cards.

The minimum content is a heading and content text; other elements are optional.

## Formatting and layout
- Keep optional elements in their prescribed positions to preserve hierarchy.
- Card width is fluid and follows the parent container or column grid, responding to viewport size.
- Height is content-driven, while cards in the same row should have consistent visual height.
- Use clear visual and textual hierarchy.

## Content guidelines
- Explain what the user will find or accomplish when following the card's destination or action.
- Keep headings around **5–7 words**, emphasizing user value.
- Use sentence case for headings, subheadings, and body text.
- Keep button and link labels to **1–4 words**, preferably an action-oriented verb phrase.
- Include only essential summarized information.
- Use consistent elements across cards displayed as a group; avoid mixing unlike card structures.
- Do not overload cards with excessive content.

## Accessibility
- Visual boundaries that identify the component's extent should meet **3:1** contrast.
- Important non-text content should meet **4.5:1** contrast against adjacent colors, per the source page.
- Use properly ordered semantic headings (`h1` through `h6`).
- Give informational images meaningful alternative text; use an empty `alt` attribute for decorative images.
- Follow brand text/background contrast requirements.
- Embedded links and buttons must follow their own component behavior and accessibility guidelines.
- Avoid fixed-height content containers that can interfere with keyboard interaction.
- **Avoid making the entire card interactive.**
- Consult the Design Standards team before substantial changes to the markup or design.
