# Changelog

All notable changes to this project will be documented in this file.

## 2026-12-24 v1.6.9 - Official Release
- 🎅🏻Merry Xmas ̗̀🎁

## 2026-12-09 v1.6.9 - Improved internal link compatibility
- Improved internal link compatibility in rich-text copy by preserving heading IDs.

## 2026-12-04 v1.6.9 - Image embadding
- Added optional local image embedding to all three Viewer export formats.

## 2026-12-03 v1.6.9 Candidate
- Fixed an issue where Mermaid diagrams could appear wider than their original size.

## 2026-11-26 v1.6.8.3 - Fixed stale previews
- Fixed stale previews when opening another file while preserving the current preview mode and split width.

## 2026-11-26 v1.6.8.2 - Security update
- Updated DOMPurify from 3.4.17 to 3.5.0 for HTML and SVG sanitization in the editor and during Word import.
- Fixed a redraw loop that could leave multiple Mermaid diagrams stuck in source view. Resizing the preview or dragging the divider now preserves rendered diagrams.
- Updated Marked from 18.0.14 to 18.3.0. Some Markdown blockquotes and lists may render differently due to parser fixes.
- Updated KaTeX from 0.19.0 to 0.19.1 for math rendering.
- Updated Mermaid from 11.16.1 to 12.3.0. The new defaults can change the layout and styling of existing diagrams. On Safari, Mermaid rendering requires Safari 17.4 or later (iOS or iPadOS 17.4 or later).

## 2026-11-22 v1.6.8.1 -Fixed the internal version (1.6.7 -> 1.6.8)
- Fixed the internal version number so the update indicator (💡) no longer stays visible when v1.6.8 is up to date.

## 2026-11-19 v1.6.8 - Official Release

##  2026-11-17 v1.6.8 Candidate
- Show Invisibles is now enabled by default, including for existing users without a saved preference. Saved ON/OFF preferences are preserved.

## 2026-11-16 v1.6.8 Candidate
- **Preserve document line endings**<br> 
Show Invisibles now distinguishes **LF (↓)** and **CRLF (↵)**, preserving the document's format across file saves, AutoSave, history, and standalone app exports. Mixed endings and lone CR normalize to LF.

- Added **Ctrl+Shift+V** shortcut<br> 
Added **Ctrl+Shift+V** (**Cmd+Shift+V** on macOS) to cycle between Editor Only, Split Preview, and Focused Preview.

- **iPad screen positioning issues**<br>
Improved screen positioning when using the on-screen keyboard on iPad.

## 2026-10-15 v1.6.7 - Official Release

## 2026-10-14 -v1.6.7 Candidate - Updated the external libraries
### External Library Updates

Updated the following external libraries:

- **Marked:** 18.0.7 → 18.0.14
- **Mammoth:** 1.12.0 → 1.13.0
- **Mermaid:** 11.12.2 → 11.16.1
- **DOMPurify:** 3.4.12 → 3.4.17
- **KaTeX:** 0.17.0 → 0.19.0
- **Typo.js:** 1.2.3 → 1.3.2

**Additional maintenance:**
- Updated the Turndown CDN reference (version unchanged: 7.2.4).
- Removed the unused `encoding-japanese` dependency.
- Strengthened integrity verification (SRI) for external resources.


## 2026-10-06 - v1.6.7 Candidate - Fixed a text rendering issue
- Fixed a Chromium text rendering issue that could temporarily hide Markdown heading markers while typing.

## 2026-10-04 - v1.6.7 Candidate - Improved inline formatting
- Improved inline formatting (Bold, Italic, Strikethrough) for multi-line selections to apply markers per line instead of wrapping the entire selection.

## 2026-10-02 - v1.6.7 Candidate - Improved Focused Preview
- Improved Focused Preview to provide a fully distraction-free reading experience.

## 2026-10-01 - v1.6.6 Official Release

