# Action card

**Source:** Optum Design Standards, Web components / Card / Action card (captured from Edge).

## Overview
An action card is a card variant focused on presenting a title and an actionable choice. The page directs readers to the main Card documentation for general rules and concentrates on action-card-specific elements.

## When to use
- Organize a small amount of related information into an easy-to-scan layout.
- Offer an entry point to more detailed content or a task.
- Arrange related information together on a page.

**Avoid:** Menu lists or using card borders only as decoration.

## Anatomy and modifiers
- **Minimum structure:** Container, title, and one of three calls to action (the browser text does not identify the three types).
- **Optional additions:** Icon, descriptive information, badge, and bottom bar.
- The source includes sections titled **Modifiers**, **Behavior**, and **Responsive behavior**, but their visual detail was not available in the extracted page text.

## Content and layout
- Clearly communicate what users can expect when they follow the action.
- Use a strong hierarchy for text and visuals.
- Aim for headings of **5–7 words**, in sentence case and focused on value.
- Use sentence case for subheadings and body text.
- Keep action labels **1–4 words**, preferably an explicit verb phrase.
- Provide meaningful alt text for informational images.

## Accessibility
- Card boundaries: **3:1** contrast against adjacent colors.
- Important non-text content: **4.5:1** contrast against adjacent colors, per source guidance.
- Maintain sequential semantic headings.
- Use `alt=""` for decorative images; meaningful alt text for informational ones.
- Follow button and link component requirements; avoid fixed-height content containers and making the entire card interactive.
- **Buttons:** Activate with Enter or Space.
- **Links:** Activate with Enter.
- Consult the Design Standards team before substantial accessibility-affecting customizations.
