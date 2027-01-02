# CM 03/04 Modern 26.5.1

A fan-made, unofficial update that brings Championship Manager 03/04 (4.1.5) into the **2026/27** football world. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable, data files, a small update helper and a speed-up runtime library, and no other game files.

26.5.1 is a **complete installer**: it contains the full database and every change, so you can install it straight onto a CM 03/04 4.1.5 game. You do **not** need to install another version first. It is the 2026/27 game.

**From 26.5.0 your saves load; you do not need a new game.** Coming from 26.4.1 or earlier, start a new game: those saves are not supported.

## What was tested

- **Installer:** the automated checks passed (91 of 91, including the upgrade from 26.5.0 and the uninstall back to the original files).
- **In the game, under Wine, with this installer:** a new game with England only (Fulham, 19 July 2026), in which Alex Iwobi has no Work Permit line, Moises Caicedo (Ecuadorian only) still has it, and a contract could be offered to the free agent Ovie Ejaria (Nigerian and English) with no permit mentioned. A game saved with 26.5.0 (all 33 nations) loaded, and one player's career was shown correctly in it.
- **Outside the game:** the work permit rule was run over all combinations of nationalities.
- **Not tested:** playing on with this version, neither a new game nor the loaded one; the moment a saved player loses the old Work Permit line; the 17 players on screen; a new game with all nations; the update notice window of this version on Windows. The full season we played was on 26.5.0.

## Changelog

### Fixed

- **Work permits.** A player whose second or further nationality is English, Scottish, Welsh, Northern Irish or Irish no longer needs a work permit at clubs of those five countries. Before, only the first nationality counted: Alex Iwobi (Nigerian and English) needed a permit at Fulham. This also covers a nationality the game itself gives a player after years in the country. About 700 players at those clubs are affected in a new game. All other non-EU players still need a permit.
- **17 missing players.** 17 players of 26.4.1 were missing in 26.5.0. They are back, as free agents. This needs a new game.

### Changed

- **The update notice can no longer be turned off.** At most once a day, when you start the game, a small helper asks GitHub whether a newer version is out, and shows a window only if there is one. It sends nothing about you and downloads nothing. Many players stayed on an old version without knowing it and reported errors that were already fixed. If you had turned the notice off, or had told it to skip a version, this version turns it on again. The installer still accepts `/noupdatecheck`, but ignores it.
- The version label is now 26.5.1. `cm0304.exe`, `CM0304-UpdateCheck.exe`, `people_db.dat`, `server_db.dat` and the three career history files in `data\db` change; the other files are identical to 26.5.0.

### How the installer treats your files

- The installer **replaces `cm0304.exe`** with our modified executable. It is part of the update: it carries the rule changes (substitutes, foreign-player limits, hidden nations, match speeds, the UEFA formats, year fixes, the 26/27 texts). No CD is needed afterwards.
- Your own exe (official 4.1.5, a no-CD exe, anything else) is backed up byte for byte and restored by the uninstaller. Other exe-level mods are not kept while the update is installed.
- The installer refuses, changing nothing, only when the folder is clearly not a CM 03/04 folder, the folder holds the 4.x update, the game is running, or files are not writable. An unusual exe length or database header only gives a warning.

### Previous versions

**25.0.0** was the first public release: players and staff from Football Manager 26 data (about 148,000 players and about 47,000 staff), current club names, stadiums and finances, 28 nations with real 2025/26 divisions and cups (14 other nations are hidden), modern squad rules, 2025/26 foreign-player limits, updated EU flags, national-team managers, African Cup of Nations and year fixes, a Contributors screen, and a single installer with backup, verification and uninstaller.

**25.0.1** was a complete installer that works with the official 4.1.5 exe and no-CD exes, with friendly-match substitutions and the 2D match speed fixed.

**25.0.2** added an update notice: a small helper that, when the game starts, looks (at most once a day) at the project's release page and tells you when a newer version exists.

