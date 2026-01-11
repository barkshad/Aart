# Palette's Journal - CRITICAL LEARNINGS ONLY

This journal is for CRITICAL UX/accessibility learnings. It is not a log of my daily work.

Format:
`## YYYY-MM-DD - [Title]`
`**Learning:** [UX/a11y insight]`
`**Action:** [How to apply next time]`

## 2024-05-24 - Keep Pull Requests Atomic

**Learning:** Including auto-generated files like `pnpm-lock.yaml` in a feature-focused pull request obscures the core changes and can be rejected during code review. Dependency updates should be handled in separate, dedicated PRs.

**Action:** Before submitting, I will always review the list of changed files to ensure that only files directly related to the feature or bug fix are included. I will discard any unrelated changes, especially those to lockfiles, unless the task is specifically about dependency management.
