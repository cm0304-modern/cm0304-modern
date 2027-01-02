# Changelog

## 26.5.1

**Fixed**

- **Work permits.** A player whose second or further nationality is English, Scottish, Welsh, Northern Irish or Irish no longer needs a work permit at clubs of those five countries. Before, only the first nationality counted: Alex Iwobi (Nigerian and English) needed a permit at Fulham. This also covers a nationality the game itself gives a player after years in the country. About 700 players at those clubs are affected in a new game. All other non-EU players still need a permit.
- **17 missing players.** 17 players of 26.4.1 were missing in 26.5.0. They are back, as free agents. This needs a new game.

**Changed**

- **The update notice can no longer be turned off.** At most once a day, when you start the game, a small helper asks GitHub whether a newer version is out, and shows a window only if there is one. It sends nothing about you and downloads nothing. Many players stayed on an old version without knowing it and reported errors that were already fixed. If you had turned the notice off, or had told it to skip a version, this version turns it on again. The installer still accepts `/noupdatecheck`, but ignores it.
- The version label is now 26.5.1. `cm0304.exe`, `CM0304-UpdateCheck.exe`, `people_db.dat`, `server_db.dat` and the three career history files in `data\db` change; the other files are identical to 26.5.0.

**26.5.1 is a small update of 26.5.0. Your 26.5.0 saves load; you do not need a new game.** Only the 17 players who are back need one. Saves made with 26.4.1 or earlier are not supported. It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike.

**What was tested.** The automated installer checks passed (91 of 91, including the upgrade from 26.5.0 and the uninstall back to the original files). Under Wine, with this installer: a new game with England only (Fulham, 19 July 2026), in which Alex Iwobi has no Work Permit line, Moises Caicedo (Ecuadorian only) still has it, and a contract could be offered to the free agent Ovie Ejaria (Nigerian and English) with no permit mentioned. A game saved with 26.5.0 (all 33 nations) loaded, and one player's career was shown correctly in it. The work permit rule was also run outside the game over all combinations of nationalities.

**Not tested:** playing on with this version, neither a new game nor the loaded one; the moment a saved player loses the old Work Permit line; the 17 players on screen; a new game with all nations; the update notice window of this version on Windows. The full season we played was on 26.5.0. Installer: `CM0304-Modern-26.5.1-Setup.exe`, 118,298,112 bytes, SHA-256 `62766065FBE094EEB4B0DBF40CDD037623CF7EEE26D83CBE07A7A87BB38B73C4`.

## 26.5.0

**Fixed**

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

**Added**

- **Players and staff.** About 355,000 players (236,000 in 26.4.1) and about 155,000 staff and referees (97,000), at about 17,000 clubs, from Football Manager 27.
- **Fuller profiles.** Place of birth, squad numbers, spoken languages with their level, and more than one other nationality where Football Manager 27 has them.
- **Careers.** About 320,000 players have a career history (200,000 in 26.4.1).
- **Past winners.** About 72,000 entries in about 3,700 competitions (17,000 in 590).
- **Day one.** About 1,500 players start the game injured and about 9,000 are on loan.
- **Agreed transfers.** 72 players who have already agreed a move are set to join their new club on the real day.
- **Start Menu news.** The Start Menu ticker now shows news from the project: at each start the game downloads a small file (`ticker.json`) from the project's public GitHub page. Without a connection you see the welcome line as before. There is no switch to turn this off.

**Changed**

- **Clubs, squads and stadiums outside the playable nations** now come from Football Manager 27 too.
- **Position ratings** are exactly those of Football Manager 27.
- **Sportsmanship and temperament.** In a new game, the game used to shift these two values by the region a person comes from. New games now keep Football Manager 27's values for about 96 % of players; the rest are a point or two off.
- **Very old and very young people** keep their real birth dates.
- **The player search of computer clubs is faster.** It cut the processor time of two test weeks by 27 %, compared with the same build without it.
- The version label is now 26.5.0. `cm0304.exe` and all database, history and coefficient files in `data\db` change; the other files are identical to 26.4.1.

**26.5.0 replaces the whole database with a far bigger one from Football Manager 27. It needs a new game.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike.

**What was tested.** The game tests below ran under Wine. On real Windows, we checked that the Start Menu news downloads and scrolls. **This installer:** the automated installer checks passed (90 of 90, including the upgrade from 26.4.1 and the uninstall back to the original files). With the installed copy, one game with all 33 nations and a Large database (Arsenal, on holiday) ran from 12 July 2026 to 1 August 2027 without a crash. Promotions and relegations match the final tables and play-offs; Brazil's Série C could not be checked in full. No second season was played. The build just before it, which lacked only the Start Menu news and the change for Norway, Iceland and Liechtenstein, created and saved a new game with England only, without a crash: in that game Manchester City starts with £451 million, sportsmanship and temperament are no longer shifted by region, and Montenegro is in the Euro 2028 qualifying draw. Two things were not checked in the game: the limit of 200 different characters in the Start Menu news, and the effect of the change for the three nations. With an earlier game program, a saved game loaded and the three European cups showed their header colours. A build before that, which also lacked the fix for those colours, created a new game with Turkey only. An earlier build, which also lacked the fixes for clubs outside your leagues and for goalkeepers, created a new game with England only. With the fixed game program, a saved game loaded and the page of a club from a league that was not ticked opened. **Test builds before it:** an earlier game with all 33 nations also ran from 12 July 2026 to 1 August 2027 without a crash, and all 100 league tables we checked were correct. The competition faults found in that season were fixed afterwards, and the fixes were seen working in replays of parts of the season.

**Not tested:** playing with this installer on Windows; a second season; loading a saved game with this installer; the day of an agreed transfer; the change to last season's places in a running game (it was checked with the results of a played season). Installer: `CM0304-Modern-26.5.0-Setup.exe`, 118,297,088 bytes, SHA-256 `B58B411447A72F54583DD00D1944BB5BAD10CC8EB4823406ED1462DC242ED3AF`.

## 26.4.1

**Fixed**

