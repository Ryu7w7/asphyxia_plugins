# DanceDanceRevolution

**Plugin Version:** 3.2.3
- Check for newer plugin versions [here](https://github.com/22vv0/asphyxia_plugins/releases?q=mdx&expanded=true).

**Supported game versions:** WORLD (2026022400, 2026032400, 2026052600)

**Required Asphyxia Core version** [1.50c](https://github.com/asphyxia-core/asphyxia-core.github.io/releases/tag/v1.50) and above

**Notes:**
- Please be aware that this plugin and the savefile it produces are incompatible with the official plugin, or any other forks. Please be cautious of using other plugins' savefiles with this fork of the plugin, or using this fork's savefile with other plugins.
- Please back up your save data to prevent unwanted issues (just in case)

Changelog
===========

### WORLD 2026052600

- Added 13 new songs: ポルカドット・ダンス・ガール, Stars In The Sky, Miles on It, Silent Flame,Never Fade, Proof of the existence, 魄, 幸せのマ法は解けなイ.*・.+ ☆, はるかぜリスタート！, 電幻圏, MYSTIC CUBE, Dual Bladez, neu (STARDOM Remix), 少女、摩天楼へ. They are unlocked, as their events and packs are not available on the server. glacia (STARDOM Remix) is in the musicdb but not released yet, so it is left out
- Added the new CHALLENGE charts of KEEP ON MOVIN', CUTIE CHASER, Abyss, サナ・モレッテ・ネ・エンテ, TSUGARU, The legend of MAX, Forever Sunshine, Mind Parasite, 怒れる大きな白い馬 and volcano (unlocked)
- Brought in the missing 2026022400 data: 打打打打打打打打打打 and Din Don Dan (にじさんじダンス部 ver.), 44 CHALLENGE charts and the CHALLENGE levels of 7 more songs and MODEL FT2 Miracle Version
- Previous Advance play songs are now unlocked
- Added the CHALLENGE charts of Arcadia, DanRevoAthlon, Don't Stop The HYPERCORE, The Ashes of Boreas and バッドユース・アウェイク, with their EXTRA SAVIOR WORLD events (The 1st MUSIC CREATOR AUDITION CHALLENGE)
- Added event data: EXTRA SAVIOR WORLD - The 5th and 6th MUSIC CREATOR AUDITION, GALAXY BRAVE - LUMINOUS and ROCK
- Added the missing Advance play events that unlock the 2026022400 CHALLENGE charts
- Added PREMIUM CUSTOMIZER 「不知火フレア」
- Fixed the DP levels of 38738 (one level was missing, shifting the DP charts)

### WORLD

- WORLD LEAGUE 15 (Duration: 2026/12/13-2027/01/11), with the updated league songs
- WORLD LEAGUE 14 (Duration: 11/14-12/12)

### WORLD LEAGUE fixes

- Player's season data are now being kept instead of being overwritten every time a new season starts
- Fixed bug where players' previous class aren't carried over to the next running season
- Fixed silver class demotion rank border not being set properly
- Fixed silver class promotion and demotion score borders being swapped
- League data saved without an id is now removed on startup

### Fixes

- Fixed World/Area/Machine chart hiscores not saving for non-existent records

### WebUI

- Added `Profile > League Data` page — check your League data from seasons 11 and above (**that is** if they haven't been overwritten yet)
- Fixed the customize previews that did not load: the newest appeal boards, characters, backgrounds, lane backgrounds and lane covers had no image

musicdb.xml Usage Guide
===========

### Upload your DDR music_db xml file(s)

#### File uploads
* `musicdb.xml for musicdata_load`: musicdb.xml file to use for importing unlock and difficulty level info. Note that the plugin has its own unlock info/diff level overrides (`SONGS_OVERRIDE_WORLD` in `data/world.ts`) that will take priority over this.
* `musicdb.xml for WebUI`: musicdb.xml file to retrieve song titles from, for use in WebUI. It's recommended to use the mdb found in the same game version you're playing on. Keep this blank if you want to use the same file as above.

#### Sample setups
1. I use a modified WORLD musicdb with all difficulties and limited info defined for all songs. I do not need to use a separate musicdb.xml for WebUI (but I would also update this file to include upcoming songs.)
2. I use the last A3 musicdb for `musicdata_load`. This will set difficulty and limited data for songs released up until A3. WORLD songs info will be set using `SONGS_WORLD` defined in `data/world.ts`. Then I use WORLD musicdb for WebUI, so I could get all titles of songs released up until WORLD (I would need to replace this file every time the game updates its song list, and whenever songs released prior to WORLD get new charts or have their difficulties adjusted, `SONGS_OVERRIDE_WORLD` defined in `data/world.ts` will handle them.)

### Configure plugin settings:
* `Unlock all songs`: makes all songs playable. Requires mdb xml to pull song ids from.
* `WORLD LEAGUE`: activates WORLD LEAGUE if toggled on while there is an ongoing season.


To do:
===========

1. Rival loading and figure out unknown values in rival record_str
