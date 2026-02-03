## 2025-05-15 - [Keyboard Focus for Hidden Inputs]
**Learning:** Components using visually hidden inputs (`sr-only`) wrapped in labels require `focus-within` on the parent container (label) to provide visual focus indicators (like Tailwind's `ring`) for keyboard navigation.
**Action:** Always check if custom radio/checkbox buttons provide a focus ring on the label when the hidden input is focused.
