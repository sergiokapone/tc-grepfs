GrepFS 1.0 - search in file contents for Total Commander (file system plugin, 32 and 64 bit)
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
