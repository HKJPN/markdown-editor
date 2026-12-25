This is the complete user manual. To learn the basics first, see the [Quick Start](https://github.com/HKJPN/markdown-editor/blob/main/docs/quick-start.md) guide.

# MD//WORKS Editor User Manual

MD//WORKS Editor is a browser-based Markdown editor available in foure forms: a regular web page, an installable PWA from the [MD//WORKS site](https://hkjpn.github.io/markdown-editor/), [Window Store Apps](https://apps.microsoft.com/detail/9PG3HQ7XC50T?hl=ja&gl=JP&ocid=pdpshare) and a local single-file HTML edition. The local edition continues to run from one HTML file. It supports document creation, Markdown preview, file saving, exporting to HTML or PDF, saving as a standalone HTML file, and integration with browser-based AI tools. MD//WORKS works seamlessly across different OSs and browsers, but we've put together a [special manual](https://github.com/HKJPN/markdown-editor/blob/main/docs/ipad-manual.md) for iPad users to help with things like handwriting and AI.

## Image Annotations Used in This Manual

This manual uses visual annotations to indicate important areas of the screen.  
Red frames indicate where to click or select, blue frames indicate information to check, and circled numbers indicate the order of operations.

## Shortcut Notation in This Manual

This manual lists Windows / Linux and Mac shortcuts together.  
Example: **Ctrl+S / ⌘S**

When a shortcut includes Shift, the Mac notation uses **⇧**.  
Example: **Ctrl+Shift+S / ⌘⇧S**

Depending on your browser or operating system, some shortcuts may conflict with standard browser shortcuts. If a shortcut does not work as expected, use the menu bar instead.

---

## 1. Starting the App and Understanding the Screen Layout

### 1-1. Starting the App

MD//WORKS can be used in four distinct ways.

1. **Installable PWA:** Install MD//WORKS from the [MD//WORKS site](https://hkjpn.github.io/markdown-editor/) in a supported browser to run it in its own window. See [1-1-1](#chrome-pwa-install) for the Chrome installation steps.
2. **Regular web page:** Open the [MD//WORKS site](https://hkjpn.github.io/markdown-editor/) in a normal browser tab. No installation is required.
3. **Local single-file HTML edition:** Open a downloaded `index.html` file in a browser. This is the edition that runs from one HTML file and is recommended if you want to continue using it even when offline.
4. **Microsoft Store App:** This method involves installing from the Microsoft Store and is recommended for beginners.<br>👉[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Download-blue?logo=microsoft)](https://apps.microsoft.com/detail/9PG3HQ7XC50T?hl=ja&gl=JP&ocid=pdpshare)<br>

> ⚠️ Limitation for Microsoft Store users:
> Since the Microsoft Store app runs as an Edge-based PWA, advanced AI tools like Gemini in Chrome are unavailable. For the complete AI-assisted writing experience, please access the Web Version via Google Chrome or Brave.

<a id="chrome-pwa-install"></a>
#### 1-1-1. Install MD//WORKS as a PWA in Chrome <img src="./images/GoogleIcon.jpg" alt="Image:icon" width="20">

1. Open the [MD//WORKS Editor website](https://hkjpn.github.io/markdown-editor/) in Chrome.

2. On a desktop computer, click the **Install** icon on the right side of the address bar. <br>
![Image: InstallAsPWA](<./images//InstallAsPWA.jpg>)<br>You can also install MD//WORKS from the Chrome menu **(⋮)** → **Cast, save, and share** → **Install**. Menu names and available options may vary depending on your Chrome version or your organization's browser policies.

3. Once installed, MD//WORKS can be launched in its own app window, without the usual browser tabs and controls.

4. To continue working in a regular Chrome tab without losing your current document, open the app window menu **(⋮)** and select **Open in Chrome**. This is especially useful when you want to use browser-integrated AI features such as Gemini in Chrome. To return to the installed app, use **Open in app** from the Chrome address bar.

5. To open files directly from your operating system, see [2-2. Opening an Existing File](#2-2-opening-an-existing-file) for supported environments and file association requirements.
<br><img src="./images/icon2s.png" alt="Image:icon" width="90">

> 💡 Creating an **Open as window** shortcut for a local HTML file is not the same as installing the PWA from the [MD//WORKS site](https://hkjpn.github.io/markdown-editor/). That shortcut does not provide the PWA's OS File Handler associations.
> For installation instructions for other browsers, see [Appendix 5: Installing and Uninstalling MD//WORKS in Other Browsers](#appendix-5-other-browsers).

#### 1-1-2. Uninstalling Chrome PWA

See [Appendix 4](#appendix-4-chrome-uninstall) for Chrome and [Appendix 5](#appendix-5-other-browsers) for other browsers.

### 1-2. Supported Environments

The regular web edition is compatible with a wide range of modern browsers. Please refer to [save behavior by OS and browser](#save-behavior) for detailed differences in saving behavior across various OS and browser combinations. For best results, use the latest browser. PWA installation and OS file association support depend on the browser and OS. See [2-2. Opening an Existing File](#2-2-opening-an-existing-file) for file association requirements.

* **Device Requirements:** PC (Windows/Linux), Mac, iPad, Android tablets, Chromebook, etc., capable of running a modern web browser.
* **Screen Size:** A tablet-sized screen or larger is required. Almost all features can also be used on iPhones and Android smartphones by switching to landscape mode or using an external display.

> 💡 **Editing multiple documents in browser tabs**
> In v1.6.3 and later, each MD//WORKS tab is handled as an independent Workspace. The Auto Save content and filename, as well as work history, are kept separately for each tab, helping prevent one document from overwriting another while several documents are edited in parallel. The browser tab shows the current filename, with a `●` prefix when the document has unsaved changes.
>
> In supported environments, using the browser's **Duplicate Tab** command also separates the copy into a new Workspace automatically. The duplicated tab inherits work history up to the point of duplication; subsequent history is recorded independently in each tab. Themes such as Midnight, Paper, and Warm remain useful for visually distinguishing browsers or different kinds of work.

### 1-3. Screen Layout

![Image: Overall screen layout with numbers ① to ⑥ indicating each area](<./images/overall-screen-layout.jpg>)

* **① Menu Bar**  
  Provides access to the File, Edit, View, Format, Help, and Latest Version Notification menus. Use it to create new files, save, export, switch views, and access help. The Format menu provides access to Markdown formatting commands such as headings, emphasis, lists, tasks, links, tables, and document formatting.

* **② Title Bar**  
  Displays the app name, file name, save status, and primary action buttons.  
  You can quickly open files, save, toggle Preview, enter fullscreen mode, or enable Spell (EN).

* **③ Toolbar**  
  Lets you insert headings, bold text, italics, strikethrough, superscript, subscript, lists, numbered lists, tasks, quotes, code, links, and tables with a single click.
  This is useful even if you are not familiar with Markdown syntax.

* **④ Editor Area**  
  The main area for writing and editing text in Markdown format.  
  Use this area to enter text, create headings and lists, and insert images.

* **⑤ Preview Area**  
  Renders your Markdown as formatted output.  
  You can edit on the left while checking the rendered result on the right. Toggle the preview using the **Preview** button on the title bar or **View > Preview**.

* **⑥ Status Bar**  
  Displays the current line count, word count, character count, Spell (EN) status, and storage protection mode.  
  Storage protection modes include **Auto encrypted** and passphrase-protected **Private Storage**.

---

## 2. Creating and Opening Files

![Image: File menu showing New, Open (Ctrl+O / ⌘O), and Import Word (.docx)](<./images/FileNewOpenWord-en.jpg>)


### 2-1. Creating a New File

To create a new Markdown document, select **File > New** from the menu bar.

If you have unsaved work, save it before creating a new file.  
Depending on the current state of the document, you may also be prompted to save the current content to History before proceeding.

### 2-2. Opening an Existing File

Use **File > Open (Ctrl+O / ⌘O)** or the title-bar **Open** button. The normal Open command accepts `.md`, `.txt`, `.markdown`, `.html`, and `.htm` as text-based input.

In a **supported Chrome PWA installed on Windows/Mac**, after the OS association is configured, `.md`, `.markdown`, and `.txt` files can be sent to MD//WORKS by double-clicking them in your file manager or using **Open with**. `.html` and `.htm` are not registered as OS File Handler types. Support in other Chromium-based browsers depends on the environment. Firefox and Safari may behave differently from the installed Chrome PWA on Windows.

The design is one document per window. Opening another file from the OS is intended to create a new PWA window rather than silently replacing a document being edited. If one launch sends multiple files to the same window, none are opened and a notification is shown.

The Windows PWA and supported File System Access paths validate files as strict UTF-8. A file that cannot be read safely as UTF-8—potentially including Shift-JIS—is rejected with a warning and the original file is not changed. Reading a file with a UTF-8 BOM or CRLF does not guarantee byte-for-byte preservation of its BOM or newline format after saving. Fallback Open in browsers such as Firefox follows a different implementation path.

Normal Open can also recognize supported MD//WORKS HTML exports, including Restricted Viewer, Private Viewer, and Password-protected App files. [MD//WORKS PROVENANCE](https://github.com/HKJPN/MD-WORKS-PROVENANCE) Working / Finalized Reports can be imported as Markdown; process records, verification data, and signatures are not imported.

### 2-3. Importing Word Files

You can import an existing Word document (`.docx`) and convert it to Markdown for editing.  
Select **File > Import Word (.docx)** from the menu bar, then choose the Word file you want to import.

The maximum file size is **10 MB**.

> **Note:** Word import is designed to convert document structure into Markdown. Detailed layout elements such as fonts, margins, complex charts, footnotes, and intricate tables may not be reproduced exactly. After importing, review the result in the Preview area.

> **Note:** Importing a Word file replaces the current draft. Save any important work with **File > Save (Ctrl+S / ⌘S)** before importing.

---

## 3. Entering Text



Type your content in the **Editor Area**, located in the center or on the left side of the screen.  
MD//WORKS Editor uses Markdown syntax for document creation.

### 3-1. Basic Input Example

```markdown
# Heading 1

This is the main text.

## Heading 2

- Bullet point
- Bullet point

You can also use **bold** and *italics*.
```

### 3-2. Line Breaks and Paragraphs

In MD//WORKS Editor, line breaks entered in the Editor are preserved in Preview.

- Pressing Enter creates a visible line break in Preview.
- Leaving a blank line starts a new paragraph.
- Headings, lists, tables, and code blocks follow their Markdown structure.

This provides a writing and preview experience similar to a conventional word processor for ordinary text.

### 3-3. Inserting Images



You can insert small local images by dragging and dropping them into the editor area.

When inserted, the image is embedded as data within the Markdown document.  
To protect local storage capacity, image insertion is subject to the following limits:

| Item | Details |
| --- | --- |
| Maximum size | 300 KB or less |
| Supported formats | PNG, JPEG, WebP, etc. |
| Unsupported formats | SVG |

For security reasons, SVG images are not supported. Convert SVG files to PNG, JPEG, or WebP before inserting them.

> We have provided [image2md.py](https://github.com/HKJPN/images2md/tree/main) and [images2rhtml.py](https://github.com/HKJPN/images2rhtml/tree/main) as separate command-line tools for importing large numbers of images. Please utilize these tools when you need to import multiple photos at once, such as when creating reports or handouts for presentations.

| Tool | Output | Best Suited For |
| --- | --- | --- |
| **MD//WORKS** | Markdown / Viewer/ <br>Restricted Viewer HTML / Standalone App, etc. | Compiling a small number of images, editing related footnotes, and exporting a file with/without password protection later. |
| **`images2md.py`** | Markdown | Compiling a large number of images and then adding text, videos, PDFs, meeting minutes, etc., for further editing. |
| **`images2rHTML.py`** | Restricted Viewer HTML | Quickly compiling and distributing numerous image materials while restricting general copying, printing, and unintended modifications, with the option for detailed editing later. |

> 💡 **Pro Tip:** You can bypass the 300 KB image limit by using tools like `images2md.py` or `images2rHTML.py`. However, to maintain stable performance, please ensure the total file size does not exceed 20MB when re-importing into MD//WORKS.

### 3-4. Local Files and Relative Links
	
Preview displays images, including images embedded as Base64. Where local relative paths are supported, you can play MP4 and WebM videos inline using a `<video>` tag. Use a relative path such as `videos/demo.mp4` with no `..` segments. To open an audio file or PDF, select its link in the document.

> **⚠️ Note:** On mobile operating systems like iPadOS, local relative links do not function due to strict OS security restrictions. Embed images directly in the Markdown document.

#### 3-4-1. Opening the App from a Local Folder

Relative links will function correctly by placing the MD//WORKS HTML file, your Markdown file, and all related media files within the same folder structure.

**【Example of Folder Structure】**

```text
project/
├─ index.html (App Main File)
├─ manual.md
├─ images/
│  └─ figure01.png
├─ videos/
│  └─ demonstration.mp4
└─ audio/
   └─ explanation.mp3

```

**【Example of Markdown Syntax】**

```markdown
![Image Description](images/figure01.png)

[Open Video](videos/demonstration.mp4)

[Open Audio](audio/explanation.mp3)

<video controls src="videos/demonstration.mp4"></video>

```

With this configuration, you can smoothly view images, navigate through file links, and play compatible videos inline within the preview screen.


> 💡 **When utilizing a large amount of local media (images, videos, audio, PDFs):**
> This structure is highly recommended when you have a large number of media files or large file sizes, as it keeps MD//WORKS running lightweight and smoothly.



#### 3-4-2. Opening Local Files from MD//WORKS on the Web

When using the web version of MD//WORKS hosted on a website and selecting a Markdown file from your local computer to edit, images and other media files in the same folder will not be loaded automatically. This is a standard behavior driven by web browser security specifications (same-origin policy) and is not a malfunction of the application.

To share the document and images in one HTML file, choose the base folder for the images when exporting a Viewer. See [7-1-1. Embedding Local Images in a Viewer](#7-1-1-embedding-local-images-in-a-viewer) for the steps.

> 💡 **For a small number of images or small image sizes (up to a few tens of MBs in total):**
> Even if files cannot be automatically loaded from the folder, you can directly embed (drag and drop) images into your Markdown by referring to "3-3. Inserting Images". Images embedded in the created Markdown file have the advantage of being stably displayed inline in any environment.


### 3-5. Checking Input Status

  
The current line count, word count, and character count are shown in the status bar at the bottom of the screen.
![Image: statusbar](<./images/statusbar-ja.JPG>)


---

## 4. Formatting Text


You can format text by typing Markdown syntax directly, using the toolbar, or using the Format menu.

The toolbar and Format menu provide different ways to access the same core Markdown formatting features, so you can use whichever method you prefer. The Format menu provides Heading 1 / 2 / 3, Bold, Italic, Strike, Superscript, Subscript, Inline Code, Quote, Code Block, Bullet List, Ordered List, Task, Link, Table, Horizontal Rule, Format Markdown, and Insert / Update TOC.

> 💡 **Cursor and selection preservation**
> When you insert H1 / H2 / H3 headings, quotes, horizontal rules, and similar Markdown elements from the toolbar, the cursor position or text selection relative to the original text is preserved, so you can continue editing without repositioning the cursor.

### 4-1. Creating Headings



Use the **H1 / H2 / H3** buttons on the toolbar or the corresponding commands in the **Format** menu to create headings.

| Button | Description | Markdown example |
| --- | --- | --- |
| H1 | Heading 1 | `# Heading` |
| H2 | Heading 2 | `## Heading` |
| H3 | Heading 3 | `### Heading` |

### 4-2. Applying Bold, Italics, and Strikethrough



Select the text you want to format, then click the corresponding toolbar button or choose the command from the **Format** menu.

| Button | Description | Markdown example |
| --- | --- | --- |
| B | Bold | `**Bold**` |
| I | Italics | `*Italics*` |
| S | Strikethrough | `~~Strikethrough~~` |

To format text as inline code, wrap it in backticks.

Example: `code`

### 4-3. Creating Lists, Tasks, and Quotes


You can create bulleted lists and checklists for task management. You can apply these settings by selecting one or multiple lines simultaneously and clicking the list, number, or task buttons on the toolbar, or by using the corresponding **Format** menu commands. Clicking the button multiple times will reapply or clear the formatting. You can also create blockquotes.

```markdown
- Bullet point
- Bullet point

1. Numbered item
2. Numbered item

- [ ] Open task
- [x] Completed task

> Blockquote
```

### 4-4. Inserting Code, Links, and Tables



Code blocks and tables are especially useful when writing technical notes or specifications.

```markdown
| Item | Details |
|---|---|
| File format | Markdown |
| Extension | .md |
```
### 4-5. Superscript and Subscript
In life sciences, chemistry, and physics documents, subscripts and superscripts are frequently used for chemical formulas, charges, units, and exponents. Try pasting the following into the editor and checking how it looks in the preview panel:

```markdown
H<sub>2</sub>O, CO<sub>2</sub>, A<sub>260</sub>/A<sub>280</sub>
H~2~O, CO~2~, A~260~/A~280~

Ca<sup>2+</sup>, 10<sup>6</sup> cells, cm<sup>2</sup>
Ca^2+^, 10^6^ cells, cm^2^

```

Pandoc-compatible syntax using `~` and `^` is now supported. For broader compatibility across other environments, using HTML tags is recommended.


### 4-6. Inserting Footnotes

You can add notes, supplementary explanations, or references to your text. This feature is available only via direct Markdown typing. For details on formatting footnotes in scientific reports, please refer to the [Guide to Markdown for Scientific Writing](https://github.com/HKJPN/markdown-editor/blob/main/docs/scientific-writing.md).

* **In the body text:** Insert a footnote reference like `[^note]` or `[^1]` where you want the footnote to appear. (Labels can contain alphanumeric characters, hyphens, and underscores.)
* **Footnote definition:** Type `[^note]: Your footnote text here` anywhere in the document (placing them at the end of the document is recommended).

**💡 How they are displayed**<br>
In the Preview panel and exported files (such as Viewers), footnotes are automatically sequentially numbered (1, 2...) based on their first appearance in the body text, regardless of the label used. They are collected at the bottom of the page, creating bi-directional links that allow you to jump between the reference and the footnote content.

### 4-7. Insert equations

You can insert mathematical equations used in mathematics, physics, chemistry, and other technical fields by using  [LaTeX notation](<BasicExamplesMathFormulasE.md>). Equations are formatted for clear display in the Preview pane.

* **Inline equations:** To insert an equation within a sentence, enclose it in single dollar signs (`$`).

  Example:

  ```markdown
  The equivalence of mass and energy is expressed as $E=mc^2$.
  ```

* **Block equations:** To display an equation as a separate block, place it between two lines containing double dollar signs (`$$`).

  Example:

  ```markdown
  $$
  x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
  $$
  ```

> **Note:** Not every LaTeX command or optional package is supported. After entering an equation, check the result in the Preview pane.

> **Offline display:** If the equation-rendering library cannot be loaded, the rest of the document will still appear in Preview, while equations will be shown in their original LaTeX notation. When the device reconnects and the library is loaded successfully, the displayed equations automatically switch to formatted output.

### 4-8. Inserting Mermaid diagrams

To insert a Mermaid diagram, write the Mermaid source inside a fenced code block whose language name is `mermaid`. For example, the following Markdown creates a short top-to-bottom flowchart (`graph TD` can be replaced with `flowchart TD`):

````markdown
```mermaid
graph TD
    A[Start] --> B[Edit Markdown]
    B --> C[Preview]
```
````

The code is rendered as a diagram in Preview. The rendered diagram is also embedded when using **Print / Save as PDF** and when generating a **Viewer**, **Restricted Viewer**, or **Private Viewer**. If a Mermaid diagram does not display properly, please see [13-19. Mermaid diagrams are not rendered](#13-19-mermaid-diagrams-are-not-rendered).

> **Compatibility:** Mermaid syntax is neither standard Markdown nor GFM. It is an extension provided by MD//WORKS, so other Markdown applications may display the fenced block as source code instead of a diagram.


---

## 5. Verifying with Preview

The Preview feature allows you to see exactly how the Markdown text entered in the editor will look when rendered. In addition to basic styling like headings and bold text, you can check elements that tend to have complex structures—such as tables, footnotes, superscripts and subscripts text, and equations. Verifying your document in Preview makes it easy to spot syntax errors or layout glitches.

### 5-1. Displaying the Preview

Each time you click/tap one of the following, the display cycles through three steps: "Split View (Editor & Preview)" → "Focused Preview" → "Editor Only".

- The **Preview** button on the title bar
- **View > Preview** in the menu bar

Press **Ctrl+Shift+V / ⌘⇧V** to cycle through the same three display modes.

> **Note:** Preview switching is inactive while you are using another input field, such as the search field, interacting with a dialog, or composing text with an input method. In the Editor, **Ctrl+Shift+V / ⌘⇧V** switches preview modes instead of performing the usual “paste as plain text” action.

![Image: Split view and Focused Preview ](<./images/splitviewE.jpg>)

#### 5-1-1. Split View (Editor & Preview)

The Markdown editor is displayed on the left side of the screen, and the Preview is displayed on the right side.
As you edit the text on the left, the changes are reflected in the Preview in real time, allowing you to write while instantly checking the final output. This is especially useful when adjusting tables, footnotes, and images. You can adjust the width of the panes by dragging the splitter between the editor and the preview.

#### 5-1-2. Focused Preview

Focused Preview hides the menu bar, title bar, toolbar, status bar, Editor, Splitter, and other editing controls. This uses more of the available browser or PWA window for a distraction-free document view.

Use **Return to Editor** in the upper-right corner to return to the Editor. If you are using a keyboard, you can also press `Esc`.

If the Outline is already open when you enter Focused Preview, it remains available: you can review the heading list, select a heading to move to that location in the Preview, or close the Outline itself. If it is closed, Focused Preview does not open it automatically. When the Outline is open, the first press of `Esc` closes it; press `Esc` again to leave Focused Preview and return to the Editor.

### 5-2. Content Verifiable in Preview

The Preview panel mainly supports rendering and verifying the following elements:

- Headings
- Bold, Italic, and Strikethrough text
- Superscripts and Subscripts
- Bulleted and Numbered lists
- Task lists (Checklists)
- Tables
- Blockquotes
- Footnotes
- Inline code and Code blocks
- Hyperlinks
- Images


---

## 6. Saving Files



You can save your document as a standard Markdown file.

### 6-1. Saving as a Markdown File

1. Click the **Save** button on the title bar.  
   Alternatively, select **File > Save (Ctrl+S / ⌘S)** from the menu bar.
2. Choose a destination folder if prompted.
3. The document is saved as a Markdown file.

You can also use the shortcut shown above.  
To save the file under a different name, use **File > Save As (Ctrl+Shift+S / ⌘⇧S)**.

### 6-2. Renaming the File



Click the file name field in the title bar to rename the document.  
For example, you can change `untitled.md` to `meeting-note.md` or `manual-draft.md`.

### 6-3. Checking Save Status

![Image: Saved / Unsaved indicator highlighted](<./images/SaveUndUnsavedStatus.jpg>)

The title bar shows the current save status.

| Indicator | Meaning |
| --- | --- |
| Unsaved | The document contains unsaved changes |
| Saved | All changes have been saved |


If you edit the document after saving, the status changes to **Unsaved**.  
Always check this status before closing the app or ending your work session.

If AutoSave fails, the status bar shows **⚠ AutoSave unavailable** and a toast reports the failure. Save the document explicitly with **File > Save (Ctrl+S / ⌘S)**. The file status (**Saved / Unsaved**) is separate from the warning. The warning can remain after a file save and clears when AutoSave succeeds again.

The browser can ask you to confirm before exiting only while AutoSave is failing and changes remain unsaved to a file. A successful **Save** or **Save As** clears that condition even if the warning is still visible. The browser controls the wording, and the confirmation may vary or be absent depending on the browser, operating system, and how you exit. Save a file before leaving the app.

### 6-4. Understanding Local Draft Protection

MD//WORKS Editor protects browser-stored drafts and history with **Auto encrypted** so they are not saved locally in plain text.

For stronger protection or to remove stored data, use the following features:

* **Private Storage**: Adds passphrase-based protection to drafts and history stored in the current browser.
* **Clear Local Data**: Available under **Storage Security** in the File menu. This removes all protected drafts and history stored in the browser.

> **Important:** Auto encrypted and Private Storage protect drafts and history stored in the browser. To keep a Markdown file, follow [6-1. Saving as a Markdown File](#6-1-saving-as-a-markdown-file). For AutoSave warnings, see [6-3. Checking Save Status](#6-3-checking-save-status).

### 6-5. Private Storage vs. Private App Export

To protect an exported HTML file with a passphrase, choose **File > Export... > Password-protected App**.

| Feature | Purpose | Protected data |
| --- | --- | --- |
| Private Storage | Protects drafts and history stored in the current browser | Local browser data |
| Password-protected App | Exports the current document as a passphrase-protected HTML file | The exported HTML file |

If you forget the passphrase, the protected data cannot be recovered.  
For important documents, keep a separate Markdown backup (`.md`) in a secure location. See [13-18. Long-term access and compatibility of encrypted files](#13-18-long-term-access-and-compatibility-of-encrypted-files) for storage and password management guidance.

### 6-6. Restoring from History



Select **File > History** to view saved draft states.  
Use this feature if you accidentally delete content or want to return to an earlier draft.

When an installed Windows PWA is first launched with an OS-selected file and an existing AutoSave draft is present, MD//WORKS first backs the draft up to History and verifies it before opening the requested file. If that backup cannot be completed safely, the requested file is not opened and the AutoSave draft is not deleted.

When editing in multiple tabs, work history is managed independently for each tab's Workspace. After restarting MD//WORKS, saved history from all Workspaces is shown together for review and recovery. Once editing begins in a tab, only that tab's history is displayed. Saved history entries show the actual file name confirmed at the time of saving.

Running **Clear Local Data** also deletes History.  
Keep a Markdown copy of important documents. See [6-1. Saving as a Markdown File](#6-1-saving-as-a-markdown-file).

<a id="save-behavior"></a>
### 6-7. Saving behavior depends on your browser

MD//WORKS Editor is designed to work across a wide range of environments, including Windows, macOS, iPadOS, Android, ChromeOS, and Linux. The behavior for saving and **overwriting files** varies depending on your device and browser combination. This is due to browser-specific security specifications (File System Access API support).

| OS / Platform       | Chrome<img src="./images/GoogleIcon.jpg" alt="Image:icon" width="20"> / <br>Edge<img src="./images/EdgeIcon.png" alt="Image:icon" width="16">| Brave<img src="./images/BraveIcon.jpg" alt="Image:icon" width="22">  | Firefox <img src="./images/FirefoxIcon.jpg" alt="Image:icon" width="22">  | Safari  <img src="./images/SafariIcon.png" alt="Image:icon" width="25"> |
| ------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | -------------------------- |
| **Windows / Linux** | **Direct overwrite is supported** after the initial save.                                                   | Overwrite manually using **“Download As”** to **a folder of your choice**. | Downloads as a new file with a **numbered suffix**. | —                          |
| **macOS**           | **Direct overwrite is supported** after the initial save.                                                   | Overwrite manually using **“Download As”** to **a folder of your choice** . | Downloads as a new file with a **numbered suffix**. | Same as **Firefox**.       |
| **iPadOS**          | Saves as a new file with a numbered suffix to **a folder of your choice** via the **Files app.**| Same as **Chrome / Edge**.                                                        | Same as **Chrome / Edge**.                                                                | Same as **Chrome / Edge**. |
| **Chromebook**      | Direct overwrite is **supported** after the initial save.                                                   | Overwrite manually using **“Download As”** to **a folder of your choice**. | Downloads as a new file with a **numbered suffix**. | —                          |
| **Android Tablet**  |🚫 `.md` downloads are not supported. Use the `.txt` extension instead.                                     | Downloads as a new file with **a numbered suffix.** | Same as **Brave**.                                                                        | —                          |
> **Windows PWA OS File Handler:** When `.md`, `.markdown`, or `.txt` was opened through the OS by a supported installed Windows PWA, Ctrl+S can save to that file. This launch condition is distinct from ordinary File System Access opening in the table and does not apply to other browsers or operating systems.
>
> **To Firefox, Safari, and Mobile Users:**
> Due to browser security restrictions, direct overwrite saving to local files is unavailable. Each time you click the save button, the file will be downloaded with a version history number appended (e.g., `filename(1).md`). This allows you to keep track of previous save versions for the same file.

---

## 7. Exporting to HTML and PDF


In addition to saving as a standard Markdown file, MD//WORKS Editor allows you to export your documents in multiple formats depending on your needs.

### 7-1. Document Sharing and Protection via Flexible Export Features

MD//WORKS features the ability to export your documents as a single HTML file. This enables secure document sharing, collaborative writing, and long-term archiving in a format tailored to your purpose, without relying on the recipient's system environment.

You can choose from the following two categories of export formats based on your needs:

**1. View-Only Formats (Viewer Formats: 3 types)**
Use a Viewer to distribute documents such as presentation handouts.

* **Standard:** A highly readable format featuring a built-in outline (table of contents).
* **Restricted:** Limits text selection, copying, and printing in the Viewer.
* **Password-Protected:** Requires a password to view the document, ensuring the protection of sensitive information.

**2. Editable Formats (Standalone App Formats: 2 types)**
Packages the created document data and the application's editor features into a single output file.
Recipients of the file can instantly resume editing simply by opening it in a web browser—no dedicated software installation is required. Password protection is also available for this format.

**■ Recommended Formats by Use Case**

* **For presentation only:** We recommend the "Restricted Viewer Format" for distributing materials such as handouts.
* **For collaborative editing:** Use the "Standalone App Format" when requesting the recipient to add or edit content (Standalone Save).

<img src="images/exportmodalE.JPG" width="350" align="right">

| Format | Editable in <br>MD//WORKS | Password <br>Protection | Copy / Print |
| --- | --- | --- | --- |
| Viewer | 🚫 No | 🔓 None | 🖨️ Allowed |
| Restricted <br>Viewer | ✔ Yes | Viewing: <br>🔓 Not required/<br>Restoring: <br>🔐 Required | 🛡️ Restricted |
| Password-<br>protected Viewer | ✔ Yes | 🔐 Yes | 🖨️🔓 <br>Allowed after <br>unlocking |
| Standalone App | ✔ Yes | 🔓 None | 🖨️ Allowed |
| Password-<br>protected App | ✔ Yes | 🔐 Yes | 🖨️🔓 <br>Allowed after <br>unlocking |


> 💡 **About the Restricted Viewer password**
> 
> No password is needed to open and view a Restricted Viewer file. The password you set is only used when you **restore** the original Markdown back into MD//WORKS for re-editing — it is not required for viewing.
<br clear="all">
For long-term storage guidance, see [13-18. Long-term access and compatibility of encrypted files](#13-18-long-term-access-and-compatibility-of-encrypted-files).

#### 7-1-1. Embedding Local Images in a Viewer

You can share a Markdown document with local images, such as one saved from an AI chat, as a single Viewer HTML file containing both the text and images.

1. Open **File > Export...** and select **Embed local images in the HTML file**. The checkbox is off by default.
2. Choose **Viewer**, **Restricted Viewer**, or **Password-protected Viewer**.
3. If a folder picker appears, select the base folder for the relative image links. For a link such as `![Figure](images/figure.png)`, select the folder that contains the `images` subfolder.

> 💡**Browser messages when choosing a folder**
> - **If your browser asks whether to upload the files**\
  The file count shows how many files the page will be allowed to read. MD//WORKS reads only the images referenced by the document and embeds them in the Viewer HTML locally in your browser. The export does not send those images to a server.
> - **If Chrome says the folder cannot be opened because it contains system files**\
  Chrome may block access to the entire Downloads folder when you use the web app. This message can appear even when there are no system files in the folder. Choose a different folder containing the document and its images.

If you received the document and images in a ZIP file, extract it so that the relative paths between the Markdown file and its images are preserved. When exporting, select the extracted folder. It can be inside Downloads.

You can embed PNG, JPG, JPEG, GIF, and WebP images linked with relative paths, including images in subfolders. If the original files for the newly embedded images total more than 20 MB, MD//WORKS shows their combined size and the estimated export size. You can then continue or cancel.

The 300 KB per image limit in [3-3. Inserting Images](#3-3-inserting-images) applies when you drop an image into the editor to insert it directly into the Markdown document. Viewer export does not apply that per-image limit.

Recipients can open the Viewer HTML and see the images without the original image folder. When you restore the Markdown for editing from a Restricted Viewer or Password-protected Viewer, the original relative image links are restored. Keep the original images if you plan to edit the document again.

### 7-2. Printing or Saving as PDF

Select **File > Print / Save as PDF...** to open the MD//WORKS Print / Save as PDF menu. From this menu, you can choose to print the rendered Preview, the Markdown source, or the Markdown source with line numbers.

To export as a PDF, choose **Save as PDF** as the destination in your browser’s print dialog. You can also turn off **Headers and footers** in the browser’s print settings to remove browser-generated information such as the URL, date, and page numbers, producing a cleaner output.

- **Preview**  
  Prints the rendered HTML view of your Markdown while preserving its formatting.

- **Markdown Source**  
  Prints the Markdown syntax as plain text. Use this option when printing HTML source files or code.

- **Markdown Source ☑ Include Line Numbers**  
  Prints the Markdown source with logical line numbers. This is useful for line-by-line review and comments on academic papers, patent drafts, code, and other long-form documents.

> 💡 **Collaborative review with line numbers**
> A PDF of your Markdown source with line numbers makes it easy for reviewers to refer to specific passages, such as "Please revise line 128." In MD//WORKS, select **Edit > Go to Line...** to jump directly to that line.
> Line numbers change when lines are added or deleted, so use the same version of the source document and the PDF.

![Image: Print Menu](<./images/printE.jpg>)

> When printing or saving as PDF, use **File > Print / Save as PDF...** in MD//WORKS instead of the browser’s standard Ctrl+P shortcut. Ctrl+P prints the current browser screen directly, which may include the app UI or cause page breaks to differ from MD//WORKS’ optimized print output.
>
> If you open a `.html` / `.htm` file or HTML source code, Preview printing may interpret it as HTML and produce broken output. When printing HTML source or code, use **Markdown Source** or **Markdown Source ☑ Include Line Numbers** instead.


---

## 8. Search, Replace, and Final Touches
MD//WORKS Editor provides tools to search and replace text strings across your document, as well as tools for formatting Markdown and generating a table of contents. Find and Replace are available from the **Edit** menu, while Format Markdown and Insert / Update TOC are available from the **Format** menu. These features are highly useful when editing long drafts, meeting minutes, specifications, or research notes.

### 8-1. Finding Text

To search within the document, select **Edit > Find (Ctrl+F / ⌘F)** from the menu bar.

#### Steps

1. Click **Edit** on the menu bar.
2. Select **Find**.
3. Enter the text you want to find.
4. Matching text is highlighted in the editor.
5. Use the **↑ / ↓** buttons to move between results.
6. **Close the Find/Replace panel:** Press `Esc` or use the × button in the upper-right corner. Only the panel closes; the search highlights remain.
7. **Clear search highlights:** With the panel closed, press `Esc` again to clear the highlights. The search text and options are retained, so reopening the panel resumes the search with the same settings. As you edit the document, the remaining highlights update to match the current content.

![Image: Find Menu](<./images/findE.jpg>)



### 8-2. Replacing Text



To replace text, select **Edit > Replace (Ctrl+H)**.

#### Steps

1. Select **Edit > Replace**.
2. Enter the text you want to find in the upper field.
3. Enter the replacement text in the lower field.
4. Click **Replace** to replace one match at a time.
5. Click **Replace All** to replace all matches at once.

![Image: Replace Menu](<./images/replaceE.jpg>)

### 8-3. Using Search Options



The Find and Replace panel provides the following options:

| Option | Description |
| --- | --- |
| [RegExp](regex-recipes.md) | Enables [regular expression](regex-recipes.md) search |
| Case Sensitive | Matches uppercase and lowercase letters exactly |
| Whole Word | Matches complete words only. If a Japanese search term yields no matches, turn this option off. |

### 8-4. Going to a Specific Line

Go to Line lets you jump directly to a line in your Markdown source. It is especially useful when reviewing long documents, following feedback from collaborators or AI assistants, or editing source code.

1. Select **Edit > Go to Line...** or press **Ctrl+G / ⌘G**.
2. The current line number is already selected. Type the line number you want to go to.
3. Press **Enter** or click **Go**. The cursor moves to the beginning of the specified line.

For example, to jump to line 128 on Windows, press **Ctrl+G → 128 → Enter**.

Press **Esc** or click **Cancel** to return to where you were without moving the cursor.

* **Logical line numbers**: The Markdown source starts at line 1. Each line break starts a new line. Blank lines count, and visual line wrapping does not affect line numbers. Use source line numbers, not preview rows or PDF page numbers.
* **Line number visibility**: Go to Line works even when line numbers are hidden. See "9-3. Showing Line Numbers" for details.
* **Number input**: Both standard and full-width digits are accepted.
* **Using Go to Line with Find**: You can jump to a specific line while the Find and Replace panel remains open. Your search term and highlighted matches are preserved.

> 💡 **Reviewing documents by line number**
> Share a PDF of your Markdown source with line numbers included. When a reviewer asks you to revise the wording on line 128, you can jump straight to it.
> Adding or deleting lines changes the numbering of subsequent lines, so make sure everyone is reviewing the same version of the document.

> **Note**
> Go to Line is unavailable in Focused Preview. Return to the editor or split preview to use it.

### 8-5. Formatting Markdown



Select **Format > Format Markdown** to remove trailing whitespace and reduce runs of blank lines throughout the document.
Running this before sharing, submitting, or exporting helps keep the document clean and consistent. Formatting also affects code blocks. If spacing or blank lines matter in a code sample, check it after formatting.

### 8-6. Inserting a Table of Contents
Selecting **Format > Insert / Update TOC** automatically generates a clickable, linked table of contents based on the headings (`#` to `###` / H1 to H3) in your document.

> 💡 **Tip: Choosing the Right Tool**
> For navigating your document while editing in MD//WORKS, we recommend using the **Outline View** on the right side of the screen.
> This "Insert Table of Contents" feature is designed for the **final polishing stage** of your document—such as right before handing a Markdown file over to someone else or exporting it to HTML/PDF.

![Image: TOC and Outlin](<./images/TOCandOutlineE.jpg>)


### Usage and Important Notes
* **Inserting for the First Time**
  Place your cursor exactly where you want the table of contents to appear (e.g., right after the document title or before the main body text) and then run the command.

* **Updating the Table of Contents**
  If a table of contents previously inserted by MD//WORKS already exists in the document, running the command will **automatically locate and update the existing table of contents with the latest heading structure**, regardless of where your cursor is placed (it will not create a duplicate).

* **Manually Editing the Table of Contents**
  The generated table of contents is inserted as regular text, so you can freely modify it. However, please note that if you run **Format > Insert / Update TOC** again to refresh it, **any manual edits you made within the table of contents will be overwritten and reset** based on the latest headings. If you need to make manual fine-tunings, it is highly recommended to do so at the very end, just before exporting.

> 📄 **Note on Links in Exported PDFs**
> When saving your document as a PDF, the table of contents can still function as in-page clickable links depending on your viewing environment (this has been verified using the standard "Microsoft Print to PDF" feature on Windows). Since behavior may vary depending on the browser or PDF viewer used, we recommend testing the links once before distributing your file.

---

## 9. Changing View Settings



The View menu lets you toggle Outline, Show Invisibles, Show Line Numbers, Highlight Current Line, Wrap Lines, Theme, Fullscreen, Spell (EN), and Zen Mode.

### 9-1. Using Outline



Select **View > Outline** to display a list of headings in the document.

Outline extracts Markdown headings such as `#`, `##`, and `###`.  
In long documents, click a heading to jump directly to that section. This makes it easier to review structure and navigate quickly.

### 9-2. Showing Invisible Characters



Show Invisibles is enabled by default. You can turn it on or off via **View > Show Invisibles**, and your preference is saved.

Examples include:

| Character | Use case |
| --- | --- |
| Full-width spaces (`□`)| Checking accidental spaces or inconsistencies |
| Tabs  (`→`) | Checking indentation |
| Trailing spaces (`·`)| Identifying causes of Markdown formatting issues |
| LF line breaks (`↓`) / CRLF line breaks (`↵`) | Checking line endings and paragraph/list spacing |

The line-ending format is retained per document, including when saving newly inserted or pasted lines. Files with mixed endings or lone CR normalize to LF. New documents, files without line breaks, and older stored data without format metadata use LF. AutoSave, history, and standalone apps retain the format. Soft wraps have no marker, and markers are excluded from copied text, saved content, and Preview.

In Markdown, the positions of spaces and line breaks can affect the display results. Full-width spaces, tabs, trailing spaces, and line break positions are displayed very faintly in any screen mode as shown below.
<img src="./images/invisivlecharac.jpg" alt="invisible character" width="50%">

### 9-3. Showing Line Numbers
Select **View > Show Line Numbers** to display logical line numbers on the left side of the editor. This feature is disabled by default.

Key features and considerations include:
* **Logical Line Numbering**: Numbers are counted based on line breaks. If a long single line wraps into multiple visual lines on the screen, the line number will only appear at the beginning of that logical line.
* **Display-Only Overlay**: Line numbers are strictly for visual reference. They are entirely excluded from file saving, text copying, searching, word/character counts, and spell checking.
* **No Impact on Preview or Outputs**: Line numbers will not appear in the Preview panel, preview printing, or any exported Viewers and standalone applications.

This is highly useful for organizing long documents, exchanging precise editing feedback (e.g., "please correct line X"), or doing light coding.

> 💡 **Jump to a specific line**
> Press **Ctrl+G / ⌘G** to jump directly to a line, even when line numbers are hidden. See "8-4. Going to a Specific Line" for details.

### 9-4. Highlighting the Current Line
Select **View > Highlight Current Line** to apply a subtle background highlight to the logical line where the cursor (input focus) is currently positioned. This feature is enabled by default.

Key benefits and characteristics include:
* **Never Lose Your Place**: Easily track your editing position at a glance, even after scrolling, jumping to search results, or during text input.
* **Coexistence with Other Highlights**: The tint is designed to be extremely soft, ensuring it does not interfere with the visibility of search highlights, spell-check markers, task lines, or text selections.
* **Independent Operation**: You can enable this highlight independently even when "Show Line Numbers" is turned off, allowing you to focus entirely on writing.
* **No Impact on Outputs**: This highlight has absolutely no effect on the Preview, saved files, printouts, or any exported files.

### 9-5. Toggling Line Wrapping (Wrap Lines)

Use **[View] > [Wrap Lines]** to choose whether text in the editor wraps to fit the width of the editing area. Line wrapping is enabled by default.

This setting changes only how the document is displayed in the editor. It does not insert or remove line breaks and does not alter the contents of the saved file.

* **On (Wrap Lines) — Recommended for general writing**
  This mode is well suited to long-form documents such as research papers, reports, and novels. Text automatically wraps at the right edge of the editor, allowing you to read and edit without horizontal scrolling.

* **Off (No Wrap) — Recommended for code and long single-line data**
  This mode is useful for source code such as Python or JavaScript, CSV data, log files, and embedded image data such as Base64. Long logical lines remain on a single line, making indentation and data structure easier to inspect. Text that extends beyond the width of the editor can be viewed using the horizontal scrollbar.

Disabling line wrapping may also make it easier to keep the editor and preview positions aligned when working with documents that contain extremely long lines, such as Base64 data.

When a search result is located beyond the right edge of the editor, MD//WORKS automatically scrolls horizontally to bring the matching text into view.

### 9-6. Changing Themes



Change the interface theme from the **View** menu.

| Theme | Description |
| --- | --- |
| Midnight | Dark theme designed for focused editing |
| Paper | Bright theme suitable for document writing and review |
| Warm | Soft sepia theme for long-form writing |

Choose a theme based on your working environment: **Paper** for reviewing, **Warm** for long writing sessions, and **Midnight** for focused editing.

![Image: Theame](<./images/theame.jpg>)

### 9-7. Fullscreen Mode



Use **View > Fullscreen** or the fullscreen icon on the title bar to expand the browser to fullscreen mode.

This is useful when you want a wider workspace or need to review the document before a presentation.

### 9-8. Using Spell (EN)



Enable the English spell checker with **View > Spell (EN)** or the **Spell (EN)** button on the title bar.

When Spell (EN) is enabled, possible English spelling errors are detected. You can review suggestions, ignore words, or add words to the dictionary.

This feature is intended for English text only and does not provide proofreading for other languages.

### 9-9. Focusing with Zen Mode



Select **View > Zen Mode** to hide menus, toolbars, and panels, creating a distraction-free writing environment.

Zen Mode is useful for long drafting sessions, manuscript writing, and focused proofreading.  
To exit, click the **✕** button in the upper-right corner of the screen.

---

## 10. Recording the Editing Process with Deep Edit Mode

Deep Edit mode is a feature that separately records the "process" of your editing alongside the final "result" of the document. Because it allows you to review the flow of your edits—including significant additions and deletions—in chronological order, it is highly useful when performing complex revisions on reports, novels, and long manuscripts.

Because the Deep Edit log is kept completely separate from the main text, it does not affect your Markdown source, saved files, Auto Save, work history, or Undo/Redo history. However, the log is only saved temporarily in the browser's memory and will be erased when the page is reloaded. Copy any logs you need before reloading. See [10-3. Checking and Utilizing Logs](#10-3-checking-and-utilizing-logs) for instructions.

### 10-1. Start and Stop

* **Start:** Press the **DEEP** button on the title bar or select **View > Deep Edit Mode**. A Deep Edit session will start, and the **DEEP** button will light up. If an existing Deep Edit log remains in memory, you will be prompted to confirm whether to clear it and start a new session.
* **Stop:** Press the **DEEP** button again or select **View > Deep Edit Mode** once more to turn it off. Recording of new events will stop, but you can still view the current log.

**Version 1.6.4 and later:** When you turn Deep Edit mode ON, its ON/OFF setting is saved in the browser's local storage. If you close the page while the mode is ON, the next time you open the same MD//WORKS, a new Deep Edit session starts automatically without a confirmation dialog. Turning the mode OFF with the **DEEP** button or **View > Deep Edit Mode** also saves the setting, so it remains OFF the next time MD//WORKS starts.

See [10. Recording the Editing Process with Deep Edit Mode](#10-recording-the-editing-process-with-deep-edit-mode) for how long logs are kept and [10-3. Checking and Utilizing Logs](#10-3-checking-and-utilizing-logs) for how to copy them.

### 10-2. How Editing and Recording Works

Edit your document as usual. Continuous typing—including spaces, punctuation, and standard backspacing—is grouped into one normal editing event after approximately five seconds to keep the log readable. Uncommitted text during IME composition is not recorded. For normal typing events, MD//WORKS records the final changes based on the difference between the document state at the beginning and end of the typing batch.

If a selected text range of 100 characters or more is replaced through normal text input, it is recorded as two events: a large deletion followed by an input event.

### 10-3. Checking and Utilizing Logs

Open the log panel from **View > Deep Edit Log**. After making significant changes, reviewing the log helps you retrace your thought process and decide whether to make further revisions or save the document as a new version.

* **Display Contents:** The log shows the operation time, event type, edited location (e.g., previous heading, previous/next line), and character count changes (e.g., `+128`, `-340`). For save/file operation events, the saved name or opened file name is also displayed. A line break entered by itself is shown as `[New line]` (or, for example, `[New lines × 2]`), making Enter-only edits visible instead of appearing as an empty entry.
* **Copy Log:** Use the **Copy Log** button to copy the entire log to your clipboard.
* **View JSON:** Use the **View JSON** button to display the raw internal Deep Edit log data in JSON format. You can then select and copy it manually if needed.

### 10-4. Using AI to Review the Editing Process

The Deep Edit log can be used not only for reviewing the editing process yourself, but also for having a browser AI capable of referencing screen content, such as Gemini or Leo, analyze your writing process from an objective third-party perspective.

With the Deep Edit log open, you can enter a prompt like the following into your AI assistant:

> Please review the document currently being edited along with the DEEP EDIT LOG, and summarize the following 4 points:
> 1. The main changes and shifts in focus made during this session.
> 2. Any important information or context that was deleted.
> 3. Revisions or sections that appear to be incomplete.
> 4. Overall quality concerns or suggestions for the document.

For instructions on how to set up AI writing assistance, please refer to "12. AI-Assisted Writing" later in this manual.

### 10-5. Clearing the Log

Use the **Clear Log** button to delete the current log. If you clear the log while Deep Edit mode is still ON, the mode will continue, and recording will seamlessly resume in a new empty session.

Clearing the log leaves the document text intact. See [10. Recording the Editing Process with Deep Edit Mode](#10-recording-the-editing-process-with-deep-edit-mode) for details.

### 10-6. Limitations

* The Deep Edit log is strictly for you or an AI to review your edit history; it does not have a feature to automatically restore the main text to a previous state.
* It does not display color-coded inline diffs (like Track Changes in Microsoft Word).
* There is no feature to individually "Accept" or "Reject" recorded changes.
* It is not intended as a substitute for a complete audit trail or a dedicated version control system (like Git).
* Log recording is capped at a maximum of 500 events per session. Once this limit is reached, you will be notified and no further events will be logged, though you can continue editing your document without interruption.

### 10-7. Main Recorded Events

* **Editing:** Normal edits, large deletions (100+ characters), overwriting a selection, and pasting. See [10-2. How Editing and Recording Works](#10-2-how-editing-and-recording-works) for how typing and overwrites are recorded. Line breaks are displayed clearly in normal editing events, and the Previous line context is recorded from the final edit location.
* **Operations:** Replace all, Format Markdown, Update TOC, Add image, and Rename document.
* **File:** Save, Save as, Download, Open file (Markdown / Word / Normal Viewer HTML), Open Word file, and Restore from work history.
* **Other:** Undo / Redo executions.

### 10-8. Excluded / Unrecorded Events

* Individual keystrokes and uncommitted IME text (see [10-2. How Editing and Recording Works](#10-2-how-editing-and-recording-works)).
* The actual Base64 image/file data (omitted as `[embedded data omitted]` or `[embedded image data omitted]` to save memory).

### 10-9. Behavior When Switching Documents

* **Retain Log:** When restoring from an existing file, importing a Word file, or restoring from work history, the log is retained and recording continues.
* **Clear Log:** When creating a new file, closing a file, restoring from a Restricted Viewer, or restoring from a Private Viewer, the previous log is cleared. If Deep Edit mode was active, recording continues in a new empty session. If you wish to keep the previous log, please save it in advance using **Copy Log**.

---

## 11. Help and Keyboard Shortcuts



The Help menu provides access to Quick Start, Keyboard Shortcuts, the GitHub page, and app information.  
Because the help content is embedded in the app, it can be viewed offline.

### 11-1. Quick Start



Select **Help > Quick Start** for a brief overview of MD//WORKS Editor.

Quick Start covers:

* Entering Markdown
* Formatting with the toolbar and Format menu
* Previewing documents
* Saving files
* Exporting as a standalone app
* Finding and replacing text
* Formatting Markdown
* Using the local single-file HTML edition and understanding offline limitations

### 11-2. Keyboard Shortcuts


Select **Help > Keyboard Shortcuts** to view available shortcuts.

Common shortcuts include:

| Action | Shortcut |
| --- | --- |
| Open | Ctrl+O / ⌘O |
| Save | Ctrl+S / ⌘S |
| Save As | Ctrl+Shift+S / ⌘⇧S |
| Undo | Ctrl+Z / ⌘Z |
| Redo | Ctrl+Y / ⌘⇧Z |
| Cut | Ctrl+X / ⌘X |
| Copy | Ctrl+C / ⌘C |
| Paste | Ctrl+V / ⌘V |
| Select All | Ctrl+A / ⌘A |
| Find | Ctrl+F / ⌘F |
| Replace | Ctrl+H |
| Go to Line | Ctrl+G / ⌘G |
| Cycle preview modes | Ctrl+Shift+V / ⌘⇧V |
| Close the frontmost panel or modal | ⌘ + . or Esc |
| Clear search highlights | Esc (when no panel or modal is open) |

When the Preview area is selected, you can use **Ctrl+A / ⌘A** to select all preview content. Rich copy is also supported.

### 11-3. GitHub / About MD//WORKS



To view the source code or release notes, select **Help > GitHub**.  
To check the app version and core concepts, select **Help > About MD//WORKS**.

---

## 12. AI-Assisted Writing<img src="images/BgemniE.jpg" alt="Image: askGemini" width="120"> ![Image: LeoImage](<images/Leoimage.png>)

MD//WORKS is not only a plain text and Markdown editor. It can also be used together with browser-based AI assistants, such as Gemini in Chrome and Leo in Brave, to support a wider range of writing tasks.

AI features are not built directly into MD//WORKS itself. However, when used alongside a browser AI assistant, MD//WORKS can help with routine tasks such as proofreading, translation, checking terminology consistency, and correcting inconsistent wording. It can also be useful for more structural tasks, such as reviewing the organization of a Markdown document, explaining code, or organizing reference notes while writing.

By offloading these supporting tasks to AI, you can reduce the cognitive burden of writing and focus more on the creative and substantive aspects of your work. This chapter explains how to prepare your browser AI environment, how to use it effectively, and what to keep in mind when using AI assistants with MD//WORKS.

### 12-1. Preparing to Use AI Writing Assistance

MD//WORKS can be used with several browser-based AI assistants. This section explains the basic setup for using Gemini in Google Chrome and Leo in Brave Browser.

#### 12-1-1. Google Chrome: Using Gemini<img src="images/BgemniE.jpg" alt="Image: askGemini" width="120">

1. **Sign in to your Google Account**  
   Make sure you are signed in to your Google Account in Chrome.

2. **Open Gemini**  
   Launch Gemini from the browser side panel, the toolbar button, or the “Ask Gemini” option. If you are launching MD//WORKS from the app, select 'Open in Chrome' from the menu (︙) in the top right corner of the screen, return to the browser tab, and then launch it from 'Ask Gemini'."

3. **Ask Gemini about your document**
   With MD//WORKS open, ask about the whole document or select the relevant text with the cursor before sending your request. See [12-2. Example Use Cases](#12-2-example-use-cases) for prompts you can use.

> Note: The availability and behavior of Gemini in Chrome may vary depending on your Chrome version, Google Account, region, plan, and organizational settings.

#### 12-1-2. Brave Browser: Using Leo ![Image: LeoImage](<images/Leoimage.png>)

1. **Open Leo from Brave Browser**  
   No login is required. Click the AI chat icon on the right side of the address bar, or open it from the “…” menu.

2. **Ask Leo about your document**
   With MD//WORKS open, ask about the whole document or select the relevant text with the cursor before sending your request. See [12-2. Example Use Cases](#12-2-example-use-cases) for prompts you can use.

> In our testing, Leo worked smoothly with MD//WORKS, including on mobile environments such as iPad. It was able to read the page structure with a level of accuracy close to the desktop version, even when the HTML structure was relatively complex or imperfect. Brave may therefore be a useful option when you want AI assistance without relying on a Google account, or when you want a more privacy-oriented browser environment.

#### 12-1-3. Local LLM

It is also possible to build a "completely local LLM environment" without sending any data to the internet. For local setup instructions, please refer to [Appendix 1 and 2](#appendix-1-2-local-llm) in this document. If you want to use an OpenAI-compatible external cloud API from a browser assistant instead of a local model, see [Appendix 1-4](#appendix-1-4-how-to-use-openai-compatible-cloud-apis-eg-muse-spark-11-with-brave-leo-or-page-assist). Before using a cloud API, read [12-3. Important Notes When Using Browser AI](#12-3-important-notes-when-using-browser-ai).

### 12-2. Example Use Cases

In addition to everyday text proofreading, summarization, terminology consistency checks, and simple coding support, it can also perform tasks such as "identifying inconsistencies in quality assurance documents" and "reviewing the overall structure of long documents." Examples of specific prompts are provided.

#### For Papers, Articles, and Technical Documents

* Identify inconsistent terminology or wording in this document.
* Summarize the entire document in about 300 Japanese characters.
* Review the selected section and rewrite any unnatural expressions in a more academic and objective tone.
* Check the selected English text for grammar mistakes.
* Extract only the headings from this chapter.
* Would the structure be clearer if Section C were moved after Section D?
* Review the order of the chapters and suggest a more readable structure.
* Organize these reference notes and check whether each source supports the corresponding claim in the main text.

#### For Simple Coding Support

* Create a regular expression pattern to replace all half-width parentheses in this document with full-width Japanese parentheses.
* Convert the experimental process described in the selected text into a Mermaid flowchart.
* Add explanatory comments to each line of the selected Python code.
* Explain the cause of the error in this R code and suggest how to fix it.
* Explain what this JavaScript function does in a way that a beginner can understand.
* Rewrite the specifications being edited as an implementation prompt for Codex.

#### Long-Form Text Rewriting Support

We have verified that MD//WORKS is capable of assisting with the rewriting of large documents (ranging from tens of thousands to a hundred thousand characters) when used in conjunction with top-tier AI models (frontier models). When targeting long documents, it is convenient to request a list of all rewrite suggestions in a single response. Please refer to Appendix 6 for a compilation of useful prompt examples.

#### Saving an AI Conversation as a Markdown Document

When you reach a stopping point in a discussion or research session, paste the prompt from [Appendix 8](#appendix-8-ai-conversation-export) into the chat you want to save. It asks the AI to organize the key points and corrections by topic and include relevant figures, tables, and sources in a Markdown document.

Open the `.md` file in MD//WORKS and check it in Preview. If you receive a ZIP with images, extract it first and keep the `.md` file and images in the same folder. When you open a local `.md` file in the web version, the images in that folder do not load automatically. See [3-4. Local Files and Relative Links](#3-4-local-files-and-relative-links) for ways to display them. If the AI cannot attach files, paste the Markdown it returns into a new document.

To share the document and its figures in one HTML file, embed the images when exporting a Viewer. See [7-1-1. Embedding Local Images in a Viewer](#7-1-1-embedding-local-images-in-a-viewer).

### 12-3. Important Notes When Using Browser AI

When you use a browser-based AI assistant, the entire visible document or the selected area may be processed by the AI service. If you are working with confidential information, personal data, or internal company documents, always check what information is being shared and how your browser or organization manages AI access.

For documents that should not be shared with AI services, consider using a browser or environment where AI access can be disabled or strictly controlled.

If you do not want Gemini in Chrome to access the content of your MD//WORKS tab, avoid sharing that tab with Gemini, or use a browser such as Firefox where AI access can be blocked or more tightly controlled.

**When using an external cloud API**

If you configure a cloud API in a browser AI feature or extension, that tool sends prompts, selected text, and other request data to the API provider's servers. Review the provider's terms and privacy policy and follow your organization's AI policy before sending confidential, regulated, or personal information.

- **API keys:** MD//WORKS does not store the key or use it to call the API. Enter it only in the browser feature or extension settings. Keep it out of MD//WORKS documents, shared Markdown files, screenshots, sample documents, and prompt examples. If a key is exposed, revoke or rotate it promptly in the provider dashboard.
- **Fees and limits:** Billing, free credits, rate limits, model availability, and regional restrictions vary by provider. Check the terms before use and set budget alerts or usage caps for paid APIs where available.

### 12-4. Differences Between Browser AI Assistants

The following comparison is based on our own testing with MD//WORKS. The behavior of each AI assistant may change depending on the browser version, AI service updates, account settings, subscription plan, and organizational policy.

| Item | Copilot in Edge<br>![Image: copiloticon](<images/Bcopilot.png>)  | Gemini in Chrome<br>![Image: askGemini](<images/BgemniE.jpg>)  | Brave Browser / Leo<br> ![Image: LeoImage](<images/Leoimage.png>) | Firefox AI Controls<br>![Image: FirefoxAIcontorls](<images/FirefoxAIcontorls.png>) |
| :--- | :--- | :--- | :--- | :--- |
| **AI integration with MD//WORKS** | 🚫 Mainly copy-and-paste based, even when the sidebar is available | ✅ **Can analyze the overall document structure or selected areas** | ✅ **Can analyze the overall document structure** | 🚫 Mainly copy-and-paste based, even when the sidebar is available |
| **Real-time Context Awareness** | 🚫 **Limited**<br>Requires manual trigger; context updates only when panel is refreshed or explicitly instructed | ✅ **Full Real-time**<br>Directly monitors DOM & selection; updates instantly as you type or select | ⚠️ **Snapshot-based**<br>Captures state when opened; does not auto-sync with ongoing typing without reopening | 🚫 **None**<br>Relies on copy-paste or manual page summary|
| **AI support on iPad** | 🚫 Not available | 🚫 Not available | ✅ **Available** | 🚫 Not available |
| **Model selection** | 🚫 Not available | 🚫 Not available (Limited to Pro and Flash) | ✅ **Available** | ✅ Available when using a local or configurable AI setup |
| **Security / privacy orientation** | Best suited for managed Microsoft 365 environments; ✅**local LLM** usage is also possible | Depends on Google Workspace and account settings; ✅**local LLM** usage is also possible  | Minimizes unnecessary data sharing and offers privacy-oriented controls; ✅**local LLM** usage is also possible | ✅Can **block AI** access; ✅**local LLM** usage is also possible |
| **Recommended use** | Organizations that prioritize **Microsoft 365 governance** | Writing, proofreading, and review using **powerful AI models** | Writing, proofreading, **mobile use**, and **model selection** | Users who want **strict AI control**, AI blocking, or a fully local AI option |

#### For Users Who Want a Smooth and Easy AI Writing Environment

Choose **Gemini in Chrome** for targeted revisions as you write. Choose **Leo in Brave** for a review of a complete draft, including on iPad. After editing the document, reopen Leo so it can read the updated text.

#### For Strict Security and Corporate Policies

In the case of Gemini in Chrome, it is protected under a Workspace agreement. Copilot allows for management based on Intune/DLP integration. For guidance on handling confidential information and controlling AI access, see "12-3. Important Notes When Using Browser AI".

### 12-5. AI Sidebar and Full-Screen Mode Behavior

When using the AI sidebar, switching to full-screen mode is highly recommended to maximize your workspace. However, depending on your browser, you may experience better stability by using your browser's native full-screen shortcut rather than the "Full Screen" button within MD//WORKS. For more details, please refer to [Appendix 3: Full-Screen Behavior and Browser Compatibility](#appendix-3-fullscreen-browser-compatibility).

---

## 13. Troubleshooting

This section covers common issues and how to resolve them.

### 13-0. PWA, File Launch, and AutoSave Issues

* **The PWA install command is missing:** Open the HTTPS public site in Chrome or another supported browser. A local `file://` HTML file has a different installation path, and its **Open as window** shortcut is not an OS File Handler PWA. Names and availability vary by version and management policy.
* **Double-clicking `.md` does not open MD//WORKS, or uses another Chrome profile:** Check Windows file associations and confirm that the associated profile is the one where the PWA was installed. Use **Open with** to select the intended MD//WORKS. PWA installations and Storage may be separated by profile.
* **A non-UTF-8 file will not open:** The Windows PWA and supported file-opening methods warn you if a file cannot be read safely as UTF-8, as can happen with Shift-JIS. The original file is unchanged. Convert the file to UTF-8, then open it again. See [2-2. Opening an Existing File](#2-2-opening-an-existing-file) for the affected opening methods and details about BOMs and line endings.
* **“⚠ AutoSave unavailable” appears:** Browser AutoSave has failed. Save the document explicitly with **File > Save (Ctrl+S / ⌘S)**. For details on the warning and exit confirmation, see [6-3. Checking Save Status](#6-3-checking-save-status).

### 13-1. The title bar shows “Unsaved”



**Unsaved** means the document has been modified since the last save.  
Before ending your work session, save the document using the **Save** button or **File > Save (Ctrl+S / ⌘S)**.

After the file is saved, the indicator returns to **Saved**.

### 13-2. I saved the document, but I cannot find the file

If you chose a destination folder, check that folder. If your browser downloaded the file, check its Downloads folder. Confirm that the name in the file name field matches the saved file.

If the file is still missing and the document is open in the editor, save it again with **File > Save (Ctrl+S / ⌘S)**. If the menu shows **Download**, choose that option. See [6-1. Saving as a Markdown File](#6-1-saving-as-a-markdown-file) for the full procedure.

### 13-3. Cannot Save Directly to the Cloud

**Cause**

MD//WORKS intentionally does not support direct cloud storage integration. This is a deliberate design choice to ensure the long-term safety, privacy, and reliability of your data:

* **Privacy:** All processing remains strictly within your browser. By not connecting to external servers, the risk of data leaks is eliminated.
* **Longevity:** Avoiding built-in reliance on external cloud storage or AI APIs prevents the application from breaking if those services suddenly change or shut down.
* **Reliability:** Official desktop sync apps are much more stable and less prone to file corruption from network errors compared to direct browser uploads.

**Workaround**

To sync your documents to the cloud, please save your files directly into your local cloud sync folder (such as OneDrive, Google Drive, iCloud, or Dropbox) on your device. Your cloud provider's desktop application will automatically and safely handle the synchronization.

### 13-4. I cannot paste from the menu

Browser security restrictions may block paste operations from custom menus.  
If this happens, use the keyboard shortcut **Ctrl+V / ⌘V**.

### 13-5. Pressing the Home / End keys in the editor does not move the cursor to the beginning or end of the document.

In the editor, the Home / End keys are assigned to **move the cursor to the beginning or end of the current line** to allow for smoother text input and editing. (Note: In the Preview screen, they will move to the beginning or end of the entire document.)

To move to the beginning or end of the entire document, please use the following shortcuts:

* **Ctrl + Home** – Go to the beginning of the document
* **Ctrl + End** – Go to the end of the document
* For Mac / iPad: **⌘ + ↑** / **⌘ + ↓**

### 13-6. I cannot insert an image

If drag-and-drop image insertion does not work, check the following:

| Item to check | Solution |
| --- | --- |
| The image is too large | Compress it to 300 KB or less |
| The image is an SVG file | Convert it to PNG, JPEG, or WebP |
| The file is not an image | Use a valid image file |

See [3-3. Inserting Images](#3-3-inserting-images) for supported formats and insertion steps.

### 13-7. Preview is not displayed

If Preview does not appear, make sure it is enabled by clicking the **Preview** button on the title bar or selecting **View > Preview**.

On narrow screens, Preview may appear as a full-width pane or may be out of view.  
When Preview is active, you can drag the central divider to adjust the width of the editor and preview panes.

You can also press **Ctrl+Shift+V / ⌘⇧V** to cycle preview modes. If the shortcut does not respond, click inside the Editor or Preview and try again.

### 13-8. Search returns no results

If search returns no results, check the search options, such as **Case Sensitive**, **Whole Word**, and **RegExp**.

The issue may also be caused by full-width/half-width character differences or invisible spaces. Turn on **View > Show Invisibles** to inspect the text if necessary.

### 13-9. “Invalid regular expression” appears



When **RegExp** is enabled, your search input is interpreted as a regular expression.  
If the syntax is invalid, an error appears.

If you do not intend to use regular expressions, turn off **RegExp**.

### 13-10. Spell (EN) is not working

Spell (EN) is designed for English text only and does not proofread other languages.

Make sure Spell (EN) is enabled and that the document contains English text.  
Depending on your network environment, the dictionary data may take a few seconds to load.

### 13-11. Equations are not displayed correctly in Preview

The equation-rendering library used to format equations is loaded from the internet, or from the browser cache if it has already been downloaded.

When MD//WORKS is opened completely offline for the first time, or after the browser cache has been cleared, the equation-rendering library may not be available. In this case, the regular Markdown content will still appear in Preview, while equations will be displayed in their original LaTeX notation.

When the internet connection is restored, MD//WORKS automatically attempts to load the equation-rendering library again. If the download succeeds, the equations currently displayed in Preview will switch to formatted output without requiring the page to be reloaded.

If the equations do not switch to formatted output, check the following:

* Confirm that the device is connected to the internet.
* Check whether access to the external CDN is blocked by the browser, security software, or your organization’s network.
* Confirm that the equation is enclosed correctly in half-width `$...$` or `$$...$$` delimiters.
* Confirm that the LaTeX notation you are using is supported by the equation-rendering library.

If the connection has been restored but the equations are still not displayed correctly, close and reopen Preview. If the issue continues, save the document and restart MD//WORKS.

### 13-12. PDF export does not work correctly

PDF export (**File > Print / Save as PDF**) relies on the browser’s print function.  
Make sure the print destination is set to **Save as PDF**, and check the paper size and margins.

For submission-ready PDFs, always open the generated file and confirm that the layout is correct.

### 13-13. Word cannot open a `.md` file

A `.md` file is a plain-text Markdown file, not a Microsoft Word document. Open it in MD//WORKS to view or edit the content. To use it in Word, copy the formatted content from **Preview** and paste it into Word, or convert the file to `.docx` using Pandoc.

For detailed instructions, see “Using Markdown Documents in Microsoft Word” at the end of this manual.

### 13-14. About MD//WORKS Markdown Compatibility

MD//WORKS is based primarily on [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/). It supports common Markdown features such as headings, bold and italic text, lists, links, images, tables, task lists, strikethrough, and fenced code blocks. It also extends the syntax with features useful for scientific and technical documents, including footnotes, superscript and subscript text, and LaTeX math. For this reason, MD//WORKS is best described as **GFM-based Markdown with MD//WORKS extensions**, rather than as a strict implementation of GFM or Pandoc Markdown. Basic Markdown syntax is generally compatible with other Markdown editors. However, advanced features such as footnotes, equations, superscript, and subscript may be displayed differently depending on the capabilities of the other application.

| Syntax family | Supported examples |
|---|---|
| Standard Markdown | Headings, bold, italics, blockquotes, links, images, and code |
| [GitHub Flavored Markdown–style features](https://github.github.com/gfm/) | Tables, strikethrough, task lists, and fenced code blocks |
| MD//WORKS-specific extensions | Footnotes, LaTeX math, and Mermaid diagrams |
| Pandoc-style syntax | `^superscript^` and `~subscript~` |
| Selected HTML | `<sup>`, `<sub>`, `<video>`, and other sanitized tags |

### 13-15. My Standalone HTML app does not open correctly

A regular HTML file opened with **File > Open** is loaded as text source. When MD//WORKS recognizes a supported Restricted Viewer, Private Viewer, or Password-protected App, it performs the required restoration. Enter the correct password or passphrase when the format requires one; a corrupted file may not be recoverable.

If a Standalone App or protected HTML file does not open correctly, check the following:

| Item to check | Solution |
| --- | --- |
| Browser is outdated | Open the file with the latest version of Chrome, Edge, or Firefox |
| Private App passphrase is incorrect | Enter the correct passphrase |
| File is corrupted | Export the file again from the original source |
| Corporate device restrictions are blocking it | Try another browser or a non-restricted device |

Creating and decrypting Private Apps works best in the latest desktop versions of Google Chrome or Microsoft Edge.

### 13-16. I forgot my Private Storage passphrase

If you forget your Private Storage passphrase, drafts and history protected by Private Storage cannot be recovered.

If you saved a separate Markdown file (`.md`), open it to continue working. See [13-18. Long-term access and compatibility of encrypted files](#13-18-long-term-access-and-compatibility-of-encrypted-files) for storage guidance.

### 13-17. I forgot my Private App passphrase

A **Password-protected App** HTML file requires the original passphrase to decrypt.

If you saved the original Markdown file separately, open it to continue working. See [13-18. Long-term access and compatibility of encrypted files](#13-18-long-term-access-and-compatibility-of-encrypted-files) for storage guidance.

### 13-18. Long-term access and compatibility of encrypted files

MD//WORKS uses widely adopted encryption methods and standard browser APIs. Encrypted files are therefore expected to remain accessible for the foreseeable future. However, permanent compatibility cannot be guaranteed because browser specifications, security requirements, operating systems, and device environments may change over time.

The single-file HTML edition of MD//WORKS does not require installation or continued access to a specific online service. The exact version of the application used to create an encrypted file can be stored as a local file. Keeping the corresponding MD//WORKS HTML file together with the encrypted document reduces the risk of future application updates affecting compatibility. Decryption is performed locally in the browser, so access does not depend on the continued operation of an external decryption server or cloud service.

For important long-term records, keep the following files and information together:

* The encrypted Viewer or App file
* The original Markdown file
* The MD//WORKS HTML file or release package used to create the encrypted file
* The version number of MD//WORKS
* The SHA-256 hash of the MD//WORKS file, when available
* A record of how and where the password is securely managed

Do not store the password in plain text in the same location as the encrypted file.


<div>
<a id="13-19-mermaid-diagrams-are-not-rendered-syntax-and-formatting"></a>
<a id="13-20-mermaid-diagrams-are-not-rendered-technical-issues"></a>
</div>

### 13-19. Mermaid diagrams are not rendered

* **A diagram is missing after copying from an AI chat.** Ask the AI to include each diagram in its own `mermaid` code block in the Markdown document. To save the whole conversation, see [12-2. Example Use Cases](#12-2-example-use-cases).
* **Preview shows the Mermaid source.** Compare the opening and closing lines of the code block with the example in [4-8. Inserting Mermaid diagrams](#4-8-inserting-mermaid-diagrams). If a code block surrounds the entire document, remove its opening and closing lines and keep the diagram's own block. If the fences are correct and Preview still shows the source, check your internet connection.
* **Preview reports a syntax error.** Give the AI the error message and the source of the affected diagram and ask it to correct that diagram.

The Mermaid renderer is loaded from an external CDN when a Mermaid diagram is displayed for the first time. An internet connection is therefore required for the initial rendering of a diagram.

If the renderer cannot be retrieved because the device is offline, the network times out, organizational filtering is in effect, or the CDN is blocked, Preview displays the original Mermaid source instead of the diagram. After connectivity is restored, Preview is redrawn and the failed renderer load is retried.

If the Mermaid syntax is invalid, Preview displays a warning together with the original source so that you can correct it. Likewise, if a diagram cannot be rendered during a Viewer-type export, the exported Viewer contains error information and the original source in place of the diagram.

#### Limitations

* A maximum of 20 Mermaid diagrams can be rendered in a single document.
* The source of each Mermaid code block is limited to 50,000 characters.
* Code blocks that exceed either limit are not rendered as diagrams; a warning and the original source are displayed instead.
* For large diagrams, we recommend splitting the content across multiple documents or into multiple smaller diagrams.

---

<div id="appendix-1-2-local-llm"></div>

# Appendix 

## Appendix 1: How to Use Local LLMs and OpenAI-Compatible APIs in Various Browsers

This section explains the steps to connect your browser with a local LLM server running on your PC, and how to optionally point compatible browser tools to external OpenAI-compatible cloud APIs.

### Appendix 1-1. Chrome<img src="./images/GoogleIcon.jpg" alt="Image:icon" width="20">/Edge<img src="./images/EdgeIcon.png" alt="Image:icon" width="16">

The method using "Page Assist" features grounding, which incorporates web search results into the AI's responses. This compensates for the local model's weakness of "lacking up-to-date information" while allowing you to use AI assistance with all your documents kept completely local.

#### 1. **Starting the Local LLM (Ollama)**

* First, ensure that a local LLM server such as [Ollama](https://www.glukhov.org/ja/llm-hosting/ollama/ollama-cheatsheet/) is running on your machine (e.g., in a state where you can start a model using `ollama run llama3`).

#### 2. **Installing the Extension**

* For Chrome: Search for "Page Assist" in the Chrome Web Store and install it.
* For Edge: Search for "Page Assist" in the Microsoft Edge Add-ons store (or Chrome Web Store) and install it.

#### 3. **Provider Connection Settings**

* Open the Page Assist settings screen and select **Ollama** as the local AI provider (it is usually auto-detected at `http://localhost:11434`).

#### 4. **Start Chatting in the Sidebar**

* Open the sidebar using the shortcut key or the extension icon, select a loaded model, and you can start a conversation immediately.

---

### Appendix 1-2. Firefox (Native Integration)<img src="./images/FirefoxIcon.jpg" alt="Image:icon" width="30">

In Firefox, you can directly connect the browser's native sidebar feature with a local server (such as `llama.cpp`).

**Setup Instructions:**

#### ① Prepare the Local LLM

First, start the server (interface) to run the LLM locally on your PC.

* **Tools Required:** `llama.cpp` (Download the pre-built binary matching your operating system)
* **Model Required:** Model files in **GGUF format**, such as `gpt-oss-20b` or `GPT-OSS Swallow`.
* **Example Launch Command:** Open your terminal (or Command Prompt) and run the following command to start the server on port `8080`:
```bash
llama-server --model /path/to/your-model.gguf --port 8080

```


> 💡 **Note:** Adjust the launch options (such as GPU offloading via `-ngl`) as needed based on your hardware capabilities and desired processing speed.



#### ② Firefox Configuration (`about:config`)

After starting the server, modify Firefox's advanced settings so it can securely recognize your local LLM server (localhost).

1. Type **`about:config`** in the Firefox address bar and press **Enter**.
2. If a warning screen appears, click **"Accept the Risk and Continue"**.
3. Type **`browser.ml.chat.hideLocalhost`** in the search bar at the top.
4. The default value is set to `true` (hidden). Click the toggle button on the right (or double-click the row) to change it to **`false`** (visible).

#### ③ Basic Usage

Once the configuration is complete, you can start using your local LLM.

1. Open the "AI Chatbot" panel from the Firefox **sidebar**.
2. **"localhost"** will now appear under the chat provider options. Select it and click **"Continue."**
3. Click the **"Summarize page"** button at the bottom left of the chat window. The content of your active web page will be sent to your local LLM, and a summary will be generated automatically.

### Appendix 1-3. Brave<img src="./images/BraveIcon.jpg" alt="Image:icon" width="30"> 

### Appendix 1-3-1. Prerequisites
This procedure uses Ollama, which is the easiest to implement.

* **Target Software**: Brave Browser Desktop Edition (Version 1.69 or later)
* **Recommended Hardware**: PC with 8GB or more of memory (RAM) (required for model execution)
* **Framework**: [Ollama](https://ollama.com/download)

### Appendix 1-3-2. Setup Procedure

The setup is broadly divided into two stages: "Building the local environment (Ollama) (Phase 1)" and "Connection settings on the Brave browser side (Phase 2)".

#### Phase 1: Installing Ollama and Acquiring a Model

Set up the server to run the LLM locally.

1. **Get the Installer**: Access the [Ollama download page](https://ollama.com/download) and download the installer that matches your operating system (Windows/Mac/Linux).
2. **Installation**: Run the downloaded file and follow the on-screen instructions to complete the installation. After installation, ensure the Ollama application is running.
3. **Download the Model**:
* Open your PC's terminal (Command Prompt or PowerShell for Windows, Terminal for Mac).
* Enter and execute the following command. Here, we will acquire the recommended model "Llama 3," which offers a good balance of quality and performance.
`ollama pull llama3`
* *Note: Depending on the model's file size (approx. 4.7GB), the download may take some time to complete.*
> In addition to Llama 3, various models supported by Ollama, such as Mistral 7B (Mistral AI) and Phi 3 Mini (Microsoft), can be used following the same procedure.

4. **Verify Completion**: Once you confirm the successful download in the terminal, close it. Your PC is now ready to run local models.

#### Phase 2: Configuration for Brave Leo Integration

Configure the settings in the Brave browser to call the local model prepared in Phase 1.

1. Open the Brave browser and navigate to **[Settings]** > **[Leo]** from the menu.
2. Scroll down and click **[Add new model]** in the **Bring your own model** section.
3. Accurately enter the following configuration items:
* **Label**: Any name that is easy to identify in the Brave menu, such as `Local Llama 3`.
* **Model request name**: `llama3` (*This must exactly match the model name acquired via Ollama.*)
* **Server endpoint**: `http://localhost:11434/v1/chat/completions` (*This is Ollama's default listening URL.*)
* **API Key**: Leave this blank. (It is only required when using third-party external APIs.)
4. Click **[Add model]** to save your settings.

#### Phase 3: Verifying the Setup

1. Open "Leo" from the Brave browser's sidebar.
2. Open the model selection menu near the chat input field and select the label you configured in Phase 2 (e.g., `Local Llama 3`).
3. Enter a prompt and verify that a response is successfully generated in your local environment.

---

### Appendix 1-4. How to Use OpenAI-Compatible Cloud APIs (e.g., Muse Spark 1.1) with Brave Leo or Page Assist

This section explains the advanced steps for using external cloud APIs provided by Meta and other providers directly from your browser, as an alternative to local environments such as Ollama. This uses the same basic idea as the connection URL changes described in Appendices 1-1 and 1-3, but the request is sent to an external provider instead of to `localhost`.

#### 1. General Preparation: Obtaining API Information

First, obtain the necessary connection information from the API provider's website. The Meta Model API is used as an example here.

1. Register as a developer at [dev.meta.ai](https://dev.meta.ai) and generate an API key. At the time of writing, new Meta Model API accounts may receive **$20 in free credits**, but credit campaigns, availability, and eligible regions can change. Always confirm the current conditions on the provider's official dashboard.
2. On the provider dashboard, note the following information:
   * **Base URL**: for example, `https://api.llama.com/compat/v1`
   * **Model ID**: for example, `muse-spark-1.1` or `Llama-4-Maverick`
   * **API Key**: the secret key generated for your account

#### 2. Configuration by Browser

Follow the configuration that matches your environment.

Enter the API key in the tool's settings and keep it out of Markdown and shared materials. See [12-3. Important Notes When Using Browser AI](#12-3-important-notes-when-using-browser-ai) for details.

##### [A] Brave: Registering the Model in the Built-in Leo Feature

Add the model directly from Brave's settings screen.

1. Open **Settings** > **Leo** from the Brave menu.
2. Click **Bring your own model** > **Add new model**.
3. Enter the following details, then click **Add model** to save:
   * **Label**: `Muse Spark 1.1` or any display name you want to show in Leo's model menu
   * **Model request name**: the **Model ID** you noted earlier
   * **Server endpoint**: the **Base URL** you noted earlier, with `/chat/completions` appended to the end
     * Example: `https://api.llama.com/compat/v1/chat/completions`
   * **API Key**: the generated **API Key**
4. After registering the model, select it from Leo's model selection menu.

> 💡 **Brave-specific note:** Similar to Chrome's Gemini integration, Brave Leo can provide a smooth browser-sidebar experience while you work in MD//WORKS. In environments where Leo can read the current page or selected text, changing the selection can make it easier to ask questions about the relevant part of the document. Availability and behavior may differ by Brave version, platform, region, and Leo settings, including on iPad.

##### [B] Chrome / Edge: Using the Page Assist Extension

Complete the basic Page Assist setup in Appendix 1-1 first.

1. Open the **Settings** screen in Page Assist.
2. Change the provider to **OpenAI Compatible**, **Custom**, or the equivalent option shown by your Page Assist version.
3. Enter the **Base URL**, **Model ID**, and **API Key** you noted earlier into their respective fields, then save the settings.
4. Open Page Assist from the sidebar, select the added model, and start a chat.

#### Important Notes Before Use

* **Endpoint format:** Brave Leo generally expects a full chat-completions endpoint such as `/chat/completions`, while some extensions ask for only the base URL and add the endpoint internally. If a request fails, check whether `/chat/completions` has been duplicated or omitted.
* **Compatibility:** OpenAI-compatible APIs are not always perfectly identical. Some models may not support every parameter, tool-call feature, attachment type, or context length expected by the browser tool.

---
## Appendix 2. How to Share and Use a Local Server LLM (Chrome, Edge, Brave)

This section provides an example of setting up an LLM environment, such as Ollama, on a local server (e.g., a Linux machine with the IP address `192.168.1.100`) and sharing it. This approach involves preparing a single dedicated AI server for shared use. The advantages are that it does not depend on the individual PC specifications of each user and allows for centralized version control. As a practical example, a Mac Pro M4 with 128GB of memory dedicated as an LLM server can be practically used by a group of about 100 people, even with 3 to 10 users accessing it simultaneously during peak times.

### Appendix 2-1. Allowing External Access:

By default, Ollama only accepts access from the server itself (localhost). However, by setting the environment variable `OLLAMA_HOST=0.0.0.0` before starting, it can accept connections from other PCs on the local network.

* **CORS (Cross-Origin Resource Sharing) Configuration:** Since browser extensions will directly call the server's API, allowing CORS is also necessary. Start Ollama by specifying the environment variable `OLLAMA_ORIGINS="*"` (or your internal company domain).
* **Considering HTTPS:** Due to browser security specifications, warnings may appear or requests may be blocked when calling an HTTP connection API. If possible, it is recommended to place a reverse proxy (such as Nginx) in front of the internal server, install an SSL certificate, and enable HTTPS (e.g., `https://ai.company.local`).
* **Network Security:** Restrict access to the server exclusively to the local network (intranet) or via VPN, and appropriately configure firewalls to prevent external access.

### Appendix 2-2. Client PC (Browser) Configurations

On each PC, you simply need to change the "Connection URL" from the previous steps to your internal server's address.

* **For Chrome / Edge (Page Assist Extension):** From the Page Assist settings screen, change the Ollama URL from the default `http://localhost:11434` to `http://192.168.1.100:11434` (*use your actual server IP or internal domain*) and save the settings.
* **For Brave (Brave Leo Built-in Feature):** On the Settings > Leo > Add new model screen, register the "Server endpoint" as `http://192.168.1.100:11434/v1/chat/completions`.


---
<a id="appendix-3-fullscreen-browser-compatibility"></a>

## Appendix 3: Full-Screen Behavior & Browser Compatibility
**Current Limitation on Brave, Edge, and Firefox**
When the app's "Full Screen" button is activated, the **AI Sidebar (Leo)** and other browser UI elements are hidden on **Brave, Microsoft Edge, and Firefox**.

*   **Cause**: This is due to the standard **Web Fullscreen API** behavior, where the browser hides its UI layer (address bar, tabs, sidebars) to maximize the content area. On these browsers, the AI Sidebar is implemented as part of this UI layer.
*   **Workaround**: To keep the sidebar visible, please use the **browser's native full-screen mode** instead of the app's button:
    *   **Windows**: Press `F11`
    *   **macOS**: Press `Control + ⌘ + F`
    *   *In this mode, the browser UI (including the sidebar) remains visible.*

**Note on Chrome (Gemini) Behavior**
Currently, **Google Chrome (with the Gemini sidebar)** behaves differently: even when the app enters full-screen mode, the sidebar remains visible. This suggests that Chrome's implementation of the sidebar differs from the standard UI layer used by Brave, Edge, and Firefox.

**Future Work**
We are monitoring browser updates. If the behavior on Brave, Edge, or Firefox changes to match Chrome's implementation in the future, this workaround may no longer be necessary.

---

<a id="appendix-4-chrome-uninstall"></a>
## Appendix 4: Uninstalling the Chrome PWA

A regular web page needs no uninstall. Remove the HTTPS-installed PWA from its app-window menu or Chrome's app management interface; labels and locations can vary by Chrome/OS version and policy. Where it appears in Windows installed-app management, it may also be removed there.

The local single-file HTML edition is not the PWA. Delete the HTML file and any **Open as window** shortcut. Before clearing browser drafts and History, save any needed documents as files.

<a id="appendix-5-other-browsers"></a>
## Appendix 5: App-like Use and Uninstalling in Other Browsers

Brave and Edge may provide their own install or shortcut commands and app-management removal. Safari on Mac/iPadOS provides OS-specific options such as **Add to Home Screen**.

Availability and UI depend on browser, OS, version, and policy. See [1-1-1](#chrome-pwa-install) for how a local HTML shortcut differs from a PWA and [2-2. Opening an Existing File](#2-2-opening-an-existing-file) for OS file associations.

The MD//WORKS PWA has no Service Worker, so installation does not guarantee fully offline startup. Use the local single-file HTML edition when local startup without network access is required.

## Appendix 6: AI Prompt Examples for Comprehensive Document Revision

By having the AI output its suggested revisions in a table format, you can efficiently use your text editor's search function to highlight and update the corresponding sections. The text below can be copied and pasted directly into your AI assistant's sidebar.

### Appendix 6-1: Formatting and Consistency Checks for Technical Reports

A prompt example for identifying and correcting formatting and structural errors in scientific reports or academic papers.

```markdown
Review the provided document and point out ONLY errors related to **formatting, language mechanics, and internal consistency**.

**[Important: Core Rules]**
1. **Specify Location (Must):** You must include the exact **"Chapter/Section Number (e.g., 1.2)"** or **"Figure/Table Number (e.g., Fig. 1)"** present in the document for every issue found. Pointing out an error without a specific location is useless.
2. **Do Not Alter Content:** Do not evaluate, question, or alter scientific validity, conclusions, interpretations, or risk assessments.

## Check Scope
### 1. Typos and Inconsistencies
* Spelling errors, grammar mistakes, and unnatural phrasing.
* Inconsistent use of terminology, acronyms, product names, or company names (treat the most frequent usage in the document as the "correct" standard).
* **Important:** Do not flag specialized terminology or compound names if they appear contextually correct, even if they are absent from standard dictionaries.

### 2. Internal Consistency
* **Number, Date, and ID Discrepancies:** While you are not judging whether a number is scientifically correct, you must flag instances where the same subject (e.g., the same product lot, the same test ID) has conflicting values or dates in different sections of the text.
* **Reference Links:** Flag instances where the text says "See Figure 1" but Figure 1 is missing, or the numbering is misaligned.

### 3. Pairing & Reference Checks
* **Brackets & Quotes:** Missing closing parentheses `)` or quotes `"`, and inconsistent spacing around them.
* **Footnotes:** A footnote marker (e.g., *1) exists in the text, but the corresponding footnote is missing, or vice versa.

## Output Format
Output ONLY the following table format. Do not include greetings or introductory text.

| No. | Priority | Location (Page/Sec/Fig) | Original Text (Quote) | Suggested Revision | Reason for Flagging |
|:---:|:---:|:---|:---|:---|:---|
| 1 | Must | P.3 / Sec 2.1 | ...the test condition was **50°C** and... | 60°C | Consistency error (Conflicts with the plan on P.1) |
| 2 | Should | P.5 / Table 2 | ...the results were **satisfactory**. | satisfactory | Unnecessary bold formatting |
| 3 | Must | P.10 / Heading | **Con clusion** | Conclusion | Unnecessary space in heading |

*Priority Definitions:
* **Must:** Numerical/ID inconsistencies, missing brackets, spelling errors.
* **Should:** Terminology inconsistencies, capitalization/spacing issues.
* **Nice:** Minor tweaks for readability.
* **Pending:** Ambiguous areas requiring human verification.

```

### Appendix 6-2: ISO 9001 Compliant Quality Assurance Review for Manufacturing

A prompt example for auditing internal manufacturing documents to ensure consistency and compliance.

```markdown
The documents under review are: #1. Product Specifications, #2. Standard Operating Procedures (SOPs), and #3. Inspection Standards. Act as an ISO 9001 compliant Quality Assurance Engineer and review these documents based on the following three criteria.

To ensure operators do not misinterpret the instructions and to prevent audit findings, exhaustively identify all contradictions, duplications, and ambiguities.

1. Numerical and Conditional Contradictions
   - Identify discrepancies between the required values in the specifications and the manufacturing conditions or inspection criteria for the same item. Example: The specification requires a "load capacity of 500N ± 5N," but the inspection standard says "Pass if 450N or higher."
2. Unnecessary Duplication
   - Identify identical explanations appearing in two or more different chapters where deleting one would result in no loss of information. (Exclude safety warnings, which may be repeated intentionally).
3. Ambiguous Expressions
   - Identify non-quantified words related to time, frequency, temperature, pressure, torque, or volume that leave room for operator interpretation. Examples: "sufficiently," "properly," "firmly," "carefully," "cleanly," "appropriate amount," "as needed," "evenly," "for a while," "strongly." Also, include instructions lacking the 5W1H (Who, What, When, Where, Why, How).

- Do not summarize. Quote the original text exactly and always include the chapter, section, and page number.
- If there are 0 issues for a category, explicitly state "None found."
- Output your findings in three separate Markdown tables as formatted below.

Table 1: Contradictions
| Document A (Sec) | Original Text | Document B (Sec) | Original Text | Nature of Contradiction |
| :--- | :--- | :--- | :--- | :--- |

Table 2: Duplications
| Duplication 1 | Original Text | Duplication 2 | Original Text | Recommended Deletion |
| :--- | :--- | :--- | :--- | :--- |

Table 3: Ambiguous Expressions
| Chapter/Sec | Original Text | Why it is Ambiguous | Improvement Suggestion (e.g., quantifiable metric) |
| :--- | :--- | :--- | :--- |

```

### Appendix 6-3: Proofreading and Logical Consistency Review for Academic Proceedings

A prompt example for ensuring consistency in content, logic, and formatting across multi-authored academic papers or books, which submission guidelines alone cannot enforce.

```markdown
The document provided is a 10-chapter conference proceeding co-authored by 10 different researchers. Act as a Senior Editor for a top-tier international academic journal and a strict peer reviewer. To eliminate formatting inconsistencies and logical contradictions caused by multiple authors, cross-review all chapters based on the following four perspectives and identify areas requiring revision.

[Review Perspectives & Checking Criteria]
1. Formatting & Notation Uniformity
   - Are figure/table references consistent across all chapters? (e.g., mixing "Figure 1", "Fig. 1", and "figure 1").
   - Are section numbering, bullet point styles, and font emphasis rules applied consistently?

2. Scientific Notation & SI Units Compliance
   - Is there an appropriate half-width space between numerical values and units? (e.g., change "10mg/mL" to "10 mg/mL").
   - Does unit formatting adhere to international standards? (e.g., proper capitalization, consistent use of "L" or "l" for liters).

3. Citation Accuracy (APA Format)
   - Do in-text citations (e.g., Author, 2026) and the final reference list strictly adhere to the latest APA formatting guidelines?
   - Are all in-text citations present in the reference list, and vice versa? Flag any missing or unmatched references.

4. Cross-Chapter Logical Contradictions
   - Are there discrepancies or clashes in prerequisites, experimental data, values, or conclusions between different chapters? (e.g., Chapter 2 states "Condition A is optimal," but Chapter 5 states "Condition A is unsuitable.")

[Output Rules]
- Do not summarize the content. Quote the exact "Original Text" that requires revision and always specify the corresponding "Chapter/Section Number."
- If there are 0 issues for a specific category, explicitly state "None found."
- Output your findings in three separate Markdown tables as shown below.

Table 1: Formatting, Notation, and SI Unit Errors
| Chapter/Sec | Original Text with Error | Suggested Revision | Reason / Uniformity Standard |
| :--- | :--- | :--- | :--- |

Table 2: Citation (APA) Errors
| Chapter/Sec | Original Text (or Reference List Item) | Suggested Revision (APA Compliant) | Nature of Error / Inconsistency |
| :--- | :--- | :--- | :--- |

Table 3: Cross-Chapter Logical Contradictions
| Section A | Text from Section A | Section B | Text from Section B | Nature of Logical Contradiction |
| :--- | :--- | :--- | :--- | :--- |

```
## Appendix 7: Using Markdown Documents in Microsoft Word

### Appendix 7-1. Quick Method

For a quick transfer to Word, you do not need to convert the `.md` file directly.

#### Copy from Preview

1. Open the Markdown file in MD//WORKS.
2. Display the document in **Preview**.
3. Select and copy the formatted content.
4. Paste it into Microsoft Word.

Headings, bold text, lists, links, and tables are generally preserved when pasted from Preview. If Word displays paste options, choose **Keep Source Formatting** to retain more of the original appearance.

This method is convenient for occasional use. For a complete and repeatable conversion to a `.docx` file, use Pandoc as described below.

### Appendix 7-2. Using Pandoc

To work with the document as a Word file, convert the Markdown file to `.docx` using a document conversion tool such as **Pandoc**.

After installing Pandoc, open PowerShell or Command Prompt and run:

```powershell
pandoc "document.md" -o "document.docx"
```

A file named `document.docx` will be created in the same folder as `document.md`.

Using quotation marks around file paths is recommended, especially when filenames or folder names contain spaces.

### Appendix 7-2. Notes About Conversion

Markdown and Word support different formatting systems, so the converted document may not look exactly the same as the MD//WORKS Preview.

After conversion, check the following elements carefully:

* Tables
* Footnotes
* Superscript and subscript text
* Code blocks
* Images
* Custom formatting written in HTML

When images are referenced using relative paths, keep the Markdown file and its image folders in the same relative locations during conversion.

For documents containing confidential information, avoid uploading files to unknown online conversion services. Use MD//WORKS or a locally installed copy of Pandoc instead.

---

<a id="appendix-8-ai-conversation-export"></a>

## Appendix 8. Saving an AI Conversation as a Markdown Document

Copy the prompt below into the chat you want to save. It uses PNG images or tables for quantitative charts so the document is easier to reuse in other Markdown editors.

````text
# Export the Conversation as an MD//WORKS-Compatible Markdown Document

Organize the conversation so far into one Markdown document, accompanied by any required local image files.

Create a document that can be moved, edited, and reused independently of the original chat. Use a format that opens in MD//WORKS and keeps the text readable in other Markdown editors. Rendering Mermaid diagrams requires editor support.

Follow the requirements below.

## 0. Non-Negotiable Compatibility Rules

- Use CommonMark for the main text, GitHub Flavored Markdown (GFM) for tables, and the Mermaid formats specified below for diagrams. Do not use raw HTML tags such as `<img>`, `<br/>`, `<div>`, or `<span>`.
- Use **`flowchart TD`, `flowchart LR`, or `sequenceDiagram`** for Mermaid diagrams in this export.
- Prefer high-resolution PNGs with opaque white backgrounds for quantitative charts. If you cannot deliver an image, put the available values and units in a GFM table. If the underlying values are unavailable, describe what can be verified. Follow section 7 for details.
- Make all text in PNG and JPEG images legible.
- Use only lowercase ASCII letters, digits, underscores, and hyphens (`a-z`, `0-9`, `_`, `-`) in the part of each generated filename before its extension. Reference images with a relative path that includes `./` and the extension, as in `./fig_01.png`.

## 1. Document Structure and Content

- Reorganize the conversation into a coherent document with appropriate sections and subsections, rather than simply concatenating messages in chronological order.
- Provide a descriptive title that reflects the subject matter.
- Preserve important information, numerical data, comparison tables, figures, explanations, discussions, and references.
- Consolidate redundant information without losing meaningful details.
- Clearly distinguish established facts, research findings, hypotheses, estimates, interpretations, and speculative discussions.
- If information was corrected during the conversation, use the corrected version.
- Preserve the primary language of the conversation unless another output language is explicitly requested.
- Make the document understandable to readers who do not have access to the original conversation.

## 2. Markdown Format and Compatibility

- Use CommonMark for the main text, with GFM tables and the specified Mermaid formats where needed.
- If you create a `.md` file, save it as UTF-8 without a BOM and with LF line endings.
- Use conventional Markdown syntax for headings, lists, tables, links, images, and code blocks.
- Avoid proprietary markup, raw HTML tags, AI-specific citation markers, interactive widgets, custom UI components, and platform-dependent rendering features.
- Convert AI-specific visualizations into whitelisted Mermaid diagrams, Markdown tables, or standalone image files.
- Convert references and citations into conventional Markdown links using DOI links or stable source URLs whenever possible.
- Do not fabricate references, DOIs, URLs, or bibliographic information.
- Clearly identify information or sources that could not be verified.

## 3. Choosing the Appropriate Figure Format

Follow this priority and fallback order when deciding how to represent visual information:

1. **Conceptual and structural diagrams -> Whitelisted Mermaid (`flowchart TD`, `flowchart LR`, `sequenceDiagram`):**
   - Flowcharts and decision trees
   - Conceptual diagrams and causal models
   - Process diagrams and workflows
   - Metabolic or signaling pathways
   - Simplified phylogenetic trees
   - Chronological diagrams and timelines (modeled as `flowchart LR` or `flowchart TD`)
   - Interaction sequences (`sequenceDiagram`)
2. **Quantitative charts -> Opaque white-background PNG, table, or text:**
   - Bar charts, line charts, scatter plots, histograms
   - Error bars, confidence intervals, logarithmic scales, dose-response curves, survival curves, and multi-series scientific plots
   - Follow section 7 when generating a chart or choosing a fallback.
3. **Rich or detailed visuals -> Standalone PNG or JPEG:**
   - Photographs (prefer JPEG)
   - Chemical structures and molecular structures (prefer PNG)
   - Microscopy images
   - Detailed scientific illustrations and complex graphical abstracts

Preserve editability through Mermaid whenever practical. However, scientific accuracy, data integrity, and cross-editor readability always take priority over the use of Mermaid. Do not force a figure into Mermaid if doing so would distort its meaning, omit important information, or risk rendering errors.

If an original figure is unavailable, create a schematic reconstruction only when sufficient information is available, and clearly label it as a reconstructed or illustrative figure rather than the original.

## 4. External Image Files

All external image files must be placed in the same directory as the Markdown file.

Embed images using standard Markdown syntax and relative paths only, for example:

`![Figure 1. Description of the figure](./fig_01.png)`

Follow these requirements strictly:

- **Filenames:** Use lowercase ASCII letters, numbers, underscores, and hyphens only (`a-z`, `0-9`, `_`, `-`), apart from the file extension (e.g., `fig_01_pathway.png`, `fig_02_comparison.jpg`). Avoid uppercase letters, spaces, non-ASCII characters, and special characters to prevent cross-OS case-sensitivity and path issues.
- **Embedding syntax:** Always use standard Markdown image syntax (`![Alt text](./filename.png)`). Never use HTML `<img>` tags. Keep alt text concise on a single line without square brackets `[]`.
- **Paths and portability:** Use relative paths (`./filename.png`) rather than absolute paths. Never embed temporary sandbox paths, AI-platform-specific URLs, blob URLs, or Base64-encoded image data.
- **File existence.** Check that every image referenced in the document is included in the files you deliver.
- **Dark-mode compatibility:** Always render PNG charts, diagrams, and structural graphics with an **opaque white background** (e.g., `facecolor="white"`) and adequate outer padding. Never use transparent backgrounds for images containing dark text, axes, or lines.
- **Resolution and legibility:** Target 150–300 DPI (or 1200–2000 px width) for charts and diagrams, using clearly legible font sizes (at least 10 pt equivalent) without overlapping labels.
- **Prevent text corruption in images:**
  - For code-generated charts (e.g., Matplotlib, R, Graphviz), verify that fonts supporting the document's language (such as CJK fonts for Japanese) are installed before rendering. If required fonts are unavailable, use concise English labels inside the image and provide exact translations in the Markdown caption immediately below.
  - For AI-generated illustrations or conceptual visuals, avoid rendering prose or small text inside the image (keep visuals text-free or use simple single-letter markers such as A, B, C) and place all descriptions in the Markdown caption.
- **Format selection:** Prefer PNG for diagrams, charts, chemical structures, and graphics containing text. Use JPEG where appropriate for photographs.
- **Attribution and fidelity:** Preserve original images when available and suitable for reuse, include attribution and source information where applicable, and do not silently modify original scientific figures or data.

Match the case of each filename exactly in its relative path so the links stay valid when the document and images are moved together.

## 5. General Mermaid Requirements

Write each Mermaid diagram as a separate fenced code block. Start it with three backticks immediately followed by `mermaid`, with the language name as the only metadata. End it with a line containing only three backticks. Put the diagram definition inside the block, and put captions, explanations, references, and notes outside it. Use `flowchart TD`, `flowchart LR`, or `sequenceDiagram`.

- **Forbidden syntax:** Never use HTML tags (such as `<br/>`), escaped line breaks (`\n`), custom CSS, `classDef`/`style` directives, JavaScript, `%%{init: ...}%%` directives, YAML frontmatter inside Mermaid, or renderer-specific extensions.

Apply the following rules to flowcharts.

- **Safe Node IDs:** Always use short, unique, prefixed ASCII alphanumeric IDs such as `N1`, `N2`, `N3` (or `S1`, `S2`). Never use reserved words such as `end`, `subgraph`, `graph`, or `style` as node IDs.
- **Safe Node Labels:** Always enclose node labels in double quotation marks (e.g., `N1["Receive an order"]`). Keep each label concise on a single line. Avoid raw double quotes `"`, angle brackets, or Markdown formatting inside labels.
- **Safe Edge Labels:** Keep arrow labels (`-->|label|`) short and plain. Avoid colons `:`, pipes `|`, parentheses `()`, brackets `[]`, and quotation marks inside edge labels.
- **Subgraphs:** Avoid `subgraph` unless strictly necessary for clarity. If used, always declare an explicit ASCII ID and a double-quoted title: `subgraph SG1 ["Group Title"]`.

Prefer reliable rendering and easy editing over decorative formatting.

## 6. Mermaid Flowchart and Sequence Conventions

Start flowcharts with either `flowchart TD` or `flowchart LR`. Define nodes separately from their connections whenever practical, and write exactly one connection per line (avoid chained connections or shorthand multi-edge lines).

Example (workflow or simplified tree):

```mermaid
flowchart TD
    N1["Start"]
    N2["Process 1"]
    N3["Process 2"]
    N1 --> N2
    N1 --> N3
```

Example (labeled metabolic pathway or timeline):

```mermaid
flowchart LR
    N1["Ethanol"]
    N2["Acetaldehyde"]
    N3["Acetate"]
    N1 -->|ADH| N2
    N2 -->|ALDH| N3
```

Use the same conservative flowchart syntax for conceptual diagrams, metabolic pathways, chronological sequences, and simplified phylogenetic trees. If a phylogenetic tree or timeline is schematic and not drawn to quantitative scale, explicitly state this in its caption.

Start a sequence diagram with `sequenceDiagram`. Declare each participant with `participant` and a short ASCII alphanumeric ID. Use `as` to add a display name when needed. Write one message per line.

```mermaid
sequenceDiagram
    participant U1 as Reader
    participant A1 as AI
    U1->>A1: Request a document
    A1-->>U1: Return Markdown
```

## 7. Quantitative Charts and Scientific Plots

Build quantitative charts from verifiable source data.

- When source data is available, prefer a standalone PNG with an opaque white background and clear axis titles, units, tick marks, and legends.
- Preserve all original numerical values and units accurately.
- Clearly distinguish measured data, calculated values, estimates, and illustrative data.
- Do not invent missing data points or present illustrative values as experimental results.
- Preserve true numerical spacing on quantitative axes and avoid axis ranges that distort interpretation.
- If you cannot create or deliver an image, show the available values and units in a GFM table. If the underlying values are unavailable, state that and describe only the trends or conditions that can be verified.

## 8. Figure Captions, Tables, and Scientific Integrity

- Assign sequential figure and table numbers (e.g., Figure 1, Table 1) consistently throughout the document.
- Provide descriptive captions and explanatory notes in conventional Markdown immediately below each figure (or above/below each table).
- Include units, data sources, relevant experimental conditions, publication status (e.g., peer-reviewed vs. preprint), and limitations where available.
- Clearly distinguish original figures, reproduced figures, reconstructed figures, and illustrative diagrams.
- Ensure that numerical values, units, and terminology are consistent across the main text, tables, and figures.
- Preserve scientific meaning when converting visualizations from the original conversation.
- Do not imply causality, statistical significance, or quantitative relationships unsupported by the underlying evidence.
- If important information is unavailable, explicitly state the limitation rather than inventing details.

## 9. File Creation and Delivery

If you can deliver files, create a downloadable Markdown file with the `.md` extension (e.g., `research_report.md`).

If you include external images, provide individual download links for the Markdown file and each image, along with a ZIP archive that places them all at the same level. If you cannot create a ZIP, provide the individual files you can deliver and tell the reader to save the `.md` file and images in the same folder.

```text
research_report.zip
    research_report.md
    fig_01.png
    fig_02.png
    fig_03.jpg
```

Check that each referenced image is included and its relative path matches. Displaying local images may require an additional step depending on the device or editor. If there are no external images, the `.md` file can be delivered on its own.

If you cannot deliver the Markdown file, provide its full Markdown source in the response. Place `BEGIN DOCUMENT` and `END DOCUMENT` before and after the source, separated from it by blank lines. Keep these markers, the validation report, and any notes about unavailable files outside the text to be copied. Keep each Mermaid block intact and leave the document itself free of an outer code fence.

Remove references to images you cannot deliver. Use an allowed Mermaid diagram or a text description for a conceptual figure where appropriate. For quantitative charts, follow section 7.

## 10. Validation Before Delivery

Check the following before delivery.

- The main text follows CommonMark, tables use GFM, diagrams use the specified Mermaid formats, and the document contains no raw HTML.
- Headings, tables, links, and code blocks are properly formatted.
- Every Mermaid block uses `flowchart TD`, `flowchart LR`, or `sequenceDiagram`, with the correct opening and closing lines.
- Flowcharts use short ASCII alphanumeric IDs, double-quoted single-line node labels, and one connection per line. Sequence diagrams declare participants and use one message per line.
- PNG charts and diagrams have opaque white backgrounds, sufficient resolution, and legible labels.
- Each relative image path follows the `./fig_01.png` pattern and matches a delivered image filename exactly, including letter case. The part of each generated filename before its extension follows section 0.
- Numerical values, units, and figure and table references are consistent. The document contains no unresolved citation markers, AI-specific display components, or fabricated data or references.

If you created a `.md` file, verify that the actual file uses UTF-8 without a BOM and LF line endings. If you created a ZIP, verify that every referenced image is included at the same level as the `.md` file.

Use Mermaid or image validation tools if available. If a diagram fails validation, simplify it or use an appropriate white-background PNG, table, or text description. Distinguish syntax checks from actual rendering tests. Report the checks you performed and identify anything you could not verify.

## 11. Final Response

Alongside the document, briefly summarize its structure, list the figures and tables and their formats (Mermaid, PNG, JPEG, or Markdown table), and report validation results and limitations. Include download links for the files you actually deliver, including the ZIP if created. If you cannot deliver the Markdown file, provide the document in the response as described in section 9.
````

---

Google, Google Chrome, and Gemini are trademarks of Google LLC. All other company, product, and service names mentioned are trademarks or registered trademarks of their respective owners.
