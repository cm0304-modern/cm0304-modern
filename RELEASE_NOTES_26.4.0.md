NEW GAME REQUIRED: Serbia, Montenegro and Romania have playable leagues in this version. Start a new game: saves made with 26.3.0 or earlier are not supported.

# CM 03/04 Modern 26.4.0

A fan-made, unofficial update that brings Championship Manager 03/04 (4.1.5) into the **2026/27** football world. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable, data files, a small update helper and a speed-up runtime library, and no other game files.

26.4.0 is a **complete installer**: it contains the full database and every change, so you can install it straight onto a CM 03/04 4.1.5 game. You do **not** need to install 25.x first. **It is the 2026/27 game**: start a new game; saves made with 26.3.0 or earlier are not supported. The 2025/26 game (25.x) stays available on the Releases page and is not changed by this release.

## What was tested

All game tests ran under Wine, not on Windows.

- **This installer:** the automated installer checks passed (90 of 90, including the upgrade from 26.3.0 and the uninstall back to the original files).
- **In the game, with this installer:** one game with Romania, Serbia and Montenegro loaded together, played from July 2026 into August 2027: the Romanian and Serbian splits, all three final tables and cups, the relegation, promotion and Conference League play-offs, the line-ups of the second season, the European places of the three nations, and save, restart and load (during the split and in the second season).
- **European qualifying with 54 nations, on an earlier build of this version:** the Euro 2028 qualifying was drawn and played to the end, and the World Cup 2030 qualifying was drawn.
- **Not tested:** native Windows; the World Cup qualifying matches with 54 nations; a second season end with this installer (the 12-club Serbian season was played to the end only on an earlier build); the leagues of other nations in this version.

Where each league differs from the real rules is listed under Known issues.

## Changelog

### Added

- **Serbia and Montenegro are two nations.** The old "Serbia and Montenegro" is now Serbia, and Montenegro is a new nation with its own national team. Serbian and Montenegrin people and clubs are listed under their own nation.
- **Playable leagues in Serbia and Montenegro.** The Serbian SuperLiga (14 clubs; after 26 rounds the top six and the bottom eight play on separately) with the Serbian Cup, and the Montenegrin First League (10 clubs, with relegation play-offs) with the Montenegrin Cup. The second divisions are not playable; their clubs are in the game.
- **Romania is playable.** The SuperLiga (16 clubs; after 30 rounds the points are halved, the top six play each other twice more and the other ten once; relegation play-offs and a Conference League play-off) with the Cupa Romaniei. Liga II is not playable; its clubs are in the game.
- **The 2026/27 clubs and squads** of the three nations from the Football Manager 27 database (about 1,370 more players and 700 more staff than in 26.3.0), with their 2025/26 finishing places, the 2026/27 European entrants and the past winners (Serbia and Romania from 2003/04, Montenegro from 2006/07).
- **Kosovo** takes part in European football with a national team and its ten top-division clubs. Its league is not playable.
- **Match officials** for Romania, Montenegro and Kosovo.

### Changed

- **European Championship and World Cup qualifying** in Europe take all 54 nations. The UEFA club competitions admit Serbian and Kosovan clubs.
- **Club names.** Clubs that carried another club's name or squad are separated: OFK Titograd (the former Mladost Podgorica), FK Mogren Budva and FK Zeleznicar Lajkovac keep their own names and past winners; FK Podgorica, FK Budva and FK Zeleznicar Pancevo are clubs of their own with their own squads. In Romania, FCSB, UTA Arad, FC Bacau and Universitatea Craiova carry their current names.
- **Second nationality:** people with Montenegrin nationality now show Montenegro, not Serbia and Montenegro.
- Players the database build generates to fill thin squads are drawn again, so some of their names and abilities differ from 26.3.0.
- The version label is now 26.4.0. `cm0304.exe` and the database and history files in `data\db` change; the other files are identical to 26.3.0.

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

## Install