**25.0.3** added a speed-up runtime (a type-cast cache and a history-file handle cache in a small replacement of the game's runtime library, about 1.4x in the transfer window) that can be switched off in `cm_proxy.cfg`.

**25.1.0** brought the modern UEFA formats: a 36-club league phase for the Champions League, Europa League and Conference League, multi-round qualifying paths, the 2026/27 access list from the association coefficients, a UEFA Club Coefficients screen, European prize money and competition history. It needs a new game.

**25.1.1** fixed the league-phase prize money that was paid several times per match, the Slovak division calendars, a rare Serie C Cup crash in a new game with Italy and the Argentine second division's second half-season, and made the update notice offer only versions of your own version line. Saves of 25.1.0 load.

**25.1.2** added a Positions pitch to the player profile: a small pitch with coloured dots shows where a player can play, from natural to cannot play. Saves of 25.1.1 load.

**26.0.0** was the 2026/27 game: a new database built from Football Manager 27 data for 30 nations (the 28 nations of 25.x plus Russia and Israel), the real 2025/26 results behind the 2026/27 European places, history screens up to 2025/26 and the 26/27 texts. It needed a new game: saves of 25.x do not load.

**26.0.1** added the Simulate button to the 'Proceed to match?' window and coloured attribute values (white 1-10, yellow 11-15, green 16-20) in the player profile. Saves of 26.0.0 load.

**26.0.2** was a new-game update: player career histories, tournament and club-cup histories, curated club and national-team records, Basque players, realistic contract end dates and a proportional Positions pitch. Saves of 26.0.1 load but do not get the new data.

**26.0.3** was a new-game update: reserve and youth squads, spoken languages from the career history and join dates from the career history. Saves of 26.0.2 load but do not get the new data.

**26.0.4** was a new-game update: real referees, manager formations and tactics, loans, first-team squads, a running-season column in the UEFA Club Coefficients screen, the Brazilian foreign-player rule and the first supporter in Contributors, with all squad, staff, club and stadium data read from the Football Manager 27 database. Saves of 26.0.3 load but do not get the new data. Its player-history files belonged to another player numbering; 26.0.5 replaces them.

**26.0.5** corrected the player histories of 26.0.4 (the History tab showed the career of another player), brought the national team managers of the Football Manager 27 database and added a second supporter to Contributors. Saves of 26.0.4 get the corrected careers in place; saves of 26.0.3 or older show wrong careers with the corrected files.

**26.0.6** fixed a crash when the game looked for a stadium (the competition's stadium list is now searched linearly); it changed only the game programme. Saves of 26.0.5 load.

**26.1.0** put the player career histories into the order the game shows, added today's newspapers and websites, filled every nation's referee list to 16, fixed the play-off position record, replaced the UEFA coefficients screens and brought the foreign-player rules to 2026/27; it also corrected the ability of lower-league players the database does not rate. It was a complete installer; the database changes appear in a new game.

**26.1.1** fixed the place of birth, the squad number and the declared-for-nation flag of every player (26.1.0 gave all players the same town of birth and the squad number 7); it changed `people_db.dat` and the version label of `cm0304.exe` only. The fix appears in a new game; a save made with 26.1.0 keeps the data it was created with.

**26.1.2** fixed the work permit row of players who play in their own country (players from England, Scotland, Wales, Northern Ireland and the Republic of Ireland at clubs of those countries no longer show "Work Permit"); it changed the version label and the work-permit rule in `cm0304.exe` only. A player who is already flagged in an older save keeps the old line until the game next processes a transfer or contract decision for him.

**26.2.0** added random youth tournaments: an offer in your news, scouts sent to an Under-15 to Under-18 tournament in a city of your club's country, and a young player found or nobody; it changed `cm0304.exe` only. The database files are identical to 26.1.2.

**26.2.1** made a young player found at a youth tournament a generated player instead of one built on a retired player's data; it changed `cm0304.exe` only. The database files are identical to 26.2.0.

**26.3.0** added the second nationality of players and staff, with the languages of that nation, and gave 70 players who showed no international caps their caps and goals; it changed `people_db.dat`, `server_db.dat` and the version label of `cm0304.exe`. The data appears in a new game; a saved game keeps the data it was created with.

**26.4.0** split Serbia and Montenegro into two nations, made the leagues of Serbia, Montenegro and Romania playable and took 54 nations into European qualifying; it changed `cm0304.exe` and the database and history files, and needed a new game.

**26.4.1** stopped European squads from becoming ineligible in the middle of a season, added 95,083 free agents and took reputations, join dates, contract dates, careers, hidden attributes, favoured and disliked clubs and people, and club balances from Football Manager 27. Most of the new data needed a new game.

**26.5.0** replaced the whole database with a far bigger one from Football Manager 27 (about 355,000 players and 155,000 staff and referees), fixed Select All, relegation in Argentina and the money of rich clubs in a new game, and added project news to the Start Menu ticker. It needed a new game.

## Install

You need a CM 03/04 installation updated to 4.1.5 (the official 4.1.5 patch, or a no-CD exe: any exe works) on Windows 10 or 11. The game folder must contain `cm0304.exe` and `data\db` with the four database files. Close the game and the editor first.

1. Download the installer below.
2. Run it and accept the administrator prompt. Windows may warn about an unknown publisher (SmartScreen): the installer is not code-signed.
3. Choose the folder containing `cm0304.exe` and let setup finish.

**Upgrading from 26.5.0:** run the new installer on the same game folder. Your saves are not touched and load in 26.5.1.

**Upgrading from 26.4.1 or earlier:** run the new installer on the same game folder, then start a **new game**: saves made with 26.4.1 or earlier are not supported. To finish an old game first, keep your version until you are done, or install 26.5.1 into a copy of your game folder.

**Going back to 26.5.0:** run `Uninstall CM 03-04 26.5.1.exe` first, then the 26.5.0 installer.

**Uninstall:** originals are backed up to `backup_pre_v25` in your game folder (an old backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking). Run `Uninstall CM 03-04 26.5.1.exe` in the game folder, or the setup with `/uninstall`. It restores everything, then removes the backup folder and the uninstaller itself.

## Checksum

`CM0304-Modern-26.5.1-Setup.exe` (118,298,112 bytes)

SHA-256: `62766065FBE094EEB4B0DBF40CDD037623CF7EEE26D83CBE07A7A87BB38B73C4`

Check it with PowerShell: `Get-FileHash .\CM0304-Modern-26.5.1-Setup.exe`

## Known issues

- 12 nations are not selectable (Kosovo, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore). Their clubs exist as foreign clubs.
- Wages and prize money are not Football Manager 27's.
- The Russian league also limits foreign players on the pitch to eight; this game's rule system can only limit the registered squad (13), which is applied. Israeli clubs' exemptions are not modelled; the eight-foreigner limit is.
- The European places of 2026/27 are worked out from the real 2025/26 results; a few clubs can differ from the real lists.
- In a game saved with 26.5.0, a player who already shows the Work Permit line keeps it until the game next handles a contract or transfer of that player.
- **The game is slower than 26.4.1, as 26.5.0 was.** With all 33 nations and a Large database our test machine needed about 17 minutes to create the game and about nine and a half hours for one season on holiday.

Full list: <https://cm0304-modern.github.io/cm0304-modern/known-issues>

## Bugs

Report problems with the issue forms. For crashes please attach a minidump: <https://cm0304-modern.github.io/cm0304-modern/report-a-bug>
