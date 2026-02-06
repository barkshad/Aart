## 2025-05-15 - Accessible Hidden Inputs
**Learning:** Components that use visually hidden inputs (`sr-only`) wrapped in labels require `focus-within` on the parent container (label) to provide visual focus indicators for keyboard navigation. Without this, keyboard users cannot see where they are in a radio or checkbox group.
**Action:** Always apply `focus-within:ring` styles to labels wrapping `sr-only` inputs to maintain accessibility.
