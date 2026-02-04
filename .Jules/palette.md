## 2025-05-15 - [Keyboard Focus for SR-Only Inputs]
**Learning:** In applications using visually hidden inputs (`sr-only`) wrapped in labels (like custom radio buttons or checkboxes), it's crucial to apply `focus-within` styles to the parent label. Without this, keyboard users navigating via Tab will not see a focus indicator, as the input itself is hidden.
**Action:** Always use `focus-within:ring-*` or similar focus indicators on container elements that wrap `sr-only` interactive elements to maintain keyboard accessibility.
