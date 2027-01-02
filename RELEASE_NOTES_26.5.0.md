**NEW GAME REQUIRED.** 26.5.0 replaces the whole database. Saves made with 26.4.1 or earlier are not supported.

# CM 03/04 Modern 26.5.0

A fan-made, unofficial update that brings Championship Manager 03/04 (4.1.5) into the **2026/27** football world. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable, data files, a small update helper and a speed-up runtime library, and no other game files.

26.5.0 is a **complete installer**: it contains the full database and every change, so you can install it straight onto a CM 03/04 4.1.5 game. You do **not** need to install another version first. It is the 2026/27 game.

**It is slower than 26.4.1, and you will notice.** The database is far bigger, so the game has much more to process every day. The figures are under "Known" below. Tick fewer nations if it is too much; we have not measured how much that saves.

## What was tested

The game tests below ran under Wine. On real Windows, we checked that the Start Menu news downloads and scrolls.

- **This installer:** the automated installer checks passed (90 of 90, including the upgrade from 26.4.1 and the uninstall back to the original files). With the installed copy, one game with all 33 nations and a Large database (Arsenal, on holiday) ran from 12 July 2026 to 1 August 2027 without a crash. Promotions and relegations match the final tables and play-offs; Brazil's Série C could not be checked in full. No second season was played. The build just before it, which lacked only the Start Menu news and the change for Norway, Iceland and Liechtenstein, created and saved a new game with England only, without a crash: in that game Manchester City starts with £451 million, sportsmanship and temperament are no longer shifted by region, and Montenegro is in the Euro 2028 qualifying draw. Two things were not checked in the game: the limit of 200 different characters in the Start Menu news, and the effect of the change for the three nations. With an earlier game program, a saved game loaded and the three European cups showed their header colours. A build before that, which also lacked the fix for those colours, created a new game with Turkey only. An earlier build, which also lacked the fixes for clubs outside your leagues and for goalkeepers, created a new game with England only. With the fixed game program, a saved game loaded and the page of a club from a league that was not ticked opened.
- **Test builds before it:** an earlier game with all 33 nations also ran from 12 July 2026 to 1 August 2027 without a crash, and all 100 league tables we checked were correct. The competition faults found in that season were fixed afterwards, and the fixes were seen working in replays of parts of the season.
- **Not tested:** playing with this installer on Windows; a second season; loading a saved game with this installer; the day of an agreed transfer; the change to last season's places in a running game (it was checked with the results of a played season).

## Changelog

### Fixed

- **Select All.** Creating a game with every nation ticked crashed when we tried it in 26.4.1. It now works.
- **Argentina.** Relegation now hits the bottom of the 30-club league, by the game's own rule: on points averages the last two go down and the two above them go to a play-off. (In real life two clubs go down and there is no play-off.)
- **Games without Romania.** In test builds of this version, creating a game with Romania unticked could crash. That is fixed.
- **Clubs outside your leagues.** In test builds of this version, a click on a club from a league you had not ticked did nothing. The club's page opens again.
- **Goalkeepers.** In test builds of this version, the squad list read "GK C" for a goalkeeper. It reads "GK" again.
- **European cups.** In test builds of this version, the headers of the Champions League, Europa League and Conference League had the wrong colours. They are dark blue, orange and green again.
- **Italy's Serie C and Brazil's Série B.** Last season's places are saved correctly.
- **European places.** Sweden's cup winner gets its place, and Spain and France keep their Conference League play-off club in the second season.
- **Club money.** In a new game, the game used to cut or replace the money of rich clubs: Manchester City started with £23 million instead of about £470 million. Rich clubs now start with their Football Manager 27 balance, give or take 10 %, rarely up to about 20 %.
- **Montenegro.** In test builds of this version, Montenegro was left out of European qualifying, and Great Britain and Crimea took part. Montenegro is back in, and those two are out.
- **Norway, Iceland and Liechtenstein.** In test builds of this version, their players counted as non-EU for work permits and foreign-player limits. They count as EU players, as the EEA rules have it. This needs a new game.
- **Last season's places after play-offs.** Clubs that had been in play-offs could be saved with a wrong place, for example in Spain's Second Division B. The final league table now counts.
- **Africa Cup of Nations 2025.** Senegal is listed as champion.

### Added

