## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.

## 2023-10-27 - Icon-only count buttons ARIA label
**Learning:** Icon-text buttons displaying only numbers (e.g., likes or comments counts) need compound ARIA labels (e.g., "点赞, 15") to provide context for screen readers; otherwise, the user only hears a number without knowing what it means.
**Action:** Always construct and dynamically update a compound `aria-label` that includes both the action's intent/state and the count when adding accessibility to icon-text count buttons.
