This is the complete user manual. To learn the basics first, see the [Quick Start](https://github.com/HKJPN/markdown-editor/blob/main/docs/quick-start.md) guide.

# MD//WORKS Editor User Manual (iPad)

MD//WORKS Editor is a browser-based Markdown editor. Alongside the public web page, a local single-file HTML edition remains available and runs from one HTML file. It supports document creation, Markdown preview, file saving, exporting to HTML or PDF, saving as a standalone HTML file, and integration with browser-based AI tools. On iPad, setting the theme to "Midnight" makes handwriting input with Apple Pencil even more comfortable. Also, by utilizing the 'Files' app, file saving and sharing is as convenient as on a Mac or PC, and even safer due to the automatic backup history.
	
## Image Annotations Used in This Manual

This manual uses visual annotations to indicate important areas of the screen.  
Red frames indicate where to click or select, blue frames indicate information to check, and circled numbers indicate the order of operations.

## Shortcut Notation in This Manual

When a shortcut includes Shift, the Mac/iPad notation uses **⇧**.  
Example: **⌘⇧S**

Depending on your browser or iPadOS settings, some shortcuts may conflict with standard browser shortcuts. If a shortcut does not work as expected, use the menu bar instead.

---

## 1. Starting the App and Understanding the Screen Layout

### 1-1. Starting the App

No installation is required; you can launch the editor directly in your browser from the following site: 👉 [MD//WORKS Editor](https://hkjpn.github.io/markdown-editor/)
You can also start it by opening a locally saved HTML file in your browser. (However, launching from the website above is recommended to ensure you are using the latest features and fixes.)

After the file opens, you can begin typing Markdown in the editor area.  
If draft data from a previous session is available, you may be asked whether you want to restore it. Choose the restore option if you want to recover the previous draft.

> 💡 **iPad Tip:** Select **Add to Home Screen** from Safari's Share button (the square with an upward arrow). MD//WORKS specifies a dedicated iPad/iPhone Home Screen icon. You can then launch it from that icon. Because there is no Service Worker, adding it to the Home Screen does not guarantee fully offline startup.<br><img src="./images/icon2.png" alt="Image:icon" width="90">

### 1-2. Supported Environments

MD//WORKS Editor works comfortably in the following iPad environments:

* **Supported Devices (Guideline)**
  * iPad (6th generation or later)
  * iPad Air (3rd generation or later)
  * iPad Pro (1st generation or later)
  * iPad mini (5th generation or later)

* **Recommended Browsers**
  * Safari, Chrome, Brave, Firefox
  * *For security, please use an iPadOS with the latest security updates applied.*

* **Supported Accessories (Optional)**
  * External Keyboard (Magic Keyboard, etc.)
  * Apple Pencil (or compatible stylus)
  * Mouse or Trackpad
 
> 💡 **Editing multiple documents in browser tabs**
> In v1.6.3 and later, each MD//WORKS tab is handled as an independent Workspace. The Auto Save content and filename, as well as work history, are kept separately for each tab, helping prevent one document from overwriting another while several documents are edited in parallel. The browser tab shows the current filename, with a `●` prefix when the document has unsaved changes.
>
> In supported environments, using the browser's **Duplicate Tab** command also separates the copy into a new Workspace automatically. The duplicated tab inherits work history up to the point of duplication; subsequent history is recorded independently in each tab. Themes such as Midnight, Paper, and Warm remain useful for visually distinguishing browsers or different kinds of work.

### 1-3. Screen Layout

![Image: Overall screen layout with numbers ① to ⑥ indicating each area](<./images/overall-screen-layout.jpg>)

* **① Menu Bar**  
  Provides access to the File, Edit, View, Format, Help, and Latest Version Notification menus. Use it to create new files, save, export, switch views, and access help. The Format menu provides access to Markdown formatting commands such as headings, emphasis, lists, tasks, links, tables, and document formatting.

* **② Title Bar**  
This section displays the app name, file name, save status, and primary operation buttons. **On iPad, specifying a file name here allows you to save (share) the file under any desired name via the "Files" app**. You can quickly perform operations such as opening and saving files, toggling the Preview, entering full-screen mode, and using Spell (EN).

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

> 💡 **When using Safari:** Tap the "aA" button on the left side of the browser's URL bar to adjust settings, such as hiding the toolbar for a wider screen or adjusting the page zoom level between 85% and 100%.

---

## 2. Creating and Opening Files

![Image: File menu showing New, Open (⌘O), and Import Word (.docx)](<./images/FileNewOpenWord-en.jpg>)

### 2-1. Creating a New File

To create a new Markdown document, select **File > New** from the menu bar.

If you have unsaved work, save it before creating a new file.  
Depending on the current state of the document, you may also be prompted to save the current content to History before proceeding.

### 2-2. Opening an Existing File

To resume editing an existing Markdown file (`.md`, `.txt`, `.markdown`, etc.), follow these steps:

**① Action to open a file**
Open the file selection screen using either of the following methods:
* **From the menu bar:** Tap **File > Open** (Keyboard shortcut: `⌘O`)
* **From the title bar:** Tap the **Open** button

**② Select from the "Files" app**
The standard iPad "Files" app will open; select your target file from here.

You can also open `.html` and `.htm` files and edit them as text source. When a file is a supported MD//WORKS format—such as a Restricted Viewer, Private Viewer, or Password-protected App—MD//WORKS identifies the format and performs the required restoration. HTML examples embedded in a Markdown or text file are not treated as one of these special formats.

> 💡 **Using Cloud Storage:** Because it integrates with the "Files" app, you can directly open files saved not only on your local iPad storage but also in cloud storage services like **iCloud Drive** or **OneDrive**.


> 💡 **Opening an MD//WORKS PROVENANCE Report**
> 
> **Working Reports** and **Finalized Reports (`.html`)** created with [MD//WORKS PROVENANCE](https://github.com/HKJPN/MD-WORKS-PROVENANCE) can be opened directly in standard MD//WORKS. The document body is imported as Markdown, so a paper created in the academic workflow can continue as an ordinary Markdown document.
> 
> ```text
> MD//WORKS PROVENANCE
>    ↓
> Working / Finalized Report (.html)
>    ↓
> Open in MD//WORKS
>    ↓
> Continue as ordinary Markdown
> ```
> 
> **Note:** Standard MD//WORKS imports the Markdown document only. Writing Process records, verification data, signatures, and other PROVENANCE information are not imported.

### 2-3. Importing Word Files

You can import an existing Word document (`.docx`) and convert it to Markdown for editing.  
Select **File > Import Word (.docx)** from the menu bar, then choose the Word file you want to import.

The maximum file size is **10 MB**.

> **Note:** Word import is designed to convert document structure into Markdown. Detailed layout elements such as fonts, margins, complex charts, footnotes, and intricate tables may not be reproduced exactly. After importing, review the result in the Preview area.

> **Note:** Importing a Word file replaces the current draft. Before importing, choose **File > Share (⌘S)** and then **Save to Files** to save your work.

---

## 3. Entering Text

Type your content in the **Editor Area**, located in the center or on the left side of the screen.  
MD//WORKS Editor uses Markdown syntax for document creation.

> 💡 **Moving the cursor with the software keyboard:** Long-press the "Space" key on the iPad keyboard to turn the entire keyboard into a trackpad. You can then slide your finger to move the cursor quickly and accurately.
>
> 💡 **Use the floating keyboard for more space**: Pinch in on the keyboard with two fingers to make it float. You can move it anywhere, which is ideal for keeping the editor visible or swipe-typing while holding an Apple Pencil.

### 3-1. Basic Input Example

Here is a basic Markdown example. Paste it into the editor to see how it renders in the preview pane.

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

You can insert small local images by dragging and dropping them into the editor area. On iPad, it is highly convenient to use the Split View feature to open the "Photos" or "Files" app on one half of the screen, then long-press an image and drag-and-drop it directly into the editor area.

When inserted, the image is embedded as data within the Markdown document.

To protect local storage capacity, image insertion is subject to the following limits:

| Item | Details |
| --- | --- |
| Maximum size | 300 KB or less |
| Supported formats | PNG, JPEG, WebP, etc. |
| Unsupported formats | SVG |

For security reasons, SVG images are not supported. Convert SVG files to PNG, JPEG, or WebP before inserting them.

> For bulk image imports on iPad, we've provided a separate command-line tool called [images2md.py](https://github.com/HKJPN/images2md/tree/main). Use it alongside MD//WORKS to quickly add multiple photos at once for presentations or reports. However, to maintain stable performance, please ensure the total file size does not exceed 20MB when re-importing into MD//WORKS.

### 3-4. Local Files and Relative Links
	
Preview displays images, including images embedded as Base64. Where local relative paths are supported, you can play MP4 and WebM videos inline using a `<video>` tag. Use a relative path such as `videos/demo.mp4` with no `..` segments. To open an audio file or PDF, select its link in the document.

> **Note:** On mobile operating systems like iPadOS, local relative links do not function due to strict OS security restrictions. Embed images directly in the Markdown document.

#### 3-4-1. Opening the App from a Local Folder on a Desktop Computer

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

When you open a Markdown file from the Files app in the web version of MD//WORKS, the browser does not automatically load images or other media from the same folder. This is a standard behavior driven by web browser security specifications (same-origin policy) and is not a malfunction of the application.

To share the document and images in one HTML file, select the base folder for the images if a folder picker appears during Viewer export. See [7-1-1. Embedding Local Images in a Viewer](#7-1-1-embedding-local-images-in-a-viewer) for the steps.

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

```markdown
Example1：<code>code</code>
Example2: `code`

```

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

The Preview feature allows you to see exactly how the Markdown text entered in the editor will look when rendered. In addition to basic styling like headings and bold text, you can check elements that tend to have complex structures—such as tables, footnotes, superscript and subscript text, and equations. Verifying your document in Preview makes it easy to spot syntax errors or layout glitches.

### 5-1. Displaying the Preview

Each time you tap one of the following, the display cycles through three steps: "Split View (Editor & Preview)" → "Focused Preview" → "Editor Only".

- The **Preview** button on the title bar
- **View > Preview** in the menu bar

With an external keyboard, press **⌘⇧V** to cycle through the same three display modes.

> **Note:** Preview switching is inactive while you are using another input field, such as the search field, interacting with a dialog, or composing text with an input method. In the Editor, **⌘⇧V** switches preview modes instead of performing the usual “paste as plain text” action.

![Image: Split view and Focused Preview ](<./images/splitviewE.jpg>)

#### 5-1-1. Split View (Editor & Preview)

The Markdown editor is displayed on the left side of the screen, and the Preview is displayed on the right side.
As you edit the text on the left, the changes are reflected in the Preview in real time, allowing you to write while instantly checking the final output. This is especially useful when adjusting tables, footnotes, and images. You can adjust the width of the panes by dragging the splitter between the editor and the preview.

#### 5-1-2. Focused Preview

Focused Preview hides the menu bar, title bar, toolbar, status bar, Editor, Splitter, and other editing controls. This uses more of the available browser or Home Screen app window for a distraction-free document view.

To return to the Editor, tap **Return to Editor** in the upper-right corner. If you are using an external keyboard, you can also press `Esc`.

If the Outline is already open when you enter Focused Preview, it remains available: you can review the heading list, tap a heading to move to that location in the Preview, or close the Outline itself. If it is closed, Focused Preview does not open it automatically. When the Outline is open, the first press of `Esc` on an external keyboard closes it; press `Esc` again to leave Focused Preview and return to the Editor.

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

## 6. Saving (Sharing) Files

You can save your document as a standard Markdown file.

### 6-1. Saving as a Markdown File

1.  **Tap the Share button** <img src="./images/share-e.jpg" alt="share" width="60"> located in the title bar. Alternatively, you can go to **File > Share** in the menu bar, or press `⌘ + S` on your keyboard. <img src="images/SaveToFiles-e.jpg" width="120" align="right">
2.  In the menu that appears, tap **Save to Files**.
3.  Choose where you want to save your document, such as **On My iPad** or **iCloud Drive**, within the Files app.
4.  Tap **Save** in the top-right corner. Your document is now saved as a Markdown file (`.md`).

> **Note:**
> Make sure to tap the Share button <img src="./images/share-e.jpg" alt="share" width="60">**inside the editor's title bar**, NOT the browser's share button <img src="images/DoNotTapBrowserShareBottons.jpeg" width="20">at the top or bottom of the screen. You cannot save a Markdown file using the browser's share menu.

### 6-2. Renaming the File and Changing Folders (Save As)

Tap the file name field in the title bar to change the document name directly.
For example, you can change `untitled.md` to `meeting-note.md` or `manual-draft.md`. Afterwards, when you perform a save (share) operation, you can specify the destination folder in the iPad's "Files" app. This allows you to save it as a new file in any location, working similarly to "Save As" on a PC or Mac.

### 6-3. Checking Save Status

The title bar shows the current save status.

| Indicator | Meaning |
| --- | --- |
| Unsaved | The document contains unsaved changes |
| Saved | When you use Share, this means the app has successfully handed the document to the selected destination. |
![Image: Saved / Unsaved indicator highlighted](<./images/SaveUndUnsavedStatus.jpg>)

If you edit the document after saving, the status changes to **Unsaved**.

Always check this status before closing the app or ending your work session.

If AutoSave fails, the status bar shows **⚠ AutoSave unavailable** and a toast reports the failure. You can still save the document by choosing **File > Share (⌘S)** and then **Save to Files**. The file status (**Saved / Unsaved**) is separate from the warning, which clears when AutoSave succeeds again.

The browser may show an exit confirmation only while AutoSave is failing and changes remain unsaved to a file. Whether it appears depends on iPadOS, the browser, and how you exit. Save a file before leaving the app.

### 6-4. Understanding Local Draft Protection

MD//WORKS Editor protects browser-stored drafts and history with **Auto encrypted** so they are not saved locally in plain text.

For stronger protection or to remove stored data, use the following features:

* **Private Storage**: Adds passphrase-based protection to drafts and history stored in the current browser.
* **Clear Local Data**: Available under **Storage Security** in the File menu. This removes all protected drafts and history stored in the browser.

> **Important:** Auto encrypted and Private Storage protect drafts and history stored in the browser. To keep a Markdown file, follow [6-1. Saving as a Markdown File](#6-1-saving-as-a-markdown-file). On iPad, switching to another app or the Home Screen while editing can cause the browser to release memory and prevent Auto encrypted from restoring the draft. For AutoSave warnings, see [6-3. Checking Save Status](#6-3-checking-save-status).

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

When editing in multiple tabs, work history is managed independently for each tab's Workspace. After restarting MD//WORKS, saved history from all Workspaces is shown together for review and recovery. Once editing begins in a tab, only that tab's history is displayed. Saved history entries show the actual file name confirmed at the time of saving.

Running **Clear Local Data** also deletes History.

Keep a Markdown copy of important documents. See [6-1. Saving as a Markdown File](#6-1-saving-as-a-markdown-file).

### 6-7. Saving behavior depends on your OS and browser

MD//WORKS Editor is designed to work across various environments. The behavior for saving and **overwriting files** varies depending on your device and browser combination.

| OS / Platform | Safari | Firefox | Brave | Chrome / Edge |
| ------------- | ------ | ------- | ----- | ------------- |
| **iPadOS** | Cannot overwrite directly. Saved as a new file with a numbered suffix to **any folder** via the **Files app**. | Same as **Safari**. | Same as **Safari**. | Same as **Safari**. |

> 💡 On iPadOS, direct overwrite saving is unavailable regardless of which browser you use, due to OS-level security restrictions. Every browser saves a new numbered file in the same way.

> 💡 **iPad File Management Tip (Pseudo-Overwrite Save)**
> Due to iPad system constraints, "direct overwrite" is not possible. Instead, a new file with a numbered suffix (1, 2, etc.) is created each time you save. For PC-like file management, we recommend the following:
> 1. Create a **new folder in the "Files" app** with the exact same name as the file you intend to create.
> 2. Whenever you save (share) from the editor, always select that specific folder as your destination.
> 
> 
> By doing this, all your editing history naturally accumulates in chronological (numbered) order inside one folder. Not only is it easy to spot the latest version, but this functions as a powerful backup that allows you to revert to past versions at any time.

---

## 7. Exporting to HTML and PDF


In addition to saving as a standard Markdown file, MD//WORKS Editor allows you to export your documents in multiple formats depending on your needs.

### 7-1. Document Sharing and Protection via Flexible Export Features

MD//WORKS features the ability to export your documents as a single HTML file. This enables **secure document sharing**, collaborative writing, and **long-term archiving** in a format tailored to your purpose, without relying on the recipient's system environment.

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
3. If a folder picker appears on your device, select the base folder for the relative image links. For a link such as `![Figure](images/figure.png)`, select the folder that contains the `images` subfolder.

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

![Image: Print Menu](<./images/printE.jpg>)

- **Preview**  
  Prints the rendered HTML view of your Markdown while preserving its formatting.

- **Markdown Source**  
  Prints the Markdown syntax as plain text. Use this option when printing HTML source files or code.

- **Markdown Source ☑ Include Line Numbers**  
  Prints the Markdown source with logical line numbers. This is useful for line-by-line review and comments on academic papers, patent drafts, code, and other long-form documents.

> 💡 **Collaborative review with line numbers**
> A PDF of your Markdown source with line numbers makes it easy for reviewers to refer to specific passages, such as "Please revise line 128." In MD//WORKS, tap **Edit > Go to Line...** to jump directly to that line.
> Line numbers change when lines are added or deleted, so use the same version of the source document and the PDF.

> 💡 When exporting a PDF from the iPad's default browser, "Safari", browser specifications will cause a warning to appear asking for automatic printing permission, and the URL will be forcibly printed on the page. If you wish to create a plain PDF without headers and footers (URL text), please open this editor using a different browser app, such as Firefox or Brave, and perform the export.
>
> When printing or saving as PDF, use **File > Print / Save as PDF...** in MD//WORKS instead of the browser’s standard Ctrl+P shortcut. Ctrl+P prints the current browser screen directly, which may include the app UI or cause page breaks to differ from MD//WORKS’ optimized print output.
>
> If you open a `.html` / `.htm` file or HTML source code, Preview printing may interpret it as HTML and produce broken output. When printing HTML source or code, use **Markdown Source** or **Markdown Source ☑ Include Line Numbers** instead.



---

## 8. Search, Replace, and Final Touches
MD//WORKS Editor provides tools to search and replace text strings across your document, as well as tools for formatting Markdown and generating a table of contents. Find and Replace are available from the **Edit** menu, while Format Markdown and Insert / Update TOC are available from the **Format** menu. These features are highly useful when editing long drafts, meeting minutes, specifications, or research notes.

### 8-1. Finding Text

To search within the document, select **Edit > Find (⌘F)** from the menu bar.

1. Click **Edit** on the menu bar.
2. Select **Find**.
3. Enter the text you want to find.
4. Matching text is highlighted in the editor.
5. Use the **↑ / ↓** buttons to move between results.
6. **Close the Find/Replace panel:** Press `Esc` or use the × button in the upper-right corner. Only the panel closes; the search highlights remain.
7. **Clear search highlights:** With the panel closed, press `Esc` again to clear the highlights. The search text and options are retained, so reopening the panel resumes the search with the same settings. As you edit the document, the remaining highlights update to match the current content.

![Image: Find Menu](<./images/findE.jpg>)

### 8-2. Replacing Text

To replace text, select **Edit > Replace**. With an external keyboard, you can also press **Ctrl+H**.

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

Go to Line lets you move directly to a specific line in a long document without having to scroll through multiple screens.

1. Tap **Edit > Go to Line...**.
2. The current line number is already selected. Enter the line number you want to go to.
3. Tap **Go**. The cursor moves to the beginning of the specified line.

Tap **Cancel** to return without moving the cursor.

**Using an external keyboard**

Press **⌘G**, type the line number, and press **Return**. Press **Esc** to cancel.

For example, to jump to line 128, press **⌘G → 128 → Return**.

* **Logical line numbers**: The Markdown source starts at line 1. Each line break starts a new line, and blank lines count. Rotating your iPad or changing the width of the editor may change how text wraps, but the line numbers stay the same. Use source line numbers, not preview rows or PDF page numbers.
* **Line number visibility**: Go to Line works even when line numbers are hidden. See "9-3. Showing Line Numbers" for details.
* **Number input**: Both standard and full-width digits are accepted.
* **Using Go to Line with Find**: You can jump to a specific line while keeping the Find and Replace panel open without losing your search term or highlighted matches.

> 💡 **Reviewing documents across devices**
> If you create a PDF of your Markdown source with line numbers on your PC, you can use those numbers to locate the corresponding text on your iPad. Make sure the PDF and the Markdown document are from the same version.

> **Note**
> Go to Line is unavailable in Focused Preview. Return to the editor or split preview to use it. If the keyboard shortcut conflicts with your browser or iPadOS, use the Edit menu instead.

### 8-5. Formatting Markdown

Select **Format > Format Markdown** to remove trailing whitespace and reduce runs of blank lines throughout the document.
Running this before sharing or exporting helps keep the document clean. Formatting also affects code blocks. If spacing or blank lines matter in a code sample, check it after formatting.

### 8-6. Inserting a Table of Contents
Selecting **Format > Insert / Update TOC** automatically generates a clickable, linked table of contents based on the headings (`#` to `###` / H1 to H3) in your document.

![Image: TOC and Outlin](<./images/TOCandOutlineE.jpg>)

> 💡 **Tip: Choosing the Right Tool**
> For navigating your document while editing in MD//WORKS, we recommend using the **Outline View** on the right side of the screen.
> This "Insert Table of Contents" feature is designed for the **final polishing stage** of your document—such as right before handing a Markdown file over to someone else or exporting it to HTML/PDF.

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

Select **View > Outline** to display a list of headings in the document. In long documents, click a heading to jump directly to that section.

### 9-2. Showing Invisible Characters

Show Invisibles is enabled by default. You can turn it on or off via **View > Show Invisibles**, and your preference is saved.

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
> Tap **Edit > Go to Line...** or press **⌘G** on an external keyboard. See "8-4. Going to a Specific Line" for details.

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
| Midnight | Dark theme designed for focused editing/developers |
| Paper | Bright theme suitable for document writing and review |
| Warm | Soft sepia theme for long-form writing |

>💡 **Tip for Apple Pencil** : The dark "Midnight" theme works exceptionally well with the Scribble (handwriting input) feature. Since you can clearly see the exact moment the pen's stroke changes color on the screen, it is easy to grasp the timing of when your handwriting is converted into text, allowing you to write at a smooth and steady pace.

![Image: Theame](<./images/theame.jpg>)


### 9-7. Fullscreen Mode

Use **View > Fullscreen** or the fullscreen icon on the title bar to expand the browser to fullscreen mode.

> 💡 **iPadOS Fullscreen Specification**<br>
> Due to browser security restrictions on iPad (Safari, etc.), **fullscreen mode is automatically canceled if the software keyboard appears on the screen.**  We recommend tapping the "aA" button on the left side of the Safari browser's URL bar to hide the toolbar and maximize your screen space.
> 
> 

### 9-8. Using Spell (EN)

Enable the English spell checker with **View > Spell (EN)** or the **Spell (EN)** button on the title bar. This feature is intended for English text only and does not provide proofreading for Japanese or other languages.

### 9-9. Focusing with Zen Mode

Select **View > Zen Mode** to hide menus, toolbars, and panels, creating a distraction-free writing environment.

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

The Deep Edit log can be used not only for reviewing the editing process yourself, but also for having a browser AI capable of referencing screen content, such as Leo in Brave Browser on iPad, analyze your writing process from an objective third-party perspective.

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

The Help menu provides access to Quick Start, Keyboard Shortcuts, the GitHub page, and app information. Because the help content is embedded in the app, it can be viewed offline.

### 11-1. Quick Start

Select **Help > Quick Start** for a brief overview of MD//WORKS Editor.

Quick Start covers:

* Entering Markdown
* Formatting with the toolbar and Format menu
* Previewing documents
* Saving files
* Exporting as a standalone app

### 11-2. Keyboard Shortcuts

Select **Help > Keyboard Shortcuts** to view available shortcuts.

| Action | Shortcut |
| --- | --- |
| Open | ⌘O |
| Share | ⌘S or ⌘⇧S |
| Undo | ⌘Z |
| Redo | ⌘⇧Z |
| Cut | ⌘X |
| Copy | ⌘C |
| Paste | ⌘V |
| Select All | ⌘A |
| Find | ⌘F |
| Replace | Ctrl+H |
| Go to Line | ⌘G |
| Cycle preview modes | ⌘⇧V |
| Close the frontmost panel or modal | ⌘ + . or Esc |
| Clear search highlights | Esc (when no panel or modal is open) |

### 11-3. GitHub / About MD//WORKS

To view the source code or release notes, select **Help > GitHub**. To check the app version and core concepts, select **Help > About MD//WORKS**.

---

## 12. AI-Assisted Writing

MD//WORKS is not only a text and Markdown editor but can also be used alongside browser-based AI assistants to support your writing. While AI features are not built directly into the app, integrating tools like Leo in Brave Browser can drastically reduce the cognitive burden of routine proofreading, summarizing, and structure reviews.

### 12-1. Preparing to Use AI Writing Assistance

You can use various browser AI tools. For iPad users, we highly recommend using **Leo in Brave Browser**.

#### 12-1-1. Brave Browser: Using Leo

1. No login is required. Tap the AI chat icon in the "..." menu to open the Leo AI chat tab.
2. Leo will analyze the content you were editing in MD//WORKS. You can limit the scope of the AI's analysis simply by selecting the text with your cursor, without needing to copy and paste.

> **Feature:** You can use Leo without a Google account while maintaining privacy. It has been confirmed to perform on iPad and mobile environments with almost the same DOM parsing accuracy as the desktop versions, steadily reading text even through complex page structures.

### 12-2. Example Use Cases

For everyday proofreading, summarizing, terminology checks, and basic structural reviews, a lightweight model is often more practical than a high-end model. Switch to frontier models only when highly advanced analysis is required.

#### For Papers, Articles, and Technical Documents

* Review the entire document and list any inconsistent terminology or spelling variations that need fixing.
* Summarize the entire document in about 300 words.
* Review the specified section (e.g., `# Chapter 3`) for awkward phrasing and revise it into a more academic and objective tone.
* Check the specified section (e.g., `# Section 3-1`) for any English grammatical errors.
* Extract only the headings from the specified chapter.
* Regarding sections `# A` through `# D`, would it be clearer if `# C` came last?
* Review the order of the chapters and suggest a more readable structure.
* Organize my reference notes and verify if they align with the claims made in the main text.

#### For Simple Coding Support

* Create a regular expression pattern to batch-replace all half-width parentheses with full-width parentheses in this document.
* Convert the experimental process described in the specified section (e.g., `# Chapter 3`) into a Mermaid flowchart.
* Check the specified lines (e.g., `Lines 120-135`) or code block for any inconsistencies in the multilingual message `I18N`.
* Identify the cause and suggest a fix for the error that occurs when running the R code block at the specified lines (e.g., `# Line 3000`).
* Explain the processing logic of the specified JavaScript function so that even a beginner can understand it.
* Rewrite the specifications being edited as an implementation prompt for Codex.

#### Long-Form Text Rewriting Support

When reviewing long documents, ask Leo or another AI assistant to output suggested revisions as a table. This makes it easier to use MD//WORKS search and replace features to apply only the changes you approve. For very long documents, consider asking the AI to list issues chapter by chapter rather than rewriting the entire text at once.

For advanced prompt examples for technical reports, quality assurance documents, and academic proceedings, see [Appendix 6 in the general MD//WORKS manual](./manual.md#appendix-6-ai-prompt-examples-for-comprehensive-document-revision).

#### Saving an AI Conversation as a Markdown Document

When you reach a stopping point in a discussion or research session, paste the prompt from [Appendix 8 in the general MD//WORKS manual](https://github.com/HKJPN/markdown-editor/blob/main/docs/manual.md#appendix-8-ai-conversation-export) into the chat you want to save. It asks the AI to organize the key points and corrections by topic and include relevant figures, tables, and sources in a Markdown document.

If you receive a ZIP with images, tap it in the Files app to extract it. In MD//WORKS, choose **File > Open**, select the `.md` file, and check it in Preview.

To share the document and its figures in one HTML file, embed the images when exporting a Viewer. See [7-1-1. Embedding Local Images in a Viewer](#7-1-1-embedding-local-images-in-a-viewer).

To insert images directly into the Markdown document, see [3-3. Inserting Images](#3-3-inserting-images). Each image you insert must be 300 KB or less.

If the AI cannot attach files, paste the Markdown it returns into a new document.

### 12-3. Important Notes When Using Browser AI

When you use a browser-based AI assistant, the entire visible document or the selected area may be processed by the AI service. If you are working with confidential information or internal company documents, always check what information is being shared and how your browser manages AI access.

**When using an external cloud API**

If you configure a cloud API in a browser AI feature or extension, that tool sends prompts, selected text, and other request data to the API provider's servers. Review the provider's terms and privacy policy and follow your organization's AI policy before sending confidential, regulated, or personal information.

- **API keys:** Enter the key only in the browser feature or extension settings. Keep it out of MD//WORKS documents, shared Markdown files, screenshots, sample documents, and prompt examples. If a key is exposed, revoke or rotate it promptly in the provider dashboard.
- **Fees and limits:** Billing, free credits, rate limits, model availability, and regional restrictions vary by provider. Check the terms before use and set budget alerts or usage caps for paid APIs where available.

**Local or private endpoints**

If your organization or your own PC/Mac provides a local or private AI endpoint, you may be able to access it through compatible browser AI tools such as Brave Leo. iPad itself is usually not the place where a local LLM server is installed, so check your network, browser, and organization settings before sending confidential documents.

### 12-4. Differences Between Browser AI Assistants

The following comparison illustrates how different AI browsers interact with MD//WORKS across operating systems (Based on June 2026 data).

> 💡 The table below is a broader comparison, useful when you also use MD//WORKS on a PC. As the "AI support on iPad" row shows, **Brave (Leo) is currently the only option that works on iPad itself**. Copilot, Gemini, and Firefox AI controls are included here for reference regarding desktop use.

| Item | Copilot in Edge<br>![Image: copiloticon](<images/Bcopilot.png>)  | Gemini in Chrome<br>![Image: askGemini](<images/BgemniE.jpg>)  | Brave Browser / Leo<br> ![Image: LeoImage](<images/Leoimage.png>) | Firefox AI Controls<br>![Image: FirefoxAIcontorls](<images/FirefoxAIcontorls.png>) |
| :--- | :--- | :--- | :--- | :--- |
| **AI integration with MD//WORKS** | 🚫 Mainly copy-and-paste based, even when the sidebar is available | ✅ **Can analyze the overall document structure or selected areas** | ✅ **Can analyze the overall document structure** | 🚫 Mainly copy-and-paste based, even when the sidebar is available |
| **Real-time Context Awareness** | 🚫 **Limited**<br>Requires manual trigger; context updates only when panel is refreshed or explicitly instructed | ✅ **Full Real-time**<br>Directly monitors DOM & selection; updates instantly as you type or select | ⚠️ **Snapshot-based**<br>Captures state when opened; does not auto-sync with ongoing typing without reopening | 🚫 **None**<br>Relies on copy-paste or manual page summary|
| **AI support on iPad** | 🚫 Not available | 🚫 Not available | ✅ **Available** | 🚫 Not available |
| **Model selection** | 🚫 Not available | 🚫 Not available (Limited to Pro and Flash) | ✅ **Available** | ✅ Available when using a local or configurable AI setup |
| **Security / privacy orientation** | Best suited for managed Microsoft 365 environments; ✅**local LLM** usage is also possible | Depends on Google Workspace and account settings; ✅**local LLM** usage is also possible  | Minimizes unnecessary data sharing and offers privacy-oriented controls; ✅**local LLM** usage is also possible | ✅Can **block AI** access; ✅**local LLM** usage is also possible |
| **Recommended use** | Organizations that prioritize **Microsoft 365 governance** | Writing, proofreading, and review using **powerful AI models** | Writing, proofreading, **mobile use**, and **model selection** | Users who want **strict AI control**, AI blocking, or a fully local AI option |

#### For users looking for smooth mobile integration

On iPad, use **Leo in Brave Browser** to review a complete draft. Reopen Leo after editing so it can read the updated text.

---

## 13. Troubleshooting

This section covers common issues and how to resolve them.

### 13-0. The Home Screen icon does not update or shows a placeholder such as “M”

1. Delete the existing MD//WORKS Home Screen icon.
2. Reload the public MD//WORKS page in Safari.
3. Choose **Share > Add to Home Screen**.
4. Confirm that the new icon appears.

### 13-1. The title bar shows “Unsaved”

This means the document has been modified since the last save. Before ending your session, choose **File > Share (⌘S)** and then **Save to Files**.

Follow the same steps if you see **⚠ AutoSave unavailable**. For details on the warning and exit confirmation, see [6-3. Checking Save Status](#6-3-checking-save-status).

### 13-2. I saved the document, but I cannot find the file

Open the Files app and check the folder you selected in **Save to Files**. If you downloaded the file, check your browser’s Downloads folder.

If the file is still missing, choose **File > Share (⌘S)** and then **Save to Files**. Check the destination folder. See [6-1. Saving as a Markdown File](#6-1-saving-as-a-markdown-file) for the full procedure.

### 13-3. Cannot Save Directly to the Cloud

**Cause**

MD//WORKS intentionally does not support direct cloud integration. This is a deliberate design choice to ensure the long-term safety, privacy, and reliability of your data:

* **Privacy:** All processing remains strictly within your browser. By not connecting to external servers, the risk of data leaks is eliminated.
* **Longevity:** Avoiding reliance on external cloud APIs prevents the application from breaking if those services suddenly change or shut down.
* **File synchronization:** The cloud provider you select handles synchronization after you save.

**Workaround**

Choose **File > Share**, then **Save to Files**. Select a folder in iCloud Drive or another cloud provider listed in the Files app.

### 13-4. I cannot paste from the menu

Browser security restrictions may block paste operations from custom menus. Use the keyboard shortcut **⌘V**.

### 13-5. Pressing the Home / End keys does not move the cursor to the beginning or end of the document

In the editor, the Home / End keys move the cursor to the beginning or end of the current line. To move to the beginning or end of the entire document on iPad, use:

* **⌘ + ↑** – Go to the beginning of the document
* **⌘ + ↓** – Go to the end of the document

### 13-6. I cannot insert an image

If the image is too large, compress it to **300 KB or less**. If it is an SVG, convert it to PNG, JPEG, or WebP before inserting it.

### 13-7. Preview is not displayed

Ensure Preview is toggled on. If the screen is narrow, use the central divider to adjust pane widths.

With an external keyboard, you can also press **⌘⇧V** to cycle preview modes. If the shortcut does not respond, tap inside the Editor or Preview and try again.

### 13-8. Search returns no results

Check search options like "Case Sensitive" or "Whole Word". Ensure there are no invisible spaces causing mismatches by toggling **View > Show Invisibles**.

### 13-9. “Invalid regular expression” appears

If you do not intend to use regular expressions, turn off the **RegExp** search option.

### 13-10. Spell (EN) is not working

Ensure the document contains English text. This feature is intended for English spelling only.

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

Ensure your print destination is set to "Save as PDF". Always review the output file layout manually.

### 13-13. Word cannot open a `.md` file

A `.md` file is a plain-text Markdown file, not a Microsoft Word document. Open it in MD//WORKS to view or edit the content. To use it in Word, copy the formatted content from **Preview** and paste it into Word, or convert the file to `.docx` using Pandoc.

For detailed instructions, see “Using Markdown Documents in Microsoft Word” at the end of the general manual.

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

If a Standalone App or protected HTML file does not open correctly, update the browser and check whether device or organizational restrictions are blocking the file. If it still does not open with the correct credentials, export it again from the original source.

### 13-16. I forgot my Private Storage passphrase

Drafts and history protected by Private Storage cannot be recovered without the passphrase.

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

If the renderer cannot be retrieved because the iPad is offline, the network times out, organizational filtering is in effect, or the CDN is blocked, Preview displays the original Mermaid source instead of the diagram. After connectivity is restored, Preview is redrawn and the failed renderer load is retried.

If the Mermaid syntax is invalid, Preview displays a warning together with the original source so that you can correct it. Likewise, if a diagram cannot be rendered during a Viewer-type export, the exported Viewer contains error information and the original source in place of the diagram.

#### Limitations

* A maximum of 20 Mermaid diagrams can be rendered in a single document.
* The source of each Mermaid code block is limited to 50,000 characters.
* Code blocks that exceed either limit are not rendered as diagrams; a warning and the original source are displayed instead.
* For large diagrams, we recommend splitting the content across multiple documents or into multiple smaller diagrams.

### 13-21. The screen sometimes shifts out of place when I close the on-screen keyboard

On iPad, this can occasionally happen when using MD//WORKS from the Home Screen. If the screen does not return to normal after a moment, close and reopen the app. You can also try opening MD//WORKS directly in Safari.

---

*Google, Google Chrome, and Gemini are trademarks of Google LLC. All other company, product, and service names mentioned are trademarks or registered trademarks of their respective owners.*