- **Players and staff.** About 355,000 players (236,000 in 26.4.1) and about 155,000 staff and referees (97,000), at about 17,000 clubs, from Football Manager 27.
- **Fuller profiles.** Place of birth, squad numbers, spoken languages with their level, and more than one other nationality where Football Manager 27 has them.
- **Careers.** About 320,000 players have a career history (200,000 in 26.4.1).
- **Past winners.** About 72,000 entries in about 3,700 competitions (17,000 in 590).
- **Day one.** About 1,500 players start the game injured and about 9,000 are on loan.
- **Agreed transfers.** 72 players who have already agreed a move are set to join their new club on the real day.
- **Start Menu news.** The Start Menu ticker now shows news from the project: at each start the game downloads a small file (`ticker.json`) from the project's public GitHub page. Without a connection you see the welcome line as before. There is no switch to turn this off.

### Changed

- **Clubs, squads and stadiums outside the playable nations** now come from Football Manager 27 too.
- **Position ratings** are exactly those of Football Manager 27.
- **Sportsmanship and temperament.** In a new game, the game used to shift these two values by the region a person comes from. New games now keep Football Manager 27's values for about 96 % of players; the rest are a point or two off.
- **Very old and very young people** keep their real birth dates.
- **The player search of computer clubs is faster.** It cut the processor time of two test weeks by 27 %, compared with the same build without it.
- The version label is now 26.5.0. `cm0304.exe` and all database, history and coefficient files in `data\db` change; the other files are identical to 26.4.1.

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

## Install

You need a CM 03/04 installation updated to 4.1.5 (the official 4.1.5 patch, or a no-CD exe: any exe works) on Windows 10 or 11. The game folder must contain `cm0304.exe` and `data\db` with the four database files. Close the game and the editor first.

1. Download the installer below.
2. Run it and accept the administrator prompt. Windows may warn about an unknown publisher (SmartScreen): the installer is not code-signed.
3. Choose the folder containing `cm0304.exe` and let setup finish.

**Upgrading from any other 26.x version:** run the new installer on the same game folder, then start a **new game**. The installer does not touch your saves, but saves made with 26.4.1 or earlier are not supported in 26.5.0. To finish an old game first, keep your version until you are done, or install 26.5.0 into a copy of your game folder.

**Going back to 26.4.1:** run `Uninstall CM 03-04 26.5.0.exe` first, then the 26.4.1 installer.

**Uninstall:** originals are backed up to `backup_pre_v25` in your game folder (an old backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking). Run `Uninstall CM 03-04 26.5.0.exe` in the game folder, or the setup with `/uninstall`. It restores everything, then removes the backup folder and the uninstaller itself.

## Checksum

`CM0304-Modern-26.5.0-Setup.exe` (118,297,088 bytes)

SHA-256: `B58B411447A72F54583DD00D1944BB5BAD10CC8EB4823406ED1462DC242ED3AF`

Check it with PowerShell: `Get-FileHash .\CM0304-Modern-26.5.0-Setup.exe`

## Known issues

- 12 nations are not selectable (Kosovo, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore). Their clubs exist as foreign clubs.
- Wages and prize money are not Football Manager 27's.
- The Russian league also limits foreign players on the pitch to eight; this game's rule system can only limit the registered squad (13), which is applied. Israeli clubs' exemptions are not modelled; the eight-foreigner limit is.
- The European places of 2026/27 are worked out from the real 2025/26 results; a few clubs can differ from the real lists.
- **The game is slower than 26.4.1, and you will notice.** The database is far bigger. With all 33 nations and a Large database our test machine needed about 17 minutes to create the game and about nine and a half hours for one season on holiday. A save took 257 MB at the start and 425 MB after one season.
- The faster player search can now and then make a computer club choose another loan player, or the manager speculation news name another man, than the slower search would have.
- **Argentina's relegation is the game's own rule, not the real one.** On points averages the last two clubs go down and the two above them go to a play-off. In real life the last club of the annual table and the last of the averages go down, without a play-off.
- 32 players on loan who have agreed a later move are left out of the agreed transfers.
- Careers leave out spells at clubs the game does not have.
- Wages and the economy are not Football Manager 27's. Past award winners are not updated. Women's football is not included.

Full list: <https://cm0304-modern.github.io/cm0304-modern/known-issues>

## Bugs

Report problems with the issue forms. For crashes please attach a minidump: <https://cm0304-modern.github.io/cm0304-modern/report-a-bug>
