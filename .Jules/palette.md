## 2025-05-15 - [Accessible Custom Confirmation Toasts]
**Learning:** Replacing native `window.confirm` with custom toasts improves visual consistency and allows for better accessibility control (e.g., `role="alertdialog"`, `aria-modal="true"`, and `autoFocus` on safe actions). Using `duration: Infinity` ensures the user has time to read and act on destructive confirmation prompts.

**Action:** Prefer persistent custom toasts over native browser dialogs for confirmation flows, ensuring proper ARIA roles and focus management.

## 2025-05-15 - [Keyboard Visibility for Hidden Inputs]
**Learning:** When using `sr-only` inputs inside label containers (common for size/color selectors), the parent container must use `focus-within` styles to provide the necessary visual focus indicator for keyboard users.

**Action:** Always apply `focus-within:ring` or similar styles to label containers that wrap visually hidden radio buttons or checkboxes.
