# CM 03/04 Modern 26.2.0

A fan-made, unofficial update that brings Championship Manager 03/04 (4.1.5) into the **2026/27** football world. Not affiliated with or endorsed by the original developers or publishers. The installer contains a modified game executable, data files, a small update helper and a speed-up runtime library, and no other game files.

26.2.0 is a **complete installer**: it contains the full database and every change, so you can install it straight onto a CM 03/04 4.1.5 game. You do **not** need to install 25.x first. **It is the 2026/27 game**: saves made with 25.x or earlier versions do not load in it. The 2025/26 game (25.x) stays available on the Releases page and is not changed by this release.

## Changelog

### Added

- **Random youth tournaments.** About four to five times a season a youth tournament for boys of one age group (Under-15, Under-16, Under-17 or Under-18, i.e. boys aged 14 to 17) is held in a city of the country of the club you manage. You get an offer in your news with the buttons Send best scout, Send best 2 scouts, Send best 3 scouts, Send all free scouts and Do not send (which of them appear depends on how many of your scouts are free; with one free scout the button reads Send scout). The offer names your best free scout and the tournament dates; if you do not answer within two days it lapses. The scouts you send are away until the return date, which is the day after the last tournament day, and do not scout for you meanwhile; only free scouts leave, scouts that are busy with a search of their own are not touched. More scouts raise the chance of a find, but each extra scout adds less than the one before, and a tournament can end with nobody found even when many scouts were sent.
- **The result.** On the return date a result news item tells you what the scouts found: a good prospect, a very good prospect or a wonderkid, or nobody worth following. The best scout you sent decides how good the boy is. A boy found is a free young player of exactly the age of the tournament, with no club, and his profile is fully open to you. For him you can click **Sign him** (he joins your first-team squad at once on the game's default contract, with no transfer fee) or **Not now**; later you can still sign him from his player screen (Actions > Approach To Sign, then make the contract offer: he signs at the next step of the game on the default contract, again with no fee).
- **Holidays.** If a tournament comes up while you are on holiday, or an offer would lapse during your holiday, your assistant manager answers it for you: he sends your best free scout (one scout) and tells you in a message. If no scout is free the offer simply expires.
- Youth tournaments are for single-player games: with two or more human managers they are switched off. They work for the club you manage; if you change club, a waiting offer is cancelled, the scouts away are released and the new club gets its own offers.

### Changed

- The version label is now 26.2.0. Only `cm0304.exe` changes; the database files, the career histories, the coefficient files, the screens and the Contributors list are identical to 26.1.2.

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

## Install

You need a CM 03/04 installation updated to 4.1.5 (the official 4.1.5 patch, or a no-CD exe: any exe works) on Windows 10 or 11. The game folder must contain `cm0304.exe` and `data\db` with the four database files. Close the game and the editor first.

1. Download the installer below.
2. Run it and accept the administrator prompt. Windows may warn about an unknown publisher (SmartScreen): the installer is not code-signed.
3. Choose the folder containing `cm0304.exe` and let setup finish.

**Upgrading from 26.1.2 or any other 26.x version, or reinstalling:** run the new installer on the same game folder. Only `cm0304.exe` is replaced; your saves are not touched.

**Upgrading from 26.0.6 or earlier:** run the installer as before, then start a new game to get the data of 26.1.x.

**Going back to 26.1.2:** run `Uninstall CM 03-04 26.2.0.exe` first, then the 26.1.2 installer. A copy back by hand must restore `cm0304.exe` from the 26.1.2 installer.

**Uninstall:** originals are backed up to `backup_pre_v25` in your game folder (an old backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking). Run `Uninstall CM 03-04 26.2.0.exe` in the game folder, or the setup with `/uninstall`. It restores everything, then removes the backup folder and the uninstaller itself.

## Checksum

`CM0304-Modern-26.2.0-Setup.exe` (46,521,344 bytes)

SHA-256: `B6822B8CBFC46707173E6F762A106723BCAB3A0B7284233B3E394D71ECA0C52C`

Check it with PowerShell: `Get-FileHash .\CM0304-Modern-26.2.0-Setup.exe`

## Known issues

- 12 nations are not selectable (Serbia and Montenegro, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore). Their clubs exist as foreign clubs, with rosters from the older Football Manager 26 data.
- Lower-division clubs that have no page in the new database keep the facts of the older database. About 14,000 young, low-profile players have estimated attributes: the new database holds none for them until a game starts.
- The economy (wages, prize money) is unchanged. Some clubs have generated squads and some clubs have no manager. Reserve, B and youth teams get their players only where the club already has such a team in the game database; at other clubs these players stay in the first-team squad. Squad numbers are not set.
- Competition histories are updated for the 30 nations (see the changelog); the histories of other competitions are still the original ones from 2003.
- The Russian league also limits foreign players on the pitch to eight; this game's rule system can only limit the registered squad (13), which is applied. Israeli clubs' exemptions (players with six seasons in Israel, Jewish players, players married to Israelis) are not modelled; the eight-foreigner limit is.
- The European places of 2026/27 are worked out from the real 2025/26 results; a few clubs can differ from the real lists.
- Creating a new game with many nations takes several minutes (10 to 12 minutes with all 30 nations on our test machine).
- A boy found at a tournament can show uneven attributes and a low morale on his profile and has no squad number yet.
- After a tournament the game's own warning "Current search is not saved" can appear when you assign a scout who went there to Youth Players again.
- On the contract screen of Approach To Sign the game shows a signing-on fee and wage as it does for any free player; a boy found at a tournament is signed on the default contract and no fee is charged.
- If you press Simulate on the day a holiday ends, the game can still treat that night as holiday and your assistant manager answers a tournament that comes up.
- Not in this release: African competitions.

Full list: <https://cm0304-modern.github.io/cm0304-modern/known-issues>

## Bugs

Report problems with the issue forms. For crashes please attach a minidump: <https://cm0304-modern.github.io/cm0304-modern/report-a-bug>
