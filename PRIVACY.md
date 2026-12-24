# OrkaNote privacy policy

Last updated: 24 December 2026

OrkaNote is a notepad made by one person, cyz-yt. It has no account, no ads and no tracking. What you write is yours and stays on your computer. Only two things ever go online, and both are described below.

## What stays on your computer

Everything OrkaNote keeps is in `%APPDATA%\OrkaNote` (or in the `Data` folder next to `OrkaNote.exe` in the portable version):

- your settings, the list of recent files and your recorded macro,
- the open tabs from your last session, including text you have not saved yet, so it comes back after closing or a crash,
- a log of what the program did, used for finding problems,
- a problem report, if it could not be sent because there was no internet.

Spell checking uses the spell checker built into Windows, on your computer - your text is never sent anywhere to be checked.

None of this is sent anywhere by itself. To delete it, uninstall OrkaNote and answer **Yes** when it asks about removing the settings, or just delete that folder. Turning off Settings > General > **Bring back my tabs, including unsaved ones** also stops OrkaNote keeping unsaved text between sessions.

## What goes online, and why

**Update checks.** When OrkaNote starts, it reads a small version file from my website (cyzs-retroweb.rf.gd) to see if there is a new version. If you choose to update, the installer is downloaded from this GitHub page and checked against its SHA-256 sum. Nothing about you is sent, apart from what any web request carries (your IP address and the program's name and version). Turn it off: Settings > Updates > **Look for a new version when OrkaNote starts**.

**Markdown preview.** The preview works like a small web page. If your Markdown shows a picture from a web address (`![](https://...)`), that picture is loaded from its server, which sees your IP address - just like opening the page in a browser. Links open in your own browser only when you click them.

**Run (F9).** Run starts your script with the program installed for it (Python, PHP, Node.js and so on) on your computer. What the script does is up to the script. If a program is missing, OrkaNote can open its download page in your browser.

## Problem reports

When OrkaNote crashes or freezes, it can offer to send me a report. **Nothing is sent unless you click Send**, and you can read the whole report before you do. You can also send one yourself from Settings > General > **Report a Problem**.

A report contains:

- what went wrong (the error and where in the program it happened),
- the OrkaNote version, the Windows and .NET version, 32 or 64-bit and whether it is the portable version,
- a few settings that matter for problems (for example the theme and whether tabs are restored),
- the last part of the log, with file names, file and folder paths, your Windows user name and the extra parts of web addresses removed,
- anything you type in the comment box.

**Your text is never part of a report.**

Reports go to a private channel on my Discord server through a Discord webhook, so Discord stores them. Only I can read them, and I use them only to find and fix bugs. They stay in that channel's history. If there is no internet, the report is saved in the OrkaNote data folder and put on your clipboard instead, and nothing is sent.

Don't want to be asked? Settings > General > **Offer to send a report when something goes wrong**.

## Other services

My website host, GitHub and Discord have their own privacy policies, and what they do with a request is up to them. OrkaNote only sends them what is listed here.

## Children

OrkaNote does not ask for anyone's age, name, e-mail or any other personal details.

## Changes

If OrkaNote starts sending anything new, this page gets updated before that version is released, and the date at the top changes.

## Questions

Open an issue in this repository, or use the contact on my website: [cyzs-retroweb.rf.gd](https://cyzs-retroweb.rf.gd/). If you sent a problem report and want it gone, tell me roughly when you sent it and I'll delete it.
