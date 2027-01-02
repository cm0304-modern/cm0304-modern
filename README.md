# CM 03/04 Modern

A fan-made, unofficial update that brings **Championship Manager 03/04** (version 4.1.5) into the 2026/27 football world: real clubs, real players and staff, current stadiums and finances, and modern squad rules.

> **Unofficial.** This project is fan-made. It is not affiliated with, endorsed by, or connected to the original developers or publishers of Championship Manager. See [NOTICE.md](NOTICE.md).

**Current version: 26.5.1** - the 2026/27 game. Download the installer from the [v26.5.1 release](../../releases/tag/v26.5.1). The 2025/26 game stays available as the 25.x line (newest: [25.1.2](../../releases/tag/v25.1.2)); see [which version do I need](docs/index.md#which-version-do-i-need-version-lines).

## Two downloads: pick one line

| | **Modern 26.x** (current) | **Era 4.x** |
|---|---|---|
| Game | The **2026/27** football world (Football Manager 27 data, 33 nations) | The **original 2003/04** database, unchanged |
| Installer | `CM0304-Modern-<version>-Setup.exe`, [v26.5.1 release](../../releases/tag/v26.5.1) | `CM0304-<version>-Setup.exe`, [v4.2.0 release](../../releases/tag/v4.2.0) |
| Adds | Modern UEFA formats, new database, all exe improvements | Simulate button, proportional Positions pitch, attribute colours, faster 2D match engine, speed-up runtime |
| Saves | Saves made with 26.5.0 load in 26.5.1; saves made with 26.4.1 or earlier are not supported (start a **new game**) | Saves of the original game load; the save format is unchanged |

The two lines are separate: each installer refuses a folder that has the other line installed (uninstall first). The GitHub "Latest release" is always the newest Modern release; the 4.x era releases are not marked Latest, so use the version links above. Modern installers older than 26.0.2 have **no** such guard and would overwrite a 4.x folder: use the installer of the line you have installed.

## What you get

- **A 2026/27 world.** About 355,000 players and about 155,000 staff and referees at about 17,000 clubs all over the world, from the Football Manager 27 database: squads, ratings, contracts, loans, careers, club reputations, finances, facilities, stadiums and kit colours.
- **33 nations with real 2026/27 divisions and cups:** the 28 nations of the 25.x line (England, Spain, Italy, France, Germany, Scotland, Holland, Portugal, Switzerland, Turkey, Czech Republic, Sweden, Wales, Northern Ireland, Argentina, Brazil, Norway, Croatia, Republic of Ireland, Slovakia, Austria, Denmark, Poland, Hungary, Greece, Finland, Ukraine and Belgium) plus **Russia, Israel, Serbia, Montenegro and Romania** (for the last three the top division and the cup). Details: [nations](docs/nations.md).
- **The real 2025/26 season behind it:** final tables, cup winners and UEFA coefficients decide the 2026/27 European places; history screens reach 2025/26 (league, cup, league cup and super cup winners with the runner-up, the Euro and the World Cup, the European competitions).
- **The modern UEFA formats** (36-club league phase, qualifying paths, coefficients screens, prize money) and the real 2026/27 UEFA calendar.
- **Modern squad rules:** 12 named players, 5 substitutes used in league and cup matches (friendlies allow 12 substitutions).
- **A Positions pitch** on the player profile, foreign-player limits per nation (where the game can express them), updated EU flags, national-team managers and a Contributors screen.
- **An update notice:** at most once a day the game asks GitHub and tells you when a newer version of your own version line is out (26.x players are told about 26.x versions). It cannot be switched off. See [the update notice](docs/update-notice.md).

Not everything is perfect. Please read the [known issues](docs/known-issues.md) before you start.

## New in 26.5.1

**Your 26.5.0 saves load; you do not need a new game.** 26.5.1 is a small update of 26.5.0.

- **Work permits.** A player whose second or further nationality is English, Scottish, Welsh, Northern Irish or Irish no longer needs a work permit at clubs of those five countries. In a game saved with 26.5.0, a player who already shows the Work Permit line keeps it until the game next handles a contract or transfer of that player.
- **17 missing players.** 17 players of 26.4.1 were missing in 26.5.0. They are back, as free agents, in a new game.
- **The update notice can no longer be turned off.** At most once a day, when you start the game, it asks GitHub for a newer version. If you had turned it off, it is on again. See [the update notice](docs/update-notice.md).

What was and was not tested is in the [changelog](docs/changelog.md).

## New in 26.5.0

**Start a new game.** 26.5.0 replaces the whole database.

- **Far more of Football Manager 27.** About 355,000 players (236,000 in 26.4.1) and about 155,000 staff and referees (97,000). Clubs, squads and stadiums outside the playable nations now come from Football Manager 27 too.
- **Fuller profiles.** Place of birth, squad numbers, spoken languages with their level, and more than one other nationality where Football Manager 27 has them.
- **More history.** Career histories for about 320,000 players (200,000 in 26.4.1), and about 72,000 past-winner entries in about 3,700 competitions (17,000 in 590).
- **The world on day one.** About 1,500 players start the game injured and about 9,000 are on loan.
- **Position ratings** are exactly those of Football Manager 27.
- **Select All works.** Creating a game with every nation ticked crashed when we tried it in 26.4.1. It now works.
- **Competitions.** Relegation in Argentina's 30-club league now hits the bottom clubs, by the game's own rule (two down, two in a play-off; in real life two go down and there is no play-off). Last season's places in Italy's Serie C and Brazil's Série B, and the European places of Sweden's cup winner and of Spain's and France's clubs in the second season are corrected too.
- **Games without Romania.** In test builds of this version, creating a game with Romania unticked could crash. That is fixed.
- **Club money.** In a new game, the game used to cut or replace the money of rich clubs: Manchester City started with £23 million instead of about £470 million. Rich clubs now start with their Football Manager 27 balance, give or take 10 %, rarely up to about 20 %.
- **Montenegro.** In test builds of this version, Montenegro was left out of European qualifying, and Great Britain and Crimea took part. Montenegro is back in, and those two are out.
- **Norway, Iceland and Liechtenstein.** In test builds of this version, their players counted as non-EU for work permits and foreign-player limits. They count as EU players, as the EEA rules have it. This needs a new game.
- **Last season's places after play-offs.** Clubs that had been in play-offs could be saved with a wrong place, for example in Spain's Second Division B. The final league table now counts.
- **Agreed transfers.** 72 players who have already agreed a move are set to join their new club on the real day.
- **Start Menu news.** The Start Menu ticker now shows news from the project: at each start the game downloads a small file (`ticker.json`) from the project's public GitHub page. Without a connection you see the welcome line as before. There is no switch to turn this off.
- **Africa Cup of Nations 2025.** Senegal is listed as champion.

**It is slower than 26.4.1, and you will notice.** The database is far bigger, so the game has much more to process every day. We have no fair side-by-side figure. With all 33 nations and a Large database, our test machine needed about 17 minutes to create the game and about nine and a half hours for one full season on holiday. A change made after that run cut the processor time of two test weeks by 27 %, compared with the same build without it. The transfer windows are the slowest part. Saves are big as well: 257 MB at the start of that game, 425 MB after one season. If that is too much, tick fewer nations; we have not measured how much that saves.

**Tested under Wine.** On real Windows, we checked that the Start Menu news downloads and scrolls. The finished installer passed its automated checks (90 of 90, including the upgrade from 26.4.1 and the uninstall). With the installed copy, one game with all 33 nations and a Large database (Arsenal, on holiday) ran from 12 July 2026 to 1 August 2027 without a crash. Promotions and relegations match the final tables and play-offs; Brazil's Série C could not be checked in full. No second season was played. An earlier test build also played one season with all 33 nations without a crash. The build just before the finished one, which lacked only the Start Menu news and the change for Norway, Iceland and Liechtenstein, created and saved a new game with England only, without a crash: in that game Manchester City starts with £451 million, sportsmanship and temperament are no longer shifted by region, and Montenegro is in the Euro 2028 qualifying draw. Two things were not checked in the game: the limit of 200 different characters in the Start Menu news, and the effect of the change for the three nations. With an earlier game program, a saved game loaded and the three European cups showed their header colours. A build before that, which also lacked the fix for those colours, created a new game with Turkey only. An earlier build, which also lacked the fixes for clubs outside your leagues and for goalkeepers, started and created a new game with England only. With the fixed game program we loaded a saved game and opened such a club. We have not checked loading a saved game with the finished installer, or an agreed transfer on its day. The change to last season's places was checked with the results of a played season, not in a running game.

## Screenshots

From the 2026/27 game, taken in the test build of 26.5.0. The side menu is cut off.

![Lamine Yamal's profile with attributes and the Positions pitch](docs/images/14-yamal-profile.jpg)

Lamine Yamal: squad number, attributes and the Positions pitch.

![Lamine Yamal's Information tab](docs/images/15-yamal-information.jpg)

Place of birth, two other nationalities, and languages with their level.

![Final Premier League table of the 2026/27 season](docs/images/18-premier-league-final-table-2027.jpg)

The Premier League at the end of the test season.

<details>
<summary>More screenshots</summary>

![New game screen with all 33 nations ticked](docs/images/13-new-game-33-nations.jpg)

The new game screen with all 33 nations ticked.

![Lamine Yamal's career history](docs/images/16-yamal-history.jpg)

![Pep Guardiola's profile](docs/images/17-guardiola-profile.jpg)

Pep Guardiola starts the game without a club.

![Kazuyoshi Miura's Information tab at the age of 60](docs/images/19-miura-aged-60.jpg)

Kazuyoshi Miura, still under contract at 60 when the test season ended.

</details>

Screenshots of the older 2025/26 game are in the [gallery](docs/screenshots.md).

## Requirements

- Windows 10 or 11.
- Championship Manager 03/04 updated to **version 4.1.5** (the official 4.1.5 patch, or a no-CD exe: any exe works, because the installer brings its own exe).
- The game folder must contain `cm0304.exe` and `data\db` with the four database files.
- The game (and the editor) must be **closed**, and the files must be writable.
- About 700 MB of free disk space, plus room for your saves (in our test game with all nations, one save took 257 to 425 MB).

This project does **not** include the game. You need your own copy.

## Install (3 steps)

1. Download `CM0304-Modern-26.5.1-Setup.exe` from the [v26.5.1 release](../../releases/tag/v26.5.1). (Optional: compare its SHA-256 with the one on the release page.)
2. Run it. It asks for administrator rights because the default game folder is under Program Files. Windows may show an "unknown publisher" (SmartScreen) warning, because the installer is not code-signed.
3. Pick your game folder (the folder that contains `cm0304.exe`; common locations are detected). Setup checks the folder, backs up the original files, installs, and verifies every file.

Then **start a new game**. 26.x is the 2026/27 game: saves made with 25.x or earlier versions, or with the original game, do not load in it (your old saves stay in the folder).

**The game starts in full screen.** 26.x keeps its settings under its own name, so your options from 25.x or from the original game do not carry over. To play in a window, open Preferences > Display Settings and untick **Full Screen** (or start `cm0304.exe` with the switch `-windowed`).

**New to this update?** The installer is complete (it contains the full database and every change). You do **not** need 25.x first: install it straight onto your CM 03/04 4.1.5 game.

**Upgrading from 26.5.0:** run the new installer on the same game folder. Your saves are not touched and load in 26.5.1.

**Upgrading from 26.4.1 or an earlier 26.x version:** run the new installer on the same game folder, then start a **new game**. The installer does not touch your saves, but saves made with 26.4.1 or earlier are not supported. To finish an old game first, keep your version until you are done, or install 26.5.1 into a copy of your game folder.

**Upgrading from 25.x:** run the new installer on the same game folder and **start a new game**. To keep a 25.x game as well, install 26.5.1 into a copy of your game folder. To go back to 25.x, run `Uninstall CM 03-04 26.5.1.exe` from the game folder first, then the 25.x installer.

**Which version do I need?** 26.x is the 2026/27 game; 25.x is the 2025/26 game (discontinued). See [which version do I need](docs/index.md#which-version-do-i-need-version-lines).

Silent install for advanced users:

```
CM0304-Modern-26.5.1-Setup.exe /S /D=C:\Program Files (x86)\Eidos\CM 03-04
```

(`/D=` must be the last parameter. Exit code 0 means success. The log is `%TEMP%\CM0304-Modern-Setup.log`.)

## Uninstall

The installer copies the original files to `backup_pre_v25` inside your game folder. To go back, run `Uninstall CM 03-04 26.5.1.exe` from the game folder (or run the setup again with `/uninstall`). It verifies the backup, restores your files from before the update (your own exe included) byte for byte, and then removes the backup folder and the uninstaller itself. Your saves and other files are not touched. If an old backup exists from an earlier install, the installer archives it as `backup_pre_v25_old_<timestamp>` instead of blocking.

## What the installer changes

It **replaces `cm0304.exe`** with our modified executable (it carries the rule changes: substitutes, foreign-player limits, hidden nations, match speeds, the UEFA formats, year fixes and the 26/27 texts; no CD is needed afterwards). Your own exe is backed up byte for byte. The installer changes **98 entries**, nothing else: `cm0304.exe`, the 4 database files and 3 player-history files in `data\db`, two UEFA data files (`club_coef.dat` and `ccs_extra.dat`), three competition pictures, seven small pictures for the Positions pitch and 55 more for its proportional ladder, six menu/community/profile/dialog XML files, the update helper `CM0304-UpdateCheck.exe`, the three speed-up files (`msvcr71.dll`, `MSVCR71_real.dll` and `cm_proxy.cfg`), and 13 old competition fixture files in `data\comps` (Belgium, France, Italy) that are removed (they go into the backup). Other exe-level mods are not kept while the update is installed.

The update helper (version 1.3.0) is added to the game folder; the uninstaller removes it and its small settings folder. The exe starts the helper at game start; once a day it looks on GitHub for newer versions of your own version line (26.x players are told about 26.x versions). The helper is an unsigned program, so antivirus or SmartScreen may warn. It cannot be switched off; if your antivirus removes it, the game still works, but you are not told about new versions. See [the update notice](docs/update-notice.md).

The installer refuses, changing nothing, only when the folder is clearly not a CM 03/04 folder, the game is running or files are not writable. An unusual exe length or database header only gives a warning.

## Help, questions, bugs

- Questions: see the [FAQ](docs/faq.md).
- Found a bug? Use [Issues](../../issues/new/choose) and pick the matching form. For crashes, please attach a crash dump: [how to report a bug](docs/report-a-bug.md).

## Disclaimer

Fan-made and unofficial. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable and data files, and no other game files. See [NOTICE.md](NOTICE.md).

## License

The documentation and text in this repository are licensed under [CC BY 4.0](LICENSE). The game, the installer's executable and data, and the football data are not covered; see [NOTICE.md](NOTICE.md).
