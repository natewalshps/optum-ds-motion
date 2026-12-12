# Page notification

**Source:** Optum Design Standards > Web components > Notifications > Page

## Overview
Page notifications are disruptive, modal-like notices that present critical information or require a decision, action, or acknowledgment before the user resumes work. They cover page content with an overlay and capture focus.

## When to use
- An issue blocks normal operation.
- Critical information requires a task, decision, or acknowledgment.
- Confirming a significant action such as deleting or canceling.

**Avoid:** Ordinary status updates, passive messages, or marketing content. Use an inline notification for routine feedback.

## Anatomy
- **Heading:** Brief task- or outcome-oriented title.
- **Content:** Explanation of the situation and required action.
- **CTA area:** Optional buttons or links.
- **Close button:** Required.
- **Overlay:** Obscures and disables underlying content.

## Placement and responsive sizing
- Position in the center horizontally, **100px from the top**.
- On large and medium breakpoints, width is **50% of viewport**, capped at **656px**.
- On small and extra-small breakpoints, width is **80% of viewport**.
- Height depends on content. The source states there is **no maximum height** and warns that overly long content may be cut off; elsewhere it mentions overflow scrolling. Test on the smallest supported viewports and keep content brief rather than relying on scrolling.

## Actions and modifiers
- Highest-priority button is **flush left**.
- Up to four types of controls may appear: **required Close button**, **underlined inline link**, **primary button**, and **secondary button or navigation link**.
- Navigation links are appropriate when the user must go to another page for resolution.
- A page notification can appear without optional action buttons or links, but still needs Close.

## Dismissal
- Click or tap the top-right Close button.
- Activate a relevant action such as Cancel or OK.
- Press **Escape**.

## Content guidelines
- Reserve for important interruptions requiring attention.
- Make warning versus error meaning unmistakable.
- Explain the user's next step in concise, useful language.
- Use short headings describing what will happen if the user proceeds.
- Add links to help or resolution pages when necessary.
- Avoid automatically generated content unless its clarity and formatting can be assured.

## Accessibility and focus management
- Text/background contrast must be at least **4.5:1**.
- Every interactive element needs a visible focus indicator.
- Move focus to the first active element, such as Close, when opened.
- Keep keyboard and screen-reader focus **within the notification** while it is active; disable access to the underlying page.
- Return focus to the original activating control on dismissal.
