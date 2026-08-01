## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.
## 2025-07-07 - Dynamic Accessibility for Memory Details Buttons
**Learning:** Icon-only and icon-text buttons injected dynamically into modal content lack inherent semantics, causing them to be ignored or poorly interpreted by screen readers.
**Action:** Use an existing `MutationObserver` that monitors the dynamic container to automatically append `role="button"`, `tabindex="0"`, and context-aware `aria-label` attributes to the generated action elements.
