# MD//WORKS Design Decisions

Initial Japanese Edition: Created and updated with maintainer notes on December 17, 2026  
English Edition: Translated and adapted from the December 17, 2026 edition

## 1. Purpose and How to Use This Document

This log records why key architectural and product decisions were made in MD//WORKS—what user problems they solved, which alternatives were weighed, and which constraints were accepted. Use Section 4 of [DEVELOPMENT_PHILOSOPHY.md](DEVELOPMENT_PHILOSOPHY.md) as the shared evaluation baseline, and consult [CHANGELOG.md](CHANGELOG.md) for version-by-version release notes.

Before proposing a change, look up related entries in Section 3 (Index), read their context and reconsideration criteria, and verify whether those constraints still hold in the current codebase. For example, if you plan to modify image-embedded Viewers, examine three separate decisions:

- [DD-010](#dd-010-separate-read-only-viewers-from-re-editable-app-exports) to confirm which format fits the recipient's workflow.
- [DD-011](#dd-011-separate-ui-interaction-deterrence-from-pre-viewing-encryption) to keep viewing permissions distinct from Markdown source recovery.
- [DD-012](#dd-012-embed-local-images-only-on-demand-during-viewer-export) to check missing-image handling, file-size growth, and re-editing requirements.

### Scope of the Initial Audit

The audited working copy of `index.html` carries internal version `v1.6.9` and matches the Git blob hash of [`index.html` at public commit `0e0746d1`](https://github.com/HKJPN/markdown-editor/blob/0e0746d14e485bc6e500287e7fc21111cf76a0a6/index.html). Local copies of `README` were labeled `v1.6.5`, and local manuals and changelogs contained minor differences from public `main`; older or differing docs were used only to understand the design and explanations at their respective points in time.

We cross-referenced public commits, Issues, and Pull Requests (PRs) against the working copy's source code, documentation, and test artifacts. Paths to tests or internal verification notes that may differ from public `main` are cited as relative working-tree paths. Historical discussions summarized by the maintainer in [DEVELOPMENT_PHILOSOPHY.md](DEVELOPMENT_PHILOSOPHY.md) provide background context; private chat transcripts are never cited as primary sources.

### Provenance of Historical Context

The December 17, 2026 supplementary update incorporated structured summaries of past development discussions compiled by the maintainer. Notes labeled **Maintainer Note** below rely on those summaries rather than direct inspection of private chat logs. Dates cited in narrative text reflect when specific discussions, estimates, or device checks occurred; the `Date` metadata field is populated only when the exact date of a decision can be established.

### How to Read the Validation Notes

References to **"Current audit run"** in Validation sections refer to tests executed when the initial edition was compiled (tests were not re-run for the supplementary notes). Physical-device checks reported by the maintainer are listed separately with their specific dates and scope:

- **Current audit run**: Executed 8 test files (`tests/*.test.cjs`) in a single process under Node.js `v24.24.0`. Out of 155 tests: 147 passed, 1 failed, and 7 were skipped. The single failure (an outdated assertion in a Help shortcut test) is documented under [DD-021](#dd-021-dedicate-ctrlcmdshiftv-in-the-editor-to-cycling-preview-modes). Skipped tests required external baseline HTML files or separately downloaded dependency assets.
- **Targeted in-memory checks**: Extracted specific functions from `index.html` into memory to verify Help text output, relative image path resolution, missing-sanitizer fail-closed behavior, and `Esc` dismissal priority. These ad-hoc checks were not added to the automated test tally.
- **Prior reports & static inspection**: Results cited from past verification reports or PRs apply strictly to the versions and environments tested at the time. Code or doc inspection alone is never treated as proof of real-device behavior, and no new browser or hardware tests were run during this documentation pass.

## 2. Rules for Recording and Updating Decisions

### What Belongs Here

Record decisions whose rationale future maintainers will need to understand: document portability, security/privacy boundaries, user habits and keyboard ergonomics, external dependencies, crash recovery, and release governance. Routine bug fixes and minor visual tweaks belong in `CHANGELOG.md`. When a localized fix reveals a pattern that applies across features, extract the reusable principle into a decision record.

| Status | Meaning |
| --- | --- |
| **Adopted** | Confirmed active in the cited target/version. Does not imply permanent immunity from future revision. |
| **Proposed** | A concrete design exists, but formal adoption is pending. |
| **Deferred** | Intentionally put on hold until missing evidence or reconsideration criteria are met. |
| **Rejected** | Evaluated against alternatives and explicitly not chosen. |
| **Superseded** | Replaced by a later decision. Both the old record and a link to its successor are preserved. |

| Evidence | Basis for the Rationale |
| --- | --- |
| **Explicitly Documented** | Purpose and reasoning are stated directly in docs, commit messages, Issues, PRs, or verification reports. |
| **Inferred from Code/History** | Behavior is verifiable, but part or all of *why* it was chosen involves architectural interpretation. |
| **Pending Maintainer Confirmation** | Formal intent or sign-off lacks sufficient public documentation; follow-up questions are tracked in Section 5. |

**Status** tracks adoption; **Evidence** tracks how well the underlying *why* is documented. Hypothetical alternatives listed for architectural comparison are distinguished from options known to have been debated historically. Impact assessments, proposed validation steps, and reconsideration criteria include recommendations formulated during this audit. Populate `Date` only when the decision date is known; use `Related Version` to note relevant or audited versions without guessing decision dates from release timestamps.

### How to Update Records

1. Assign each new major decision the next unused sequential ID (`DD-XXX`). Never renumber or reuse IDs. When a *Proposed* or *Deferred* item is decided, update its Status and append the decision basis under the same ID.
2. When reversing or substantially altering an existing decision, create a new ID. Mark the old entry *Superseded*, link old → new and new → old, and preserve the original rationale and validation history.
3. Typo fixes and newly uncovered historical citations may be added in place. If an inferred rationale is later confirmed, record the source, update the `Evidence` field, and sync the Section 3 table.
4. If a change challenges a core principle, check alignment with `DEVELOPMENT_PHILOSOPHY.md`. Log unapproved exceptions or open questions in Section 5, and re-verify all internal anchor links whenever headings change.

## 3. Index of Design Decisions

This initial edition covers 28 decisions across 10 categories: 26 *Adopted*, 1 *Deferred*, and 1 *Proposed* (21 *Explicitly Documented*, 6 *Inferred from Code/History*, and 1 *Pending Maintainer Confirmation*).

| ID | Decision Title | Category | Status | Evidence |
| --- | --- | --- | --- | --- |
| [DD-001](#dd-001-focus-product-scope-on-writing-and-portable-handoff) | Focus product scope on writing and portable handoff | Product Scope | Adopted | Explicitly Documented |
| [DD-002](#dd-002-defer-rendered-text-search-in-preview) | Defer rendered-text search in Preview | Product Scope | Deferred | Explicitly Documented |
| [DD-003](#dd-003-deliver-core-editing-in-a-single-self-contained-html-file) | Deliver core editing in a single self-contained HTML file | Architecture | Adopted | Explicitly Documented |
| [DD-004](#dd-004-never-write-display-workarounds-back-into-source-text) | Never write display workarounds back into source text | Architecture | Adopted | Explicitly Documented |
| [DD-005](#dd-005-bundle-core-rendering-and-isolate-optional-external-dependencies) | Bundle core rendering and isolate optional external dependencies | Architecture | Adopted | Explicitly Documented |
| [DD-006](#dd-006-pin-versions-and-verify-integrity-of-distributed-assets) | Pin versions and verify integrity of distributed assets | Security | Adopted | Explicitly Documented |
| [DD-007](#dd-007-fall-back-to-raw-source-only-when-rendering-remains-safe) | Fall back to raw source only when rendering remains safe | Security | Adopted | Inferred from Code/History |
| [DD-008](#dd-008-make-boundaries-between-local-processing-and-network-requests-explicit) | Make boundaries between local processing and network requests explicit | Privacy | Adopted | Explicitly Documented |
| [DD-009](#dd-009-separate-local-draft-protection-from-exported-file-protection) | Separate local draft protection from exported file protection | Privacy | Adopted | Explicitly Documented |
| [DD-010](#dd-010-separate-read-only-viewers-from-re-editable-app-exports) | Separate read-only Viewers from re-editable App exports | Portability | Adopted | Explicitly Documented |
| [DD-011](#dd-011-separate-ui-interaction-deterrence-from-pre-viewing-encryption) | Separate UI interaction deterrence from pre-viewing encryption | Security | Adopted | Explicitly Documented |
| [DD-012](#dd-012-embed-local-images-only-on-demand-during-viewer-export) | Embed local images only on demand during Viewer export | Portability | Adopted | Explicitly Documented |
| [DD-013](#dd-013-preserve-heading-ids-during-rich-text-copy-for-toc-links) | Preserve heading IDs during rich-text copy for TOC links | Portability | Adopted | Explicitly Documented |
| [DD-014](#dd-014-isolate-autosave-drafts-and-work-history-across-browser-tabs) | Isolate AutoSave drafts and Work History across browser tabs | Save & Recovery | Adopted | Explicitly Documented |
| [DD-015](#dd-015-detach-file-handles-when-switching-or-closing-documents) | Detach file handles when switching or closing documents | Save & Recovery | Adopted | Explicitly Documented |
| [DD-016](#dd-016-adapt-save-pathways-to-platform-capabilities) | Adapt save pathways to platform capabilities | Save & Recovery | Adopted | Inferred from Code/History |
| [DD-017](#dd-017-preserve-line-ending-format-per-document) | Preserve line-ending format per document | Save & Recovery | Adopted | Inferred from Code/History |
| [DD-018](#dd-018-distinguish-default-changes-from-explicitly-saved-user-preferences) | Distinguish default changes from explicitly saved user preferences | UI/UX | Adopted | Inferred from Code/History |
| [DD-019](#dd-019-dismiss-one-ui-layer-at-a-time-with-esc) | Dismiss one UI layer at a time with Esc | UI/UX | Adopted | Inferred from Code/History |
| [DD-020](#dd-020-preserve-native-undo-for-standard-edits-and-warn-before-exceptions) | Preserve native Undo for standard edits and warn before exceptions | UI/UX | Adopted | Explicitly Documented |
| [DD-021](#dd-021-dedicate-ctrlcmdshiftv-in-the-editor-to-cycling-preview-modes) | Dedicate Ctrl/Cmd+Shift+V in the editor to cycling Preview modes | UI/UX | Adopted | Inferred from Code/History |
| [DD-022](#dd-022-keep-ai-choice-and-data-sharing-under-user-control) | Keep AI choice and data sharing under user control | AI Collaboration | Adopted | Explicitly Documented |
| [DD-023](#dd-023-use-portable-markdown-and-prompts-for-ai-conversation-handoff) | Use portable Markdown and prompts for AI conversation handoff | AI Collaboration | Adopted | Explicitly Documented |
| [DD-024](#dd-024-isolate-deep-edit-revision-logs-from-document-text-and-undo) | Isolate Deep Edit revision logs from document text and Undo | Writing Process | Adopted | Explicitly Documented |
| [DD-025](#dd-025-separate-third-party-process-verification-from-markdown-reuse) | Separate third-party process verification from Markdown reuse | Writing Process | Adopted | Explicitly Documented |
| [DD-026](#dd-026-maintain-separate-bilingual-and-ipad-specific-user-manuals) | Maintain separate bilingual and iPad-specific user manuals | Quality Assurance | Adopted | Explicitly Documented |
| [DD-027](#dd-027-separate-automated-testing-from-real-device-release-sign-off) | Separate automated testing from real-device release sign-off | Quality Assurance | Adopted | Explicitly Documented |
| [DD-028](#dd-028-partner-with-ai-in-development-while-keeping-critical-decisions-human) | Partner with AI in development while keeping critical decisions human | AI Collaboration | Proposed | Pending Maintainer Confirmation |

## 4. Individual Design Decisions

### DD-001 Focus product scope on writing and portable handoff

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified in `v1.6.5` README
- **Category**: Product Scope

#### Context

The person drafting a report and the colleague reading the finished document rarely share the exact same apps, accounts, or plugin setups.

#### Decision

Focus MD//WORKS on everyday writing, local protection, crash recovery, and portable distribution. Explicitly exclude full code IDEs, plugin ecosystems, knowledge graphs, real-time cloud collaboration, and desktop publishing/typesetting from core product goals.

#### Alternatives

Comparative alternatives include handling collaborative editing and print-ready typesetting natively in core, or building around an extensible plugin architecture.

#### Rationale

Both the English and Japanese READMEs define distraction-free writing and effortless portability, re-editing, and protection as the product's raison d'être.

#### Consequences and Trade-offs

Users can start writing immediately with zero setup. Specialized downstream workflows rely on clean standard-Markdown handoff to external tools.

#### Validation

Confirmed identical target use cases and non-goals across English and Japanese READMEs. User-segment demand or performance benchmarks across competing scopes have not been measured.

#### Related Principles

User Ownership, Open Standards, Simplicity & Performance

#### Reconsideration Criteria

Revisit only if standard file handoff repeatedly blocks everyday writing workflows in ways that better documentation or external interoperability cannot resolve.

#### References

[README (English)](README.md) / [Japanese](README-ja.md), [DEVELOPMENT_PHILOSOPHY.md](DEVELOPMENT_PHILOSOPHY.md)

---

### DD-002 Defer rendered-text search in Preview

- **Status**: Deferred
- **Evidence**: Explicitly Documented
- **Date**: 2026-10-08
- **Related Version**: Unversioned design note (recorded at deferral)
- **Category**: Product Scope

#### Context

Raw Markdown like `H~2~O` renders cleanly with a subscript in Preview, yet searching the raw source for `H2O` will not match it. Searching visible words while reading serves a different purpose than locating exact syntax offsets for editing.

#### Decision

Preserve exact raw-source matching for Find and Replace, and defer rendered-text search in Preview without a scheduled release target.

#### Alternatives

Documented options included jumping from raw-source matches to corresponding Preview positions, or providing a read-only search mode restricted to rendered Preview text.

#### Rationale

Internal design notes identified unresolved complexities around mapping rendered text back to raw source offsets, highlight rendering, inline formatting boundaries, math equations, and performance on long documents.

#### Consequences and Trade-offs

Find and Replace targets remain unambiguous and predictable. However, users searching for phrases that span inline formatting markers must account for raw Markdown syntax.

#### Validation

Static inspection confirms `performSearch()` operates strictly on `editor.value`. User demand and long-document performance prototypes for Preview search remain untested.

#### Related Principles

Open Standards, Simplicity & Performance, Backward Compatibility

#### Reconsideration Criteria

Revisit when concrete reading workflows demand it and a prototype on large documents demonstrates clean handling of unmappable rendered constructs (such as math or generated diagrams).

#### References

[`index.html`](index.html) (`performSearch`), working-tree `docs/future-preview-search-ja.md`

---

### DD-003 Deliver core editing in a single self-contained HTML file

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified across `v1.6.2`, `v1.6.6`, `v1.6.9`
- **Category**: Architecture

#### Context

Writers often work on restricted machines where installing software or using cloud storage is blocked, yet still need a reliable way to open and edit local manuscripts.

**Maintainer Note**: On May 19, 2026, MD//WORKS was positively evaluated as a personal writing environment accessible immediately on any new device. By June 10, as features outgrew its original tiny-web-app beginnings, the maintainer noted the need for disciplined complexity management.

#### Decision

Require no backend server, user registration, or cloud database for core editing. Maintain a single local HTML file capable of standalone execution, while offering hosted Web delivery and PWA file-handling integration as optional access paths.

**Maintainer Note**: On June 26, 2026, parallel support for the hosted PWA and standalone single-HTML file was established. On June 29, the maintainer reaffirmed the single-HTML core concept while allowing decorative app icons to remain optional external assets.

#### Alternatives

Comparative alternatives include server-backed editing sessions or install-only desktop/mobile packages.

#### Rationale

A single HTML file lets users carry both their manuscript and editing environment anywhere without setup, continuing their work across devices. Missing decorative icons never block core editing. Fallback behavior when optional external libraries cannot be fetched is covered under [DD-005](#dd-005-bundle-core-rendering-and-isolate-optional-external-dependencies).

#### Consequences and Trade-offs

A saved copy of the app continues working even if the hosting server disappears. However, first-time web loads, PWA launch plumbing, and CDN-backed extended features are not uniformly "100% offline" under every condition.

#### Validation

Static inspection confirms `manifest.json` is injected conditionally on HTTPS paths. PR #53 explicitly distinguishes Web, PWA, and local-HTML behaviors. Cold-start behavior across every OS was not re-tested in this audit.

#### Related Principles

User Ownership, Standalone First, Local First, Platform Independence

#### Reconsideration Criteria

Revisit if distribution packaging changes or a build step is proposed. Before adopting any build pipeline (currently unapproved), verify that the shipped output remains a single self-contained artifact that works standalone and can be audited by third parties.

#### References

[SECURITY.md](SECURITY.md), [README (English)](README.md) / [Japanese](README-ja.md), [`manifest.json`](manifest.json), [PR #53](https://github.com/HKJPN/markdown-editor/pull/53), [Maintainer Notes](#provenance-of-historical-context) (discussions on May 19 and June 10, 26, 29, 2026)

---

### DD-004 Never write display workarounds back into source text

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified in `v1.6.9`
- **Category**: Architecture

#### Context

In Issue #52, font ligatures rendered the VHDL operator `<=` as `≤` inside code blocks, making code syntax harder to inspect accurately.

#### Decision

Keep `editor.value` authoritative. Disable font ligatures via CSS (`font-variant-ligatures: none; font-feature-settings: "liga" 0, "calt" 0`) specifically on rendered code blocks, leaving raw text and the Markdown parser untouched.

#### Alternatives

PR #54 explicitly ruled out character replacement or parser modifications. Disabling ligatures globally across the entire UI was another comparative option.

#### Rationale

The issue lay in glyph shaping, not stored characters. Scoping the CSS rule to rendered code blocks preserved exact two-character input, copying, and file saving.

#### Consequences and Trade-offs

Visual legibility improves without risking source corruption, though font rendering in external tools or unstyled contexts remains outside MD//WORKS's control.

#### Validation

PR #54 verified CSS rules across Preview, print HTML, and `exportHtml()`. Confirmed present in `v1.6.9`; visual rendering across all Viewer variants and physical printers was not re-tested here.

#### Related Principles

Open Standards, Backward Compatibility, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit whenever adding new export/render targets or if any presentation helper risks altering copied or saved characters.

#### References

[Issue #52 & comment](https://github.com/HKJPN/markdown-editor/issues/52#issuecomment-5901883753), [PR #54](https://github.com/HKJPN/markdown-editor/pull/54), [`index.html`](index.html) (`renderPreview`, `exportHtml`)

---

### DD-005 Bundle core rendering and isolate optional external dependencies

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.2`, `v1.6.4`, `v1.6.7`
- **Category**: Architecture

#### Context

On an uncached offline device, fetching core Markdown parsing or HTML sanitization from a CDN would cause standard Preview to fail completely.

**Maintainer Note**: On July 30, 2026, math support was planned in three stages: Stage 1 (Live Preview), Stage 2 (Viewers), and Stage 3 (Standalone App & offline considerations).

#### Decision

Bundle `marked` and `DOMPurify` inline inside `index.html`. Load extended libraries—math (`KaTeX`), diagrams (`Mermaid`), spellcheck dictionaries (`Typo.js` data), and Word import (`Mammoth` + `Turndown` + sandboxed `DOMPurify`)—dynamically from pinned CDNs.

#### Alternatives

**Maintainer Note**: A July 30, 2026 estimate projected that bundling KaTeX and its fonts inline into the ~393 KiB app would grow the single file to roughly 1.0–1.3 MB (an early estimate rather than a hard size cap). Comparative alternatives are bundling every library/font inline or loading even core Markdown rendering from a CDN.

#### Rationale

Commit `e14541cc` (`v1.6.2`) explicitly bundled `marked` and `DOMPurify` so standard Markdown preview works offline on first launch. Optional extensions like math can degrade gracefully to readable LaTeX source when offline, whereas losing core sanitization blocks Preview entirely. Whether the size estimate alone decided KaTeX's CDN loading remains unconfirmed.

#### Consequences and Trade-offs

Core preview is immune to CDN outages, while base file size stays compact. However, maintainers must track both inline bundles and external CDN pins, and older exported HTML files do not receive automatic library updates.

#### Validation

Stage 2 dependency tests confirmed safe core Markdown preview during simulated CDN failures. Cold offline launch of `v1.6.9` was not re-tested in this pass.

#### Related Principles

Standalone First, Local First, Simplicity & Performance

#### Reconsideration Criteria

Revisit if a core workflow becomes CDN-dependent, a CDN asset is deprecated, or bundle size/update frequency shifts significantly—weighing failure impact, capability gained, file size, offline reach, security, and maintenance cost.

#### References

[Commit `e14541cc`](https://github.com/HKJPN/markdown-editor/commit/e14541cca1a27a3e909c9eddaef57f58f3615a5e), Dependency Inventory ([English](docs/dependency-inventory.md) / [Japanese](docs/dependency-inventory-ja.md)), [Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md), [Maintainer Notes](#provenance-of-historical-context) (July 30, 2026 staged plan and size estimate)

---

### DD-006 Pin versions and verify integrity of distributed assets

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.5.4`, `v1.6.7`, `v1.6.8.2`
- **Category**: Security

#### Context

Inline bundles and dynamic CDN tags inside a single HTML file aren't tracked automatically by a standard lockfile, and different CDN endpoints sometimes serve different bytes for the same version number.

#### Decision

Maintain a formal Dependency Inventory recording exact versions, URLs, licenses, and cryptographic hashes. Enforce Subresource Integrity (SRI) on external scripts/stylesheets, verify hashes when fetching spellcheck dictionaries, and publish a SHA-256 checksum for official HTML releases.

#### Alternatives

In one concrete case, a CDN-rebuilt bundle of Turndown was replaced with the official UMD build URL so its bytes matched the upstream package artifact deterministically.

#### Rationale

As noted in the Dependency Inventory, switching to canonical build artifacts ensures the code executed by users matches audited upstream bytes bit-for-bit.

#### Consequences and Trade-offs

Tampered or mismatched CDN assets are blocked automatically, though every legitimate library bump requires updating pinned hashes and tests. Web fonts and transitive upstream build chains are not covered identically.

#### Validation

Current Node tests verified pinned versions, URLs, and SRI attributes in `index.html`. Live byte-comparison tests were skipped in this offline run; prior verification reports confirmed rejection on hash mismatch.

#### Related Principles

Privacy by Design, Transparency, Verifiable Open Source

#### Reconsideration Criteria

Revisit whenever changing CDNs, updating libraries, adding unlisted external assets, or if any fallback path risks bypassing integrity verification.

#### References

[SECURITY.md](SECURITY.md), Dependency Inventory ([English](docs/dependency-inventory.md) / [Japanese](docs/dependency-inventory-ja.md)), [Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md), [Public CHANGELOG.md](https://github.com/HKJPN/markdown-editor/blob/0e0746d14e485bc6e500287e7fc21111cf76a0a6/CHANGELOG.md), working-tree `tests/dependency-security.test.cjs`

---

### DD-007 Fall back to raw source only when rendering remains safe

- **Status**: Adopted
- **Evidence**: Inferred from Code/History
- **Related Version**: `v1.6.2`, `v1.6.4`, `v1.6.8.2`
- **Category**: Security

#### Context

Failing to load an optional math or diagram renderer carries very different security implications from losing the HTML sanitizer itself.

#### Decision

When KaTeX or Mermaid fails to load, leave the escaped original LaTeX notation or Mermaid code block visible; on Mermaid syntax/render errors, display an error banner alongside the escaped source. Conversely, if `window.DOMPurify` is missing, disable Preview rendering completely rather than injecting unsanitized HTML.

#### Alternatives

Comparative alternatives include halting the entire Preview pane whenever a single diagram or equation fails, or falling back to rendering the entire Markdown document as unformatted escaped plain text when `DOMPurify` is missing.

#### Rationale

**Inferred**: When only an isolated visual enhancement fails, preserving readable source keeps the author productive; when the sanitization boundary itself is missing, failing closed prevents XSS exposure from raw HTML execution.

#### Consequences and Trade-offs

Authors can keep writing offline, though exported or printed previews may show raw LaTeX/Mermaid source if generated while offline. Both fail-open (escaped notation) and fail-closed (no sanitizer) paths must be maintained.

#### Validation

In-memory checks confirmed the security error banner when `DOMPurify` is absent. Past reports verified KaTeX offline fallback and online recovery; live network reconnection was not re-tested in `v1.6.9`.

#### Related Principles

Privacy by Design, Transparency, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit when adding new renderers or export targets, especially if a safe fallback cannot be guaranteed or if a degraded export could be mistaken for a complete render.

#### References

[`index.html`](index.html) (`renderPreview`, `setMermaidError`, `sanitizeMermaidSvg`), [Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md), [PR #40](https://github.com/HKJPN/markdown-editor/pull/40), [Commit `f4bf6c44`](https://github.com/HKJPN/markdown-editor/commit/f4bf6c44d706db27b46b9c108ba3b526e905db37)

---

### DD-008 Make boundaries between local processing and network requests explicit

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified in `v1.6.9`
- **Category**: Privacy

#### Context

Even when editing locally in a browser, update checks, CDN fonts/libraries, external AI assistants, and cloud-synced OS folders can involve network traffic. Users deserve clarity about what stays local and what touches the network.

#### Decision

Never automatically transmit document content, filenames, history, or passphrases to the developer. Keep GitHub Release update checks (throttled to at most once per 24 hours, disabled in Standalone Apps) free of user content. Document user-initiated sharing and OS folder syncing separately in the Privacy Policy.

#### Alternatives

Comparative alternatives include shipping a strictly zero-network air-gapped bundle with all fonts/libraries inline, or operating a cloud-hosted document sync service.

#### Rationale

The Privacy Policy establishes on-device processing as the baseline, while `SECURITY.md` notes that minimizing network transmissions reduces server-side exposure.

#### Consequences and Trade-offs

No user accounts are required. However, third-party CDNs and GitHub's API still observe standard HTTP request metadata (such as IP addresses), meaning casual slogans like "100% offline/local" require careful qualification.

#### Validation

Cross-checked `fetchLatestRelease()` request headers/options against both English and Japanese Privacy Policies. Full packet capture across browser extensions or OS sync daemons is outside scope.

#### Related Principles

Local First, Privacy by Design, Transparency

#### Reconsideration Criteria

Revisit before adding any new CDN endpoint, telemetry, sync mechanism, or direct AI integration—evaluating destination, payload, trigger conditions, and opt-out behavior.

#### References

Privacy Policy ([English](docs/privacy-policy.md) / [Japanese](docs/privacy-policy-ja.md)), [SECURITY.md](SECURITY.md), [`index.html`](index.html) (`fetchLatestRelease`)

---

### DD-009 Separate local draft protection from exported file protection

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.5.5`, `v1.6.9`
- **Category**: Privacy

#### Context

Crash-recovery drafts stored in browser storage can contain sensitive text, yet encrypting local browser storage does nothing to protect a `.md` file saved to disk or emailed to a colleague.

#### Decision

Use **Auto encrypted** mode by default (storing an AES-GCM key in IndexedDB so local drafts and history aren't sitting as raw plaintext in `localStorage`), offer optional passphrase-derived **Private Storage** (PBKDF2 + AES-GCM) for stronger local browser protection, and handle shared-file protection separately via explicit Export formats.

#### Alternatives

Comparative alternatives include forcing a mandatory passphrase prompt on every app launch, or disabling local draft persistence altogether.

#### Rationale

Built-in Help and manuals clearly distinguish avoiding casual plaintext in browser storage (`Auto encrypted`) from user-passphrase encryption (`Private Storage`), while keeping exported file protection independent.

#### Consequences and Trade-offs

Users choose their preferred balance of convenience and local security. Forgetting a Private Storage passphrase or clearing site data permanently destroys local drafts/history, and regular `.md` saves remain plain text on disk.

#### Validation

Cross-checked `togglePrivateStorage()` and `migrateToMode()` against the general and iPad manuals (including iPad notes on background tab eviction). Live key-migration and device-recovery tests were not re-run in this pass.

#### Related Principles

User Ownership, Privacy by Design, Transparency

#### Reconsideration Criteria

Revisit whenever modifying storage backends or key derivation—testing legacy draft migration, prompt cancellation, wrong passphrases, and storage eviction.

#### References

[Commit `955cc05e`](https://github.com/HKJPN/markdown-editor/commit/955cc05e3b3ed2919c7d1ac30631605609b9ce13), [`index.html`](index.html) (`togglePrivateStorage`, `migrateToMode`), General Manual ([English](docs/manual.md) / [Japanese](docs/manual-ja.md)), iPad Manual ([English](docs/ipad-manual.md) / [Japanese](docs/ipad-manual-ja.md)), Privacy Policy ([English](docs/privacy-policy.md) / [Japanese](docs/privacy-policy-ja.md))

---

### DD-010 Separate read-only Viewers from re-editable App exports

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.5.3`, `v1.5.7`, `v1.6.1`
- **Category**: Portability

#### Context

A reviewer who only needs to read a finished report, a co-author editing in another Markdown tool, and someone continuing work inside MD//WORKS without installing anything each need different artifacts.

#### Decision

Keep raw `.md` files (plus assets) as the canonical format for cross-tool reuse; provide lightweight HTML **Viewers** for reading/sharing; and provide **Standalone Apps** (`.app.html`) to bundle the document alongside the full MD//WORKS editor. Standard Viewers are intentionally one-way presentation exports without raw Markdown recovery.

#### Alternatives

Historical commits consolidated older basic HTML exports into the Viewer lineup. Sending a full editable Standalone App to every read-only recipient is a comparative alternative.

#### Rationale

The README and manuals separate clean, distraction-free reading artifacts from portable self-contained editing environments.

#### Consequences and Trade-offs

Exports carry only the UI and data appropriate for their audience. Standalone App exports freeze the editor version at export time, and long-term archiving still requires keeping original `.md` files, images, and passwords.

#### Validation

Prior dependency update reports verified generation and opening across Viewer variants and Standalone Apps. Long-term future browser compatibility is not guaranteed automatically.

#### Related Principles

User Ownership, Standalone First, Open Standards

#### Reconsideration Criteria

Before introducing any new export format, identify specifically which combination of *reading*, *Markdown recovery*, or *portable editing* existing formats fail to serve.

#### References

[README (English)](README.md) / [Japanese](README-ja.md), General Manual ([English](docs/manual.md) / [Japanese](docs/manual-ja.md)), [CHANGELOG.md](CHANGELOG.md), [Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md), [`index.html`](index.html) (`exportViewer`, `exportStandalone`)

---

### DD-011 Separate UI interaction deterrence from pre-viewing encryption

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.5.7`, `v1.6.9`
- **Category**: Security

#### Context

Sometimes an author wants recipients to read a document easily without a password while discouraging casual copy-pasting or printing; other times, nobody should see the document at all without a password.

#### Decision

Provide three distinct Viewer tiers:
1. **Standard Viewer**: Plain HTML, open to read, copy, and print.
2. **Restricted Viewer**: Opens without a viewing password while suppressing selection, copy, context menu, drag, and print in the browser; embeds the original Markdown encrypted under a separate *recovery password* for author re-editing.
3. **Password-protected Viewer**: Encrypts both rendered HTML and original Markdown under a password required before anything can be viewed.

#### Alternatives

Comparative alternatives include requiring password authentication for all protected viewers, or relying on an external DRM/permissions server.

#### Rationale

To prevent users from mistaking the Restricted Viewer's recovery password for a viewing lock, PR #62 and the Export modal wording explicitly distinguish *who can view* from *who can recover the raw Markdown*.

#### Consequences and Trade-offs

Authors can choose between frictionless reading and strict pre-viewing encryption. Client-side UI restrictions are a deterrent rather than unbreakable DRM, and decrypted content in browser memory can always be photographed or re-shared by an authorized reader.

#### Validation

Statically verified `exportRestrictedViewer()` and `exportPrivateViewer()` payload structures; prior reports tested round-trip opening. UI restriction behavior across every mobile browser remains unverified.

#### Related Principles

User Ownership, Privacy by Design, Transparency

#### Reconsideration Criteria

Revisit whenever renaming or altering protected formats—verifying viewing, copying, printing, and Markdown recovery expectations from both author and recipient perspectives.

#### References

[`index.html`](index.html) (`exportRestrictedViewer`, `exportPrivateViewer`), General Manual ([English](docs/manual.md) / [Japanese](docs/manual-ja.md)), [PR #62](https://github.com/HKJPN/markdown-editor/pull/62), [Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md)

---

### DD-012 Embed local images only on demand during Viewer export

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.9`
- **Category**: Portability

#### Context

Relative image links (`./figs/chart.png`) keep Markdown clean during editing, but sending an exported HTML file alone breaks those images—whereas Base64-embedding large images directly into the Markdown source bloats the manuscript during writing.

#### Decision

Offer an optional **"Embed local images in the HTML file"** checkbox across all three Viewer exports. Prompt the user to select the image folder locally, replace matching relative `<img>` sources in the exported HTML with Base64 Data URLs, abort with an explicit list if any referenced images are missing, and ask confirmation when source images exceed 20 MB.

#### Alternatives

Comparative alternatives include zipping image folders separately, embedding Base64 directly into raw Markdown, or uploading images to external hosting.

#### Rationale

Commit `6ad89917` aimed to let users share text and images in a single HTML file, while PR #70 ensured that restoring Markdown from a Restricted or Password-protected Viewer returns the clean original relative image paths.

#### Consequences and Trade-offs

Recipients get a true single-file reading experience without broken images, while authors still need to keep the original image files alongside their `.md` source for future re-editing. The 20 MB prompt threshold serves as a size warning, not a hard limit.

#### Validation

In-memory tests verified relative paths, spaces, parent-directory traversal rejection (`..`), and external URL exclusion. PR #70 and #71 checked UI guidance, while iPad directory-picker behavior on physical hardware remains unverified.

#### Related Principles

User Ownership, Standalone First, Privacy by Design, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit when expanding supported image formats or directory-access APIs—testing missing files, picker cancellation, Markdown restoration, and mobile memory limits.

#### References

[Commit `6ad89917`](https://github.com/HKJPN/markdown-editor/commit/6ad8991771b38aa948fde0002c1b4ec67a8f21aa), [PR #70](https://github.com/HKJPN/markdown-editor/pull/70), [PR #71](https://github.com/HKJPN/markdown-editor/pull/71), [`index.html`](index.html) (`getViewerImagePath`, `createViewerRenderPackage`, `confirmViewerImageSize`)

---

### DD-013 Preserve heading IDs during rich-text copy for TOC links

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.9`
- **Category**: Portability

#### Context

When copying rendered content from Preview into rich-text editors, Table of Contents links (`#section-name`) fail if the sanitizer strips `id` attributes from the destination heading elements.

#### Decision

Retain `id` attributes specifically on heading elements (`H1`–`H6`) when cleaning clipboard HTML in `cleanPreviewClipboardHtml()`, and reconstruct the enclosing heading tag with its `id` even when the user's text selection stays strictly inside a single heading's text node.

#### Alternatives

Comparative alternatives include leaving all DOM attributes unfiltered on copy, or copying plain text only.

#### Rationale

Recorded in `v1.6.9` to improve internal anchor link compatibility when pasting rich text into external documents, scoped tightly to heading IDs.

#### Consequences and Trade-offs

Internal TOC links and target headings travel together on the clipboard, though whether the destination app honors HTML anchor IDs remains up to that app.

#### Validation

Verified commit diff against `cleanPreviewClipboardHtml()` and `buildPreviewClipboardPayload()`. Future regression tests should check `href`/`id` pairing on the clipboard separately from destination-app paste behavior.

#### Related Principles

Platform Independence, Open Standards, Backward Compatibility

#### Reconsideration Criteria

Revisit if modifying clipboard serialization or `slugifyHeading()` rules—testing duplicate headings, partial selections, and copies without matching targets.

#### References

[Commit `844586ff`](https://github.com/HKJPN/markdown-editor/commit/844586ff2cb2afc4e0fa0519ba0005219fd0fe9e), [`index.html`](index.html) (`cleanPreviewClipboardHtml`, `slugifyHeading`), [Public CHANGELOG.md](https://github.com/HKJPN/markdown-editor/blob/0e0746d14e485bc6e500287e7fc21111cf76a0a6/CHANGELOG.md)

---

### DD-014 Isolate AutoSave drafts and Work History across browser tabs

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.3`
- **Category**: Save & Recovery

#### Context

Opening multiple MD//WORKS tabs simultaneously used to risk one tab's AutoSave silently overwriting another tab's draft—yet after restarting the browser, users also need an easy way to find recent drafts regardless of which tab originally held them.

#### Decision

Scope AutoSave text, filename, line-ending metadata, and Work History per tab workspace (`sessionStorage` workspace ID + `BroadcastChannel` collision detection). When a tab is duplicated, fork it into a new workspace (cloning prior history and appending `(2)` etc. to the filename). On a fresh startup without an existing tab session, display aggregated history across all workspaces (`All History`).

#### Alternatives

Comparative alternatives include sharing a single global AutoSave slot across all tabs, or permanently walling off each tab's history even after a browser restart.

#### Rationale

The manuals explicitly cite preventing cross-tab draft overwrites, while PR #37 documents why fresh startups surface combined history so previous work is never "lost" in an orphaned workspace ID.

#### Consequences and Trade-offs

Concurrent multi-tab editing and post-restart recovery coexist smoothly. However, two tabs editing the exact same disk file via File System Access can still overwrite each other on manual save, and legacy migration plus storage cleanup add internal state complexity.

#### Validation

Cross-checked `forkDuplicatedWorkspace()` and `migrateLegacySharedDataToWorkspace()` against PR #34 and #37. End-to-end browser testing of legacy migration → tab duplication → divergent edits → browser restart was not re-run in this pass.

#### Related Principles

Backward Compatibility, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit whenever changing multi-window lifecycle or storage sync—verifying that saving or clearing one tab never clobbers an active draft in another.

#### References

[Commit `a274d4c6`](https://github.com/HKJPN/markdown-editor/commit/a274d4c6c4ae0368d70e80e4f3a54da43181439b), [PR #34](https://github.com/HKJPN/markdown-editor/pull/34), [PR #37](https://github.com/HKJPN/markdown-editor/pull/37), [`index.html`](index.html) (`forkDuplicatedWorkspace`, `migrateLegacySharedDataToWorkspace`)

---

### DD-015 Detach file handles when switching or closing documents

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.5.2`, `v1.6.6`, `v1.6.9`
- **Category**: Save & Recovery

#### Context

If an active `FileSystemFileHandle` remained attached after clicking *New* or *Close*, pressing `Ctrl+S` on the new draft would silently overwrite the previous disk file. Similarly, opening a file from the OS into an already-occupied PWA window could wipe out unsaved work.

#### Decision

Clear `fileHandle` on *New*, *Close*, History restore, Word/Viewer import, and tab fork; lock the inline filename input to read-only while a desktop `fileHandle` is bound (requiring *Save As* to rename). For PWA file launches, refuse to overwrite an occupied window and back up any pre-existing AutoSave draft to Work History before opening the launched file (aborting the open if backup fails).

#### Alternatives

Comparative alternatives include treating inline filename edits as implicit Save-As operations, or unconditionally replacing the current window's document on OS file launch.

#### Rationale

PR #1 fixed accidental file overwrites after *New*, PR #7 resolved confusion between the displayed filename and bound save handle, and PR #53 added PWA launch draft protection.

#### Consequences and Trade-offs

Prevents destructive overwrites at the cost of requiring *Save As* to rename an open desktop file. Note also that `openFileFromHandle()` enforces strict fatal UTF-8 decoding (`new TextDecoder('utf-8', { fatal: true })`), rejecting non-UTF-8 files rather than mangling them, whereas fallback `<input type="file">` uses `File.text()`.

#### Validation

Current Node tests simulated standard tabs and PWA launches to verify Save, Save As, and handle detachment. AutoSave launch backup and non-UTF-8 rejection were verified via code inspection; real OS file-association launches were not re-tested here.

#### Related Principles

User Ownership, Platform Independence, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit when modifying OS file associations, window reuse, or character-encoding support—verifying that both disk files and local drafts survive cancellation or backup failure.

#### References

[PR #1](https://github.com/HKJPN/markdown-editor/pull/1), [PR #7](https://github.com/HKJPN/markdown-editor/pull/7), [PR #53](https://github.com/HKJPN/markdown-editor/pull/53), [`manifest.json`](manifest.json), [`index.html`](index.html) (`resetDocumentIdentity`, `preserveAutoSaveForFileLaunch`, `openFileFromHandle`)

---

### DD-016 Adapt save pathways to platform capabilities

- **Status**: Adopted
- **Evidence**: Inferred from Code/History
- **Related Version**: Verified in `v1.6.9`
- **Category**: Save & Recovery

#### Context

Direct in-place file writing, native mobile Share sheets, and browser downloads vary across operating systems—and triggering an automatic fallback download right after a user intentionally cancels a mobile Share sheet violates user intent.

#### Decision

Use File System Access (`showSaveFilePicker`) on capable desktop browsers, native file sharing (`navigator.share`) with download fallback on mobile/iPadOS, and a dedicated `handleAndroidSave()` path on Android that initiates sharing synchronously within user activation, aborts cleanly on `AbortError` (user cancel), and marks the document saved only if no further edits occurred while the share sheet was open.

#### Alternatives

Comparative alternatives include forcing browser downloads everywhere, or treating Share-sheet cancellation identically to technical failure and immediately downloading a file.

#### Rationale

**Inferred**: Respects native platform conventions, honors explicit user cancellation, and ensures edits typed mid-share aren't falsely marked as saved.

#### Consequences and Trade-offs

Each platform gets its most natural save workflow, though overwrite vs. copy semantics differ—and Web Share API resolves once handed off to the OS target without guaranteeing the user completed saving inside the receiving app.

#### Validation

Current Node tests simulated Android share cancellation, mid-share edits, iPad share fallback, and desktop picker writes. Real mobile OS share sheets were not re-tested in this pass.

#### Related Principles

Platform Independence, Transparency, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit when browser Share or File System APIs change—testing user cancellation, permission rejection, mid-save typing, and History write failures independently.

#### References

[`index.html`](index.html) (`handleSave`, `handleAndroidSave`), [PR #37](https://github.com/HKJPN/markdown-editor/pull/37), iPad Manual ([English](docs/ipad-manual.md) / [Japanese](docs/ipad-manual-ja.md)), working-tree `tests/android-save.test.cjs`

---

### DD-017 Preserve line-ending format per document

- **Status**: Adopted
- **Evidence**: Inferred from Code/History
- **Related Version**: `v1.6.8`
- **Category**: Save & Recovery

#### Context

HTML `<textarea>` normalizes text internally to LF (`\n`), which can cause an editor to rewrite every line of a Windows CRLF (`\r\n`) file on save—creating noisy full-file diffs in Git for a one-line edit.

#### Decision

Normalize `editor.value` to LF during editing, track document-level `documentLineEnding` (`'LF'` or `'CRLF'`), and serialize back to CRLF on save/export if the file was purely CRLF. Normalize mixed LF/CRLF files, bare CRs, new documents, and legacy records without metadata to `'LF'`. Render invisible newline markers (`↓` for LF, `↵` for CRLF) strictly in the visual backdrop overlay.

#### Alternatives

Comparative alternatives include saving every file unconditionally as LF, or tracking per-line Heterogeneous line endings across edits and pastes.

#### Rationale

**Inferred**: Document-level tracking preserves clean Git diffs for standard LF and CRLF files without the fragility of tracking per-line line-ending provenance across clipboard pastes and regex replacements. Specific historical rejection notes for per-line tracking were not found.

#### Consequences and Trade-offs

Clean LF and CRLF files round-trip cleanly without spurious diffs. Mixed-ending files normalize to LF, and combined with Unicode NFC normalization, byte-for-byte identity on non-standard inputs is intentionally not promised.

#### Validation

Current Node tests verified LF, CRLF, mixed endings, bare CR, legacy metadata fallback, and Share/Download serialization. Full round-trip across every encrypted export format was not exhaustively re-tested here.

#### Related Principles

Open Standards, Backward Compatibility, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit if workflows requiring mixed per-line line endings emerge, and verify `lineEnding` metadata propagation whenever adding new storage or export containers.

#### References

[PR #59](https://github.com/HKJPN/markdown-editor/pull/59), [CHANGELOG.md](CHANGELOG.md), [`index.html`](index.html) (`detectDocumentLineEnding`, `serializeDocumentText`), working-tree `tests/line-endings.test.cjs`

---

### DD-018 Distinguish default changes from explicitly saved user preferences

- **Status**: Adopted
- **Evidence**: Inferred from Code/History
- **Related Version**: `v1.6.8`
- **Category**: UI/UX

#### Context

Showing invisible characters (full-width spaces, tabs, trailing spaces, line breaks) helps catch formatting bugs early, yet turning it back on for users who explicitly disabled it would disrespect their choice.

#### Decision

Default `Show Invisibles` to ON whenever `localStorage` has no saved `'0'` value (`getStoredShowInvisibles()` returns `localStorage.getItem(KEY) !== '0'`), preserving any explicit `'0'` (off) or `'1'` (on) choice while falling back gracefully to ON if storage access throws.

#### Alternatives

Comparative alternatives include force-resetting all users to ON on upgrade, or applying the new default only to brand-new profiles while keeping existing unconfigured users OFF.

#### Rationale

**Inferred**: Commit history highlights both the utility of visible whitespace/line-ending markers and respect for saved user choices—prioritizing explicit preference over install cohort. Whether this exact rule applies to every future setting is unconfirmed.

#### Consequences and Trade-offs

Explicitly chosen preferences stick reliably, while existing users who never touched the toggle saw invisible markers appear after upgrading to `v1.6.8`.

#### Validation

Current Node tests verified fresh profiles, unconfigured existing profiles, saved ON, saved OFF, `localStorage` read exceptions, and re-initialization after toggling.

#### Related Principles

Simplicity & Performance, Backward Compatibility

#### Reconsideration Criteria

Do not blindly copy this pattern when changing defaults that affect **activity logging or external data sharing**—those require explicit opt-in rather than silent default flips.

#### References

[Commit `b92632a8`](https://github.com/HKJPN/markdown-editor/commit/b92632a8c756480f9743fb5f9b161333eeee2fb1), [PR #60](https://github.com/HKJPN/markdown-editor/pull/60), [`index.html`](index.html) (`getStoredShowInvisibles`), working-tree `tests/invisibles-settings.test.cjs`

---

### DD-019 Dismiss one UI layer at a time with Esc

- **Status**: Adopted
- **Evidence**: Inferred from Code/History
- **Related Version**: `v1.5.4`, `v1.6.3`, `v1.6.9`
- **Category**: UI/UX

#### Context

Writers frequently close the Find panel with `Esc` so they can edit around highlighted matches—and when multiple modals, menus, or panels are open, having a single `Esc` wipe out everything at once is disorienting.

#### Decision

Maintain a priority-sorted `closableUiRegistry` (modals → Search/Replace panel → dropdown menus → Spell/Outline/Deep Log panels → Focused Preview). Each `Esc` press closes only the single highest-priority open item; only when no registered UI remains open does `Esc` clear active search highlights. Ignore `Esc` completely during active IME composition.

#### Alternatives

Comparative alternatives include letting individual panels attach independent `Esc` listeners, or clearing search highlights immediately whenever the Find panel closes.

#### Rationale

**Inferred**: Allows users to peel back UI layers step by step without losing search context or interrupting Japanese/CJK IME candidate cancellation. Exact historical debate over individual panel priority numbers was not found.

#### Consequences and Trade-offs

Search highlights stay visible after closing `#sr-panel` until a subsequent `Esc` (after any lower-priority open panels close). Every newly added modal or floating panel must register an appropriate priority in `closableUiRegistry`.

#### Validation

In-memory checks confirmed IME composition exclusion and sequential panel-then-highlight dismissal; registry priority order was verified statically. Full matrix testing with live OS IMEs across all panels remains manual.

#### Related Principles

Simplicity & Performance, Backward Compatibility

#### Reconsideration Criteria

Revisit whenever adding a new modal, dialog, or view mode—checking focus restoration, IME Esc handling, search-highlight retention, and priority ordering.

#### References

[Commit `f6fa7b32`](https://github.com/HKJPN/markdown-editor/commit/f6fa7b32da789543a482bfe9f7a8c84fd4a0736c), [Commit `a274d4c6`](https://github.com/HKJPN/markdown-editor/commit/a274d4c6c4ae0368d70e80e4f3a54da43181439b), [`index.html`](index.html) (`closableUiRegistry`, `handleGlobalEscape`)

---

### DD-020 Preserve native Undo for standard edits and warn before exceptions

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified in `v1.6.9`
- **Category**: UI/UX

#### Context

Mutating `editor.value` directly (or using `setRangeText`) for indentation, formatting, or Replace All breaks the browser's native Undo stack—preventing the user from undoing both that command and edits made before it. Yet `document.execCommand('insertText')` can freeze the browser on massive pastes.

#### Decision

Route standard programmatic edits (`replaceEditorText()`, indentation, list toggling, Replace All, TOC insertion, Format Markdown) through `document.execCommand('insertText')` while preserving selection direction and scroll position without double-applying on partial failure. For plain-text pastes of **10,000 or more UTF-16 code units** (post-normalization), warn the user upfront via `confirm()` before falling back to `setRangeText()`.

#### Alternatives

Internal verification compared direct `editor.value` assignment, `setRangeText()`, and `execCommand('insertText')`, retaining the fast `setRangeText` path for large pastes with an explicit pre-execution warning.

#### Rationale

Stage 1 testing showed that switching programmatic edits to `execCommand('insertText')` restored native Undo continuity while keeping backdrop/preview updates intact; Stage 2 added the confirmation prompt so users aren't blindsided by an un-undoable large paste.

**Unconfirmed Detail**: Even with maintainer notes, the exact benchmark or reason for choosing `10,000` UTF-16 code units as the threshold could not be located; regression tests verify the warning behavior rather than threshold optimality.

#### Consequences and Trade-offs

Everyday formatting and Replace All integrate cleanly with `Ctrl+Z` / `Ctrl+Y`. Confirming a ≥10,000-character paste still clears prior native Undo history.

#### Validation

Prior browser verification reports passed 142 standard-edit Undo cases and 36 large-paste warning cases across Chrome and Edge. Current Node tests verified multiline formatting selection direction and scroll preservation; native browser Undo was not re-run in Playwright during this pass.

#### Related Principles

Simplicity & Performance, Backward Compatibility, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit if browser `execCommand` support changes or if tuning the 10,000-unit threshold—testing boundary lengths (`9,999` vs. `10,000`), prompt cancellation, prior Undo/Redo stacks, and backward selections.

#### References

[`index.html`](index.html) (`replaceEditorText`, `PASTE_SET_RANGE_TEXT_THRESHOLD`), working-tree `artifacts/undo-fix-stage1-20261017/report.md`, working-tree `artifacts/paste-warning-stage2-20261017/report.md`, [Maintainer Notes](#provenance-of-historical-context)

---

### DD-021 Dedicate Ctrl/Cmd+Shift+V in the editor to cycling Preview modes

- **Status**: Adopted
- **Evidence**: Inferred from Code/History
- **Related Version**: `v1.5.8`, `v1.6.8`, `v1.6.8.3`
- **Category**: UI/UX

#### Context

Writers constantly glance at split preview, expand to full-width reading, and jump right back to their exact cursor spot—yet `Ctrl+Shift+V` / `Cmd+Shift+V` is also a common browser shortcut for "Paste as plain text."

#### Decision

**Maintainer Note**: On November 16, 2026, the maintainer selected `Ctrl+Shift+V` (`Cmd+Shift+V` on Apple platforms) and specified the three-step cycle: **Editor only → Split Preview → Focused Preview → Editor only**.

**Current Implementation**: Both the Preview button/menu and `Ctrl/Cmd+Shift+V` advance through the exact same cycle, restoring cursor selection and scroll position on return. The shortcut is suppressed when focus is inside other text inputs (filename, Find/Replace), when a modal is open, or during IME composition. (Note: standard `Ctrl/Cmd+V` inside `#editor` already pastes plain text via MD//WORKS's custom paste handler.)

#### Alternatives

Comparative alternatives include leaving `Ctrl/Cmd+Shift+V` as browser paste, choosing another keybinding, or cycling preview modes via toolbar/menu clicks only.

#### Rationale

**Inferred**: Prioritizes rapid single-shortcut round-tripping between writing and reading while restoring exact editor state. Why this specific key won over other candidates—and how the trade-off with habitual `Ctrl+Shift+V` plain-text pasting was weighed—remains unconfirmed.

#### Consequences and Trade-offs

 Seamless keyboard-driven preview cycling; users who press `Ctrl+Shift+V` expecting plain-text paste inside the editor trigger Preview instead (though `Ctrl+V` already pastes plain text). Switching files preserves split-pane width without flashing the previous file's preview.

#### Validation

Current Node tests passed cycle order, selection restoration, and IME exclusion. One assertion in `tests/preview-shortcut.test.cjs` failed because it searched for an older static `keyboardShortcutsDoc` string definition rather than the current getter; direct invocation in memory confirmed accurate bilingual Help output. Real-OS key interception was not re-tested here.

**Maintainer Note**: On November 26, 2026, the maintainer verified on physical hardware that opening a different file no longer leaves a stale preview of the previous document (distinct from cross-OS shortcut verification).

#### Related Principles

Simplicity & Performance, Backward Compatibility, Hardware-Grounded Judgment

#### Reconsideration Criteria

Revisit if users report frequent paste misfires or if an OS/browser intercepts the shortcut before it reaches the page—comparing alternative bindings, user configuration, or clearer Help hints.

#### References

[PR #58](https://github.com/HKJPN/markdown-editor/pull/58), [Commit `8e972a30`](https://github.com/HKJPN/markdown-editor/commit/8e972a305ac489b6e043d04bd26e4bcda3c047bd), [`index.html`](index.html) (`handlePreviewShortcut`, `keyboardShortcutsDoc`), working-tree `tests/preview-shortcut.test.cjs`, [Maintainer Notes](#provenance-of-historical-context) (Nov 16 & Nov 26, 2026)

---

### DD-022 Keep AI choice and data sharing under user control

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified in `v1.6.5` README and `v1.6.9`
- **Category**: AI Collaboration

#### Context

Some writers want AI help for proofreading and synthesis, while others handle confidential manuscripts that cannot leave their machine—and the same writer often switches postures from document to document.

#### Decision

Require zero AI accounts, vendor logins, or API keys in MD//WORKS. Let users freely pair the editor with browser AI sidebars, cloud chat apps, local LLMs, or no AI at all, with zero automatic background transmission to any AI service.

#### Alternatives

Comparative alternatives include gating features behind a proprietary AI login or hardcoding API calls to a single LLM provider inside the editor.

#### Rationale

The README, manuals, and Privacy Policy address both active AI-assisted writing and strict confidentiality, leaving sharing scope entirely in the author's hands.

#### Consequences and Trade-offs

Manuscripts outlive any AI vendor or subscription change. Users must still understand that browser-built-in AI assistants or extensions operate under their own page-reading permissions and cloud policies outside MD//WORKS's control.

#### Validation

Confirmed external-AI privacy guidance across all four manuals (English/Japanese × General/iPad). Third-party AI vendor settings and terms of service are outside audit scope.

#### Related Principles

User Ownership, Privacy by Design, AI Independence

#### Reconsideration Criteria

Revisit if any proposal introduces automatic transmission of document text or selections to an AI endpoint—evaluating offline operation when disabled, payload transparency, and explicit opt-in consent.

#### References

[README (English)](README.md) / [Japanese](README-ja.md), Privacy Policy ([English](docs/privacy-policy.md) / [Japanese](docs/privacy-policy-ja.md)), General Manual ([English](docs/manual.md) / [Japanese](docs/manual-ja.md)), iPad Manual ([English](docs/ipad-manual.md) / [Japanese](docs/ipad-manual-ja.md)), [PR #28](https://github.com/HKJPN/markdown-editor/pull/28)

---

### DD-023 Use portable Markdown and prompts for AI conversation handoff

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.9`
- **Category**: AI Collaboration

#### Context

Multi-turn AI research threads full of mid-course corrections quickly lose the connection between final conclusions, boundary conditions, tables, and sources once buried in chat history.

#### Decision

Provide ready-to-use bilingual **AI Conversation Export Prompts** in the manuals so users can instruct any AI chat to structure a thread into standalone Markdown, open or paste it into MD//WORKS, and link companion images via relative paths.

#### Alternatives

Comparative alternatives include building provider-specific chat-import APIs/scrapers into MD//WORKS, or saving chat transcripts as static screenshots/PDFs.

#### Rationale

The published export prompts work across AI providers without lock-in, turning conversations into editable, reusable Markdown documents. Whether provider APIs were formally prototyped beforehand is unconfirmed.

#### Consequences and Trade-offs

Zero provider-specific maintenance or auth tokens in core, though the human author remains responsible for verifying factual accuracy, units, citations, and downloaded image files.

#### Validation

PR #69 verified manual anchor links and release-notes modal links across all four manuals (distinct from physical iPad workflow testing or LLM output accuracy evaluation).

#### Related Principles

User Ownership, AI Independence, Open Standards

#### Reconsideration Criteria

Revisit if users repeatedly hit dropped text, untraceable citations, or broken image references—refining prompt instructions and handoff conventions before considering code complexity.

#### References

[Commit `a36e8fcb`](https://github.com/HKJPN/markdown-editor/commit/a36e8fcb97dc8956f84679a9f8128a1076752951), [PR #69](https://github.com/HKJPN/markdown-editor/pull/69), [`index.html`](index.html) (`releaseNotesContent`)

---

### DD-024 Isolate Deep Edit revision logs from document text and Undo

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.1`, `v1.6.4`
- **Category**: Writing Process

#### Context

Discarded hypotheses and intermediate rewrites vanish from a finished manuscript—valuable for the author to revisit later, yet dangerous if silently bundled into shared documents.

#### Decision

Keep **Deep Edit Mode** under explicit user control (with a confirmation notice before starting), isolate its event log in memory away from `editor.value`, AutoSave, Work History, and native Undo/Redo, persist only the boolean on/off toggle in `localStorage`, and discard in-memory logs on page reload.

#### Alternatives

Comparative alternatives include embedding full revision history permanently inside every saved file, or relying solely on ephemeral browser Undo stacks for reflection.

#### Rationale

The README and manuals explain Deep Edit as a tool for authors to reflect on how their thinking evolved (e.g., revisiting a deleted hypothesis) and optionally share selected log excerpts with AI—requiring strict separation from the distributable manuscript.

#### Consequences and Trade-offs

Writers can inspect their revision trail without polluting exported files. Deep Edit Logs are a summarized reflection aid (capped at 500 events / 500-char snippets), not a full document-restore backup; if left enabled across reloads, a fresh empty session starts automatically, and any log text manually copied elsewhere by the user persists outside the app.

#### Validation

Cross-checked `saveDeepEditModeSetting()` and `clearDeepEditLog()` against PR #42. Native Undo continuity across log clearing was not re-tested in a live browser during this pass.

#### Related Principles

User Ownership, Privacy by Design, Source Preservation & Recovery

#### Reconsideration Criteria

Revisit before proposing persistent disk/IndexedDB storage, automatic sharing, or export bundling for Deep Edit Logs—re-evaluating user awareness, deletion guarantees, and third-party exposure of deleted text snippets.

#### References

[Commit `687701b5`](https://github.com/HKJPN/markdown-editor/commit/687701b5f499235b5f304300d7ce38d0bcdac1ee), [PR #31](https://github.com/HKJPN/markdown-editor/pull/31), [PR #42](https://github.com/HKJPN/markdown-editor/pull/42), Privacy Policy ([English](docs/privacy-policy.md) / [Japanese](docs/privacy-policy-ja.md)), [`index.html`](index.html) (`saveDeepEditModeSetting`, `clearDeepEditLog`), [Maintainer Notes](#provenance-of-historical-context)

---

### DD-025 Separate third-party process verification from Markdown reuse

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: Verified in standard MD//WORKS `v1.6.9` and public PROVENANCE docs
- **Category**: Writing Process

#### Context

**Maintainer Note**: Both Deep Edit Mode and the sibling project **MD//WORKS PROVENANCE** grew from the conviction that the writing process itself holds value—yet trust assumptions and responsibilities differ sharply depending on *who* uses the record and *why*:

| Dimension | Standard MD//WORKS Deep Edit ([DD-024](#dd-024-isolate-deep-edit-revision-logs-from-document-text-and-undo)) | Sibling Edition: MD//WORKS PROVENANCE |
| --- | --- | --- |
| **Primary User & Goal** | Author reflecting on revisions and reusing insights/knowledge. | Third-party reviewer verifying the integrity of a submitted writing record. |
| **Trust Model** | Self-managed memory aid for the writer's own reflection. | Verifier checks hash chains, server timestamps, and signatures within bounded scope. |
| **Responsibility Scope** | Supports opt-in logging, clearing, and copying; makes zero third-party proof claims. | Flags tampering or unverified intervals; separates cryptographic integrity from content quality. |

#### Decision

Allow standard MD//WORKS to import the raw Markdown body (`payload.document.markdown`) from a PROVENANCE Academic Report HTML file (`importAcademicReportHtml()`) so the author can keep editing it—while explicitly dropping allWriting Process records, hash chains, server anchors, and cryptographic signatures, and notifying the user via toast. Keep Local Hash Chain, Server Anchor, and Final Signature verification inside PROVENANCE.

#### Alternatives

Comparative alternatives include requiring verification infrastructure just to re-edit a report's prose, or locking submitted reports into permanently uneditable files.

#### Rationale

PR #50 states clearly that authors must be able to reuse their prose as plain Markdown while ensuring cryptographic verification applies strictly to the unaltered submission artifact. Moreover, PROVENANCE verification never claims to prove absence of AI use, real-world author identity, or factual truth.

**Unconfirmed Detail**: While the functional split is clear in code and public repositories, the exact date and discussion record establishing the split into a separate repository were not confirmed.

#### Consequences and Trade-offs

PROVENANCE supports offline writing/logging while requiring connectivity only when anchoring timestamps or signing submissions; authors must archive their original signed Academic Report separately from any re-edited `.md` derivative.

#### Validation

Cross-checked `tryParseAcademicReport()` and `importAcademicReportHtml()` against PROVENANCE's public READMEs. Standard MD//WORKS performs schema extraction, not signature verification; PROVENANCE's server/crypto implementation was not audited here.

#### Related Principles

User Ownership, Local First, Transparency

#### Reconsideration Criteria

Revisit if any proposal seeks to carry cryptographic signatures across edits, add identity authentication, or build submission grading into core MD//WORKS—evaluating verification claims and network dependencies separately.

#### References

[PR #50](https://github.com/HKJPN/markdown-editor/pull/50), [`index.html`](index.html) (`tryParseAcademicReport`, `importAcademicReportHtml`), PROVENANCE README ([English](https://github.com/HKJPN/MD-WORKS-PROVENANCE/blob/main/README.md) / [Japanese](https://github.com/HKJPN/MD-WORKS-PROVENANCE/blob/main/README-ja.md)), [DEVELOPMENT_PHILOSOPHY.md](DEVELOPMENT_PHILOSOPHY.md), [Maintainer Notes](#provenance-of-historical-context)

---

### DD-026 Maintain separate bilingual and iPad-specific user manuals

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.3`, `v1.6.6`, `v1.6.9`
- **Category**: Quality Assurance

#### Context

In-place desktop saving (`Ctrl+S`) and iPadOS saving (`Share` → `Save to Files`) involve completely different OS screens—and literal word-for-word translation of UI labels can point users to buttons that don't exist in their language or on their device.

#### Decision

Maintain four distinct manuals in `docs/`: English General (`manual.md`), Japanese General (`manual-ja.md`), English iPad (`ipad-manual.md`), and Japanese iPad (`ipad-manual-ja.md`). Keep behavioral semantics and security warnings aligned across all four while adapting key labels, OS dialogs, and supported features to each platform, and centralizing shared long-form references where appropriate.

#### Alternatives

Comparative alternatives include a single monolithic all-platforms manual, or duplicating identical desktop instructions verbatim across all four files.

#### Rationale

PR #53 documented keeping Windows PWA instructions out of iPad guides to avoid user confusion, while PR #34 established idiomatic phrasing paired with functional parity across English and Japanese.

#### Consequences and Trade-offs

Users get instructions that match their actual screen, at the cost of keeping four manuals plus built-in Help synchronized (note: a few Japanese-only `prompt`/`confirm` strings still remain in Private Storage code).

#### Validation

Cross-checked save and protection sections across all four working-tree manuals and public PRs (#34, #53, #69, #71); live iPad system dialogs were not visually re-verified during this pass.

#### Related Principles

Platform Independence, Transparency, Hardware-Grounded Judgment

#### Reconsideration Criteria

Revisit whenever save flows or shortcuts change, or if documentation drift recurs across the four manuals—re-evaluating which sections should be centralized vs. device-tailored.

#### References

General Manual ([English](docs/manual.md) / [Japanese](docs/manual-ja.md)), iPad Manual ([English](docs/ipad-manual.md) / [Japanese](docs/ipad-manual-ja.md)), [PR #34](https://github.com/HKJPN/markdown-editor/pull/34), [PR #53](https://github.com/HKJPN/markdown-editor/pull/53), [PR #69](https://github.com/HKJPN/markdown-editor/pull/69), [PR #71](https://github.com/HKJPN/markdown-editor/pull/71)

---

### DD-027 Separate automated testing from real-device release sign-off

- **Status**: Adopted
- **Evidence**: Explicitly Documented
- **Related Version**: `v1.6.7` dependency update, `v1.6.8` viewport handling
- **Category**: Quality Assurance

#### Context

Synthetic DOM/Playwright events cannot reproduce OS/browser interception of reserved shortcuts before they reach the page, iPad virtual-keyboard viewport settling, or native OS print/share dialogs.

**Maintainer Note**: Testing practices evolved across three phases:

| Period | Workflow & Verification Scope |
| --- | --- |
| **May–June 2026** | Primarily manual testing followed by several days of real-world dogfooding before deciding to release. |
| **September 15, 2026** | Shifted bulk verification to automated Codex test suites while reserving iPad and physical-hardware checks for human testing. |
| **November–December 2026** | Established a clear four-part loop: collaborative spec design → AI implementation & automated testing → human physical-device verification → human release sign-off. |

#### Decision

Record automated test results separately from remaining physical-device checks during dependency updates and platform-specific fixes, treating release readiness as conditional until required hardware checks pass. (*Adopted* here refers to this split verification practice; a fixed mandatory device matrix for every release remains unfinalized.)

#### Alternatives

Comparative alternatives include gating releases purely on automated CI pass rates, or relying entirely on manual human regression testing for deterministic logic.

#### Rationale

The Stage 2 Dependency Update Report explicitly marked release readiness conditional pending real-device checks, and the `Ctrl+H` verification report carefully distinguished synthetic Playwright `keydown` delivery from physical OS keystrokes.

#### Consequences and Trade-offs

Deterministic regressions are caught quickly and repeatably, while IME behavior, OS dialogs, and mobile viewports get real human observation—requiring discipline to document untested environments transparently.

#### Validation

Current Node tests exercised delayed viewport-resampling simulations and shortcut logic; physical browsers, live IMEs, OS save/share dialogs, and printers were not run in this pass (see DD-021 for the single Help test assertion mismatch).

#### Related Principles

Transparency, Verifiable Open Source, Hardware-Grounded Judgment

#### Reconsideration Criteria

Revisit whenever a device-specific bug slips past automated suites or when target platforms change—rebalancing what can be simulated vs. what must remain on physical hardware.

#### References

[Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md), working-tree `docs/ctrl-h-verification-ja.md`, working-tree `docs/ipad-keyboard-phase1-ja.md`, working-tree `tests/viewport-resample.test.cjs`, [Maintainer Notes](#provenance-of-historical-context)

---

### DD-028 Partner with AI in development while keeping critical decisions human

- **Status**: Proposed
- **Evidence**: Pending Maintainer Confirmation
- **Related Version**: Process proposal (version-independent)
- **Category**: AI Collaboration

#### Context

When multiple contributors and AI agents iterate on prototypes and research, the line between an *exploratory AI suggestion*, *working code*, *automated test pass*, and *formally approved policy* can blur easily.

**Maintainer Note**: In May–June 2026, human and AI thoroughly refined specifications before handing implementation to Codex; later, AI's role expanded into automated verification ([DD-027](#dd-027-separate-automated-testing-from-real-device-release-sign-off)). Specific tool names reflect historical practice rather than locking in future tooling.

#### Decision

**Proposed Ongoing Governance**: Use AI extensively across issue discovery, spec exploration, trade-off analysis, coding, test writing, and code review. Iterate through discussion, prototyping, and testing on complex changes—while reserving final sign-off on specifications, principle exceptions, updates to `DEVELOPMENT_PHILOSOPHY.md`, and official releases strictly for human maintainers.

#### Alternatives

Comparative alternatives include human-only manual development across all stages, or fully automated specification/release pipelines gated solely on passing test suites.

#### Rationale

**Proposal Rationale**: Expands analytical and testing bandwidth while preserving clear human accountability for user-facing risks—and keeps architectural rationale documented in the repository rather than trapped in private chat threads.

#### Consequences and Trade-offs

Future contributors and agents can trace decisions reliably, at the cost of explicitly recording approvers, exceptions, and unverified areas. Passing tests alone never constitutes formal product approval.

#### Validation

Aligned with Sections 9, 10, and 12 of `DEVELOPMENT_PHILOSOPHY.md`. While practiced informally, formal adoption as permanent governance awaits maintainer sign-off; validate on upcoming major changes by checking whether a newcomer can distinguish *proposal* from *approved decision* purely from repo docs.

#### Related Principles

AI Independence, Transparency, Verifiable Open Source, Hardware-Grounded Judgment

#### Reconsideration Criteria

Revisit if maintainership, approval authority, or release workflows change, or if any change ships without traceable decision ownership.

#### References

[DEVELOPMENT_PHILOSOPHY.md](DEVELOPMENT_PHILOSOPHY.md), [Maintainer Notes](#provenance-of-historical-context)

---

## 5. Open Questions for Maintainer Confirmation

Section 12 of `DEVELOPMENT_PHILOSOPHY.md` notes items awaiting formal approval. Below are documentation/implementation discrepancies identified during the initial audit alongside open questions remaining after the maintainer's historical notes.

### Discrepancies Between Implementation and Documentation

| Related Decisions | Observed Discrepancy | Question to Resolve |
| --- | --- | --- |
| [DD-003](#dd-003-deliver-core-editing-in-a-single-self-contained-html-file), [DD-008](#dd-008-make-boundaries-between-local-processing-and-network-requests-explicit) | Strong "completely local / offline" phrasing in older README sections contrasts with nuanced network/audit caveats in `SECURITY.md` and the Privacy Policy. | How should we phrase offline core editing, non-transmission of user text, and optional CDN/update requests per delivery mode (local HTML vs. Web vs. PWA)? |
| [DD-009](#dd-009-separate-local-draft-protection-from-exported-file-protection), [DD-026](#dd-026-maintain-separate-bilingual-and-ipad-specific-user-manuals) | Despite the guideline for bilingual parity on security prompts, several critical `prompt()`/`confirm()` strings in Private Storage are hardcoded in Japanese. | To what extent should full English/Japanese parity across security warnings, cancellations, and recovery prompts be a release requirement? |
| [DD-015](#dd-015-detach-file-handles-when-switching-or-closing-documents), [DD-017](#dd-017-preserve-line-ending-format-per-document) | An older local Japanese README mentioned Shift_JIS reading, whereas `openFileFromHandle()` enforces `TextDecoder('utf-8', { fatal: true })` and `<input type="file">` uses `File.text()`. | Which character encodings are officially supported per open pathway, and what behavior do we guarantee for non-UTF-8 files? |
| [DD-018](#dd-018-distinguish-default-changes-from-explicitly-saved-user-preferences), [DD-021](#dd-021-dedicate-ctrlcmdshiftv-in-the-editor-to-cycling-preview-modes) | Saved preferences are preserved, yet unconfigured users see visual default shifts, and `Ctrl/Cmd+Shift+V` overrides browser plain-text paste habits. | Where is release-note documentation sufficient, and what threshold of behavioral impact requires an alternative keybinding, toggle, or migration prompt? |

### Historical Context and Policy Decisions to Confirm

- **[DD-003](#dd-003-deliver-core-editing-in-a-single-self-contained-html-file) & [DD-005](#dd-005-bundle-core-rendering-and-isolate-optional-external-dependencies)**: Maintaining the single-HTML concept (with optional external icons) is confirmed. Going forward, does the single-HTML requirement apply strictly to the *shipped artifact* (allowing a future build step if auditable), or to the *editable repository source* itself? Under what conditions are larger inline bundles acceptable?
- **[DD-007](#dd-007-fall-back-to-raw-source-only-when-rendering-remains-safe), [DD-016](#dd-016-adapt-save-pathways-to-platform-capabilities), & [DD-017](#dd-017-preserve-line-ending-format-per-document)**: Were there specific rejected alternatives or recorded reasons behind the minimum bar for safe fallback display, marking mobile files saved upon Share-sheet handoff, and normalizing mixed line endings to LF?
- **[DD-020](#dd-020-preserve-native-undo-for-standard-edits-and-warn-before-exceptions) & [DD-021](#dd-021-dedicate-ctrlcmdshiftv-in-the-editor-to-cycling-preview-modes)**: Do any benchmark notes survive explaining why 10,000 UTF-16 code units was chosen for the large-paste Undo warning? Which alternative shortcuts were compared against `Ctrl/Cmd+Shift+V` for Preview cycling?
- **[DD-024](#dd-024-isolate-deep-edit-revision-logs-from-document-text-and-undo) & [DD-025](#dd-025-separate-third-party-process-verification-from-markdown-reuse)**: Is there a specific decision date or record for splitting third-party verification into the separate PROVENANCE project, and under what conditions would the boundary between standard MD//WORKS and PROVENANCE ever shift?
- **[DD-027](#dd-027-separate-automated-testing-from-real-device-release-sign-off) & [DD-028](#dd-028-partner-with-ai-in-development-while-keeping-critical-decisions-human)**: Based on proven workflow experience, should the human–AI governance model (Philosophy Section 9) and conflict priority order (Section 10) be formally adopted—and how should required hardware checks, exception approvers, and release sign-offs be logged?

Once clarified, public-ready rationales, compared alternatives, dates, and target versions should be folded back into the respective `DD-XXX` entries without linking to personal accounts or private chat sessions.

## 6. Template for New Design Decisions

Copy the template below to the end of Section 4, assign the next unused `DD-XXX` ID and a concise action-oriented title, remove unused optional metadata lines, and add a matching row to the Section 3 index table.

```markdown
### DD-XXX Concise Title of Design Decision

- **Status**: Adopted | Proposed | Deferred | Rejected | Superseded
- **Evidence**: Explicitly Documented | Inferred from Code/History | Pending Maintainer Confirmation
- **Date**: YYYY-MM-DD (omit this line if the exact decision date is unknown)
- **Related Version**: Relevant or audited version (or `Unknown`)
- **Category**: Category name
- **Supersedes**: DD-YYY (if applicable)
- **Superseded By**: DD-ZZZ (if applicable)

#### Context

Who encountered what friction or risk, and in which environment?

#### Decision

What scope was adopted, and what was left out? (If Proposed or Deferred, state its current standing.)

#### Alternatives

Separate historically documented alternatives from options added for comparative analysis.

#### Rationale

Which constraints or observations drove the choice? Clearly label any inferred reasoning.

#### Consequences and Trade-offs

Benefits gained, constraints accepted, and ongoing costs for users or maintainers.

#### Validation

Target version, test method, environment, results, and unverified areas. Clearly distinguish completed checks from proposed test plans.

#### Related Principles

Relevant principle names from Section 4 of `DEVELOPMENT_PHILOSOPHY.md`.

#### Reconsideration Criteria

Which assumptions or real-world observations would trigger revisiting this decision?

#### References

Docs, code symbols, commits, Issues, PRs, or verification reports.

#### Update History (Optional)

Summary of updates, new evidence, and related IDs (keep decision dates distinct from record-edit dates).
```