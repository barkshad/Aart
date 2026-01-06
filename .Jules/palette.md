## 2024-07-25 - Prefer focus-visible for Keyboard-Only Focus States

**Learning:** Using `focus:` utility classes in Tailwind CSS applies focus rings for all users (mouse, touch, keyboard), which can be visually noisy. The `focus-visible:` variant is a better choice for accessibility and a cleaner UX, as it only shows the focus indicator during keyboard navigation. This avoids distracting outlines for mouse users while ensuring keyboard users have a clear visual cue.

**Action:** When implementing focus states for interactive elements, default to using `focus-visible:` variants over `focus:` to provide a more tailored and less intrusive user experience.
