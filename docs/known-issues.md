# Known issues

This is what we know is not right in 26.5.1. If you find something else, please [report it](report-a-bug.md). Issues of the 25.x line are listed at the end.

## Speed and size (26.5.0 and 26.5.1)

- **The game is slower than 26.4.1, and you will notice.** The database is far bigger. With all 33 nations and a Large database our test machine needed about 17 minutes to create the game and about nine and a half hours for one season on holiday; the transfer windows are the slowest part. A save took 257 MB at the start and 425 MB after one season. Ticking fewer nations means less to process; we have not measured how much that saves.
- **The faster player search** can now and then make a computer club choose another loan player, or the manager speculation news name another man, than the slower search would have.
- **Not tested:** playing with the finished installer on Windows (only the Start Menu news was checked there), a second season, loading a saved game with it, and the day of an agreed transfer. The [changelog](changelog.md) lists what was tested.

## Nations

- **12 nations are not selectable:** Kosovo, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR and Singapore. Their clubs exist as foreign clubs with their Football Manager 27 squads, but their leagues are not played. (Russia and Israel are playable since 26.0.0; Serbia, Montenegro and Romania since 26.4.0.)
- **Argentina's relegation is the game's own rule, not the real one.** On points averages the last two clubs of the 30-club league go down and the two above them go to a play-off. In real life the last club of the annual table and the last of the averages go down, without a play-off.

## Serbia, Montenegro, Kosovo and Romania

- **Serbia.** While the first 26 rounds are played, the table separates clubs level on points by their matches against each other; the real rule for that interim table is goal difference. From 2027/28 the top division has 12 clubs, and how those seasons are played is assumed: only 2026/27 has been published.
- **Montenegro.** The tables put head-to-head first all season; the real rules use goal difference first for places that decide nothing. The cup quarter-final hosts are drawn by lot (in reality a club that was at home in the round of 16 plays away). Mid-season the table can mark the bottom club as going to the play-offs before its relegation is certain (it is right at the end of the season). Some clubs have small squads.
- **Romania.** Clubs still level after every tie-break keep a fixed order (in reality they play a deciding match). The Cupa Romaniei is a plain knockout (the real cup has a group stage). There are no licensing rules, so any club can be promoted or play in Europe (CSA Steaua can go up; in reality it may not). Who goes up from Liga II, and who meets 13th and 14th, comes from the game's simulation of divisions that are not played. The super cup is not played.
- **Romania's first season.** The game records FCSB 4th in 2025/26 (really 8th), so that the four real clubs play in Europe.
- **Kosovo's** league is never played, so the same Kosovan clubs qualify for Europe every season.
- Not tested in play: the World Cup qualifying matches with 54 nations.

## The new data

- **Estimated attributes.** Football Manager 27 holds few or no attributes for many low-profile players. Where a skill is missing, the game rolls it from the ability when a new game starts. Where the ability, position, height or birth date is missing, it is estimated from similar players. These values are plausible, not real.
- **Small clubs left out.** Many very small Football Manager 27 clubs without a full squad, and their players, are left out to keep the game playable. Careers leave out spells at clubs the game does not have.
- **Stadiums.** They come from Football Manager 27. A club without a ground there shares a ground in its city.
- **Staff dates.** The game recalculates some staff contract and birth dates itself when a new game starts, so the dates on the staff screens can differ from the database.
- **The economy is unchanged.** Wages and prize money follow the same model as in 25.x; they are not Football Manager 27's or the 2026/27 figures.
- **No generated squads.** Earlier versions filled some clubs with made-up players. That has stopped: a club for which Football Manager 27 has no players has none in the database.
- **Missing managers.** Some clubs have no manager.
- **National team managers** come from Football Manager 27. Where it names nobody, the game generates the manager. Some have no preferred formation (Unknown).
- **Agreed transfers.** 72 players are set to join their new club on a later day. 32 players on loan who have agreed a later move are left out. We have not checked such a move on its day yet.
- **Award winners** of past seasons are not updated.
- **Women's football** is not included.
- **Reserve, B and youth teams.** The database puts nearly all players of a club in its first-team squad.
- **Squad numbers** come from Football Manager 27. Where two players of a club have the same number, only one of them keeps it.
- **Histories.** Past winners come from Football Manager 27 and, for some competitions, from public sources. A latest edition without a known winner or runner-up is left out, and a place can be empty when the club is not in the game.
- **Player accuracy.** We do not claim that every player's details are correct.
- **Other nationalities.** The effects on national team selection and foreign-player limits were not tested in play. In 26.5.0 a second nationality did not free a player from a UK or Irish work permit; 26.5.1 fixes that (in a game saved with 26.5.0, a player who already shows the Work Permit line keeps it until the game next handles a contract or transfer of that player).

