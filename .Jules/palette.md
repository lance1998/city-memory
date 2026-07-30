## 2025-07-07 - Global Keyboard Accessibility for Pseudo-Buttons
**Learning:** Adding `tabindex="0"` and `role="button"` makes `div`/`span` elements focusable and semantic, but it does *not* automatically trigger `click` handlers when pressing `Enter` or `Space` (unlike native `<button>` elements). This is a common accessibility trap in apps that heavily rely on pseudo-buttons.
**Action:** When adding accessibility to non-native interactive elements across an application, establish a global `keydown` event listener to delegate `Enter` and `Space` key presses to `document.activeElement.click()`, ensuring consistent keyboard accessibility without having to refactor every single component.

## 2026-07-30 - Compound ARIA Labels for Icon+Count Buttons
**Learning:** When icon buttons conditionally display text (such as action counts) and rely primarily on visual cues, dynamically building a compound `aria-label` (e.g., '取消点赞, 15') via a MutationObserver provides much better context for screen readers than simply adding static labels or relying on raw numbers.
**Action:** Always construct a compound `aria-label` that includes both the intended action/state and the associated count/text when adding accessibility to dynamically rendered interactive elements.
