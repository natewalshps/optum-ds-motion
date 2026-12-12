# Breadcrumbs

**Source:** [Breadcrumbs · Optum Design Standards](https://zeroheight.com/2a5f819ca/v/57640/p/63998c-breadcrumbs)

## Overview
Breadcrumbs are supplemental navigation trails showing a user's location in a website's hierarchy. They typically appear below global navigation and above the page title, beginning at the site root (often Home) and progressing toward the current page.

## Component usage
- **Use when:** Helping users understand their position in a multi-level site, or offering shortcuts to sibling content within parent categories.
- **Do not use when:** A page is top-level; the UI represents steps in a process (use a step tracker); or navigation is within a page or category (use side navigation).

## Variants and anatomy
- Expanded breadcrumb variants contain **two to four levels**.
- The default expanded trail supports up to **four hierarchical levels**.
- The trail consists of ordered page links from root to current location.

## Formatting
### Labels
- Keep link names short, descriptive, and consistent with destination page names.
- Order links from highest-level parent to increasingly specific pages.
- Use sentence case, except for proper nouns.

### Placement
- Position at the **top left of the main content area**, below the header/global navigation and above the page title.
- Left-align with the main navigation.
- Start with Home or the relevant root, then follow the hierarchy to the active page.

## Behavior and states
- Visual states distinguish links without substantially changing the component's appearance.
- **Keyboard focus:** A 3px outline follows the shape of the focused element.
- **Overflow:** Wrap to additional lines if space is limited; preferably no more than three lines.
- **Cursor:** Use a pointer for hovered or active links.

## Usage guidelines
### Do
- Treat breadcrumbs as supplementary to primary navigation, not as a replacement.
- Reflect the site's information architecture, **not the user's browsing history**.
- Use on clearly structured, content-rich sites with at least two hierarchy levels, particularly deep categories.
- Keep labels short and align the trail under global navigation.

### Don't
- Use breadcrumbs on Home or another top-level page alone.
- Include decorative icons in the trail.
- Substitute breadcrumbs for a sequential step tracker.

## Accessibility
- Implement using semantic HTML: a `nav` landmark containing an ordered list of links.
- Hide purely visual separators from screen reader announcements.
- Match breadcrumb names to page names.
- Ensure text contrast of **at least 4.5:1** against the background.
- Preserve keyboard operation and assistive-technology compatibility.
- Consult the Design Standards team before substantial markup or design changes that could affect accessibility.

## Keyboard interactions
| Key | Expected interaction |
|---|---|
| Tab | Focus the next link or button. |
| Shift + Tab | Focus the previous link or button. |
| Enter | Follow the focused link. |
