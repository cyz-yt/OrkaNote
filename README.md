# OrkaNote

A Notepad for Windows with tabs that come back after closing, colours for code, a Markdown preview, spelling, Run (F9) for your scripts and a dark theme. Light, quick, and nothing to sign up for.

![OrkaNote](screenshots/markdown-light.png)

**[Download the latest version](https://github.com/cyz-yt/OrkaNote/releases/latest)** · [Website](https://cyzs-retroweb.rf.gd/orkanote.php)

Current version: **3.3 "Dimbula"**

## What it does

**Tabs that come back**
- Many files in one window. Close OrkaNote and every tab is there the next time - even the ones you never saved.
- The open tabs are saved every few seconds, so even a crash or a power cut does not lose your text.

**A real code editor**
- Line numbers, colours for HTML, CSS, JavaScript, JSON, Python, batch files, C-like languages, VB, INI and XML, code folding and matching brackets.
- Find and Replace with regular expressions, whole words and all open tabs at once. Go to Line (Ctrl+G).
- Find in Files (Ctrl+Shift+F) searches a whole folder with subfolders.
- Word suggestions after three letters, bookmarks on lines (Ctrl+F2, F2).
- Colours in CSS and HTML get a little square next to them - click it to pick another colour.
- A minimap: a small picture of the whole file on the right - click or drag to jump.
- Coloured brackets: matching pairs get the same colour, a bracket without a pair turns red.
- Word wrap, zoom, and a toolbar whose icons are built into OrkaNote, so they look the same on Windows 10 and 11.

**Markdown and spelling**
- A `.md` file shows its finished look next to the text (Ctrl+Shift+M), and the two scroll together. The preview has its own zoom, a width you can drag and a preview-only mode.
- Spelling with the dictionaries already in Windows: a red wavy line and suggestions on right click.

**Run your scripts (F9)**
- Python, PHP, Node.js, Ruby, PowerShell, batch files and VBScript start right from OrkaNote, in a console that waits for a key so you can read the result. Web pages open in your browser.
- An unsaved tab runs too - pick its language in the status bar.

**Macros and tools**
- Record what you type (Ctrl+Shift+R) and play it back (Ctrl+Shift+P) - once, several times or to the end of the file.
- Compare Tabs (Ctrl+Shift+D): two tabs side by side, with everything added, removed or changed marked down to single words. F8 jumps to the next difference.
- Sort lines, remove duplicates and empty lines, trim spaces, join lines, tabs to spaces, format or minify JSON, Base64, URL encoding, word count.

**Files done right**
- UTF-8, ANSI (Windows-1250 Polish letters) and UTF-16 are recognised. Batch files are saved so `cmd` shows Polish letters.
- Saving cannot leave half a file behind, even if the computer switches off in the middle.
- A file changed by another program reloads by itself, or OrkaNote asks first if you changed it too.
- OrkaNote can sit in "Open with" for text files and add "Edit with OrkaNote" to the right-click menu.

**Light or dark, Windows 11 style - or classic**
- Buttons, tick boxes, menus and Settings are drawn by OrkaNote itself, with smooth animations you can turn off.
- The dark theme darkens the whole window: menus, tabs, title bar, scroll bars and dialogs. At first it is the same as Windows - pick the other one in Settings. The classic look gives square menus, tabs and buttons, like Windows 10.
- Windows in 8 languages: English, Polish, German, Spanish, French, Italian, Portuguese and Ukrainian - or make your own.

## Screenshots

| | |
|---|---|
| ![Compare Tabs](screenshots/compare-light.png) | ![Compare Tabs, dark](screenshots/compare-dark.png) |
| Compare Tabs (Ctrl+Shift+D) - new in 3.3 | The same in the dark theme |
| ![Markdown, dark](screenshots/markdown-dark.png) | ![Dark theme](screenshots/dark-python.png) |
| The Markdown preview in the dark theme | The dark theme, the minimap and coloured brackets |
| ![Documentation](screenshots/docs.png) | ![Spelling](screenshots/spelling.png) |
| Documentation (F1) | Spelling |
| ![Find in Files](screenshots/find-in-files.png) | ![Colours in CSS](screenshots/css-colours.png) |
| Find in Files | Colours in CSS |
| ![Tools](screenshots/tools-menu.png) | ![Run](screenshots/run.png) |
| The Tools menu | Running a Python script with F9 |
| ![Settings](screenshots/settings.png) | ![Classic look](screenshots/classic.png) |
| Settings | The classic look, square like Windows 10 |

## Installing

1. Download `OrkaNote-3.3-setup.exe` from [Releases](https://github.com/cyz-yt/OrkaNote/releases/latest).
2. Run it. Windows may show "Windows protected your PC", because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. Have OrkaNote 2.5? Setup finds it and offers to remove it.
4. **Express** installs everything. **Custom** lets you pick - including **Just the editor**, which leaves out the toolbar, Tools, macros, Run, update checks and problem reports: a plain notepad that never goes online.

**Requirements:** Windows 7 SP1 or newer and .NET Framework 4.7.2 or newer. Windows 10 and 11 already have it.

**Quiet install** (for scripts):

```
OrkaNote-3.3-setup.exe /SILENT /CURRENTUSER /openwith=yes /updates=yes /theme=dark
```

`/openwith=no` leaves file associations alone, `/contextmenu=yes` adds "Edit with OrkaNote", `/updates=no` turns off the update check, `/TYPE=compact` installs just the editor, and `/ALLUSERS` installs for everyone.

Without these switches, an update keeps what is set now.

### Portable version (no setup)

1. Download `OrkaNote-3.3-portable.zip` from [Releases](https://github.com/cyz-yt/OrkaNote/releases/latest).
2. Unpack it anywhere - a folder on your disk or a pendrive (right click > **Extract All**).
3. Run `OrkaNote.exe`. Windows may warn about it the same way as about the installer: **More info**, then **Run anyway**.

Settings, open tabs (unsaved ones too) and the log are kept in the `Data` folder next to `OrkaNote.exe`, so the whole program goes wherever the folder goes. Nothing goes to AppData.

- **Updating:** when OrkaNote finds a new version, **Download the Zip** opens the Releases page. Unpack the new zip over the old folder and replace the files - `Data` stays, and so do your settings.
- **Moving from the installed version:** copy everything from `%APPDATA%\OrkaNote` into `Data`.
- **Settings in AppData after all:** delete `portable.txt`, and OrkaNote works like the installed version.

## Keyboard

| Key | What it does |
|---|---|
| Ctrl+N, Ctrl+W | New tab, close tab |
| Ctrl+Tab, Ctrl+Shift+Tab | Next and previous tab |
| Ctrl+O, Ctrl+S, Ctrl+Shift+S | Open, save, save as |
| Ctrl+F, Ctrl+H, F3 | Find, replace, find next |
| Ctrl+Shift+F | Find in Files |
| Ctrl+Shift+D | Compare two tabs |
| F8, Shift+F8 | Next and previous difference while comparing |
| Ctrl+Shift+M | Markdown preview |
| Ctrl+F2, F2 | Bookmark a line, jump to the next one |
| Ctrl+G | Go to line |
| F9 | Run the file |
| Ctrl+Shift+R, Ctrl+Shift+P | Record and play a macro |
| Ctrl+D, Ctrl+Shift+L | Duplicate and delete a line |
| Ctrl+J, Ctrl+Alt+J | Join lines, format JSON |
| Ctrl++, Ctrl+-, Ctrl+0 | Zoom |
| Alt+Z | Word wrap |

## What goes online

- **Update check:** each time OrkaNote starts, it reads a small version file from the website in the background. A new version is downloaded only from this GitHub page, only after you say yes, and only runs when its SHA-256 matches. *Settings > Updates*
- **Problem reports:** sent only when you click **Send Report**. You see every line first, and there is none of your text, file names, folders or your Windows user name in it. *Settings > General*

Both can be left out in Setup ("Just the editor").

## Changes in 3.3 "Dimbula"

- Compare Tabs (Ctrl+Shift+D): two tabs side by side, with the differences marked down to single words.
- Settings, About, updates, messages and reports are now the same windows as in OrkaPaint, and the light or dark look changes right away while you pick it.
- Fixed: with two monitors the ? menu opened on the other one, and Undo and Redo looked active with nothing to undo.
- Developer mode has its own menu and a small panel (F12).

## Changes in 3.2 "Ceylon"

- A new look: buttons, tick boxes, menus and Settings drawn by OrkaNote itself, the same family look as OrkaPaint. Smooth animations - you can turn them off.
- A minimap and coloured brackets.
- Markdown preview: zoom, a preview-only mode, a width you can drag and code blocks that show their language.
- Documentation (F1) and a log window in the ? menu, and File > Settings (Ctrl+,).
- Toolbar icons built into the program - the same on Windows 10 and 11.
- UTF-16 files without a BOM open as text, and a program file (.exe) asks before it opens, read-only.
- Updates started from OrkaNote install quietly in the background, and OrkaNote starts again by itself.

## Changes in 3.1.2 "Bancha"

Bug fixes. I am very sorry for putting out such faulty updates - 3.1.1 should not have gone out with these bugs.

- "Print" is gone from the Explorer right-click menu - it did not work as it should. Ctrl+P in OrkaNote stays.
- Language Editor: the name field no longer runs into its label, and a new Delete button.
- Setup keeps your options on an update.

## Changes in 3.1.1 "Bancha"

- A classic Windows 10 look: square menus, tabs and buttons.
- Light or dark, the same as Windows at first.
- A language editor in Settings. The Polish is written from scratch.
- "Print" in the Explorer right-click menu (removed again in 3.1.2), and the Explorer menu in the program's language.
- A new "Up to Date" window.

## Changes in 3.1 "Bancha"

- Markdown preview (Ctrl+Shift+M).
- Spelling with the dictionaries already in Windows.
- Find in Files (Ctrl+Shift+F).
- Word suggestions and bookmarks on lines.
- Colour squares in CSS and HTML.
- The theme follows Windows, a new tab guesses its language, and a picture offers OrkaPaint.
- Windows in 8 languages, or make your own. Report a Problem in Settings.

## Changes in 3.0.1 "Assam"

A bugfix release for 3.0.

- The toolbar icons show up with Windows scaling at 125, 150 or 175 percent - most laptops. Before, the buttons were there but empty.
- New versions are looked for every time OrkaNote starts, not once a day.

## Changes in 3.0 "Assam"

Written from scratch - everything above is new. From 2.5 only one thing is gone: saving as RTF. OrkaNote is a plain text editor now.

## Privacy

OrkaNote has no account, no ads and no tracking. What it sends online, why, and how to switch each thing off is in [PRIVACY.md](PRIVACY.md).

## Built with

- VB.NET and Windows Forms on .NET Framework 4.7.2
- [ScintillaNET](https://github.com/jacobslusser/ScintillaNET) 3.6.3 (MIT) - the editing component
- [Newtonsoft.Json](https://www.newtonsoft.com/json)

## More from the same author

- [OrkaPlayer](https://github.com/cyz-yt/OrkaPlayer): a media player with lyrics that sing along, karaoke, radio, TV and podcasts.
- [OrkaPaint](https://github.com/cyz-yt/OrkaPaint): a drawing program for Windows - a bit more than plain Paint, with layers, selections and effects.
- [OrkaLinux](https://github.com/cyz-yt/OrkaLinux): a Linux distribution built on Debian 13 with KDE Plasma 6.
- [cyz's ISO Creator](https://github.com/cyz-yt/cyzs-ISO-Creator): makes an ISO file from a folder - for getting documents into a virtual machine without VMware Tools.
- [cyz's LAN Drop](https://github.com/cyz-yt/cyzs-LAN-Drop): sends files, folders and text to another computer on the same network with a 4-digit code, or to a phone with a QR code. Nothing goes through the internet.
