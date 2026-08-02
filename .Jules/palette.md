## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.

## 2025-07-07 - Compound aria-labels for icon-count buttons
**Learning:** When an icon-only button also contains a visible numerical count (e.g., likes or comments count next to an icon), screen readers can fail to provide context if the `aria-label` only specifies the icon intent. Providing just the count makes it ambiguous, and providing just the intent hides the count.
**Action:** Always construct and dynamically update a compound `aria-label` that includes both the action's intent/state and the count (e.g., '点赞, 15') to provide adequate context for screen readers.
