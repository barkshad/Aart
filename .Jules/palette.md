## 2025-05-15 - Persistent Confirmation Toasts
**Learning:** For destructive actions, custom confirmation toasts provide better visual integration than native confirm dialogs. However, they must be made persistent (duration: Infinity) and accessible by using role='alertdialog', aria-modal='true', and proper focus management.
**Action:** When implementing custom confirmations, ensure the 'Cancel' button is auto-focused and proper ARIA labels are used.
