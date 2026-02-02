## 2025-05-15 - Focus Visibility for Composite Selectors
**Learning:** Components using visually hidden inputs (sr-only) wrapped in labels lack default focus indicators, making them inaccessible to keyboard users.
**Action:** Use `focus-within:ring` on the parent label to provide clear visual feedback when the hidden input receives focus.
