# MD//WORKS Development Philosophy and Design Principles

**First Revised Draft (English) | December 17, 2026 | Pending Formal Approval**

> If the service or device you rely on today changes tomorrow, can you keep writing in your own words? And can the person receiving your work still read what matters?

These two questions are the starting point for every feature proposal, implementation detail, code review, and release decision in MD//WORKS.

Throughout this document, we distinguish between three layers:
- **Development Background**: Past discussions summarized and recalled by the maintainer.
- **Verified Facts**: Behavior and intent directly observable in public documentation, code, and commit history.
- **Design Guidance**: Architectural intent distilled from those facts, along with proposals for future work. Items awaiting formal maintainer sign-off are collected in Section 12.

## 1. Mission

MD//WORKS exists to make everyday writing fast and frictionless while ensuring authors can store their own work, protect it when necessary, and reopen or edit it across different environments.

We apply the exact same philosophy to AI conversations. By distilling comparative conclusions, mid-conversation corrections, decision tables, and source citations into clean Markdown that stands on its own without chat context, authors can layer in their own insights and reuse that work later. Only then does an AI conversation become a lasting knowledge asset.

**Verified Facts**: Both the [English README](README.md) and [Japanese README](README-ja.md) define writing, protection, recovery, and portability as core goals. The built-in release notes in [`index.html`](index.html) and [commit `a36e8fcb`](https://github.com/HKJPN/markdown-editor/commit/a36e8fcb97dc8956f84679a9f8128a1076752951) (which added AI conversation export guides across all four manuals) explicitly extend this mission to AI workflows.

## 2. Vision

Imagine needing to correct a single number in a research note years from now on a completely different device. Even if the original chat session is long gone, you can trace the citation in your local file and fix the table in any text editor. And when you send the revised version to a colleague, they can read it immediately without installing the app you used to write it.

Our development process should be just as portable. A new contributor should be able to understand what a piece of code protects—and under what conditions a decision can be revisited—without needing access to anyone's private chat logs or personal accounts.

## 3. Core Values

- **Author Autonomy**: Writers choose where their work is stored, whom it is shared with, how it is protected, and how much is exposed to AI. Ownership here means the practical ability to extract, move, and continue using your own work.
- **Value of the Thinking Process**: Rewritten passages and deleted drafts hold valuable clues about what an author explored and why they changed course. Whether to record that trial-and-error process—and what to keep or share—belongs entirely to the writer.
- **Trust in the Source Text**: Regardless of themes, previews, or visual overlays, authors must always be able to trust what is actually written in their source text, see what changed, and return smoothly to writing.
- **Focus on Writing**: Even in long documents, the editor must never get in the way of typing, allowing authors to inspect document structure or final formatting only when they want to.
- **Verifiable Openness**: The value of open source lies in enabling users and third parties to check claims against actual behavior, audit dependencies, fix issues, and maintain the software independently.

## 4. Design Principles

This initial edition expands our original ten hypotheses with three additional principles at the end—because surviving failures without data loss, enabling third-party verification, and validating behavior on real hardware each require distinct evidence. During design reviews, select the principles relevant to a proposal and answer them in terms of concrete user actions.

| Principle | Key Question for Design Reviews |
| --- | --- |
| **User Ownership** | If an account or browser storage is lost, can the user resume work from their saved Markdown files and companion assets? |
| **Standalone First** | Can the app run locally as a single file? Are we forcing recipients of exported files to set up special environments or join an external service? |
| **Local First** | When network access is cut off, can the user continue typing, saving, and using core Markdown preview locally? |
| **Privacy by Design** | What data is read, where is it stored, and where could it be sent? Have we eliminated unnecessary collection and given users clear ways to cancel or delete? |
| **Platform Independence** | When certain browser APIs are unavailable or keyboard shortcuts conflict, is there still a reliable path to accomplish the same goal? |
| **AI Independence** | Can the user freely choose whether to use AI, which AI to use, and what to share—and switch choices later without losing their documents, citations, or workflow? |
| **Open Standards** | When the raw file is opened in another editor, do headings, tables, references, and extended syntax remain readable and meaningful? |
| **Simplicity & Performance** | Does this make frequent actions effortless? Can users keep typing smoothly in long documents, during rapid input, or with many search matches? |
| **Backward Compatibility** | How does this affect existing documents, recovery data, explicit user settings, and muscle memory? Is a clean migration path available? |
| **Transparency** | Before the user makes a choice, do we clearly explain what works, what works conditionally, and what remains unverified? |
| **Source Preservation & Recovery** | If rendering fails, a save is canceled, a tab is duplicated, or edits occur mid-operation, what stays intact and where can the user recover from? |
| **Verifiable Open Source** | Can a third party inspect dependencies, understand why changes were made, reproduce behavior, and modify or redistribute the software themselves? |
| **Hardware-Grounded Judgment** | Have we clearly separated what automated tests verified from what requires human observation on real devices? |

## 5. Architectural Philosophy

### Separate Source Text from Derived Views

**Verified Facts**: The editor holds plain text while the preview is generated from it. Line breaks are normalized to LF during editing and serialized back to the document's LF or CRLF format upon saving. Asynchronous preview rendering tracks generation tokens so stale renders never overwrite newer edits.

**Design Guidance**: Treat the Markdown source text as the single source of truth. Never allow visual markers, search highlights, rendered diagrams, or edit logs to leak into saved document text. If an asynchronous task finishes late, ensure it cannot apply stale results to a switched file or newer text.

For example, when switching files, keeping the split-pane width makes sense because it belongs to the user's workspace layout—whereas the previous document's text, search state, and file handle must never carry over. This distinction is reflected in [commit `8e972a30`](https://github.com/HKJPN/markdown-editor/commit/8e972a305ac489b6e043d04bd26e4bcda3c047bd) (fixing stale previews on file switch) and [safeguards against accidental overwrites after creating a new file](CHANGELOG.md).

### Keep Revision Logs Independent of Document Text and Undo

**Development Background**: Discussions around Deep Edit starting in June 2026 emphasized helping writers reflect on trial-and-error revisions that disappear from a finished draft.

**Verified Facts**: [CHANGELOG.md](CHANGELOG.md) records the introduction of Deep Edit Mode on July 24, 2026. As documented in the [User Manual](docs/manual.md), the Deep Edit Log is completely separate from the document body, AutoSave drafts, Work History, and native Undo/Redo stacks. While the on/off preference persists, logs live strictly in memory and are cleared on manual deletion or page reload.

**Design Guidance**: Give users explicit control over starting, stopping, and clearing logs. Turning logging off must never disrupt editing or crash recovery, and clearing the log must leave both the manuscript and native Undo history untouched.

### Place Dependencies According to Failure Impact

**Verified Facts**: Core Markdown parsing (`marked`) and HTML sanitization (`DOMPurify`) are bundled directly inside `index.html`. Extended features—math (`KaTeX`), diagrams (`Mermaid`), spellcheck dictionaries, and Word import (`Mammoth` + `Turndown`)—fetch external assets on demand. Web deployments also reference a manifest and icons. The Dependency Inventory ([English](docs/dependency-inventory.md) / [Japanese](docs/dependency-inventory-ja.md)) also documents the removal of unused dependencies.

**Design Guidance**: Prioritize the single-HTML format as the unit delivered to users, while evaluating internal code organization based on ease of distribution, maintainability, and auditability. Before adding any external dependency, ask three questions:

1. Can standard browser APIs or existing internal utilities achieve the goal?
2. What breaks if the asset fails to load? Have we weighed bundled file size and update maintenance against network reliance and offline availability?
3. Can we document its purpose, exact version, distribution URL, license, integrity check, and affected export formats? Pin executable versions, verify cryptographic hashes, and never retry a failed integrity check by stripping verification.

Under the [MIT License](LICENSE), keep the codebase readable, modifiable, and redistributable, while respecting the individual license terms of third-party libraries, fonts, and dictionaries.

## 6. Security and Privacy

**Verified Facts**: The Privacy Policy ([English](docs/privacy-policy.md) / [Japanese](docs/privacy-policy-ja.md)) distinguishes local document/history processing from network requests used for app delivery, update checks, and external asset loading. [SECURITY.md](SECURITY.md) notes that security updates target the latest version and transparently states that the project has not undergone a formal third-party security audit.

**Design Guidance**: For every new feature, map out the data lifecycle from input to deletion upfront, making four boundaries unmistakably clear to users:

- **Local Device vs. External Services**: Never automatically transmit document content or edit logs to the developer or AI services. Clearly explain what metadata external CDNs may observe when fetching assets, how browser-integrated AI tools access page content, and how OS cloud-synced folders behave.
- **Recovery vs. Long-Term Storage**: AutoSave and Work History exist to help users recover from accidents, but browser storage can be evicted or cleared. Always encourage saving important manuscripts as regular files, and never bundle edit logs (which may contain deleted passages) into shared exports automatically.
- **Local Drafts vs. Exported Files**: Private Storage protects browser-stored drafts and history with a passphrase; it does not encrypt `.md` files saved to disk. Warn users before enabling Private Storage that losing their passphrase makes local drafts unrecoverable.
- **UI Deterrence vs. Cryptographic Confidentiality**: A Restricted Viewer opens without a password and suppresses casual copying and printing, using a recovery password solely to protect the embedded Markdown source for re-editing. True pre-viewing confidentiality requires a Password-protected Viewer—and even then, never claim that post-decryption re-sharing or screenshots can be completely prevented.

### What Writing Process Records Can—and Cannot—Verify

**Development Background**: Between August and September 2026, discussions around Writing Process Records and the sibling project **MD//WORKS PROVENANCE** explored scenarios where a third party verifies an author's revision history. The three mechanisms below describe PROVENANCE's architecture, not verification features built into standard MD//WORKS:

- **Local Hash Chain**: Links recorded events sequentially via cryptographic hashes on the device to detect mid-chain tampering. By itself, a local chain cannot prove the entire chain wasn't regenerated from scratch.
- **Server Anchor**: Cross-checks hashes against timestamped server receipts to establish that a given state existed no later than a specific time—though it cannot pinpoint the exact timestamp of every individual keystroke between anchors.
- **Final Signature**: Verifies that the signed submission payload has not been altered since signing.

Crucially, none of these mechanisms can prove whether AI was used, verify the real-world identity of the human author, or validate the factual accuracy of the text.

**Verified Facts**: As explained in the [User Manual](docs/manual.md), standard MD//WORKS supports extracting the Markdown body from a compatible PROVENANCE Academic Report so the author can continue editing it—without importing or validating its cryptographic signatures or process logs.

**Design Guidance**: *Local First* authoring and optional *Online Verification* can coexist cleanly. Keep writing and local logging functional offline, and whenever online verification is opted into, state clearly what data is sent, what is verified, and which intervals remain unverified.

### Graceful Degradation vs. Failing Closed

| Observed Implementation | Guiding Rule |
| --- | --- |
| If KaTeX or Mermaid assets cannot be fetched, raw LaTeX notation or Mermaid source blocks remain visible. | When a visual enhancement fails, preserve the source text safely and let the user keep reading and editing. |
| If `DOMPurify` is missing or unavailable, the preview pane is disabled with an error notice. | Fail closed when safety cannot be guaranteed. Never create a fallback path that injects unsanitized HTML or SVG. |
| If a local image referenced for Viewer embedding is missing, export aborts and lists the missing paths. | When an explicit user request cannot be fulfilled accurately, report what is missing so the user can reselect or cancel rather than silently producing a broken export. |

## 7. User Experience

**Verified Facts**: Preview cycles cleanly through Editor-only, Split Preview, and Focused Preview. Pressing `Esc` closes one active UI layer at a time in priority order before clearing search highlights. Standard editing commands preserve native browser Undo continuity, while large pastes that bypass the Undo stack prompt for confirmation first.

**Design Guidance**: Judge every interaction by whether the writer can type their very next character without friction right after completing it:

- Ensure toolbar buttons, menu items, and keyboard shortcuts produce consistent results across selection range, cursor placement, scroll position, and Undo history. Never hijack Enter or Esc during active IME composition.
- When changing a default setting, distinguish between *unconfigured* users and users who *explicitly chose* a preference—just as [enabling Show Invisibles by default](https://github.com/HKJPN/markdown-editor/commit/b92632a8c756480f9743fb5f9b161333eeee2fb1) preserved existing saved `"off"` preferences.
- Reserve confirmation dialogs for irreversible actions or high-impact misunderstandings. For instance, if a browser directory picker displays system wording like "Upload," explain beforehand that image embedding happens locally inside the browser.
- Ensure English and Japanese convey the exact same operational outcomes, error meanings, and recovery steps—while tailoring platform instructions (such as saving via the Share sheet on iPad) to what users actually see on screen.

## 8. Compatibility and Portability

### Choosing the Right Portable Format

| Goal | Recommended Format | Handoff Checklist |
| --- | --- | --- |
| Re-edit or reuse across other tools | Raw Markdown (`.md`) + companion assets | Are referenced images included alongside the file with working relative paths? |
| Share for reading in any browser | Viewer (`.view.html`, Restricted, or Password-protected) | Can the recipient read it standalone? Are local images embedded if needed? Are viewing vs. recovery rules clear? |
| Hand off both document and editor | Standalone App (`.app.html` or Password-protected App) | Can it be opened, edited, and re-saved on another machine? Are offline limitations for external assets understood? |

**Verified Facts**: A standard Viewer is a read-only presentation format, not a round-trip container for raw Markdown. [Optional local image embedding](https://github.com/HKJPN/markdown-editor/commit/6ad8991771b38aa948fde0002c1b4ec67a8f21aa) converts images into Data URLs inside the Viewer's rendered HTML, whereas restoring Markdown from a recovery-capable Viewer returns the original relative image paths. Rendered Mermaid diagrams are baked into exported Viewers as sanitized SVGs, while math equations may still load KaTeX at view time.

**Design Guidance**: Test recipient viewing and author re-editing separately. For archival storage, always keep the original Markdown files and source images. Because previously exported HTML files do not automatically receive future app updates, ensure documents can be cleanly re-exported when needed.

### Defining Compatibility

- **Syntax**: Use CommonMark as the foundation and GFM for tables and task lists. Treat footnotes, LaTeX math, Mermaid diagrams, and sub/superscripts (covered in the [Scientific Writing Guide](docs/scientific-writing.md)) as extended syntax whose support varies across external tools. Encourage authors to keep key conclusions and numbers understandable even when diagrams aren't rendered.
- **Save & Restore**: Verify existing files and legacy storage payloads across a complete open → edit → save → reopen loop. Document-level LF and CRLF endings are preserved, whereas mixed line endings and bare CRs normalize to LF. Because Unicode NFC normalization is also applied on load/paste, source preservation focuses on textual integrity rather than strict byte-for-byte identity.
- **Platform Paths**: Direct File System Access writes, browser downloads, and mobile OS Share sheets are distinct code paths. Verify whether each overwrites in place or creates a new copy, and ensure canceling never discards unsaved work. Likewise, distinguish what MD//WORKS can preserve on copy (such as [retaining heading IDs during rich-text copy](https://github.com/HKJPN/markdown-editor/commit/844586ff2cb2afc4e0fa0519ba0005219fd0fe9e)) from how destination apps handle pasted markup.

Refer to the General Manuals ([English](docs/manual.md) / [Japanese](docs/manual-ja.md)) and iPad Manuals ([English](docs/ipad-manual.md) / [Japanese](docs/ipad-manual-ja.md)) when verifying platform-specific workflows.

## 9. AI Collaboration

### Putting the Writer in Control of AI

**Verified Facts**: Saving AI conversations works through portable export prompts that users run in their chosen AI chat, pasting or opening the resulting Markdown in MD//WORKS. Neither AI accounts nor API keys are required for editing.

**Authoring Guidance**: *AI Independence* means empowering writers to use AI on their own terms—choosing freely among cloud AI, browser-integrated AI, local LLMs, or no AI at all depending on sensitivity and task. Because browser AI extensions and sidebars vary widely in where they process page content, transparency around data boundaries matters.

For example, an author might spot a discarded hypothesis in their Deep Edit Log, compare it against their current draft, and selectively share an excerpt with an AI to check for blind spots or alternative interpretations—turning the AI's questions into their next research lead while keeping final editorial judgment firmly in human hands.

Whenever AI summarizes or compares material, writers should verify mid-thread corrections, units of measurement, boundary conditions, and primary sources—marking unverified claims explicitly and replacing ephemeral chat citations with durable references.

### Human–AI Roles in Development

**Proposed Development Model**: Use AI actively as an engineering partner for issue discovery, specification analysis, trade-off comparison, implementation, test generation, and review. Keep final accountability with human maintainers for specification sign-off, exceptions to design principles, backward-compatibility trade-offs, updates to this philosophy, and official releases.

Record the problem statement, chosen rationale, rejected alternatives, reproduction steps, test outcomes, and unverified areas in repository docs so future contributors can follow the reasoning without needing access to private AI chat sessions.

## 10. Decision-Making Framework

**Proposed Priority Order**: When design goals conflict:
1. First, prevent **data loss, unintended disclosure, and unsafe rendering**.
2. Next, protect **uninterrupted writing, crash recovery, and backward compatibility** with existing documents and habits.
3. Among options that satisfy both, optimize for **ease of use, responsiveness, and low maintenance overhead**.

**Evaluating Feature Proposals**: Never add a feature simply because it is easy to code. Weigh keeping the status quo, clearer documentation, external tool interoperability, targeted UX polish, and full feature additions side by side across user value, cognitive load, regression risk, maintenance cost, and security:

1. **Reproduce the friction**: State clearly who gets stuck, in what environment, doing what task—and define observable criteria for success.
2. **Test failure modes first**: Check offline states, permission denials, user cancellations, legacy files, and mid-task edits or tab switches. Hold back any design that risks losing source text or leaking data.
3. **Trace downstream impact**: A rendering change affects more than the live preview pane—check Viewers, Print/PDF, Markdown recovery, and legacy documents. Provide fallbacks or migration paths when security updates alter behavior.
4. **Separate automated tests from hardware checks**: Use automated suites for deterministic logic and regressions; use real target hardware for OS save/share dialogs, browser-reserved shortcuts, IME composition, iPad virtual keyboards, and physical/PDF printing.
5. **Document the release decision**: Record tested environments, discrepancies, unverified areas, and workarounds. Update bilingual manuals and changelogs for user-facing changes, have a human evaluate residual risk, and publish the SHA-256 hash of the finalized HTML release.

**Tackling Complex Features**: Prototype the riskiest assumption first. For instance, if adjusting editor scroll position when the iPad virtual keyboard appears, test on an actual iPad to ensure automatic adjustments never fight manual finger scrolling. If real-world behavior diverges from expectations, revisit the spec and iterate through discussion, prototyping, and testing.

**Example in Practice**: Updating a diagram library might drop support for older browsers. First confirm that raw diagram source remains intact and falls back safely; next compare layout differences across existing diagrams and exported Viewers, and document affected environments and workarounds (as practiced in the [Stage 2 Dependency Security Update Report](docs/dependency-security-update-stage2-ja.md) and [commit `f4bf6c44`](https://github.com/HKJPN/markdown-editor/commit/f4bf6c44d706db27b46b9c108ba3b526e905db37)).

## 11. Non-Goals

**Explicitly Scoped Out in README**: MD//WORKS does not aim to become a plugin ecosystem, knowledge-graph PKM tool, full code IDE, real-time cloud collaborative editor, or desktop publishing/typesetting suite. By producing clean, portable documents, it coexists naturally with specialized tools in those categories.

**Proposed Architectural Boundaries**: We do not aim to provide always-on integration with a single AI vendor, mandatory background surveillance of writing activity, unbreakable DRM copy prevention, pixel-identical rendering across every OS/browser generation, or indefinite maintenance of all historical app exports.

**Choosing Not to Build Into Core**: Whenever open file standards, prompts, or standalone companion tools solve a problem cleanly, prefer interoperability over bloating the core editor—just as Markdown export prompts eliminate the need to hardcode proprietary chat-scraping APIs into MD//WORKS.

## 12. Evolution of Principles

### Practical Limits Observed in the Current Architecture

| Strict Reading of Principle | Observed Reality & Future Approach |
| --- | --- |
| *"Single-HTML means 100% offline everywhere."* | Opening a local `.html` file for core editing, launching the hosted web app for the first time, and loading CDN extensions (math/diagrams/Word import) each have different network requirements. Explain capabilities per delivery mode and feature. |
| *"Local processing means zero network traffic or risk."* | Some early README phrasing sounded absolute, whereas our security and privacy policies detail update checks, CDN fetches, and local threat boundaries. State concretely what is never sent and what connections can occur. |
| *"Backward compatibility means nothing ever changes."* | `Ctrl/Cmd+Shift+V` in the editor prioritizes preview cycling over plain-text paste, and security updates to rendering libraries can subtly shift output. Document trade-offs and alternative actions clearly, evaluating exceptions case by case. |
| *"Bilingual UI guarantees equal clarity everywhere."* | Initial review found a few Japanese-only confirmation prompts in Private Storage. Audit security setup, cancellation, and recovery prompts across both languages—not just primary toolbar labels. |

### Open Questions for Maintainer Confirmation

- How far does the single-HTML mandate extend? If a build pipeline is ever introduced in the future, is it acceptable so long as the shipped artifact remains a single, easily auditable HTML file?
- Under what criteria do changes to legacy recovery formats, browser shortcut overrides, or extended Markdown rendering require compatibility toggles or migration utilities?
- Should the human–AI division of responsibilities (Section 9) and conflict-resolution priority order (Section 10) be formally adopted, and how should required real-device test matrices and exception sign-offs be recorded per change type?

### Proposed Process for Updating This Document

Revisit this document whenever storage formats, external network touchpoints, core dependencies, default shortcuts, or supported platforms change—or whenever exceptions to the same principle recur. Document the trigger, the user workflow being protected, alternatives weighed, validation results, and reconsideration criteria in public-ready form. Update this file when principles evolve, and update the manuals, dependency inventory, and changelog when version-specific behavior changes.

When placing an `AGENTS.md` file in the repository for AI coding assistants, keep it concise: instruct agents to read this philosophy first and report relevant principles, validation results, exceptions, and unverified items with every task—keeping core rationale centralized here regardless of which development tools are used.