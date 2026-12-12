# Modal

**Source:** Optum Design Standards > Components > Web components > Modal

## Overview
A modal is a deliberately disruptive dialog for critical information or a decision/action required before returning to the underlying page. While open, it blocks interaction with the main content. Use sparingly.

## When to use
- An issue prevents normal operation.
- A critical task, decision, or acknowledgment requires immediate attention.
- A user must confirm a consequential action, such as deletion or cancellation.

**Avoid:** Routine status feedback (use notifications), marketing messages, long transactions, complex tasks, or multi-step workflows.

## Anatomy
1. **Heading:** Brief, sentence-case title describing the task or decision.
2. **Close icon (required):** Dismisses without submitting data.
3. **Content area:** Essential information needed to decide or act.
4. **Call to action (optional):** Button/link area. Although the anatomy mentions one to three elements, the usage guidance recommends **no more than two actions**.
5. **Overlay:** Darkens and disables the page behind the dialog.

## Placement and formatting
- Center the modal vertically and horizontally.
- Overlay the entire background with **70% Neutral 90**.
- The underlying page cannot be clicked or scrolled while the modal is open.
- For two action buttons, put **primary on the left** and **secondary on the right**.
- Keep headings and content concise and task-oriented.

## Dismissal
- Close icon in the upper-right corner.
- Cancel, OK, or another applicable action button.
- Clicking or tapping the overlay.
- Pressing **Escape**.

## Responsive behavior
- Width adapts to the viewport; height follows content.
- At **95% of viewport height**, an internal scrollbar appears.
- Below **540px**, the modal switches to mobile styling and extends to the viewport edges.
- Avoid excessive content that forces scrolling and hides important details.

## Usage guidelines
- Show **only one modal at a time**; do not replace it with another modal.
- Reserve modals for genuinely critical interruptions.
- Use short titles that communicate the outcome of continuing.
- Avoid complex interactions and lengthy content.

## Accessibility and focus management
- Text must contrast at least **4.5:1** with its background.
- Every interactive element needs a visible keyboard-focus indicator.
- When opened, move focus to the first active control, such as **Close**.
- **Trap focus inside the modal** until dismissal; underlying content must be unavailable to keyboard and screen-reader navigation.
- The overlay must disable background interaction.
- When dismissed, return focus to the control that opened the modal.
