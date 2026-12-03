# CM 03/04 Modern 26.1.0

A fan-made, unofficial update that brings Championship Manager 03/04 (4.1.5) into the **2026/27** football world. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable, data files, a small update helper and a speed-up runtime library, and no other game files.

26.1.0 is a **complete installer**: it contains the full database and every change, so you can install it straight onto a CM 03/04 4.1.5 game. You do **not** need to install 25.x first. **It is the 2026/27 game**: saves made with 25.x or earlier versions do not load in it. The 2025/26 game (25.x) stays available on the Releases page and is not changed by this release.

## Changelog

### Fixed

- **Sorting the association coefficients by EPS now keeps the rows without an EPS value at the bottom.** The country screen shows '-' for a nation that has not yet played a 2026/27 European match, so it has no single-season rank. In 26.1.0 those rows sorted to the top in both directions (the stock comparator reads their rank as 0); a comparator hook now returns them last whichever way the column is sorted, and every other column keeps the stock order (CMR-335).
- **People the Football Manager 27 database does not rate no longer appear with top-of-the-world ability.** For a lower-league player or a part-time coach the database often holds no ability value at all and only one or two rated attributes. The import estimated the ability from those few ratings, so a 23-year-old defender at Cemaes Bay and a 17-year-old at Cheltenham Town both came out at 188 of 200 - higher than Erling Haaland - and about 170 club and unattached staff, from a physiotherapist at a Norwegian amateur club to a technical director in the Dutch lower leagues, came out between 185 and 195 (CMR-338). About 5,450 such people now take a value grounded in the data instead: a player who is not rated takes the same conservative 40 of 200 as every other unrated player, and a staff member takes his reputation on the same 0-200 scale, never zero. The famous names that do have real Football Manager ratings are unchanged (Haaland 188, Mbappe 192, Klopp 190, Guardiola 190), and the two names this started from (Ben Amos, Mark Barber) are 40.
- **A play-off no longer overwrites the league position the game stores for a team.** The routine that records a team's final position in a competition (CMR-333) was first restricted to league competitions, but the real 2026-27 season showed the play-off reaching it as the league competition itself: the game models a play-off as a stage inside the league, and at the play-off final it writes the play-off status codes (2 = winner, 3 = loser) into the league table for the four entrants just before the record is stamped. The type test therefore passed, and the winner was stored as 3rd, the three losers as 4th, with positions 5-7 missing (Championship, League One, League Two and Belgium's divisions 2 and 3; the Premier League, which has no play-off, was unaffected). The record now runs only for a league competition whose table is COMPLETE - every entry holds a distinct position 0..n-1 - so a table carrying play-off status codes stores nothing and each club keeps the league position its own complete table gave it. Proven on the loaded real world, with the game's own competition objects: the League Two object stamps 24 of 24 clubs correctly from its real table, and with the four entrants' entries set to the live status codes it stores 3/4 on the earlier build and nothing at all on this one; the Premier League object stamps 20 of 20 in both cases. This supersedes the previous "league competitions only" rule, which did not fix a real season.
- **The foreign-player rules now follow the 2026/27 regulations.** England, Scotland, Wales and Northern Ireland are no longer counted as EU nations after Brexit, so a British player takes a non-EU place in the leagues that limit non-EU players (Spain, Italy, France, Greece, Turkey). The Czech league may field one player from outside the EU/EEA per match (it was five), Greece may register seven non-EU players (it was six), the Israeli Premier League allows eight foreign players per team (it was five), and Argentina now has a six-player foreign registration limit and may field five in a match (it had no registration limit and four in a match). Russia keeps its 13 registered foreign players: the current Russian rule also limits eight on the pitch, which this game's rule system cannot express, so only the registration limit is applied (CMR-339).

### Added

- **Today's newspapers and websites.** 144 national newspapers and news websites of the 28 fully updated nations are now in the database (for example Kicker and Bild for Germany, Marca and AS for Spain, Gazzetta dello Sport and Corriere dello Sport for Italy, L'Équipe for France, A Bola and Record for Portugal, Fanatik and Sabah for Turkey, The Athletic and The Guardian for England). The game's media list now holds 213 entries instead of the 69 of 2003. They appear where the game shows media (news items about a story, for example); the exact wording on the news screen was not checked for this release.
- **The UEFA association coefficients screen is new.** It replaces the stock table with our own: position, nation, the running season 2026/27, the number of clubs that have entered Europe this season, the points of the three competitions for that season, the five completed seasons 2021/22 to 2025/26, the total at three decimals, and the two current extra-place (EPS) ranks highlighted. The running-season figures are read from the game while it runs (in a fresh game on 19 July 2026: Croatia 2.000 with one entrant, Romania 2.000 with two, Hungary 1.500, England and Spain already marked as the two EPS places of 2025/26). England's total is 119.519.

### Changed

