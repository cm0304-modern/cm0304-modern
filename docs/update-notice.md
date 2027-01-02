# The update notice

Since version 25.0.2 the game can tell you when a newer version of CM 03/04 Modern is available. This page explains exactly what it does. Since 26.5.1 it cannot be turned off.

## What it is

When the game starts, it also starts a small helper program, `CM0304-UpdateCheck.exe`, which sits in your game folder next to `cm0304.exe`. The helper compares the version you have with the newest version **of your own version line** on this project's GitHub releases page. If a newer one exists, it shows a short window.

## Which versions it offers

Only versions of your own line: a 25.x game is told about newer 25.x versions, a 26.x game about newer 26.x versions, a 4.x game about newer 4.x versions (see [which version do I need](index.md#which-version-do-i-need-version-lines)). This rule is part of helper version 1.1.0 and later, which come with 25.1.1, with every 26.x release and with 4.2.0. Exception: the helpers of 25.0.2 - 25.1.0 follow GitHub's latest release and will offer 26.x, which is a different game (a NEW game is needed). 4.x games are told about 4.x versions only. The GitHub latest release is the newest 26.x release.

## Exactly what it does

- It runs **at most once a day**. Starting the game again the same day does nothing.
- It contacts GitHub: **one request** to the releases page of this project (`cm0304-modern/cm0304-modern`). That is all it talks to.
- It sends **nothing about you or your game**: no name, no save, no list of files, no settings. Like any web request, GitHub sees your internet address; the helper adds nothing else.
- It **never downloads, installs or changes anything** by itself. It only offers to open the download page in your browser, and only if you click Yes.
- If you are offline, or anything goes wrong, it stays silent and the game starts as usual.
- It keeps a small settings file (when it last checked and the newest version it saw) in `%LOCALAPPDATA%\CM0304Modern`. The uninstaller removes it.

## What it looks like

A small window titled "CM 03/04 Modern update" appears over the game a few seconds after it starts. It says that a newer version is available and asks whether to open the download page. You can answer Yes (opens the page in your browser) or No (ask again another day). The game keeps running while the window is open.

## It cannot be turned off

Since 26.5.1 there is no switch for the update notice: once a day, when you start the game, it contacts GitHub. Many players stayed on an old version without knowing it and reported errors that were already fixed.

If you had switched it off in an earlier version, or had told it not to remind you about a version, installing 26.5.1 or later switches it on again. The old ways (the box in the installer, the file `update-check.disabled`, the setting `CM0304_NO_UPDATE_CHECK`) no longer have any effect. The installer still accepts `/noupdatecheck` (`CM0304-Modern-26.5.1-Setup.exe /S /noupdatecheck /D=...`), so old scripts keep working, but ignores it.

## The Start Menu news is separate

Since 26.5.0 the game itself also downloads one small file (`ticker.json`) from this project's public GitHub page at each start, to show news in the Start Menu ticker. It is not part of the update notice. There is no switch for it either. Without a connection you see the welcome line as before.

## Antivirus and SmartScreen

The helper is not code-signed, so antivirus software or Windows SmartScreen may warn about it. That is expected for a small unsigned program. If your antivirus removes it, the game still works, but you are not told about new versions; running the installer again puts it back.

## Only with the 4.x, 25.x and 26.x game program

The notice only works with the version 4.x, 25.x or 26.x `cm0304.exe` that this installer puts in your game folder. The original game program, the official 4.1.5 exe and no-CD exes do not start the helper, so they never show the notice. (After you uninstall, your own exe comes back and the helper is removed.)

Back to the [FAQ](faq.md) or the [start page](index.md).