## 2026-09-30 - v1.6.6 Candidate - PWA support
- **You can now install MD//WORKS as an app.**
- On supported devices, you can open, edit, and save `.md`, `.markdown`, and `.txt` files directly from your OS.

## 2026-09-24 - v1.6.5 Official Release

## 2026-09-16 - v1.6.5 Candidate - Improved editing usability
- Improved editing usability with clearer paste-failure guidance, Ctrl/Cmd+B and Ctrl/Cmd+I shortcuts, and safer heading and horizontal-rule insertion.

## 2026-09-10 - v1.6.5 Candidate - Improved search performance and responsiveness
- Improved search performance and responsiveness in long documents, especially with many matches.

## 2026-09-08 - v1.6.5 - Added a Format menu
- Added a dedicated Format menu and unified the top-level menu structure.

## 2026-08-27 v-1.6.4 　Official Release

## 2026-08-23 - v1.6.4 candidate - Minor update
- Fixed the three-state Task toolbar cycling issue.
- Fixed Undo/Redo functionality.

## 2026-08-23 - v1.6.4 candidate - Mermaid Diagram & Persist Deep Edit Mode
- Mermaid Diagram Support for Preview and Exports
- Persist Deep Edit Mode preference in localStorage

## 2026-08-20 - v1.6.3　Official Release

## 2026-08-19 - v1.6.3 - Persist per-tab work history
- Persisted per-tab work history across  browser restarts, with a unified history view on launch.

## 2026-08-07 - v1.6.3 candidate - Smarter, Safer Editing

- Improved multi-tab editing with isolated Auto Save/work history, safer duplicated tabs, filename-based tab titles, and correct filenames in history.   
- Improved Deep Edit Mode logging for typing, line breaks, and previous-line context.  
- Search highlights now remain after closing Find/Replace and can be cleared with a second Esc. 
- Heading, quote, and horizontal-rule insertion now preserves the cursor position and text selection. 
- Improved File > Open detection for protected/restricted HTML formats, preventing normal HTML and Markdown files from being misidentified.  

## 2026-08-06 - v1.6.2　Official Release

## 2026-07-31 - v1.6.2　LaTeX Math Rendering

- Added Preview support for inline math using `$...$` and display math using `$$...$$` in LaTeX notation.
- Extended equation rendering to Viewer, Restricted Viewer, Password-protected Viewer, Standalone App, and Password-protected App.
- Bundled Marked 18.0.7 and DOMPurify 3.4.12 directly into the app, allowing regular Markdown Preview to remain available even when MD//WORKS is opened offline for the first time.
- When KaTeX cannot be loaded, equations remain visible in their original LaTeX notation and automatically switch to formatted math after the internet connection is restored.

## 2026-07-29 -v1.6.1  Official Release
- Added support for reopening Password-protected Apps directly from File > Open.

## 2026-07-24 - v1.6.1 Deep Edit Mode
- Added Deep Edit Mode to record and review the editing process as a chronological log.

## 2026-07-21 - v1.6.0.1  Security and dependency updates

Updated the external libraries used for Markdown preview, HTML sanitization, and Word import.

- Marked: 18.0.3 → 18.0.6
- DOMPurify: 3.4.5 → 3.4.12
- Mammoth: 1.11.0 → 1.12.0
- Turndown: 7.2.4（unchanged)


## 2026-07-16 - v1.6.0　Official Release
### Line Wrapping
* Toggle text wrapping via **[View] > [Wrap Lines]**.
* Support horizontal scrolling for long lines (e.g., code, logs).
* Auto-scrolls horizontally to show search results in No Wrap mode.

### "Replace All" Improvements
* Added a progress indicator for large bulk replacements.
* Improved processing speed and stability in long documents.
* Fixed a bug where `Ctrl+Z` (Undo) selected the entire text.


## 2026-07-10 - v1.5.9　Official Release
* Fixed update verification process.

## 2026-07-10 - v1.5.9 candidate- Stabilize search result scrolling#2

* **Stabilize search result scrolling** :Fixed search match scroll position when long lines exist like base64. 

