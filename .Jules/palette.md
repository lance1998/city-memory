## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.

## 2025-07-07 - Accessibility for Dynamically Generated Menu Items
**Learning:** Custom dropdown/menu items constructed dynamically with pseudo-elements (like `div`) without explicitly declared HTML missing native interactive properties are completely invisible to keyboard users and screen readers unless explicitly marked.
**Action:** Always add `role="button"` and `tabindex="0"` to dynamically generated non-native interactive elements to ensure they are accessible.
