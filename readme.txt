GrepFS 1.6.1 - search in file contents for Total Commander (file system plugin, 32 and 64 bit)
Freeware. https://github.com/sergiokapone/tc-grepfs

WHAT IT DOES
  Runs ripgrep (included) and shows every found file as a row in the panel with the columns
  Matches, Line, Fragment and Folder.

  Enter, F3   open the file in the editor at the found line
  Alt+Enter   show the file in its real folder
  F5          copies the real file
  F4          edits a copy; Total Commander writes the changes back to the real file
  F8          removes the row from the results only; no file is ever deleted

  A plain text search finds a phrase even when a line ends in the middle of it, and takes
  the Cyrillic letters ie and io as one. In books, words hyphenated at the end of a line
  are found as whole words.

  The DjVu viewer plugin DjVuView 1.1 (github.com/sergiokapone/tc-djvuview) shows a found
  book in Quick View on the found page, with the searched text highlighted.

INSTALL
  Open this zip in Total Commander and confirm. The plugin appears in Network Neighborhood
  as "GrepFS" (keep this name).

SEARCH THE CURRENT FOLDER WITH A HOTKEY (64-bit TC)
  Add to usercmd.ini, then give em_GrepHere a hotkey, for example Ctrl+Alt+G:

  [em_GrepHere]
  cmd=%SystemRoot%\System32\rundll32.exe "%COMMANDER_PATH%\plugins\wfx\GrepFS\GrepFS.wfx64",GrepHere
  param=%P
  menu=Search in file contents here (GrepFS)

SEARCH IN THE SELECTED FILES AND FOLDERS (64-bit TC)
  [em_GrepSel]
  cmd=%SystemRoot%\System32\rundll32.exe "%COMMANDER_PATH%\plugins\wfx\GrepFS\GrepFS.wfx64",GrepSel
  param=%WL
  menu=Search in the selected (GrepFS)

  In a result list the row "Narrow down" searches another text among the found files only.

QUICK VIEW (Ctrl+Q) WITH ALL MATCHES
  Configuration - Options - Plugins - Lister plugins (WLX) - Add: choose GrepFS.wlx in the
  plugin folder and move it to the top of the list. It takes only files of a GrepFS result.

PDF AND DOCUMENTS
  The search window has a box for each: PDF, DjVu, "DOCX, ODT, EPUB". DjVu needs nothing.
  PDF needs pdftotext.exe (Xpdf command line tools: https://www.xpdfreader.com/download.html),
  DOCX, ODT and EPUB need pandoc.exe (https://github.com/jgm/pandoc/releases/latest). Put
  them into the plugin folder, or into PATH, or set their paths in the settings. While a
  program is missing, its box is grey and a link under it tells what to do.
  For PDF and DjVu the page is shown, and Enter opens the book on it: a PDF in SumatraPDF (or
  your "PDF viewer at a page"), a DjVu in the program associated with .djvu (WinDjView and
  SumatraPDF are given the page; or set "DjVu viewer at a page").

  The extracted text is kept in %LOCALAPPDATA%\GrepFS.cache, for 60 days. The settings can
  put it elsewhere ("." = in the plugin folder). The row "Clear the cache" in the plugin
  root shows how much there is and deletes it.

LISTS, SKIPPED FOLDERS, EXPORT
  "Find" and "Files" drop down earlier texts and ready masks (settings: "Mask sets").
  The folders node_modules, __pycache__, build and _archive are skipped while the box
  "Skip the folders" is checked (settings: "Folders to skip", or none).
  The row "Export the matches" saves the matches to .md (in books a short passage around each
  match with a link to the page, in text files the line with a link to it)
  or to .txt (file:line: text). A program of your own can open such a link at the page:
  rundll32.exe "<plugin folder>\GrepFS.wfx64",GrepOpen <link>   (non-ASCII as %XX, UTF-8)

EDITOR
  Empty setting = the first installed of Notepad++, VS Code, VSCodium, Sublime Text.
  Otherwise set "Editor at a line" with %f (file), %l (line), %c (column).

REQUIREMENTS
  The included rg.exe is 64-bit and needs Windows 10 or later. On other systems set
  "Path to rg.exe" in the settings.

LICENSE
  GrepFS: freeware, see LICENSE.txt.
  rg.exe is ripgrep by Andrew Gallant, https://github.com/BurntSushi/ripgrep, under the
  MIT license (ripgrep-LICENSE-MIT.txt) or the Unlicense (ripgrep-UNLICENSE.txt).