- **Player career histories are in the game's order.** The history files held each season's clubs in the order of the old import; the History screen lists a chain oldest season first and, inside a season, in the order the player played for the clubs (a mid-season move shows the club he left at the bottom of the pair). That order now comes from the player's career rows of the Football Manager 27 database: 35,008 of the 115,588 career chains were reordered, no row was added, removed or changed (for example Haaland 2018 now reads Molde FK then SV Salzburg and 2019 SV Salzburg then Borussia Dortmund; Ronaldo 2021 Juventus then Manchester United; Salah 2014 Chelsea then Fiorentina). The order was verified against the files, not on the screen (see the verification status).
- **Every nation with referees now has at least 16 of them.** Where the database held fewer, the remaining slots were filled first from the Football Manager 27 referees (real name and date of birth) and then with names from the nation's own name list. The number of officials rises from 4,835 to 5,522 (+14 %); 65 nations were filled, 687 officials added (122 of them real Football Manager 27 referees). The added referees have no ability values in the database (all zero), so the game generates their ratings, as it already does for the stock referees; that behaviour was not re-checked for this release.
- **The UEFA club coefficients screen** now lists the top 100 clubs (it was the top 200) plus, directly under them as row 101, your own club when it is not in the top 100. The total column is the club's own five-season points; the 20 % association floor is no longer shown as if it were the club's points, and clubs with no points in the five seasons no longer appear as filler rows. The screen title is "UEFA Club Coefficients". Checked live: 1st FC Bayern 147.500, 100th Sheriff 20.000, 101st Barnet 0.000 in a new game.
- The version label is now 26.1.0. The game programme is 26.0.6 plus the play-off position fix, the two coefficient screens and the 2026/27 foreign-rule corrections; all other screens, the interface files, the update helper, the speed-up library and the 13 removed competitions are unchanged from 26.0.6. The database files are rebuilt: the people, server, language and client database and the three career-history files.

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

## Install

You need a CM 03/04 installation updated to 4.1.5 (the official 4.1.5 patch, or a no-CD exe: any exe works) on Windows 10 or 11. The game folder must contain `cm0304.exe` and `data\db` with the four database files. Close the game and the editor first.

1. Download the installer below.
2. Run it and accept the administrator prompt. Windows may warn about an unknown publisher (SmartScreen): the installer is not code-signed.
3. Choose the folder containing `cm0304.exe` and let setup finish.

**Upgrading from 26.0.6, or reinstalling:** run the new installer on the same game folder. `cm0304.exe` (version label, the play-off fix and the two coefficient screens), the people, server, language and client database, the three career-history files (`pl_hist_dt.dat`, `pl_hist_id.dat` and `pl_hist_index.dat` in `data\db`) and the club coefficient files are replaced; your old saves are not touched.

**Upgrading from 26.0.5 or earlier:** run the installer as before, then start a new game.

**Going back to 26.0.6:** run `Uninstall CM 03-04 26.1.0.exe` first, then the 26.0.6 installer. A copy back by hand must restore `cm0304.exe` and the four database files (`people_db.dat`, `server_db.dat`, `lang_db.dat`, `client_db.dat`), all three career-history files and the two coefficient files; the exe alone is not enough.

**Uninstall:** originals are backed up to `backup_pre_v25` in your game folder (an old backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking). Run `Uninstall CM 03-04 26.1.0.exe` in the game folder, or the setup with `/uninstall`. It restores everything, then removes the backup folder and the uninstaller itself.

## Checksum

`CM0304-Modern-26.1.0-Setup.exe` (46,488,576 bytes)

SHA-256: `092C13CFEB6FF16A31148B7A9D4745DB72C3F5D9D9A1F0ABA9254E418FB74483`

Check it with PowerShell: `Get-FileHash .\CM0304-Modern-26.1.0-Setup.exe`

## Known issues

- 12 nations are not selectable (Serbia and Montenegro, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore). Their clubs exist as foreign clubs, with rosters from the older Football Manager 26 data.
- Lower-division clubs that have no page in the new database keep the facts of the older database. About 14,000 young, low-profile players have estimated attributes: the new database holds none for them until a game starts.
- The economy (wages, prize money) is unchanged. Some clubs have generated squads and some clubs have no manager. Reserve, B and youth teams get their players only where the club already has such a team in the game database; at other clubs these players stay in the first-team squad. Squad numbers are not set.
- Competition histories are updated for the 30 nations (see the changelog); the histories of other competitions are still the original ones from 2003.
- The Russian league also limits foreign players on the pitch to eight; this game's rule system can only limit the registered squad (13), which is applied. Israeli clubs' exemptions (players with six seasons in Israel, Jewish players, players married to Israelis) are not modelled; the eight-foreigner limit is.
- The European places of 2026/27 are worked out from the real 2025/26 results; a few clubs can differ from the real lists.
- Creating a new game with many nations takes several minutes (10 to 12 minutes with all 30 nations on our test machine).
- The database changes (career order, media, referees) appear in a new game; an existing save keeps the data it was created with. Loading a save of 26.0.6 with 26.1.0 was not re-tested for this release.
- Not in this release: African competitions.

Full list: <https://cm0304-modern.github.io/cm0304-modern/known-issues>

## Bugs

Report problems with the issue forms. For crashes please attach a minidump: <https://cm0304-modern.github.io/cm0304-modern/report-a-bug>