## Game engine limits

- Some divisions keep their original size because the old game cannot handle another size without breaking its cups. Belgium, for example, keeps 18 clubs in each of its top two divisions, and the sizes of some other divisions (for example in Finland, Croatia, the Czech Republic and Holland) differ from the real ones.
- Lower divisions in several nations cannot be inspected while the game runs, so their fixture dates were not checked as closely as the top divisions.
- Second and later rollovers (more than two simulated seasons) have been tested for fewer nations than the first rollover, and not in 26.5.0 or 26.5.1.
- The game shows at most two hosts for a tournament: Euro 2028 shows England and the Republic of Ireland, World Cup 2030 shows Morocco and Spain.
- Creating a new game with many nations takes a while: about 17 minutes with all 33 nations and a Large database on our test machine.

## European competitions

- The European places of 2026/27 are worked out from the real 2025/26 final tables, cup winners and UEFA coefficients. A few clubs differ from the real lists (for example København and Penybont, who qualified through play-offs).
- The value pillar of the UEFA prize distribution is not modelled, so European income is lower than the real figures (the amounts are also scaled by 0.75).
- In the league-phase tables the Q (round of 16) and PI (play-off) marks appear only when a place is clinched, not provisionally after every matchday.
- A few tie-break details of the league phase are simplified (the disciplinary-points rule is not used).
- The Round drop-down on a competition screen can list a round that has not been drawn yet when a later round of the other path is already drawn.
- The competition pictures are simple 60x60 files; you can replace them with your own files of the same names in `data\graphics\pictures\competitions` (restart the game afterwards).
- Russia and Liechtenstein do not send clubs to the European competitions. Before 26.4.0, Serbia and Montenegro and Kosovo sent none either.

## Install and compatibility

- Only CM 03/04 updated to version 4.1.5 is supported. The installer replaces `cm0304.exe`, so exe-level mods and cracks you use are replaced (your own exe is backed up and restored by the uninstaller).
- The installer cannot be tested against every game variant or language version. An unusual exe length or database header only gives a warning during install.
- **Saves.** Saves made with 26.5.0 load in 26.5.1. Saves made with 26.4.1 or earlier are not supported, and saves from 25.x and from the original game do not work.
- **Settings.** 26.0.0 keeps its settings under its own name, so options from your other CM 03/04 games do not carry over and the game starts in full screen: untick **Full Screen** under Preferences > Display Settings, or start `cm0304.exe` with `-windowed`. In the other interface languages two game texts (the welcome line and the server name) are shown in English.
- The commentary match view follows the same speed setting as the 2D view, so a fast setting also speeds up the commentary.
- The installer is not code-signed, so Windows SmartScreen shows an "unknown publisher" warning.
- **Update helper.** The game exe starts a small helper, `CM0304-UpdateCheck.exe`, when the game starts (an unsigned program, so antivirus or SmartScreen may warn about it). It only checks for a newer version of your own version line, see [the update notice](update-notice.md). Since 26.5.1 it cannot be switched off. If your antivirus removes it, the game still works, but you are not told about new versions.
- Only Windows 10 and 11 are considered.
- The speed-up settings are read from `cm_proxy.cfg` (environment variables do not reach the game, which runs with administrator rights).

## The 25.x line

- Everything under "Game engine limits", "European competitions" and "Install and compatibility" above applies to 25.x too, except that Russia and Israel are hidden there and that its club and competition histories are still from 2003.
- **Fixed in 25.1.1:** in 25.1.0 the league-phase prize money was paid several times per match when the League Table tab of the live match screen was open. Money that a save already received through this bug stays in that save (it cannot be repaired). If you are still on 25.1.0, do not open that tab during a live European league-phase match.
- **Fixed in 25.1.1 for NEW games:** the Argentine second division (Primera Nacional, 36 clubs) has all 35 matchdays in its second half-season; a save made with an earlier version keeps its old Argentine second-division calendar and the Argentine leagues stay stuck in it. The Slovak First and Second Division calendars have 33 and 26 matchdays in new games (an existing save gets the right calendar at its next season). A rare crash of the Serie C Cup knock-out stage on 10-11 September of a new game with Italy (about 1 in 200 new games with Italy) is fixed; a save whose Serie C Cup was already built too short cannot be repaired.
- Saves from the original game and from versions before 25.1.0 do not work in 25.x (25.1.0 saves do).
