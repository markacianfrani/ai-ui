# @cianfrani/ai-ui

## 0.1.0-alpha.5

### Minor Changes

- 306e374: Add public typography and radius tokens, and make the `--ai-*` surface win over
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

## 0.1.0-alpha.4

### Minor Changes

- 8fd2499: Remove the built-in "Assistant" label from ai-message. The label attribute is gone; supply a label via the existing `actor` slot instead (slotted content inherits the overline label styling via `--ai-message-assistant-label-color`).

## 0.1.0-alpha.3

### Patch Changes

- a6e7479: Fix implicit-undefined return in `extractFirstStructuredField`.

  The function declared a `string[] | undefined` return type but had no
  `return` statement after its loop, relying on implicit undefined return.
  This tripped TS7030 (`noImplicitReturns`) in consumers that type-check
  this package's source under stricter compiler flags. Runtime behavior is
  unchanged — the function already returned `undefined` when no structured
  field was found; the return is now explicit.

## 0.1.0-alpha.2

### Patch Changes

- b31e936: Align the event disclosure chevron with tool call chevrons.

## 0.1.0-alpha.1

### Minor Changes

- 5e0c636: Set up npm OIDC trusted publishing via GitHub Actions. Future releases
  publish automatically on merge of a Version Packages PR, with provenance
  attestation and no stored NPM_TOKEN.
