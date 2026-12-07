# GrepFS - search in file contents, with the results as files in a panel

A file system plugin (WFX) for Total Commander, 32 and 64 bit, freeware. It runs [ripgrep](https://github.com/BurntSushi/ripgrep) (included) and shows what it found as a folder.

**Download:** [GrepFS 1.0](https://github.com/sergiokapone/tc-grepfs/releases/latest)

![The search window](screenshots/search.png)

## What it does

- Each found file is a row in the panel with the columns **Matches**, **Line**, **Fragment** (the text around the first match) and **Folder**.
- **Enter** or **F3** opens the file in your editor **at the found line**. **Alt+Enter** shows the file in its real folder.
- **F4** and **F5** work on the real file. **F8** only removes the row from the results; the file is never deleted, and moving is refused.
- Regular expressions, match case, whole words, hidden files, `.gitignore`, file masks (`*.c;*.h`, `!*.log`).
- UTF-8 and UTF-16, plus a second pass in a national code page (windows-1251 by default) for non-ASCII text.
- The last searches stay as folders in the plugin root; each can be repeated or changed.
- A settings window; dark and light theme; English, Russian and Ukrainian.

## Install

1. Open `GrepFS-1.0.zip` in Total Commander and confirm the installation.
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

## Version history

### 1.0 (2026-12-07)

First release.

## License

Freeware, see [LICENSE](LICENSE). ripgrep by Andrew Gallant is included under the MIT license or the Unlicense.
