# Optum Design Standards: Web Components (master file)

**Read this file first.** It holds everything common to all component docs and lists every component file. Component files contain only component-specific content and do not repeat anything below.

## About this documentation
- **Origin:** Structured paraphrases of the accessible text of the Optum Design Standards site (zeroheight: https://zeroheight.com/2a5f819ca/v/57640). Each component file has a `Source:` line with its own page.
- **Not included:** Figma assets, visual examples and anatomy diagrams. Where a source page exposed no text for a section, the component file says so.
- **File naming:** `documentation-<component>.md`, one component (or component variant) per file.
- **Section pattern:** Overview / usage, Anatomy or variants, Formatting, Behavior and states, Usage guidelines, Accessibility, and (where documented) Keyboard interactions. Not every file has every section.

## Conventions that apply to every component
- **Text:** Sentence case (except proper nouns and product names); no colon after field labels.
- **Contrast:** Text and meaningful icons need at least 4.5:1 against their background; component boundaries and important non-text content follow the 3:1 / 4.5:1 rules stated in each file.
- **Keyboard focus:** A visible focus indicator is required (typically a 3px outline).
- **Spacing:** 8px spacing scale (4px increments for fine adjustments).
- **Color alone:** Never convey status by color alone; pair with text and, where appropriate, a familiar icon.
- **Markup:** Prefer native semantic HTML elements. Changes to component markup or design can affect accessibility; consult the Design Standards team before substantial customization.
- **Component choice:** Links navigate; buttons perform actions. Use the `Use when` / `Avoid when` guidance in each file to pick between similar components.

## Component files

| Component | File |
|---|---|
| Action card | [documentation-action-card.md](documentation-action-card.md) |
| Autocomplete | [documentation-autocomplete.md](documentation-autocomplete.md) |
| Avatar | [documentation-avatar.md](documentation-avatar.md) |
| Badge | [documentation-badge.md](documentation-badge.md) |
| Breadcrumbs | [documentation-breadcrumbs.md](documentation-breadcrumbs.md) |
| Buttons | [documentation-buttons.md](documentation-buttons.md) |
| Card (basic card; shared card rules) | [documentation-card.md](documentation-card.md) |
| Checkbox | [documentation-checkbox.md](documentation-checkbox.md) |
| Chips (overview and Selectable) | [documentation-chips.md](documentation-chips.md) |
| Clickable card | [documentation-clickable-card.md](documentation-clickable-card.md) |
| File upload | [documentation-file-upload.md](documentation-file-upload.md) |
| Loading indicator | [documentation-loading-indicator.md](documentation-loading-indicator.md) |
| Modal | [documentation-modal.md](documentation-modal.md) |
| Notifications (overview and Banner) | [documentation-notifications.md](documentation-notifications.md) |
| Notification: Inline | [documentation-inline-notification.md](documentation-inline-notification.md) |
| Notification: Page | [documentation-page-notification.md](documentation-page-notification.md) |
| Notification: Toast | [documentation-toast-notification.md](documentation-toast-notification.md) |
| Selectable card | [documentation-selectable-card.md](documentation-selectable-card.md) |

**Related families:** the four card types (Card, Action, Clickable, Selectable) share rules in the Card file; the Notifications file is the overview for Banner, Inline, Page and Toast.

## Not yet documented
Accordion, Carousel, Cell, Datepicker, Footer, Global nav, Hero, Link, Pagination, Popover, Progress bar, Radio button, Ratings, Segmented control, Select, Side navigation, Step tracker, Tabs, Text area, Text field, Timeline, Toggle switch, Tooltip, Wizard. Chips: Dismissible and Dropdown subpages are not captured.

## Other files in this folder
- [rad-spacing-main/rad-spacing.md](rad-spacing-main/rad-spacing.md): a Figma spacing skill, not a component doc.
- `comonent-documentation-2.md`, `component-documentation copy.md`, `component-documentation.md`: superseded source compilations/duplicates (the split files above replace them).
