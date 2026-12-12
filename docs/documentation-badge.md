# Badge

**Source:** [Badge · Optum Design Standards](https://zeroheight.com/2a5f819ca/v/57640/p/81d496-badge)

## Overview
A badge is a compact, noninteractive label placed within or near a larger UI component to communicate status, metadata, counts, attention needs, or featured content. Text, emphasis, and purposeful icons can help communicate its meaning.

## Component usage
- **Use when:** Highlighting keywords, messages, status, or classifications.
- **Do not use when:** Interaction is needed or a Notification component would be more appropriate.

## Variants
Badges may appear with or without icons, positioned on either side of the label. Icons should reinforce meaning, never serve as decoration.

| Color variant | Purpose | Optional icon |
|---|---|---|
| Neutral | General attributes; grouped labels with visual hierarchy | Contextual system icon |
| Information | Informational message, blue background | Information icon |
| Success | Positive or successful status, green background | Checkmark |
| Error | Negative or error status, red background | Error icon |
| Warning | Important caution, yellow background | Warning icon |

## Formatting
### Labels
- Use sentence case.
- Limit badge labels to three words.

### Alignment and grouping
- Badges may appear individually or in horizontal or vertical groups.
- Generally use the same color variant within a group.
- Separate adjacent badges with **8px** of spacing.
- Avoid mixing default and semantic badges, or including more than one semantic badge in a group.

## Modifiers
### Icons
- An icon may appear to the left or right of the label when it clarifies meaning.
- Use the specified matching icon for each semantic variant.
- Primary and neutral variants can use a contextual system icon.
- Do not add icons purely for visual decoration or use them excessively.

## Behaviors
### Flexible width
- Badge width expands to accommodate its label.
- Keep labels short enough to avoid wrapping at responsive sizes.
- The basic badge is not interactive.

## Usage guidelines
### Do
- Use badges for concise metadata, attributes, and content classification.
- Use semantic variants when status meaning needs reinforcement.
- Pair semantic badges only with their designated alert icons.

### Don't
- Use more than one semantic badge in the same group.
- Mix default and semantic badges in one group.
- Treat badges as interactive controls or replacements for notifications.

## Accessibility
- Never convey status through color alone: include descriptive text, optionally supported by an icon.
- Ensure the badge label communicates status independently of its color.
- Use icons with familiar, unambiguous meanings.
- Ensure **4.5:1** contrast for badge text and icons against the badge background.
- Badge-to-page-background contrast has no specific requirement because badges are noninteractive, but improve it when possible.