You need a CM 03/04 installation updated to 4.1.5 (the official 4.1.5 patch, or a no-CD exe: any exe works) on Windows 10 or 11. The game folder must contain `cm0304.exe` and `data\db` with the four database files. Close the game and the editor first.

1. Download the installer below.
2. Run it and accept the administrator prompt. Windows may warn about an unknown publisher (SmartScreen): the installer is not code-signed.
3. Choose the folder containing `cm0304.exe` and let setup finish.

**Upgrading from 26.3.0 or any other 26.x version, or reinstalling:** run the new installer on the same game folder, then start a new game. Saves made with 26.3.0 or earlier are not supported. The installer does not touch your saves.

**Going back to 26.3.0** (for example to continue an old save): run `Uninstall CM 03-04 26.4.0.exe` first, then the 26.3.0 installer.

**Uninstall:** originals are backed up to `backup_pre_v25` in your game folder (an old backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking). Run `Uninstall CM 03-04 26.4.0.exe` in the game folder, or the setup with `/uninstall`. It restores everything, then removes the backup folder and the uninstaller itself.

## Checksum

`CM0304-Modern-26.4.0-Setup.exe` (46,870,528 bytes)

SHA-256: `D94AC36F3A7EBB49FCA3273B5196258F699DE0B5CD4E68D80D65D1CB17083CBF`

Check it with PowerShell: `Get-FileHash .\CM0304-Modern-26.4.0-Setup.exe`

## Known issues

- 12 nations are not selectable (Kosovo, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore). Their clubs exist as foreign clubs; apart from Kosovo's, their rosters are from the older Football Manager 26 data.
- Lower-division clubs that have no page in the new database keep the facts of the older database. About 14,000 young, low-profile players have estimated attributes: the new database holds none for them until a game starts.
- The economy (wages, prize money) is unchanged. Some clubs have generated squads and some clubs have no manager. Reserve, B and youth teams get their players only where the club already has such a team in the game database; at other clubs these players stay in the first-team squad. Squad numbers are not set.
- Competition histories are updated for the nations with playable leagues; the histories of other competitions are still the original ones from 2003.
- The Russian league also limits foreign players on the pitch to eight; this game's rule system can only limit the registered squad (13), which is applied. Israeli clubs' exemptions (players with six seasons in Israel, Jewish players, players married to Israelis) are not modelled; the eight-foreigner limit is.
- The European places of 2026/27 are worked out from the real 2025/26 results; a few clubs can differ from the real lists.
- Creating a new game with many nations takes several minutes (10 to 12 minutes with 30 nations on our test machine).
- **Serbia, where it differs from the real rules:** while the first 26 rounds are played, clubs level on points are separated by their matches against each other (the real rule for that interim table is goal difference). From 2027/28 the top division has 12 clubs, and how those seasons are played is assumed: only 2026/27 has been published.
- **Montenegro, where it differs:** the tables put head-to-head first all season (the real rules use goal difference first for places that decide nothing). The cup quarter-final hosts are drawn by lot (in reality a club that was at home in the round of 16 plays away). Mid-season the table can mark the bottom club as going to the play-offs before its relegation is certain (it is right at the end of the season). Some clubs have small squads.
- **Romania, where it differs:** clubs still level after every tie-break keep a fixed order (in reality they play a deciding match). The Cupa Romaniei is a plain knockout (the real cup has a group stage). There are no licensing rules, so any club can be promoted or play in Europe (CSA Steaua can go up; in reality it may not). Who goes up from Liga II, and who meets 13th and 14th, comes from the game's simulation of divisions that are not played. The super cup is not played. The game records FCSB 4th in 2025/26 (really 8th), so that the four real clubs play in Europe in the first season.
- **Kosovo's league** is never played, so the same Kosovan clubs qualify for Europe every season.

Full list: <https://cm0304-modern.github.io/cm0304-modern/known-issues>

## Bugs

Report problems with the issue forms. For crashes please attach a minidump: <https://cm0304-modern.github.io/cm0304-modern/report-a-bug>
