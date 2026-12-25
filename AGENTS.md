# MD//WORKS Guidelines for Development Agents

## 1. Project Overview

MD//WORKS is a portable Markdown editor designed for local editing, reliable saving, and easy distribution of both documents and the editing environment itself. It treats AI conversations not as disposable chat logs, but as durable documents that users can reread, edit, and reuse. Core editing must never depend on user accounts, specific AI providers, or dedicated backend servers.

## 2. Reference Documents

- Use [DEVELOPMENT_PHILOSOPHY.md](DEVELOPMENT_PHILOSOPHY.md) as your primary baseline. Check the relevant principles in Section 4 and the open questions in Section 12 before making design choices.
- Look up related Decision IDs in Section 3 (Index) of [DESIGN_DECISIONS.md](DESIGN_DECISIONS.md), and read their context, trade-offs, validation notes, and reconsideration criteria. For saving and recovery, start with DD-014 through DD-017; for UI and keyboard behavior, see DD-018 through DD-021.
- Distinguish between **Status** (adoption state) and **Evidence** (basis for the rationale). Note that DD-028 is currently *Proposed*. Do not treat past practices or inferred rationales as permanently approved policy.
- Cross-check your target `index.html` against related files in `docs/` and `tests/`. If documentation lags behind or differs from the implementation, explicitly note the versions and discrepancies.

## 3. Development Workflow

1. Confirm the requested deliverables and scope of change upfront. For research- or proposal-only requests, present clear evidence and options without modifying files outside the requested output.
2. When given a clear implementation request, avoid unnecessary back-and-forth: inspect the current codebase, implement the change, and run verification. Ask clarifying questions only when specifications branch meaningfully, require an exception to core principles, or involve undecided irreversible behavior.
3. For bug fixes, establish clear reproduction steps and expected outcomes first. For complex features, build a small prototype and refine the specification based on observed behavior.

## 4. Implementation Rules

- Keep core editing fully functional offline within a single self-contained `index.html` bundling HTML, CSS, and JavaScript. Trace target functions and their callers carefully, and reuse existing shared utilities wherever possible. No build step should be required to verify core functionality.
- Do not perform unrelated refactoring, whole-file reformatting, bulk line-ending conversions, or unrequested changes to bundled libraries.
- For significant design changes, explain the rationale, alternatives considered, impact scope, and validation results. When superseding an existing design decision, keep the old record marked as *Superseded* and cross-reference it with the new Decision ID.

## 5. Data Protection and Security

- Never let preview transformations or export-only formatting leak back into the Markdown source text. Ensure that file switching, tab duplication, and late-completing asynchronous tasks never overwrite another document's content, save target, or dirty (unsaved) state.
- Never automatically transmit document text, work history, Deep Edit Logs, or passphrases externally. Distinguish clearly between transmitting user content and fetching external assets. Before altering network behavior or storage scope, check [SECURITY.md](SECURITY.md) and the Privacy Policy ([English](docs/privacy-policy.md) / [Japanese](docs/privacy-policy-ja.md)).
- Keep Deep Edit Mode strictly opt-in, and isolate its logs from document content and native Undo/Redo history. When importing Markdown body text from a derived PROVENANCE report, do not carry over cryptographic signatures or verification statuses.
- If math or diagram rendering fails, fall back safely to displaying the original source notation. If HTML or SVG sanitization is unavailable or fails, halt rendering rather than exposing unsanitized markup. When updating dependencies, verify versions, distribution URLs, and hashes against the Dependency Inventory ([English](docs/dependency-inventory.md) / [Japanese](docs/dependency-inventory-ja.md)) and `tests/dependency-assets.json`, and never bypass integrity checks.

## 6. Compatibility and User Experience

- When modifying save or restore logic, test opening existing documents and legacy recovery data through a full edit, save, and reload cycle. Preserve LF/CRLF line endings, saved user preferences, cursor position, selection range/direction, scroll position, and Undo/Redo continuity. If breaking compatibility is unavoidable, document the impact and provide a migration path or fallback.
- For keyboard shortcuts, check for conflicts with IME composition, `Esc` dismissal priority, and browser/OS default shortcuts. On platforms without direct file-system write access, verify download and share-sheet flows, including user cancellation behavior.
- When changing rendering logic, trace downstream effects across Viewers, Standalone Apps, and Print/PDF output. Keep viewing permissions distinct from Markdown recovery, and never conflate UI copy/print suppression with cryptographic password protection.

## 7. Testing and Validation

Select tests relevant to your changes, and ensure bug fixes include regression coverage capable of catching recurrences. Whenever possible, run before-and-after checks under identical conditions. The examples below assume Node.js 24 at the repository root:

```sh
# Run a specific test suite (e.g., line endings)
node --test --test-isolation=none tests/line-endings.test.cjs
# Run the full Node.js test suite
node --test --test-isolation=none "tests/*.test.cjs"
```

- When a test fails, compare actual application behavior against the test's assumptions. If tests are skipped due to missing baseline HTML or external dependency assets, verify why they were skipped.
- Browser suites (`tests/*.browser.cjs`) run separately. Check each script for Playwright requirements, target browsers, environment variables, and artifact paths. Always distinguish synthetic automated key events from physical keystrokes on a real OS.
- When physical-device verification remains necessary—such as iPad on-screen keyboards, native OS save/share dialogs, or actual printing—clearly list the target environments, test steps, and expected results. For documentation-only changes, verify headings, tables, links, and example commands.

## 8. Documentation and Localization

When changing UI text or application behavior, check the impact on the bilingual dictionary `T` and built-in Help inside `index.html`, as well as `README.md`, `README-ja.md`, and `CHANGELOG.md`. Across the general manuals (`docs/manual.md`, `docs/manual-ja.md`) and iPad manuals (`docs/ipad-manual.md`, `docs/ipad-manual-ja.md`), keep the meaning of warnings consistent while adapting key labels and save instructions to each platform. If documentation updates fall outside the requested scope, list them as follow-up items in your report.

## 9. Git and Release Management

- When Git is available, inspect diffs before and after your work and preserve any pre-existing user changes. In unversioned working copies, compare target files before and after modification.
- Only bump versions, commit, push, or publish when explicitly instructed. Final release approval and publication decisions belong to human maintainers. During release preparation, reconcile the internal version number, release notes modal, and changelog, and compute the final SHA-256 hash only after the distributable HTML is finalized.

## 10. Completion Report

Provide a concise report covering modified files, outcomes, relevant principles and Decision IDs, and the tests executed along with their results. Clearly separate pre-existing test failures, newly introduced issues, and unverified items, and highlight any principle exceptions, remaining limitations, or decisions requiring human review.