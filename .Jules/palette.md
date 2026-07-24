## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.

## 2025-07-24 - Dynamic ARIA Labels for Numeric Icon Buttons
**Learning:** Icon-text buttons that visually display only a numerical count (like likes or comments) are read poorly by screen readers if they only announce the number. A static `aria-label` is also insufficient if the state or count changes dynamically.
**Action:** Always construct and dynamically update a compound `aria-label` that includes both the action's intent/state and the count (e.g., "点赞, 15" or "取消点赞, 16") to provide full context, and ensure the logic safely checks for the icon node rather than relying strictly on text siblings, as some buttons might be pure icon-only.
