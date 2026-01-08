## 2024-05-22 - Group Focus for Linked Buttons

**Learning:** When a `<button>` is wrapped in an `<a>` tag, the `<a>` tag receives keyboard focus, not the button itself. Applying `focus-visible:` styles directly to the button will have no effect.

**Action:** To provide a focus ring on the button when the parent link is focused, use Tailwind's `group` utility. Add the `group` class to the parent `<a>` tag and then use `group-focus-visible:` variants on the child `<button>` component. This correctly applies the focus styles during keyboard navigation while avoiding them on mouse clicks.
