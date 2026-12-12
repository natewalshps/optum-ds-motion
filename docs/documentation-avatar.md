# Avatar

**Source:** [Avatar · Optum Design Standards](https://zeroheight.com/2a5f819ca/v/57640/p/131646-avatar)

## Overview and use
An avatar visually represents an individual, team, organization, group, or project.

## Variants
- Text (default): Displays initials when a name is provided.
- Dynamic O.
- Account icon.
- Image: A user-uploaded image can replace initials.

## Anatomy
1. **Avatar:** Initials or uploaded image.
2. **Name label:** Person, organization, or group name.
3. **Title:** Optional supporting context below the name.

## Formatting
### Size
The page lists six sizes: XS, small, medium, large, XL, and XXL (although its prose says “four”). Use consistent sizes within a group.

| Size | Recommended contexts |
|---|---|
| XS / Small | Tables, global navigation, chat |
| Medium | Tree structures |
| Large / XL / XXL | Lists, tree structures, cards |

### Color
- Six primary and three secondary color choices are available.
- Reserve Orange lighter, Iron, and Bright blue for contexts needing extra differentiation.
- When displaying multiple avatars, vary colors to reduce the overall amount of brand color.
- Text on avatars must meet at least 4.5:1 contrast against the background.
- Avatars are monochromatic; internal icons inherit the border color.

### Labels
- Display a label by default; it may be plain text, an internal link, or an external link.
- Labels may be right-aligned beside the avatar or centered beneath it.
- Unlabeled avatars must not be interactive.
- A label may be omitted when avatars only communicate a count of participants rather than identity.

### Initials
- Two-word name: Use the uppercase first letter of each word.
- Single-word name: Use its first two letters, first uppercase and second lowercase.
- Use no more than two initials to avoid overflow.
- When initials are unavailable, use a placeholder icon.

### Images
- Uploaded images replace initials.
- Encourage sharp head-and-shoulders portraits with neutral backgrounds, especially for larger avatars.

## Modifiers
- **Title:** Optional second line of descriptive context.
- **Label alignment:** Beside or centered below.
- **Shape:** Circular or rounded rectangle.
- **Outline:** With or without an outline.

## Behaviors and states
- Visual states communicate status while retaining a consistent appearance.
- Keyboard focus adds a 3px outline around the avatar and focused label link.
- Hovering an interactive avatar uses the pointer cursor.

## Usage guidelines
### Do
- Vary avatar colors to distinguish multiple people or entities on one page.
- Keep avatar sizes consistent within a collection.
- Include meaningful alt text, usually the represented person or entity name.
- Provide a visible label, especially for interactive avatars.

### Don't
- Mix avatar sizes in the same list or collection.
- Make an unlabeled avatar interactive.
- Display more than two initials.

## Accessibility
- Avatars may be static or interactive.
- A visible label is recommended for all avatars and required for avatars functioning as links.
- Visible labels must have a minimum 4.5:1 contrast ratio against the background.
- Provide alt text identifying the represented person or entity.

## Keyboard interactions
| Key | Expected interaction |
|---|---|
| Space or Enter | Activate an avatar link. |
