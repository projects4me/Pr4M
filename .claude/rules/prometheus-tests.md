---
paths:
  - "prometheus/tests/**"
---

# Prometheus test conventions

- No absence or negative assertions ("does not exist", "is not visible", "has no …") unless the issue asks for them. The reviewer removes them; they pass for the wrong reason and flake.
- After closing a modal, wait with `waitForModalClosed` (`tests/acceptance/steps/common-steps/modal-steps.js`, step "The modal is closed") before asserting anything else. Never assert on a modal's existence or absence right after the close action: a native dialog closes in a later task, so `settled()` can resolve too early.
- A test the issue requires is never replaced by a weaker one (fewer steps, dropped assertion, skipped scenario). If it can't be built as specified, say so in the hand-off and propose a follow-up issue for it.
- Selectors are `data-test-*` only (see `prometheus-ui-components.md`).
