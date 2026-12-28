NEW GAME REQUIRED: Most of the new data (free agents, reputations, join dates, contract start dates, hidden attributes, favoured and disliked clubs and people, club balances) appears only in a new game. In a game saved with 26.4.0 the squad registration fix stops further registration losses.

# CM 03/04 Modern 26.4.1

A fan-made, unofficial update that brings Championship Manager 03/04 (4.1.5) into the **2026/27** football world. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable, data files, a small update helper and a speed-up runtime library, and no other game files.

26.4.1 is a **complete installer**: it contains the full database and every change, so you can install it straight onto a CM 03/04 4.1.5 game. You do **not** need to install 25.x first. **It is the 2026/27 game.** Most of the new data appears only in a new game; in a game saved with 26.4.0 the squad registration fix stops further losses. The 2025/26 game (25.x) stays available on the Releases page and is not changed by this release.

## What was tested

All game tests ran under Wine, not on Windows.

- **This installer:** the automated installer checks passed (90 of 90, including the upgrade from 26.4.0 and the uninstall back to the original files).
- **A new game, with this installer's files:** England and France, managing Brighton. Mitoma's contract showed `Started 20.10.2023` and Haaland's `17.1.2025`. The message to register European players came with the list already filled in; the list was submitted and the game played on to 23 July with no error message.
- **Saving and loading that game:** it was saved, quit, started again, loaded and played on to 29 July.
- **With the previous build of this installer** (same game programme and history files; only the contract start dates in the database differ):
  - Sancho, Icardi, Zaha, Pogba and Martial had no club on the first day.
  - One player's history and the Brighton finance screen (balance €141M, no loans) were looked at.
  - A copy of a game saved with 26.4.0 loaded and played on for one day.
  - All 22,919 players in a saved new game had all five hidden attributes between 1 and 20, also where the database leaves them blank.
- **Swapping a player in the registration list** was tried with the same game programme on an earlier database.
- **Not tested:** native Windows; more than ten days of play, so no matches of your own club, no season end and no second season; favourites and disliked entries beyond the two players looked at.

Where the game differs from the real rules is listed under Known issues.

## Changelog

### Fixed

