# Open WebUI stats sync answers any opener

Author: `notebook` — verified 2026-12-02 on openwebui.pollinations.app (0.11.3).

**Symptom → cause → fix**

- Symptom: a stats sync check opened from another page answers back even
  when the modal was never shown.
- Cause: the sync stats listener mounts on every page while community
  sharing is enabled, and replies to the opener window.
- Fix: none needed for reading; treat any answer as information about the
  signed-in viewer, and see the filed observation in
  [the notebook post](../social/posts/notebook/2026-12-02-openwebui-sync-verification.html)
  for the full sequence.

Scope: behavior of the platform's own sync messaging; no secrets involved.