## 2026-07-07 - v1.5.9 candidate- Stabilize search result scrolling

* **Stabilize search result scrolling** :Fixed intermittent failure to scroll the editor to the current search match. 

## 2026-07-07 - v1.5.9 candidate- Line Numbers and Print/PDF Improvements

* **Added optional logical line numbers in the editor.**  
* **Added a subtle current-line highlight.**  
* **Reorganized Print / Save as PDF into a modal.**  
* **Improved Preview printing stability.**  
* **Added a warning for Preview printing of HTML source.**  
* **Improved editor line-number alignment.**

## 2026-06-30 - v1.5.8 candidate - Academic Writing and Workflow Improvements

* **Added footnote support:** Use `[^1]` syntax for citations and notes.
* **3-step preview cycle:** Easily switch between split, focus, and editor-only views.
* **Expanded super/subscript support:** Added Pandoc-compatible syntax (`^superscript^` and `~subscript~`).
* **Update notifications:** Added a version status icon to the menu bar.
* **Blank new documents:** Removed initial sample text to let you start writing immediately.

## 2026-06-29 - v1.5.7.1
- Added a dedicated app icon.
- Added a new section on how to install the editor as an app in the manual.

## 2026-06-26 - v1.5.7 - Hotfix v1.5.7candidate
- Fixed regex replacement so escape sequences such as `\n` and `\t` are interpreted correctly.

## 2026-06-23 - v1.5.7candidate - Viewer Export and Export UI Improvements

- Added Viewer, Restricted Viewer, and Password-protected Viewer exports.
- Organized export formats in a dedicated Export dialog.
- Consolidated the legacy plain HTML export into Viewer.
- Improved the menu-bar latest-version notification.


## 2026-06-17 -v1.5.6- TOC and Editing Stability Improvements

- Added Table of Contents (TOC) generation.
- Improved paste handling stability for large text.
- Adjusted menu layout for iPad Safari fullscreen mode.
- Added sup and sub tag support in markdown preview.
- Added Scientific Writing Guide and iPad manual.

## 2026-06-05 -v1.5.5- Writing Comfort and File Handling Improvements

- Invisible characters can now be shown.
- Tab editing has been improved.
- Fullscreen  mode has been added.  
- File handling has been improved.
- Storage protection and safety have been improved. 

## 2026-05-25 -v1.5.4 - Usability and Navigation Improvements

- **Centralized Esc key handling:** Unified the behavior of the Escape key for a more consistent user experience.
- **Help menu & Documentation modal:** Added a new Help menu and an in-app documentation modal for easier access to guides.
- **'Select All' in Preview:** You can now use `Ctrl+A` / `Cmd+A` within the preview screen.
- **Improved navigation accuracy:** Enhanced the precision of automatic scrolling to search results and outline jumps.

## 2026-05-19 -Hotfix v1.5.3.2

- Fixed an issue of PDF printing.

## 2026-05-19 -Hotfix v1.5.3.1

Updated the external libraries used for Markdown preview, HTML sanitization, and Word import.

- Marked: 12.0.1 → 18.0.3
- DOMPurify: 3.0.9 → 3.4.5
- Mammoth: 1.8.0 → 1.11.0
- Turndown: 7.1.3 → 7.2.4

Also fixed the CDN path for the Marked 18 UMD bundle.

## 2026-05-18 -v1.5.3

### v1.5.3 - Save as Private App

- You can now save the encrypted HTML documents using save as Privete App.
- The exported app opens directly in a browser, with no installation or server required.
- AES-GCM 256-bit encryption
- PBKDF2 key derivation (310,000 iterations)

## 2026-05-18 - Hotfix v1.5.2

### Fixed

- Fixed an issue where `File > New` or `File > Close` could leave the previous file handle active.
- After creating or closing a document, `Save` now prompts for a new save location instead of overwriting the previously opened file.
- This prevents accidental overwriting of the previously opened file after starting a new or closed document.

## Earlier versions

- Initial public version.