- **European squads no longer become ineligible (`Ine`) in the middle of a season** (GitHub #30 and #33). The game could remove every European squad registration during a season; only the clubs that had to qualify got theirs back. The cause was our own earlier change to squad registration. In a saved game the fix stops further registration losses.

### Added

- **Free agents.** Players without a club in the Football Manager 27 data are now in the database (95,083 of them). The better-known ones (current ability 100 or more, potential 130 or more, or world reputation 60 or more: 2,707 players, among them Jadon Sancho, Mauro Icardi, Paul Pogba, Anthony Martial and Wilfried Zaha) are in every new game, whichever nations you pick. The others appear only as far as the game's usual rule keeps them.
- **Many more career histories.** About 200,000 players have one (about 115,000 in 26.4.0). The new rows are Football Manager 27's. Careers that were already there stay, except that the order of two clubs within one season can differ. Staff have none.
- **Favoured and disliked clubs and people** of players and staff, from Football Manager 27 (about 136,000 entries on about 61,000 people).

### Changed

- **Player reputations** are Football Manager 27's; where it holds none, the previous value stays.
- **Join dates** are Football Manager 27's for about 137,000 of the 141,000 players at clubs.
- **Contract start dates** ("Started") are Football Manager 27's signing dates for signings up to 20 May 2026, about 98,000 of the 141,000 players at clubs. The game cannot show a later one. Before, the game made many of these dates up.
- **Hidden attributes** (Consistency, Dirtiness, Important Matches, Injury Proneness, Versatility) are Football Manager 27's; where it holds none the database leaves the value blank and the game picks one itself in a new game. Many personalities come from Football Manager 27 too.
- **Club balances** are Football Manager 27's: many clubs have far more money than before, some have less. The bank loans carried over from the 2003 database are removed. No wages were taken from Football Manager 27: wages and prices are as before.
- When a new game asks your club to register its European squad for the qualifying rounds, the list is already filled in and you can change it.
- The version label is now 26.4.1. `cm0304.exe`, `people_db.dat`, `server_db.dat` and the three history files in `data\db` change and are larger; the other files are identical to 26.4.0.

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

## Install

You need a CM 03/04 installation updated to 4.1.5 (the official 4.1.5 patch, or a no-CD exe: any exe works) on Windows 10 or 11. The game folder must contain `cm0304.exe` and `data\db` with the four database files. Close the game and the editor first.

1. Download the installer below.
2. Run it and accept the administrator prompt. Windows may warn about an unknown publisher (SmartScreen): the installer is not code-signed.
3. Choose the folder containing `cm0304.exe` and let setup finish.

**Upgrading from 26.4.0 or any other 26.x version, or reinstalling:** run the new installer on the same game folder. The installer does not touch your saves. Start a new game to get the free agents, the new reputations, join dates, contract start dates, hidden attributes, favoured and disliked clubs and people, and the club balances without the old loans. Career histories are read from the history files when a game is loaded, so a saved game is expected to show the new ones for players it already had (worked out from the game's code, not checked on screen).

**Going back to 26.4.0:** run `Uninstall CM 03-04 26.4.1.exe` first, then the 26.4.0 installer.

**Uninstall:** originals are backed up to `backup_pre_v25` in your game folder (an old backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking). Run `Uninstall CM 03-04 26.4.1.exe` in the game folder, or the setup with `/uninstall`. It restores everything, then removes the backup folder and the uninstaller itself.

## Checksum

`CM0304-Modern-26.4.1-Setup.exe` (57,187,328 bytes)

SHA-256: `6E4697F404FF22A374F096C0E0C247D31D84C331A8EC01E2C917472130D8389C`

Check it with PowerShell: `Get-FileHash .\CM0304-Modern-26.4.1-Setup.exe`

## Known issues

- 12 nations are not selectable (Kosovo, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore). Their clubs exist as foreign clubs; apart from Kosovo's, their rosters are from the older Football Manager 26 data.
- Lower-division clubs that have no page in the new database keep the facts of the older database. About 14,000 young, low-profile players have estimated attributes: the new database holds none for them until a game starts.
- Wages and prize money are unchanged while club balances are now Football Manager 27's, so rich clubs have far more money in the bank than before. Some clubs have generated squads and some clubs have no manager. Reserve, B and youth teams get their players only where the club already has such a team in the game database; at other clubs these players stay in the first-team squad. Squad numbers are not set.
- Competition histories are updated for the nations with playable leagues; the histories of other competitions are still the original ones from 2003.
- The Russian league also limits foreign players on the pitch to eight; this game's rule system can only limit the registered squad (13), which is applied. Israeli clubs' exemptions (players with six seasons in Israel, Jewish players, players married to Israelis) are not modelled; the eight-foreigner limit is.
- The European places of 2026/27 are worked out from the real 2025/26 results; a few clubs can differ from the real lists.
- Creating a new game with many nations takes several minutes (10 to 12 minutes with 30 nations on our test machine).
- Some players still show a "Started" date the game chose (often 2.1.2025, 4.1.2024 or 5.1.2023), or their join date.
- Because of the later contract dates, about 10,000 more players count as inside their protected contract period (the first three years of a contract, two for a player signed at 28 or older), so fewer show as "Unprotected" in the player search.
- About 24,000 free agents and 12,000 players at clubs still have no career history.
- Unemployed staff are still not complete: 12,456 of them are not in the game.

Full list: <https://cm0304-modern.github.io/cm0304-modern/known-issues>

## Bugs

Report problems with the issue forms. For crashes please attach a minidump: <https://cm0304-modern.github.io/cm0304-modern/report-a-bug>
