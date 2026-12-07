GrepFS 1.2 - search in file contents for Total Commander (file system plugin, 32 and 64 bit)
Freeware. https://github.com/sergiokapone/tc-grepfs

WHAT IT DOES
  Runs ripgrep (included) and shows every found file as a row in the panel with the columns
  Matches, Line, Fragment and Folder.

  Enter, F3   open the file in the editor at the found line
  Alt+Enter   show the file in its real folder
  F4, F5      work on the real file
  F8          removes the row from the results only; no file is ever deleted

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
  Tick "In PDF, DjVu, documents". DjVu needs nothing else. PDF needs pdftotext.exe (Poppler
  or Xpdf), DOCX, ODT and EPUB need pandoc.exe: from PATH or set in the settings.
  For PDF and DjVu the page is shown, and Enter opens SumatraPDF (or your "PDF viewer at a
  page") on it.

LISTS, SKIPPED FOLDERS, EXPORT
  "Find" and "Files" drop down earlier texts and ready masks (settings: "Mask sets").
  The folders node_modules, __pycache__, build and _archive are skipped while the box
  "Skip the folders" is checked (settings: "Folders to skip", or none).
  The row "Export the matches" saves every match as file:line: text to .md or .txt.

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
