# GrepFS - search in file contents, with the results as files in a panel

A file system plugin (WFX) for Total Commander, 32 and 64 bit, freeware. It runs [ripgrep](https://github.com/BurntSushi/ripgrep) (included) and shows what it found as a folder.

**Download:** [GrepFS 1.6.1](https://github.com/sergiokapone/tc-grepfs/releases/latest)

![The search window](screenshots/search.png)

![Quick View of a found file: every match](screenshots/quickview.png)

## What it does

- Each found file is a row in the panel with the columns **Matches**, **Line**, **Fragment** (the text around the first match) and **Folder**.
- **Enter** or **F3** opens the file in your editor **at the found line**. **Alt+Enter** shows the file in its real folder.
- **F5** copies the real file. **F4** edits a copy, and Total Commander writes the changes back to the real file. **F8** only removes the row from the results; the file is never deleted, and moving is refused.
- Regular expressions, match case, whole words, hidden files, `.gitignore`, file masks (`*.c;*.h`, `!*.log`).
- **Ctrl+Q** on a result shows every match with a few lines around it, highlighted (needs the Lister part, see below).
- **PDF, DjVu, DOCX, ODT, EPUB** (optional, see below); for PDF and DjVu the page of the first match.
- A **phrase** is found even when a line ends in the middle of it; **е** and **ё** count as one letter (plain text search, not in regular expressions).
- In books, **words hyphenated** at the end of a line are found as whole words.
- While a search runs, its window **lists the files found so far**.
- With the viewer plugin [DjVuView](https://github.com/sergiokapone/tc-djvuview) 1.1, a found DjVu book opens in Quick View / Lister **on the found page**, the text highlighted.
- Search only in the **selected** files and folders, or **narrow down** the found files by another text.
- Drop-down lists of earlier search texts and ready file masks.
- Skips `node_modules`, `__pycache__`, `build` and `_archive` folders: a visible check box in the search window; the list is a setting.
- **Export the matches** of a result. Markdown: a heading per file; in a book each match as a short passage (with the end of the line before and the start of the line after) and a **link to its page** (PDF, DjVu); in a text file the matching line with a link to it; the found text in bold, also for a regular expression. After saving, the file can be opened at once. Text: `file:line: text`.
- UTF-8 and UTF-16, plus a second pass in a national code page (windows-1251 by default) for non-ASCII text.
- The last searches stay as folders in the plugin root; each can be repeated or changed.
- A settings window; dark and light theme; English, Russian and Ukrainian.

## Install

1. Open `GrepFS-1.6.1.zip` in Total Commander and confirm the installation.
2. The plugin appears in Network Neighborhood as `GrepFS`. Keep this name: F3 and the button below rely on it.

## Search the current folder with a hotkey (recommended)

Add a user command (*Configuration - Options - Misc - Redefine hotkeys*, or `usercmd.ini`):

```ini
[em_GrepHere]
cmd=%SystemRoot%\System32\rundll32.exe "%COMMANDER_PATH%\plugins\wfx\GrepFS\GrepFS.wfx64",GrepHere
param=%P
menu=Search in file contents here (GrepFS)
```

Then give `em_GrepHere` a hotkey, for example **Ctrl+Alt+G**. Keep the plugin path in `cmd=`: Total Commander reads `%` in `param=` as its own placeholders. Adjust the path if you installed the plugin elsewhere. This command needs 64-bit Total Commander.

## Search in the selected files and folders

A second user command, for example on **Ctrl+Alt+Shift+G** (64-bit Total Commander):

```ini
[em_GrepSel]
cmd=%SystemRoot%\System32\rundll32.exe "%COMMANDER_PATH%\plugins\wfx\GrepFS\GrepFS.wfx64",GrepSel
param=%WL
menu=Search in the selected (GrepFS)
```

## Quick View with all matches

The zip also holds `GrepFS.wlx` / `GrepFS.wlx64`. Add it in *Configuration - Options - Plugins - Lister plugins (WLX)* and move it to the **top** of the list. It takes only files of a GrepFS result list; all other files go to your usual viewers. A found DjVu book is left to [DjVuView](https://github.com/sergiokapone/tc-djvuview), if you have it.

## PDF and documents

The search window has a box for each kind of document:

| Box | Needs |
|---|---|
| **DjVu** | nothing: the plugin reads the text layer itself |
| **PDF** | `pdftotext.exe` from the [Xpdf command line tools](https://www.xpdfreader.com/download.html) (or Poppler) |
| **DOCX, ODT, EPUB** | `pandoc.exe` from [Pandoc](https://github.com/jgm/pandoc/releases/latest) |

Neither program is included. Put `pdftotext.exe` / `pandoc.exe` into the plugin folder, or have them in `PATH`, or set their paths in the settings. While a program is missing, its box is grey and a link under it tells where to get it. A scan without a text layer has nothing to search in. The converted text is cached in `%LOCALAPPDATA%\GrepFS.cache` (removed after 60 days), so only the first search is slow. The folder is a setting: `.` keeps the cache in the plugin folder. For a PDF or DjVu the *Fragment* column starts with the page number, and Enter opens it on that page: a PDF in [SumatraPDF](https://www.sumatrapdfreader.org/) (if found in `PATH`) or your *PDF viewer at a page*; a DjVu in the program Windows opens `.djvu` with (WinDjView and SumatraPDF are given the page) or your *DjVu viewer at a page*.

## The editor

If nothing is set, GrepFS uses the first installed of Notepad++, VS Code, VSCodium or Sublime Text. Without them the Windows "edit" action opens the file, not at the line. Any other editor: set *Editor at a line* in the settings, with `%f` (file), `%l` (line) and `%c` (column), for example:

```
"C:\Tools\Code\Code.exe" -g "%f:%l:%c"
```

## Notes and limits

- **F3:** TC's external viewer gets no line number, so inside a GrepFS result list the plugin takes F3 itself and opens the editor. Switch this off in the settings (`F3Hook=0`) if you prefer the normal viewer.
- The included `rg.exe` is 64-bit and needs Windows 10 or later. On other systems set *Path to rg.exe*.
- A result is a snapshot: use *Repeat the search* after files changed.
- At most 5000 files per search by default.
- Settings and the remembered searches (with the searched words and folders) are stored in the plugin folder.

## Links in the exported Markdown

A link looks like `file:///C:/Books/book.pdf#page=12` or `file:///C:/code/a.py#L12`. What a click does depends on the program that shows the Markdown; many open the file and ignore the page. A program of your own can pass such a link to GrepFS, which opens the page (or the line in your editor):

```
rundll32.exe "<plugin folder>\GrepFS.wfx64",GrepOpen <link>
```

Characters outside ASCII are written as `%XX` (UTF-8) on that command line.

## Version history

### 1.6.1 (2026-12-15)

- Smooth (anti-aliased) buttons, check boxes and the turning dots of the search window, the same in all dark and light windows.
- Messages and questions of the plugin use the Total Commander theme (dark in a dark Total Commander) instead of the light system box.

### 1.6 (2026-12-14)

- **Fixed:** F4 on a found file edited a temporary copy, and the changes were lost. Now Total Commander writes them back to the real file.
- **Fixed:** a PDF opens on the found page also when SumatraPDF is already running with another book, or "reuse instance" is off.
- Markdown export: in a book each match is a short passage (with the end of the line before and the start of the line after) and a link to its page; the found text is in bold, also for a regular expression; a long line is cut around the match.
- After the export, the file can be opened at once.
- F3 on the row "Export the matches" describes the new format.
- Right click > Properties on the plugin folder opens the settings window.

### 1.5 (2026-12-08)

- **Fixed:** Ctrl+Q / Lister on a result did not show the matches in Total Commander (since 1.1).
- **Fixed:** Enter opened a PDF on page 1 when SumatraPDF was closed and had never shown that book.
- Markdown export is easier to read: the file name once, the found text in bold, page or line numbers as links.
- The export no longer shows the search window with its file list; a long export has a small window of its own.
- The search window lists the files as they are found.
- [DjVuView](https://github.com/sergiokapone/tc-djvuview) 1.1 gets the found page and text from GrepFS and shows them.

### 1.4 (2026-12-08)

- PDF, DjVu and documents: words hyphenated at a line end are found.
- A phrase broken over a line end is found, in books and in text files.
- е and ё are the same letter in a plain text search.
- Documents on paths longer than 259 characters are read.
- Turning dots in the progress window while a search runs.
- The text of the books is extracted again once (the first search is slow); *Clear the cache* removes the old one at once.

### 1.3 (2026-12-07)

- Separate boxes for PDF, DjVu and DOCX/ODT/EPUB.
- A box without its program is grey, with a link that tells what to download and where to put it.
- `pdftotext.exe` and `pandoc.exe` are also found in the plugin folder.
- DjVu opens in the program associated with `.djvu`, WinDjView at the found page.
- Fixed: files with very long names lost their extension and icon in the results.
- Fixed: the text cache of the plugin is not searched.
- The text cache of books moved from the plugin folder to `%LOCALAPPDATA%\GrepFS.cache` (a portable TC does not carry it around); a setting chooses another place.
- A row **Clear the cache** in the plugin root: shows how much extracted text there is and deletes it.

### 1.2 (2026-12-07)

- Search in DjVu (text layer), no extra programs needed.
- Fixed: Stop now ends a search in documents at once.
- `gfpre.exe` started by hand tells what it is.

### 1.1 (2026-12-07)

- Quick View (Ctrl+Q) with every match and its context.
- Search in PDF, DOCX, ODT, EPUB.
- Search in the selected files and folders; *Narrow down* among the found files.
- Lists of earlier texts and ready masks; skipped folders; export of the matches.

### 1.0 (2026-12-07)

First release.

## License

Freeware, see [LICENSE](LICENSE). ripgrep by Andrew Gallant is included under the MIT license or the Unlicense.
