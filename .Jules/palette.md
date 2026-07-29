## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.

## 2025-07-28 - Compound Aria-Labels for Action Icons
**Learning:** Icon-only buttons or buttons that display an icon alongside a numerical count (like "Heart Icon" + "15") often lack sufficient context for screen readers. Simply reading "15" is confusing.
**Action:** When adding accessibility to such elements (like `.detail-action`), dynamically construct a compound `aria-label` that combines the action's intent (derived from the icon class, e.g., `fa-heart` -> "点赞") with the visible count (e.g., "15"), resulting in a clear label like "点赞, 15".
