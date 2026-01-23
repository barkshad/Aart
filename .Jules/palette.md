## 2024-07-25 - Replace System Alerts with Inline Errors

**Learning:** System `alert()` calls for form validation are disruptive and inaccessible. They interrupt the user flow, are not consistently styled, and can be missed by screen readers. Replacing them with non-disruptive inline error messages associated with the relevant input fields is a significantly better UX pattern.

**Action:** In future form validation tasks, I will prioritize implementing inline error messages that are programmatically linked to their respective inputs using `aria-describedby`. This improves accessibility and provides a smoother user experience.
