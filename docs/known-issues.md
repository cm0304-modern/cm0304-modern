# Known issues

This is what we know is not right in 26.3.0. If you find something else, please [report it](report-a-bug.md). Issues of the 25.x line are listed at the end.

## Nations

- **12 nations are not selectable:** Serbia and Montenegro, Australia, Japan, Mexico, Colombia, Indonesia, South Korea, Hong Kong, South Africa, India, China PR and Singapore. Their clubs exist as foreign clubs, with rosters from the older Football Manager 26 data, but their leagues were not updated. (Russia and Israel are playable in 26.0.0.)
- A few clubs (for example in Wales, Russia, Israel and Argentina) have no counterpart in the game's old club list and could not be placed in their league.

## The new data

- **Estimated attributes.** The Football Manager 27 database holds no attributes for many young, low-profile players (the game creates them when a new game starts). About 14,000 of them have attributes taken from the older Football Manager 26 database or estimated; they are plausible, not real.
- **Older facts for some clubs.** Lower-division clubs that have no page in the new database keep the facts (reputation, finances, facilities) of the older one.
- **Stadiums.** The stadiums of the clubs come from the older Football Manager 26 data (the new database has no stadium information), so a stadium that was built, renamed or enlarged for 2026/27 can still show its older name or capacity.
- **Staff dates.** The game recalculates some staff contract and birth dates itself when a new game starts, so the dates on the staff screens can differ from the database.
- **The economy is unchanged.** Wages and prize money follow the same model as in 25.x; they are not the 2026/27 figures.
- **Generated squads.** Some clubs have no matching squad in the source data. Those clubs get a generated squad (made-up players) so they can play.
- **Missing managers.** Some clubs have no manager.
- **National team managers.** 188 national teams have a manager read from the Football Manager 27 database (26.0.5). For 42 of the 230 national teams the game generates the manager: where the database names nobody (for example Mexico, Turkey and Ghana), where it names a manager without any ability data (nine nations) and for historic teams such as the Soviet Union. In a new game the preferred formation of every national team manager shows Unknown, and 33 of the 188 have no attribute values in the database.
- **Missing clubs.** A few real clubs could not be placed in a league and are left out of their country's league structure.
- **Reserve, B and youth teams.** Reserve, B and youth teams get their players only where the club already has such a team in the game database (1,342 players in 96 clubs); at other clubs these players stay in the first-team squad.
- **Squad numbers** are not set.
- **Histories.** The competition histories of the 30 nations are updated to 2025/26 (see the changelog); the histories of other competitions are still the original ones from 2003.
- **Player accuracy.** We do not claim that every player's details are correct.
- **Second nationality (26.3.0).** A person has at most one second nationality, even where Football Manager 27 lists more. One with no matching nation in the game (for example Gibraltar, Monaco or Zanzibar) is left out. For players, Montenegro shows as Serbia and Montenegro, South Sudan as Sudan, Chinese Taipei as China PR and Bonaire as Netherlands Antilles. The effects on national team selection, work permits and foreign-player limits were not tested in play.

## Game engine limits

- Some divisions keep their original size because the old game cannot handle another size without breaking its cups. Belgium, for example, keeps 18 clubs in each of its top two divisions, and the sizes of some other divisions (for example in Finland, Croatia, the Czech Republic and Holland) differ from the real ones.
- Lower divisions in several nations cannot be inspected while the game runs, so their fixture dates were not checked as closely as the top divisions.
- Second and later rollovers (more than two simulated seasons) have been tested for fewer nations than the first rollover.
- The game shows at most two hosts for a tournament: Euro 2028 shows England and the Republic of Ireland, World Cup 2030 shows Morocco and Spain.
- Creating a new game with many nations takes several minutes (10 to 12 minutes with all 30 nations on our test machine).

## European competitions

- The European places of 2026/27 are worked out from the real 2025/26 final tables, cup winners and UEFA coefficients. A few clubs can differ from the real lists (for example a club that qualified through a play-off, or a cup winner that is not in the game).
- The value pillar of the UEFA prize distribution is not modelled, so European income is lower than the real figures (the amounts are also scaled by 0.75).
- In the league-phase tables the Q (round of 16) and PI (play-off) marks appear only when a place is clinched, not provisionally after every matchday.
- A few tie-break details of the league phase are simplified (the disciplinary-points rule is not used).
- The Round drop-down on a competition screen can list a round that has not been drawn yet when a later round of the other path is already drawn.
- The competition pictures are simple 60x60 files; you can replace them with your own files of the same names in `data\graphics\pictures\competitions` (restart the game afterwards).
- Nations that are hidden in the new-game screen, Russia, Serbia and Montenegro, Liechtenstein and Kosovo do not send clubs to the European competitions.

## Install and compatibility

- Only CM 03/04 updated to version 4.1.5 is supported. The installer replaces `cm0304.exe`, so exe-level mods and cracks you use are replaced (your own exe is backed up and restored by the uninstaller).
- The installer cannot be tested against every game variant or language version. An unusual exe length or database header only gives a warning during install.
- **Saves.** Saves from 25.x, from earlier versions and from the original game do not work in 26.0.0. Start a new game.
- **Settings.** 26.0.0 keeps its settings under its own name, so options from your other CM 03/04 games do not carry over and the game starts in full screen: untick **Full Screen** under Preferences > Display Settings, or start `cm0304.exe` with `-windowed`. In the other interface languages two game texts (the welcome line and the server name) are shown in English.
- The commentary match view follows the same speed setting as the 2D view, so a fast setting also speeds up the commentary.
- The installer is not code-signed, so Windows SmartScreen shows an "unknown publisher" warning.
- **Update helper.** The game exe starts a small helper, `CM0304-UpdateCheck.exe`, when the game starts (an unsigned program, so antivirus or SmartScreen may warn about it). It only checks for a newer version of your own version line, see [the update notice](update-notice.md). You can switch it off, or simply delete it: the game works without it.
- Only Windows 10 and 11 are considered.
- The speed-up settings are read from `cm_proxy.cfg` (environment variables do not reach the game, which runs with administrator rights).

## The 25.x line

- Everything under "Game engine limits", "European competitions" and "Install and compatibility" above applies to 25.x too, except that Russia and Israel are hidden there and that its club and competition histories are still from 2003.
- **Fixed in 25.1.1:** in 25.1.0 the league-phase prize money was paid several times per match when the League Table tab of the live match screen was open. Money that a save already received through this bug stays in that save (it cannot be repaired). If you are still on 25.1.0, do not open that tab during a live European league-phase match.
- **Fixed in 25.1.1 for NEW games:** the Argentine second division (Primera Nacional, 36 clubs) has all 35 matchdays in its second half-season; a save made with an earlier version keeps its old Argentine second-division calendar and the Argentine leagues stay stuck in it. The Slovak First and Second Division calendars have 33 and 26 matchdays in new games (an existing save gets the right calendar at its next season). A rare crash of the Serie C Cup knock-out stage on 10-11 September of a new game with Italy (about 1 in 200 new games with Italy) is fixed; a save whose Serie C Cup was already built too short cannot be repaired.
- Saves from the original game and from versions before 25.1.0 do not work in 25.x (25.1.0 saves do).
