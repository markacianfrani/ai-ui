---
"@cianfrani/ai-ui": minor
---

Add public typography and radius tokens, and make the `--ai-*` surface win over
the legacy component-local aliases.

- `--ai-font-size-title`, `--ai-font-size-ui`, `--ai-font-size-meta`, and
  `--ai-font-size-xs` are now documented and consumed first; `--font-size-*`
  remains as a fallback.
- `--ai-markdown-h1-size`, `--ai-markdown-h2-size`, `--ai-markdown-h3-size`,
  and `--ai-markdown-radius` expose markdown typography and code-block radius.
- `--ai-event-radius` and the new `--ai-event-summary-radius` are documented;
  the latter owns the summary/control radius, so existing `--ai-event-radius`
  behavior is unchanged.
- Code-block and user-bubble radii prefer `--ai-markdown-radius` / `--ai-radius`
  before the generic `--radius`.
- Component spacing now falls back through `--ai-space-*` before the built-in
  rem defaults, so an app-wide spacing scale reaches shadow styles.

Defaults and the previous aliases are unchanged, so no visual change is
expected for consumers who do not set the new tokens. No component API was
removed.