- **European squads no longer become ineligible (`Ine`) in the middle of a season** (GitHub #30 and #33). The game could remove every European squad registration during a season; only the clubs that had to qualify got theirs back. The cause was our own earlier change to squad registration. In a saved game the fix stops further registration losses.

**Added**

- **Free agents.** Players without a club in the Football Manager 27 data are now in the database (95,083 of them). The better-known ones (current ability 100 or more, potential 130 or more, or world reputation 60 or more: 2,707 players, among them Jadon Sancho, Mauro Icardi, Paul Pogba, Anthony Martial and Wilfried Zaha) are in every new game, whichever nations you pick. The others appear only as far as the game's usual rule keeps them.
- **Many more career histories.** About 200,000 players have one (about 115,000 in 26.4.0). The new rows are Football Manager 27's. Careers that were already there stay, except that the order of two clubs within one season can differ. Staff have none.
- **Favoured and disliked clubs and people** of players and staff, from Football Manager 27 (about 136,000 entries on about 61,000 people).

**Changed**

- **Player reputations** are Football Manager 27's; where it holds none, the previous value stays.
- **Join dates** are Football Manager 27's for about 137,000 of the 141,000 players at clubs.
- **Contract start dates** ("Started") are Football Manager 27's signing dates for signings up to 20 May 2026, about 98,000 of the 141,000 players at clubs. The game cannot show a later one. Before, the game made many of these dates up.
- **Hidden attributes** (Consistency, Dirtiness, Important Matches, Injury Proneness, Versatility) are Football Manager 27's; where it holds none the database leaves the value blank and the game picks one itself in a new game. Many personalities come from Football Manager 27 too.
- **Club balances** are Football Manager 27's: many clubs have far more money than before, some have less. The bank loans carried over from the 2003 database are removed. No wages were taken from Football Manager 27: wages and prices are as before.
- When a new game asks your club to register its European squad for the qualifying rounds, the list is already filled in and you can change it.
- The version label is now 26.4.1. `cm0304.exe`, `people_db.dat`, `server_db.dat` and the three history files in `data\db` change and are larger; the other files are identical to 26.4.0.

**26.4.1 fixes European squads becoming ineligible mid-season, adds free agents and takes much more from Football Manager 27: reputations, join dates, contract dates, careers, hidden attributes, favoured and disliked clubs and people, and club balances.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike.

**What needs a new game:** free agents, reputations, join dates, contract start dates, hidden attributes, favoured and disliked clubs and people, club balances and the removal of the old loans. A game saved with 26.4.0 does not get them; in such a save the registration fix stops further losses. Career histories are read from the history files whenever a game is loaded, so a saved game is expected to show the new careers of players it already had (worked out from the game's code, not checked on screen).

**What was tested (read this).** All game tests ran under Wine, not on Windows. **This installer:** the automated installer checks passed (90 of 90, including the upgrade from 26.4.0 and the uninstall back to the original files). In a new game with England and France, managing Brighton, Mitoma's contract showed `Started 20.10.2023` and Haaland's `17.1.2025`; the message to register European players came with the list already filled in, the list was submitted and the game played on to 23 July with no error message; the game was saved, quit, started again, loaded and played on to 29 July. **With the previous build of this installer** (same game programme and history files; only the contract start dates in the database differ): Sancho, Icardi, Zaha, Pogba and Martial had no club on the first day; one player's history and the Brighton finance screen (balance €141M, no loans) were looked at; a copy of a game saved with 26.4.0 loaded and played on for one day; and all 22,919 players in a saved new game had all five hidden attributes between 1 and 20, also where the database leaves them blank. Swapping a player in the registration list was tried with the same game programme on an earlier database.

**Not tested:** native Windows; more than ten days of play, so no matches of your own club, no season end and no second season; favourites and disliked entries beyond the two players looked at. Installer: `CM0304-Modern-26.4.1-Setup.exe`, 57,187,328 bytes, SHA-256 `6E4697F404FF22A374F096C0E0C247D31D84C331A8EC01E2C917472130D8389C`.

## 26.4.0

**Added**

- **Serbia and Montenegro are two nations.** The old "Serbia and Montenegro" is now Serbia, and Montenegro is a new nation with its own national team. Serbian and Montenegrin people and clubs are listed under their own nation.
- **Playable leagues in Serbia and Montenegro.** The Serbian SuperLiga (14 clubs; after 26 rounds the top six and the bottom eight play on separately) with the Serbian Cup, and the Montenegrin First League (10 clubs, with relegation play-offs) with the Montenegrin Cup. The second divisions are not playable; their clubs are in the game.
- **Romania is playable.** The SuperLiga (16 clubs; after 30 rounds the points are halved, the top six play each other twice more and the other ten once; relegation play-offs and a Conference League play-off) with the Cupa Romaniei. Liga II is not playable; its clubs are in the game.
- **The 2026/27 clubs and squads** of the three nations from the Football Manager 27 database (about 1,370 more players and 700 more staff than in 26.3.0), with their 2025/26 finishing places, the 2026/27 European entrants and the past winners (Serbia and Romania from 2003/04, Montenegro from 2006/07).
- **Kosovo** takes part in European football with a national team and its ten top-division clubs. Its league is not playable.
- **Match officials** for Romania, Montenegro and Kosovo.

**Changed**

- **European Championship and World Cup qualifying** in Europe take all 54 nations. The UEFA club competitions admit Serbian and Kosovan clubs.
- **Club names.** Clubs that carried another club's name or squad are separated: OFK Titograd (the former Mladost Podgorica), FK Mogren Budva and FK Zeleznicar Lajkovac keep their own names and past winners; FK Podgorica, FK Budva and FK Zeleznicar Pancevo are clubs of their own with their own squads. In Romania, FCSB, UTA Arad, FC Bacau and Universitatea Craiova carry their current names.
- **Second nationality:** people with Montenegrin nationality now show Montenegro, not Serbia and Montenegro.
- Players the database build generates to fill thin squads are drawn again, so some of their names and abilities differ from 26.3.0.
- The version label is now 26.4.0. `cm0304.exe` and the database and history files in `data\db` change; the other files are identical to 26.3.0.

**26.4.0 splits Serbia and Montenegro and makes Serbia, Montenegro and Romania playable.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike. **A new game is needed; saves made with 26.3.0 or earlier are not supported.**

**What was tested (read this).** All game tests ran under Wine, not on Windows. **This installer:** the automated installer checks passed (90 of 90, including the upgrade from 26.3.0 and the uninstall back to the original files). Installed under Wine, one game with Romania, Serbia and Montenegro loaded together was played from July 2026 into August 2027: the Romanian and Serbian splits, all three final tables and cups, the relegation, promotion and Conference League play-offs, the line-ups of the second season, the European places of the three nations, and save, restart and load (during the split and in the second season). **European qualifying with 54 nations, on an earlier build of this version:** the Euro 2028 qualifying was drawn and played to the end, and the World Cup 2030 qualifying was drawn.

**Not tested:** native Windows; the World Cup qualifying matches with 54 nations; a second season end with this installer (the 12-club Serbian season was played to the end only on an earlier build); the leagues of other nations in this version. Installer: `CM0304-Modern-26.4.0-Setup.exe`, 46,870,528 bytes, SHA-256 `D94AC36F3A7EBB49FCA3273B5196258F699DE0B5CD4E68D80D65D1CB17083CBF`.

## 26.3.0

**Fixed**

- **International caps.** 70 players who showed 0 caps and 0 goals now have their Football Manager 27 values (for example Scott McTominay: 73 caps, 15 goals).

**Added**

- **Second nationality.** About 30,800 players and staff now have their second nationality from the Football Manager 27 database, shown on the profile's Information tab as **Other Nationalities** (for example Lamine Yamal: Moroccan; Harry Kane: Irish).
- **Languages.** A person with a second nationality also speaks the languages of that nation (for example Lamine Yamal: Spanish, Arabic, French).

**Changed**

- **National teams.** A player with a second nationality and no senior caps can be picked by a human national team manager of either nation. A player with senior caps can only be picked by the first nation. The squads of computer-managed national teams are not changed.
- **Work permits and foreign-player limits.** The game counts both nationalities, so a non-EU player whose second nationality is an EU one can be free of work permit and foreign-player limits. This changes which players many clubs can sign and register.
- **Real Sociedad** can now sign a non-Basque Spaniard who has a second nationality.
- The version label is now 26.3.0. `people_db.dat`, `server_db.dat` and `cm0304.exe` change; the other files are identical to 26.2.1.

**26.3.0 adds second nationalities and the languages that come with them.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike. The new data is in the database, so it appears in a **new game**; a saved game keeps the data it was created with.

**Verification status of this release (read this).** Run in the game under Wine (not on Windows): a new England game with nothing simulated, in which four profiles were viewed (Lamine Yamal, Dejan Kulusevski, Harry Kane and Scott McTominay). Each showed the second nationality and the languages, and McTominay showed 73 caps and 15 goals. Proven without the game: the database build passes its 194 checks; the number of second nationalities equals the number computed again from the source database; every language of a second nation that the first does not have is present; apart from the second nationalities, their languages and the caps and goals of those 70 players, no data differs from the 26.2.1 database; the game programme differs from 26.2.1 only in the version label. The effects on national teams, work permits, foreign-player limits and Real Sociedad come from reading the game's code.
**Not tested:** those effects in play (national team call-ups, work permits, squad registration, transfers), any simulation or full play-through, native Windows, and other screens than the profile. Installer: `CM0304-Modern-26.3.0-Setup.exe`, 46,693,376 bytes, SHA-256 `6E58BF082844ED27C0DAA721800B53F7429EFB9BF888412765ACD72736E27459`.

## 26.2.1

**Fixed**

- **A young player found at a youth tournament is now generated from scratch.** Until 26.2.0 the game built him on the playing data of a retired player (or, when no retired player was available, on a copy of another player's data): his position and most of his skills were that player's, which is why the boys found so far were strikers again and again. Now his position is drawn with the shares of real squads (about 12 % goalkeepers, 31 % defenders, 44 % midfielders and 14 % forwards, the shares of the game's own young players) and every skill is drawn to fit that position, his age (14 to 17) and his ability, so he looks like the young players already in the game. His birthday, nationality, potential, reputation and the rest are as in 26.2.0.

**Changed**

- The version label is now 26.2.1. Only `cm0304.exe` changes; the database files, the career histories, the coefficient files, the screens and the Contributors list are identical to 26.2.0 and 26.1.2.

**26.2.1 is a bug-fix update of 26.2.0.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike. The fix is in the game programme (`cm0304.exe`), not in the database; young players already found with 26.2.0 keep the position and skills they have (a saved game is not changed by an update).

**Verification status of this release (read this).** Not run in the game: no game was started for this release, on Windows or under Wine (owner decision of 2026-12-14: no Wine test, static tests only), so the patched programme has not been seen executing inside the game. Proven without the game: the new generator is compiled from the same source for the host and run against an independent Rust reference on 120,000 requests, and on 40,000 more under each of five other compiler modes (one of them with undefined-behaviour checks on), byte for byte equal; a fake game that runs the shipping youth-factory code (1,504 checks, 1,485 in the production configuration, 0 failed) shows that 1,200 requests, each created on two worlds whose old record content differs, give the same 65 position and skill bytes (so nothing of a retired or donor record is left, and the bytes outside them are untouched), that a record which is not the one handed to the creator is never written, and that the youth pool invariant holds; against 17,661 real young players of the game's world the generated boys differ in class means by at most 0.44 of an attribute point and match the real position shares; the whole youth test suite (178 tests) passes; the game programme differs from 26.2.0 only inside the added youth section and in the seven version-label bytes.
**Not tested:** the patched `cm0304.exe` running in the game (a youth tournament with the new code, the boy's player screen, saving and loading a game with a new boy), native Windows layout and speed, two human managers, other countries than England, long play, and whether other game screens read the boy's skills in a way that this does not cover. Installer: `CM0304-Modern-26.2.1-Setup.exe`, 46,526,976 bytes, SHA-256 `18A475ECD37FAECA7481551C21CFCEF6D8FA63B9C842264B8C46440C793C23BF`.

## 26.2.0

**Added**

- **Random youth tournaments.** About four to five times a season a youth tournament for boys of one age group (Under-15, Under-16, Under-17 or Under-18, i.e. boys aged 14 to 17) is held in a city of the country of the club you manage. You get an offer in your news with the buttons Send best scout, Send best 2 scouts, Send best 3 scouts, Send all free scouts and Do not send (which of them appear depends on how many of your scouts are free; with one free scout the button reads Send scout). The offer names your best free scout and the tournament dates; if you do not answer within two days it lapses. The scouts you send are away until the return date, which is the day after the last tournament day, and do not scout for you meanwhile; only free scouts leave, scouts that are busy with a search of their own are not touched. More scouts raise the chance of a find, but each extra scout adds less than the one before, and a tournament can end with nobody found even when many scouts were sent.
- **The result.** On the return date a result news item tells you what the scouts found: a good prospect, a very good prospect or a wonderkid, or nobody worth following. The best scout you sent decides how good the boy is. A boy found is a free young player of exactly the age of the tournament, with no club, and his profile is fully open to you. For him you can click **Sign him** (he joins your first-team squad at once on the game's default contract, with no transfer fee) or **Not now**; later you can still sign him from his player screen (Actions > Approach To Sign, then make the contract offer: he signs at the next step of the game on the default contract, again with no fee).
- **Holidays.** If a tournament comes up while you are on holiday, or an offer would lapse during your holiday, your assistant manager answers it for you: he sends your best free scout (one scout) and tells you in a message. If no scout is free the offer simply expires.
- Youth tournaments are for single-player games: with two or more human managers they are switched off. They work for the club you manage; if you change club, a waiting offer is cancelled, the scouts away are released and the new club gets its own offers.

**Changed**

- The version label is now 26.2.0. Only `cm0304.exe` changes; the database files, the career histories, the coefficient files, the screens and the Contributors list are identical to 26.1.2.

**26.2.0 is an update of 26.1.2 with a new feature: random youth tournaments.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike. The feature is in the game programme (`cm0304.exe`), not in the database. What the offers, the scouts and the boys found look like is described in the Added section above.

**Verification status of this release.** Proven: the game programme is the 26.1.2 programme plus the new youth section and the new version label, and it is byte-identical (apart from the 14 bytes of the version label) to the build that was tested in the game; every database file is identical to 26.1.2; the installer test suite passed 90 of 90 checks (including the upgrade from the published 26.1.2 installer and the uninstall back to the original game); the installer was also run on a copy of the original game under Wine (all 98 files correct), the start menu then read 26.2.0, a new England game ran a week of holiday without a dialog and the youth code found the club and made its saved draw plan, and a save made with 26.1.1 (Arsenal, 10 February 2027) loaded in 5 seconds and ran a week of holiday the same way, without a dialog and with the youth data starting empty. Checked in the game (WSL / Wine, England only, Premier League only, Arsenal, new games from 19 July 2026; most checks ran with a test build of the same code that has extra test entries, the build without them ran one game up to February 2027): 29 planned checks in four rounds, 25 passed, 3 only in part and 1 finding, none failed. What was seen working: the offer appears in the news, the inbox and the ticker and its five buttons fit the window; sending one, two, three, all or no scouts, only free scouts leave and come back on the return date; the result news with the quality of the boy found, or nobody found; Sign him puts the boy in the squad on a default contract and no money moves; Not now and signing later from the player screen for boys of 14, 15, 16 and 17; the assistant manager's answer during a holiday, a lapsing offer in a holiday and no scout free; a club change; saving, quitting, starting and loading again keeps the busy scouts, a waiting result and a boy who can still be signed; four draws of the build without test entries fell on exactly the days the code had predicted. The game starts with an empty youth pool, so the boy is made by the game on demand when a tournament finds him (checked live on both builds). Not tested: running the game on Windows (all checks ran under Wine: window layout, fonts and speed at the native resolution), games with two human managers or with a club and a national team job, taking a job abroad after an offer, other countries than England and games with many nations, loading more than that one save made by an earlier release, a full season or more than about seven months of play, typing higher contract terms on the negotiation screen, and some of the less common message texts (for example when your squad is full or when another club signed the boy first). Installer: `CM0304-Modern-26.2.0-Setup.exe`, 46,521,344 bytes, SHA-256 `B6822B8CBFC46707173E6F762A106723BCAB3A0B7284233B3E394D71ECA0C52C`.

## 26.1.2

**Fixed**

- **English players at English clubs showed a work permit.** Since 26.1.0 the game counts England, Scotland, Wales and Northern Ireland as non-EU nations, because the foreign-player limits of Spain, Italy, France, Greece and Turkey need that. The game's own work-permit rule reads the same setting, so players from those countries (for example English players at English clubs) showed the contract row "Work Permit: x of y games played", as if they needed a permit. `cm0304.exe` now treats a player from England, Scotland, Wales, Northern Ireland or the Republic of Ireland as not needing a permit at a club of one of those five countries, as before 26.1.0. The EU flags of the nations are not changed, so British players still count as non-EU in the foreign-player limits of the other countries; players who really need a permit (non-EU foreigners) still show the row. The fix is in the game programme, so it works in any save and no new game is required; a player who is already flagged in an older save keeps the old Work Permit line until the game next processes a transfer or contract decision for him, and a new game has none.

**Changed**

- The version label is now 26.1.2. Only `cm0304.exe` changes; the database files, the career histories, the coefficient files, the screens and the Contributors list are identical to 26.1.1.

**26.1.2 is a bug-fix update of 26.1.1.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike. The fix is in the game programme (`cm0304.exe`), not in the database, so no new game is required. In any save, players from England, Scotland, Wales, Northern Ireland and the Republic of Ireland are no longer treated as needing a work permit at clubs of those countries. A player who is already flagged in an older save keeps the old Work Permit line until the game next processes a transfer or contract decision for him; a new game has none.

**Verification status of this release.** Proven: the game programme differs from 26.1.1 in exactly 49 bytes (the seven bytes of the version label and 42 bytes of the fix); every database file is identical to 26.1.1; the installer test suite passed 90 of 90 checks (including the upgrade from the published 26.1.1 installer and the uninstall back to the original game); a test install over 26.1.1 verified all 85 installed files and left the saves untouched. Checked in the game (WSL / Wine, England only, Arsenal, a new game at 19 July 2026, with a build that differs from the release programme only in the version label): the English players Rice, Saka, Konsa and Lewis-Skelly show no work permit row, and a Brazilian and an Ecuadorian player still show it; with 26.1.1 the same English player shows the row; a game played for 63 days ran without a crash. The release programme itself was checked again in a new game: Rice shows no work permit row, the Brazilian player Guimaraes still shows it, a player profile left open for 65 seconds stayed unchanged, and a week of holiday ran without a crash; a save made with 26.1.1 loaded in it and a week of holiday ran without a crash too. Checked in a save made with 26.1.1 (game start 19 July 2026, loaded with the new programme): the save loads; over one game week the game's work-permit check was called about 261,000 times, for English players at English clubs 162,454 times and never required a permit, while non-EU foreigners still did; Scottish, Welsh, Northern Irish and Irish players at English clubs were exempt in the same check; the save was played for 35 more days without a crash; the stored Work Permit line of a player who was flagged before the update (Rice) was still shown after four game weeks, while the game cleared the stored flag of English and Northern Irish players when it processed their contract or transfer events. Not tested: British players counting as non-EU in the foreign-player limits of Spain, Italy, France, Greece and Turkey (the code of those limits is unchanged; checked by reading the code only), a game with Scottish, Welsh or Northern Irish clubs (only the work-permit check itself was run for them), a full season, running the game on Windows (all checks ran under Wine) and the work-permit news headlines. Installer: `CM0304-Modern-26.1.2-Setup.exe`, 46,494,208 bytes, SHA-256 `40E78D02305DCCAB443AEAAC0DD4195269D26A087C6D75DE8117CD5BC84862E6`.

## 26.1.1

**Fixed**

- **Every player was born in the same town.** In a new game made with 26.1.0 the place of birth of every player was Ain El Beida in Algeria. The database build copied the birth place of one stock player to all 139,690 players. Players now have no place of birth set, as in 26.0.6 and before.
- **Every player had squad number 7 and was not marked as declared for his nation.** The same copy gave all players the squad number 7 and cleared the flag that says a player has declared for his nation. The squad number is now not set (as in 26.0.6 and before; the game assigns numbers itself) and the flag is set again for every player, as in 26.0.6.

**Changed**

- The version label is now 26.1.1. Besides `cm0304.exe` (the label only) and `people_db.dat` (the three fields above), nothing differs from 26.1.0: the other database files, the career histories, the coefficient files, the screens and the Contributors list are identical.

**26.1.1 is a bug-fix update of 26.1.0.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike. The fix is in the database, so it appears in a **new game**; a save made with 26.1.0 keeps the data it was created with.

**Verification status of this release.** Proven: the database build (190 FAIL-level gates, including a new check that every player carries the three values); the database differs from 26.1.0 in exactly 139,690 player records and exactly those three fields; the game programme differs from 26.1.0 in exactly the seven bytes of the version label; the installer test suite (90 of 90, including the upgrade from the published 26.1.0 installer and the uninstall back to the original game). Checked in the game (WSL / Wine, a new England game at 19 July 2026, nothing simulated, then saved and read): all 12,495 players have no place of birth set and all have the declared-for-nation flag; squad numbers are unset for 8,907 of them and the rest carry the numbers the game itself gave to the English clubs when the game was created. Not tested: how the game displays an unset place of birth, loading a 26.1.0 save with the 26.1.1 files, and that an existing save keeps its old values. Installer: `CM0304-Modern-26.1.1-Setup.exe`, 46,494,208 bytes, SHA-256 `FC0CBD57565023E1E7899F04A48C24AD0AC4AB95A497CE0C289FC60702374CC1`.

## 26.1.0

**Fixed**

- **Sorting the association coefficients by EPS now keeps the rows without an EPS value at the bottom.** The country screen shows '-' for a nation that has not yet played a 2026/27 European match, so it has no single-season rank. In 26.1.0 those rows sorted to the top in both directions (the stock comparator reads their rank as 0); a comparator hook now returns them last whichever way the column is sorted, and every other column keeps the stock order (CMR-335).
- **People the Football Manager 27 database does not rate no longer appear with top-of-the-world ability.** For a lower-league player or a part-time coach the database often holds no ability value at all and only one or two rated attributes. The import estimated the ability from those few ratings, so a 23-year-old defender at Cemaes Bay and a 17-year-old at Cheltenham Town both came out at 188 of 200 - higher than Erling Haaland - and about 170 club and unattached staff, from a physiotherapist at a Norwegian amateur club to a technical director in the Dutch lower leagues, came out between 185 and 195 (CMR-338). About 5,450 such people now take a value grounded in the data instead: a player who is not rated takes the same conservative 40 of 200 as every other unrated player, and a staff member takes his reputation on the same 0-200 scale, never zero. The famous names that do have real Football Manager ratings are unchanged (Haaland 188, Mbappe 192, Klopp 190, Guardiola 190), and the two names this started from (Ben Amos, Mark Barber) are 40.
- **A play-off no longer overwrites the league position the game stores for a team.** The routine that records a team's final position in a competition (CMR-333) was first restricted to league competitions, but the real 2026-27 season showed the play-off reaching it as the league competition itself: the game models a play-off as a stage inside the league, and at the play-off final it writes the play-off status codes (2 = winner, 3 = loser) into the league table for the four entrants just before the record is stamped. The type test therefore passed, and the winner was stored as 3rd, the three losers as 4th, with positions 5-7 missing (Championship, League One, League Two and Belgium's divisions 2 and 3; the Premier League, which has no play-off, was unaffected). The record now runs only for a league competition whose table is COMPLETE - every entry holds a distinct position 0..n-1 - so a table carrying play-off status codes stores nothing and each club keeps the league position its own complete table gave it. Proven on the loaded real world, with the game's own competition objects: the League Two object stamps 24 of 24 clubs correctly from its real table, and with the four entrants' entries set to the live status codes it stores 3/4 on the earlier build and nothing at all on this one; the Premier League object stamps 20 of 20 in both cases. This supersedes the previous "league competitions only" rule, which did not fix a real season.
- **The foreign-player rules now follow the 2026/27 regulations.** England, Scotland, Wales and Northern Ireland are no longer counted as EU nations after Brexit, so a British player takes a non-EU place in the leagues that limit non-EU players (Spain, Italy, France, Greece, Turkey). The Czech league may field one player from outside the EU/EEA per match (it was five), Greece may register seven non-EU players (it was six), the Israeli Premier League allows eight foreign players per team (it was five), and Argentina now has a six-player foreign registration limit and may field five in a match (it had no registration limit and four in a match). Russia keeps its 13 registered foreign players: the current Russian rule also limits eight on the pitch, which this game's rule system cannot express, so only the registration limit is applied (CMR-339).

**Added**

- **Today's newspapers and websites.** 144 national newspapers and news websites of the 28 fully updated nations are now in the database (for example Kicker and Bild for Germany, Marca and AS for Spain, Gazzetta dello Sport and Corriere dello Sport for Italy, L'Équipe for France, A Bola and Record for Portugal, Fanatik and Sabah for Turkey, The Athletic and The Guardian for England). The game's media list now holds 213 entries instead of the 69 of 2003. They appear where the game shows media (news items about a story, for example); the exact wording on the news screen was not checked for this release.
- **The UEFA association coefficients screen is new.** It replaces the stock table with our own: position, nation, the running season 2026/27, the number of clubs that have entered Europe this season, the points of the three competitions for that season, the five completed seasons 2021/22 to 2025/26, the total at three decimals, and the two current extra-place (EPS) ranks highlighted. The running-season figures are read from the game while it runs (in a fresh game on 19 July 2026: Croatia 2.000 with one entrant, Romania 2.000 with two, Hungary 1.500, England and Spain already marked as the two EPS places of 2025/26). England's total is 119.519.

**Changed**

- **Player career histories are in the game's order.** The history files held each season's clubs in the order of the old import; the History screen lists a chain oldest season first and, inside a season, in the order the player played for the clubs (a mid-season move shows the club he left at the bottom of the pair). That order now comes from the player's career rows of the Football Manager 27 database: 35,008 of the 115,588 career chains were reordered, no row was added, removed or changed (for example Haaland 2018 now reads Molde FK then SV Salzburg and 2019 SV Salzburg then Borussia Dortmund; Ronaldo 2021 Juventus then Manchester United; Salah 2014 Chelsea then Fiorentina). The order was verified against the files, not on the screen (see the verification status).
- **Every nation with referees now has at least 16 of them.** Where the database held fewer, the remaining slots were filled first from the Football Manager 27 referees (real name and date of birth) and then with names from the nation's own name list. The number of officials rises from 4,835 to 5,522 (+14 %); 65 nations were filled, 687 officials added (122 of them real Football Manager 27 referees). The added referees have no ability values in the database (all zero), so the game generates their ratings, as it already does for the stock referees; that behaviour was not re-checked for this release.
- **The UEFA club coefficients screen** now lists the top 100 clubs (it was the top 200) plus, directly under them as row 101, your own club when it is not in the top 100. The total column is the club's own five-season points; the 20 % association floor is no longer shown as if it were the club's points, and clubs with no points in the five seasons no longer appear as filler rows. The screen title is "UEFA Club Coefficients". Checked live: 1st FC Bayern 147.500, 100th Sheriff 20.000, 101st Barnet 0.000 in a new game.
- The version label is now 26.1.0. The game programme is 26.0.6 plus the play-off position fix, the two coefficient screens and the 2026/27 foreign-rule corrections; all other screens, the interface files, the update helper, the speed-up library and the 13 removed competitions are unchanged from 26.0.6. The database files are rebuilt: the people, server, language and client database and the three career-history files.

**26.1.0 brings the career histories into the order the game displays, adds today's newspapers and websites, fills the referee lists, fixes the play-off position record, modernises the two UEFA coefficients screens and brings the foreign-player rules to 2026/27.** It is a complete installer: it works on a CM 03/04 4.1.5 game directly and on an installed 26.x version alike.

**Verification status of this release.** Proven: the database build (cm-build, 189 FAIL-level gates, 0 failed, including the four United Kingdom EU flags); the foreign-rule set (the Czech, Greek, Israeli and Argentine bytes and the Argentina code-cave entry, check PASS / verify MATCH on the 78-set ledger; the server_db differs from the previous build in exactly the four FGroupMembership rows); the ability correction (the rebuild changed 5,431 sparse-page staff and 18 unrated players, with their wages, reputations and contract dates, and nothing else in the database - every other database file is byte-identical, and every person with real Football Manager ratings is unchanged); the play-off position fix on the real competition objects of a loaded world (the game's own League Two object: 24 of 24 clubs correct from its real table, and nothing stored from a table carrying the live play-off status codes, where the earlier build stored 3/4; the Premier League object: 20 of 20 in both builds); the club and country coefficients screens, the row-101 case and the corrected club points on live WSL/Wine screenshots; the installer (fresh install, upgrade over 26.0.6, uninstall back to the original files, saves untouched) in the scratch-folder test suite. Not proven: a whole season replayed from an earlier save in one continuous world (the play-off fix is proven on the real objects with the real play-off table shape, not on a simulated season end); the reordered careers and the new media names as they appear on the History and news screens (verified in the files only); that the game randomizes the ratings of the added referees; and the "entered" count of the country screen, which counts a club from its first European match, so a club that has entered but not yet played is not counted until it plays. Installer: `CM0304-Modern-26.1.0-Setup.exe`, 46,488,576 bytes, SHA-256 `092C13CFEB6FF16A31148B7A9D4745DB72C3F5D9D9A1F0ABA9254E418FB74483`.

## 26.0.6

**Fixed**

- **Quit to the desktop around the German League Cup.** In some games the game quit to the desktop when you pressed Continue at the end of July or the start of August 2026 (the first season), when the German League Cup (Ligapokal) had to choose the stadium of a match. To find the stadiums of a nation the game uses a search that assumes the nations are stored in memory in a fixed order. Windows does not guarantee that order, so for some nations in some games the search found nothing, and the game took the nation's number for a stadium and crashed on the next step. Which nations were affected differs from game to game and from start to start. The search now looks at every entry and cannot miss. The Portuguese Super Cup and the French Cup use the same search.

**Changed**

- The version label is now 26.0.6. Besides `cm0304.exe`, nothing differs from 26.0.5: the database files, the player histories, the screens and the Contributors list are identical.

**26.0.6 is a bug-fix update of 26.0.5.** Only `cm0304.exe` changes. **Saves made with 26.0.5 load in 26.0.6**; no new game is needed. Saves made with 26.0.4 keep the behaviour described for 26.0.5, saves made with 26.0.3 or older show wrong careers with the corrected history files (start a new game for those), and saves made with 25.x or earlier do not belong to the 2026/27 game. Not in this release: African competitions. Installer: `CM0304-Modern-26.0.6-Setup.exe`, 45,211,136 bytes, SHA-256 `B23B3E6A98213BFDD5D689BF20D35543D495A6C0358A59C8497EE53AB555A62D`.

## 26.0.5

**Fixed**

- **Player career histories.** In 26.0.4 the History tab of most players showed the career of a different player: the history files shipped with 26.0.4 had been built for the player numbering of 26.0.3. They now match the players: 903,879 season rows for 120,741 players, and 6,272 more players have a history than before.

**Added**

- **National team managers from the Football Manager 27 database.** 188 national teams now have a manager read from the Football Manager 27 database (179 in 26.0.4). Compared with 26.0.4 the database names a different manager for 82 teams (for example France: Zidane, Germany: Klopp, Italy: Mancini, Portugal: Jorge Jesus, Holland: Xavi, Belgium: van Bommel, Scotland: Pocognoli, Croatia: Bilic), a manager for 28 teams that had none (for example the Netherlands Antilles: Advocaat) and nobody for 16 teams: among them Mexico, Turkey and Ghana, where the game generates a manager when a new game starts, because the database has none. For nine of the managers it names, the database holds no ability data (see Known); six of those nine are among the 82 and 28 teams above, so the game generates the manager there. In a new game 84 teams keep their 26.0.4 manager, 78 get a different one and 26 get one where there was none (188 in all); Ethiopia, Chinese Taipei, Guyana and Vanuatu lose the real manager they had in 26.0.4.
- **Contributors.** The Contributors list in the community info screen now shows a second supporter.

**Changed**

- The version label is now 26.0.5. Besides the people and server database (national team managers), the three player-history files and the community info screen, nothing differs from 26.0.4: the other database files, the other screens and the game programme are those of 26.0.4.

**26.0.5 corrects the player histories of 26.0.4 and brings the national team managers of the Football Manager 27 database.** Saves made with 26.0.4 get the corrected careers in place (tested on a game-start save); saves from 26.0.3 or older show wrong careers with the corrected history files (a 26.0.3 save still showed the right careers in 26.0.4): start a new game, or keep 26.0.4 until you have finished such a save. The new national team managers and the other data changes appear only in a NEW game; starting a new game is recommended, not required. An existing 26.0.4 save keeps its old national team managers. Saves made with 25.x or earlier do not belong to the 2026/27 game. Not in this release: African competitions. Installer: `CM0304-Modern-26.0.5-Setup.exe`, 45,210,624 bytes, SHA-256 `63023F9CA4ADE4A6BE1FAEEFA35E4C10CC39C2223E680AB2BD4D1CAC5A82159E`.

## 26.0.4

**Added**

- **Real referees.** Referees now come from the Football Manager 27 database: 3,758 real referees in 55 nations. Nations that have no referees in that data keep the officials they had before.
- **Manager formations and tactics.** 4,862 managers and coaches now have a preferred formation (and about 1,300 of them tactical tendencies such as marking, offside trap and sitting back) from the Football Manager 27 data. In the game it shows on the manager's profile and the AI plays it.
- **Contributors.** The Contributors list in the community info screen now shows our first supporter.
- **UEFA Club Coefficients: running season.** The coefficients screen has a new yellow column before Total with the points of the season that is being played. It grows after every European match. The Total and the ranking are unchanged.
- **Loans.** Loans now come from the Football Manager 27 database, with the real loan club and end date: 5,295 players start the game on loan (3,500+ before), including nations that had none before.

**Changed**

- **Brazil: foreign players.** The Brazilian leagues (Serie A to D) and the Copa do Brasil now follow the current CBF rule: up to 9 foreign players on the match sheet, with no limit on registered foreigners. The game used to allow only 2 foreign players in a match squad and 3 registered. (Libertadores and Sudamericana were already unlimited.)
- **First-team squads.** The first team of each club is now the usual 25 players (3 goalkeepers, 8 defenders and the best 14 others). Clubs that used to start with 80 or more players, such as Boca Juniors, no longer do.
- All squad, staff, club and stadium data are now read directly from the Football Manager 27 game database instead of from web pages. It needs a new game.
- The version label is now 26.0.4.

**26.0.4 is a new-game release.** It brings new data in the database (referees, manager formations and tactics, and the squad, staff, club and stadium data read from the Football Manager 27 database); the save stream version stays 148. **Saves made with 26.0.3 still load in 26.0.4, but they do not get the new data**: start a NEW game to see it. Saves made with 25.x or earlier do not belong to the 2026/27 game. The 4.x line (the original database with the exe improvements) is a separate download and is not changed by this release. Not in this release: African competitions. Installer: `CM0304-Modern-26.0.4-Setup.exe`, 44,934,656 bytes, SHA-256 `0E6DD1968AC6FA76728771A992B45CBAA26B05F10F882A626E4ECAC67E176C0B`.

## 26.0.3

**Added**

- **Reserve and youth squads.** Players are placed into the club's existing secondary team (B, C, II, U21 and so on) when their team name in the Football Manager 27 data ends with that team's type: 1,342 players in 96 clubs (Spain 699, Czech Republic 229, Germany 187, Switzerland 139, Portugal 66, Slovakia 15, Norway 4, New Zealand 3). No team is created; clubs without such a team are unchanged.
- **Spoken languages.** Players now speak the language of each nation where his club career lasted at least one season (23,213 players, 52,381 entries). The proficiency follows the original data: one season gives Basic, two seasons 8 and three or more seasons 10. The language of the player's own nation comes from the game as before.

**Changed**

- **Join dates.** The date a player joined his club now comes from his career history: the start of his stint at the club, on 1 July of that season (83,370 players). Players whose current club is not in their history join on 1 July 2026 (31,099 players); the 31,909 players without a history are unchanged. The game gives a foreign player the second nationality of his club's country after enough years at the club; with the new dates this follows real spells (for example Dusan Vlahovic, who joined Besiktas this season, no longer gets a Turkish second nationality, while players with a long real spell at a club still do).
- The version label is now 26.0.3.

**26.0.3 is a new-game release.** It brings new squad, language and join-date data in the database; the save stream version stays 148. **Saves made with 26.0.2 still load in 26.0.3, but they do not get the new data**: start a NEW game to see it. Saves made with 25.x or earlier do not belong to the 2026/27 game. The 4.x line (the original database with the exe improvements) is a separate download and is not changed by this release. Not in this release: African competitions. Installer: `CM0304-Modern-26.0.3-Setup.exe`, 45,274,112 bytes, SHA-256 `E9074D31830CB3A4CC80C1C5FF9936BE19B1DC4C28F99D89DCB6137658B38488`.

## 26.0.2

**Added**

- **Tournament histories.** The history screens now list the winners of the national-team tournaments and of the continental and Inter-Continental club cups, including the 2025 editions (Paris Saint-Germain and Flamengo in the Inter-Continental Cup). The 2025 Africa Cup of Nations is shown with Morocco as winner, as decided by the CAF Appeal Board on 17 March 2026; the ruling of the Court of Arbitration for Sport is still pending, and a later update may follow it.
- **Player career histories.** The History tab of the players shows their real career: 864,727 season rows for 114,469 players. Clubs that are not loaded in your world show as Unknown Club.
- **Club and national-team records.** All 148 curated club records now apply, including RB Leipzig (most league appearances and/or goals, as of November 2026), and 175 nations have their most-capped player (as of July 2026); other clubs start without a stored record.
- **Basque players.** Players with Basque roots (born in the Basque Country or Navarre, or in the current Athletic squads) can again be signed by the clubs with a Basque-only policy, such as Athletic Club.
- **Proportional Positions pitch.** The pitch of the player profile is drawn in the proportions of the real pitch. 55 pre-rendered sizes (`pitch_r46.png` to `pitch_r100.png`) are installed next to the pitch pictures, and the game takes the one that fits the window.

**Changed**

- Contract end dates of the players are spread over a realistic range of years instead of ending in the same few seasons. The game accepts contract end years up to 2048.
- The update helper is version 1.2.0: it tells you only about newer releases of your own line (26.x), and it knows the separate 4.x line.
- The version label is now 26.0.2.

**26.0.2 is a new-game release.** It brings new history, record and contract data in the database and a changed save format (save stream version 148). **Saves made with 26.0.1 still load in 26.0.2, but they do not get the new data**: start a NEW game to see it. Saves made with 25.x or earlier do not belong to the 2026/27 game. The 4.x line (the original database with the exe improvements) is a separate download and is not changed by this release. Not in this release: African competitions. Installer: `CM0304-Modern-26.0.2-Setup.exe`, 45,122,048 bytes, SHA-256 `4624F52B0D4A7F29062354480DC5C7F4D46E8F92E6F4EACA7CAD104CB26BBD7E`.

## 4.2.0

**Added**

- **Simulate.** The 'Proceed to match?' window that opens when you click Go To Match has a new button, **Simulate**, to the left of No. It plays that one match with your current squad and tactics, without the match screen, and gives control back at midnight (0:00) after the match day. The **Last Match** page of the simulated match then opens by itself. Yes and No work as before.
- **Proportional Positions pitch.** The pitch picture on the Positions page of the player profile now keeps its proportions at every size of the profile window, with the position dots drawn on it.
- **Faster 2D match engine.** The 'Fast' and 'Very Fast' match speeds are quicker, and the 2D view pace follows the speed setting.
- **Attribute colours.** On the player profile the attribute values are coloured by level: 1-10 white, 11-15 yellow, 16-20 green (the names stay white).
- **Substitutes.** 12 players can be named and 5 used in every competition (friendlies: 12 named, 12 used).
- **Faster game.** A small runtime library next to the game makes the game faster (the installer can skip it with `/noproxy`).

**Changed**

- The version label is now 4.2.0.

**4.2.0 keeps the ORIGINAL 2003/04 database.** This is the line for players who want the game of 2003/04 with quality-of-life fixes only: the clubs, players and competitions are the original ones, no player, club or season data is changed. Saves made with the original game (4.1.5) and with other versions of the 4.x line load. The save format (147) is unchanged: CM Scout and other save tools keep working. The foreign-player limits and the EU flags are not included (the original rules apply). **Saves made with CM 03-04 Modern 26.x do not belong to this line** (and the reverse): use separate game folders, or uninstall one line before installing the other. Installer: `CM0304-4.2.0-Setup.exe`, 4,377,600 bytes, SHA-256 `8D9AF0100C7F3C9373B593394CAAF918B8D440C82B720AE58E775D0C94CFF2BB`.

## 26.0.1

**Added**

- **Simulate.** The 'Proceed to match?' window that opens when you click Go To Match has a new button, **Simulate**, to the left of No. It plays that one match with your current squad and tactics, without the match screen, and gives control back at midnight (0:00) after the match day. The **Last Match** page of the simulated match then opens by itself, with the score, the incidents and the fixture, so you see the result at once. Yes and No work as before. If a selected player cannot play (banned or injured), the game shows its usual notice first and that window has no Simulate: replace the player and click Go To Match again.
- **Three-colour attribute values on the player profile.** The values of the attributes are coloured in three steps: white for 1 to 10, yellow for 11 to 15 and green for 16 to 20. The attribute names stay white. Before, every value was yellow, with a lighter yellow from 15.

**Changed**

- The version label is now 26.0.1.

**26.0.1 adds the Simulate button and the three-colour attribute values.** The database files and the update helper are identical to 26.0.0; only `cm0304.exe` and two screen files change: the player profile screen (`data\panels\player profile.xml`) and the 'Proceed to match?' window (`data\panels\dialog.xml`, new in this update). **Saves made with 26.0.0 load in 26.0.1.** Saves made with 25.x or earlier do not belong to the 2026/27 game: start a NEW game for those. Installer: `CM0304-Modern-26.0.1-Setup.exe`, 39,270,400 bytes, SHA-256 `AF3AE4C8508CB229FC9E22F0DD93ED7CCABA95955918EBF223D8209100F16200`.

## 26.0.0

**Added**

- **The 2026/27 season.** A new game now starts in July 2026 (Sunday 12 July 2026 when all 30 nations are ticked). Players, ratings, contracts, loans, staff, club reputations, finances, facilities and kit colours are rebuilt from the Football Manager 27 database for 30 nations: the 28 nations of 25.x plus Russia and Israel. The database holds more than 140,000 players and more than 48,000 staff.
- **Russia and Israel are playable.** Both can be ticked on the new-game screen: Russia with a 16-club Premier League and an 18-club FNL, Israel with a 14-club Premier League and a 16-club Liga Leumit. Israel sends clubs to the European competitions; Russia sends nobody. The other 12 nations that were hidden in 25.x stay hidden (see Known issues).
- **League structures of 2026/27.** The Turkish second division (TFF 1. Lig) has 20 clubs, the Welsh Cymru Premier 16, the Northern Irish Championship 16, the Russian FNL 18, the Israeli Premier League 14 and Liga Leumit 16. The promotion and relegation of the 2025/26 season are applied: the first divisions of the 30 nations hold their real 2026/27 clubs where the game has them.
- **Real 2025/26 final tables, European places and coefficients.** First-division clubs start with their real 2025/26 final positions, and the real 2025/26 cup winners are known to the game, so the 2026/27 places in the Champions League, Europa League and Conference League are worked out from the real results. The UEFA association and club coefficients carry the real points up to and including 2025/26, and the UEFA calendar is the real 2026/27 one (for example the Super Cup on 12 August 2026).
- **History up to 2025/26.** For the 30 nations the winners of the league, the national cup, the league cup and the super cup from 2003/04 to 2025/26 are in the history screens, with the runner-up and, for leagues, the third place wherever it is certain (editions that are disputed or were not held are left out). The European Championship 2004-2024 and the World Cup 2006-2026 winners are there, and the Euro 2028 and World Cup 2030 screens show their hosts (England and the Republic of Ireland; Morocco and Spain: the game shows at most two hosts). The European competition histories reach 2026.
- **Kit colours from the new data.** Hundreds of clubs that had no kit, or whose old colours did not match the club, now have their real colours (Alanyaspor are orange and green).
- **Loans.** More than 3,500 players start the game on loan at their loan clubs, as in the data.
- **Stadiums.** The grounds of 4,283 clubs were changed to the real stadium name and capacity (for example Arsenal at the Emirates Stadium, 60,704; FC Bayern München at the Allianz-Arena, 75,000; Juventus at the Allianz Stadium, 41,507; Ajax at the Johan Cruijff ArenA, 55,500). The old stadium-move entries of the original game that concern the clubs of the 30 nations (moves scheduled for 2026-2028) are switched off in the database.

**Changed**

- **26/27 everywhere.** The game window is titled 'Championship Manager 26/27', the Start Menu header and the Quit hint say 26/27, and the version label is 26.0.0. Competition names follow the new data (for example Süper Lig, Premier League).
- **Staff attributes are on the game's own 1-20 scale.** The attributes of coaches, scouts, physios and the other staff are converted from the source's larger scale to the 20-point scale the game uses.
- **Staff dates.** In the database every staff contract ends after the start of the game and nobody keeps the dummy birth year 1900: more than 1,000 staff whose source page gave no age have a plausible one. The game recalculates some staff dates itself when a new game starts, so the dates on the staff screens can still differ.
- **Midfield labels.** The squad list and the player profile print one midfield label per player (defensive midfield before attacking midfield before midfield), so a weaker 'accomplished' role could hide a natural one. About 11,000 such roles in the database were lowered one step, so that the natural role is the one that is shown; the Positions pitch still draws them as accomplished (light green). About 880 natural wing-backs who had no defender position now count as defenders.
- **The Positions pitch of the player profile (25.1.2) is included**, with the original attribute-group colours.
- **The prize-money fix and the calendar fixes of 25.1.1 are included**: European league-phase prize money is paid once per match, the Slovak divisions have the right number of matchdays, the rare Serie C Cup crash is fixed and the Argentine second division completes its season.

**26.0.0 is the 2026/27 game and needs a NEW game.** It has a new database and a new calendar: saves made with 25.x (or earlier) do not belong to it and must not be loaded in it; they stay in your game folder. The game keeps its settings under its own name ('Championship Manager 26/27'), so window and display options start from the defaults and **the game starts in full screen** (Preferences > Display Settings > untick 'Full Screen', or start `cm0304.exe` with `-windowed`). The 12 hidden nations keep rosters from the older Football Manager 26 data, about 14,000 young low-profile players have estimated attributes (the source database holds none until a game starts), and the economy (wages and prize money) is unchanged. The 2025/26 game (25.x) stays available on the Releases page. The update helper is version 1.1.0: a 26.x game is only told about newer 26.x versions. Installer: `CM0304-Modern-26.0.0-Setup.exe`, 39,268,864 bytes, SHA-256 `6D7AF568A329E58A773F9021C067EA3C6C9DE2BE64250EB2105EF6222B9A485F`.

## 25.1.2

**Added**

- Player profile: a Positions pitch shows where a player can play, as coloured dots (green natural, light green accomplished, yellow competent, orange unconvincing, grey cannot play); hover the pitch for a list. The pitch is drawn from seven small pictures in `data\graphics\pictures\positions`.

**Changed**

- The version label is now 25.1.2.

**25.1.2 adds the Positions pitch to the player profile.** The database files and the update helper are identical to 25.1.1; only `cm0304.exe`, the player profile screen (`data\panels\player profile.xml`) and the seven new pictures change. **Saves made with 25.1.1 load in 25.1.2** (no new game needed). Installer: `CM0304-Modern-25.1.2-Setup.exe`, 39,713,792 bytes, SHA-256 `F17FE1EA3414570E72BB164DBA53DD1CD86912EB6A137CC972ADBEF086F3C063`.

## 25.1.1

**Fixed**

- The prize money of the league phase of the Champions League, Europa League and Conference League was paid several times per match when the League Table tab of the live match screen was open: every refresh of that tab paid every club of the night again, and your inbox filled with the same message ('given $2,500,000' ten times for one match). It is now paid once per match, when the match is decided. The amounts are unchanged. Matches you do not watch, or watch with that tab closed, were always paid correctly.
- The Slovak divisions play exactly the number of matches they declare. The calendars of the First Division (12 clubs, 33 matches each) and the Second Division (14 clubs, 26 matches each) had 36 and 30 dates; they now have 33 and 26 matchdays. In an existing save the current season keeps its old calendar and the next season is created with the right one.
- A rare crash of the Serie C Cup knock-out stage on 10-11 September of a NEW game with Italy (about 1 in 200 new games with Italy) is fixed. A save whose Serie C Cup was already built too short cannot be repaired.
- The Argentine second division (Primera Nacional, 36 clubs) now completes its second half-season (35 matchdays instead of 21), so the Argentine leagues finish their season and move on to the next one; the Argentine second division stays at 36 clubs and the Premier Division at 30.

**Changed**

- The update notice only offers newer versions of the version line you have installed (25.x offers 25.x). A different major version (26.x) is a separate game and is never offered by it. The helper is now version 1.1.0.
- The version label is now 25.1.1.

**25.1.1 is a bug-fix update of 25.1.0.** The database files are identical to 25.1.0; only `cm0304.exe` and the update helper change. **Saves made with 25.1.0 load in 25.1.1** (no new game needed). Money that a save has already received through the prize-money bug stays in that save: it cannot be repaired. Until you update 25.1.0: do not open the League Table tab of the match screen during a live European league-phase match. **Argentina is fixed for new games only.** The calendar of a season is stored in the save: a save made with an earlier version keeps its old Argentine second-division calendar, in that save the division still cannot complete its season and the Argentine leagues stay stuck. Start a new game for the corrected structure. Installer: `CM0304-Modern-25.1.1-Setup.exe`, 39,704,064 bytes, SHA-256 `88163018132BC3F674CD504A83D8DA4F0FB6648C6AC3B89CEA9CC6F22133AB3D`.

## 25.1.0

**Added**

- Pictures for the Champions League, Europa League and Conference League in the title bar of their competition screens, and fixed header colours for the three competitions (dark blue, orange, green) instead of the colours of the last winner. The pictures are the three 60x60 PNG files in `data\graphics\pictures\competitions` (named by the competition id); you can replace them with your own.
- The qualifying rounds are listed one column per round on the competition screens, with the second chain labelled (Champions Path / League Path); the draw message arrives once per draw and 'View draw' opens that round.
- UEFA 2024+ competition formats: Champions League, Europa League and Conference League each play a 36-club league phase (Swiss-system draw with pots, 8 / 8 / 6 matchdays, the real tie-break order), then knockout play-offs, round of 16, quarter-finals, semi-finals and the final. The Super Cup is played between the Champions League and Europa League winners.
- Multi-round qualifying paths for all three competitions with the loser matrix between them (Champions League qualifying losers drop into the Europa League or Conference League qualifying, and so on), on the 2025/26 summer calendar.
- The 2026/27 UEFA access list: how many clubs each association sends to which round is worked out at every season rollover from the association coefficients (the five seasons before the closing one). Associations without a selectable league do not send clubs.
- Real UEFA association coefficients 2020/21-2024/25 and the 2024+ coefficient points rule (points per win/draw, elimination points, league-phase position bonuses, knockout bonuses); the UEFA Coefficients screen shows the new values.
- New screen **UEFA Club Coefficients** (Competitions > Europe): the top 200 clubs over the last five seasons with the total, from real club points plus the clubs of nations that are not part of your game.
- European prize money of the 2026/27 UEFA distribution (scaled by 0.75) for the Champions League, Europa League, Conference League and the Super Cup, paid through the clubs' normal finances.
- European competition history 2004-2025 (Champions League, Europa League, Conference League from 2022, Super Cup) and the new competition and round names.

**Changed**

- A new game starts from the real 2024/25 season end: league positions and the domestic cup winners decide who enters the 2025/26 Champions League, Europa League and Conference League (the previous champions and cup winners are no longer guessed from the era data).
- Squad registration for the European qualifying rounds: the first registration deadline is before the first qualifying round (27 June) and a game that starts after it asks for the squad list on the first day, so a human club in qualifying is no longer left with an unregistered squad.
- On the UEFA Club Coefficients screen your own club is shown in yellow and the club and nation columns use the same font.
- The version label is now 25.1.0.
- Clubs that play in a division of a real nation but had no nation of their own in the data now get the nation of their division (needed by the new access list).

**25.1.0 needs a NEW game.** Saves now hold club coefficient data (save stream version 148); saves made with 25.0.x, earlier versions or the original game are not compatible and are refused with the message 'Could not load the database'. Known gaps: the value pillar of the UEFA distribution is not modelled, some provisional marks in the league-phase tables appear only for clinched positions, and a few tie-break details (rule 10) are simplified. Installer: `CM0304-Modern-25.1.0-Setup.exe`, 39,702,528 bytes, SHA-256 `FBBB257A67F11CC5107A8959FAF84E608982A53B39F451BE3F30108589E32B7E`.

## 25.0.3

**Added**

- Speed-up: the game runs faster through a type-cast cache and a history-file handle cache (about 1.4x in the transfer window in our tests). Both caches live in a small replacement of the game's own runtime library: `msvcr71.dll` in the game folder is replaced, your original runtime is kept next to it as `MSVCR71_real.dll`, and the optional settings are in `cm_proxy.cfg`.
- You can switch the speed-up off at any time by putting the line `CM_PROXY_DISABLE=1` into `cm_proxy.cfg` (the game then behaves as before), or install without it with the `/noproxy` switch of a silent install. The uninstaller puts your own `msvcr71.dll` back byte for byte and removes the two other files.
- If your `msvcr71.dll` is not the original runtime but another valid one, the installer keeps your file as `MSVCR71_real.dll`; if it is not a usable runtime, the installer leaves it alone and installs everything else without the speed-up (the last page says so).

**Changed**

- The version label is now 25.0.3.

Database content is unchanged from 25.0.2, so existing 25.0.x saves keep working. The speed-up library is not code-signed: if your antivirus program reports it, add the game folder to its exclusions or install with `/noproxy`. Installer: `CM0304-Modern-25.0.3-Setup.exe`, 39,649,792 bytes, SHA-256 `BCC56B34CE982F4B8B3F430AC82BD25908AB559C609AA640C3C9AC04D9648B02`.

## 25.0.2

**Added**

- Update notice: when you start the game, a small helper checks the project's GitHub releases page at most once a day. If a newer version exists, a short dialog tells you and offers to open the download page. It sends no data about you or your game, and it never changes anything by itself.
- You can turn the update notice off in the installer ("Check for updates when the game starts"), with the `/noupdatecheck` switch of a silent install, or later by creating an empty file named `update-check.disabled` in the game folder (or by setting the environment variable `CM0304_NO_UPDATE_CHECK=1`).

**Changed**

- The version label is now 25.0.2.

Database content is unchanged from 25.0.1, so existing 25.0.x saves keep working. The uninstaller removes the update helper and its settings folder along with everything else. Installer: `CM0304-Modern-25.0.2-Setup.exe`, 39,419,904 bytes, SHA-256 `27EE32E75508B13D7DE15258600B3F0316AD2410F3ADFC6D1EED87F052E42E42`.

## 25.0.1

**Fixed**

- Friendly matches allow 12 substitutions again (25.0.0 wrongly limited them to 5). League and cup matches keep 12 named players and 5 substitutions used.
- The 2D match view now follows the speed option. Fast is about 3x and Very Fast about 4.5x the pace of Medium (approximate figures). Medium, Slow and Very slow stay as before.
- Installer: the 25.0.0 installer accepted only one specific 4.1.5 executable, so players with the official 4.1.5 exe (installed with the official 4.1.4 and 4.1.5 patches) were refused. The 25.0.1 installer works with the official exe and with no-CD exes.
- Installer: reinstalling after an uninstall works, and uninstalling cleans up.

**Changed**

- The installer replaces `cm0304.exe` with the modified executable (it carries the rule changes: substitutes, foreign-player limits, hidden nations, speeds, year fixes). Your own exe is backed up byte for byte and restored by the uninstaller. No CD is needed afterwards.
- A stale backup from an earlier install is archived as `backup_pre_v25_old_<timestamp>` instead of blocking the install.
- The installer refuses (changing nothing) only when the folder is clearly not a CM 03/04 folder, the game is running or files are not writable. An unusual exe length or database header only gives a warning.
- The game reports version 25.0.1.

Database content is unchanged from 25.0.0, so existing 25.0.0 saves keep working. Installer: `CM0304-Modern-25.0.1-Setup.exe`, 39,401,984 bytes, SHA-256 `97CC09DA977A93498B97E646EDB31E4E3BC2683BEB8C39577A520C4BDA61E7BB`.

## 25.0.0 - first public release

**World**

- Players and staff replaced with a 2025/26 set built from Football Manager 26 data (about 148,000 players and about 47,000 staff).
- Current club names, stadiums and finances for the supported nations.
- 28 nations with real 2025/26 divisions and cups, tested through full seasons and rollovers: England, Spain, Italy, France, Germany, Scotland, Holland, Portugal, Switzerland, Turkey, Czech Republic, Sweden, Wales, Northern Ireland, Argentina, Brazil, Norway, Croatia, Republic of Ireland, Slovakia, Austria, Denmark, Poland, Hungary, Greece, Finland, Ukraine and Belgium.
- 13 nations (Serbia and Montenegro, Australia, Japan, Russia, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR, Singapore) plus Israel are not selectable. Their clubs remain as foreign clubs with current rosters.

**Rules**

- Modern squad rules: 12 named players, 5 substitutes used.
- 2025/26 foreign-player limits per nation, where the game can express them.
- Updated EU flags.
- National-team managers.
- African Cup of Nations and year-related fixes.

**Interface**

- A Contributors screen.
- The game reports version 25.0.0.

**Installer**

- One setup program for a CM 03/04 4.1.5 installation. Checks every file, backs up the originals to `backup_pre_v25`, verifies the result, rolls back on failure, includes an uninstaller and a silent mode.
- SHA-256 of `CM0304-Modern-25.0.0-Setup.exe`: `e9c81c506b4e3e8b2b456e95873531c9e96cc557c367854c3967cb621ae00746`

See [known issues](known-issues.md) for what is not done yet.
