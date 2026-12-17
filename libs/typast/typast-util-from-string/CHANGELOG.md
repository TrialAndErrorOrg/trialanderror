# typast-util-from-string

## 0.1.0

### Minor Changes

- [`3059bc4`](https://github.com/TrialAndErrorOrg/trialanderror/commit/3059bc4469cbf3cef0d748f87ddb238b49bdf630) Thanks [@tefkah](https://github.com/tefkah)! - Typst support: `typast`, a unist syntax tree that mirrors Typst's own (`typst-syntax`), parsed with
  Typst's parser (`typast-util-from-string`, native through napi-rs in Node.js, WebAssembly in the
  browser) and serialized with `typast-util-to-typst`; the `retypst` unified processor and plugins;
  `typast-util-visit`, `typast-util-to-string` and `typast-builder`; docx → Typst (`ooxast-util-to-typast`, `reoff-typast`)
  and LaTeX → Typst (`unified-latex-util-to-typast`, `unified-latex-typast`) converters for the JOTE
  article template. `ooxast-util-remove-rsid` no longer drops the content after a line break when it
  merges runs.

### Patch Changes

- Updated dependencies [[`3059bc4`](https://github.com/TrialAndErrorOrg/trialanderror/commit/3059bc4469cbf3cef0d748f87ddb238b49bdf630)]:
  - typast@0.1.0
  - typast-syntax-node@0.1.0
  - typast-syntax-wasm@0.1.0
