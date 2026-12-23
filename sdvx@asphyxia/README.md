SOUND VOLTEX
===
**Plugin Version:** fork-7.2.4
- Check for newer plugin versions [here](https://github.com/22vv0/asphyxia_plugins/releases?q=kfc&expanded=true).

**Supported game versions:**
- BOOTH (2013052900)
- infinite infection (2014102200)
- GRAVITY WARS (2016121200)
- HEAVENLY HAVEN (2019020600)
- VIVID WAVE (2020122200)
- EXCEED GEAR (2025120900)
- ∇ (2026122101)

**Required Asphyxia Core version** [1.50d](https://github.com/asphyxia-core/asphyxia-core.github.io/releases/tag/v1.50d) or above

**Notes**
- This is a fork of the [official Asphyxia SDVX plugin](https://github.com/asphyxia-core/plugins). If you have any concerns and issues with this fork of the plugin, please do **not** ask for support on the official Asphyxia channels, and do **not** contact the devs of the official plugin as they would not be able to help you because do not maintain this fork. Direct your concerns to the [GitHub issues page](https://github.com/22vv0/asphyxia_plugins/issues) of this repository.
- **Please keep a copy/backup of your savedata directory** so you have something to come back to in case of a problem with your database.
- Before using this plugin, make sure you have your latest `music_db.xml` files uploaded and run the [WebUI Asset Update](/plugin/sdvx@asphyxia/update%20webui%20assets). Do this every data and/or plugin update.


---
## Changelog

### ∇

#### 2026080400

- Added stamp event: `THE VOLTENIZER 2026 SPECIAL STAMP`
- Added new game over screens; appears at random
- Updated login info popups list
- Added version check/filter for game over chara textures

#### 2026082500

- Added new login gift toggles: `hololive Dreams X BEMANI Touch Panel Background Present`
- Added `PREMIUM GENERATOR Vol.9`
- Updated licensed songs list
- Added new Weekly Stamp Sheets
- Added music override: `BEMANI PRO LEAGUE -SEASON 5- Triple Tribe 0` songs - now blc unlockable
- Added music override: `GITADORA Special Stamp!` songs - now blc unlockable

#### 2026090100

- Added `VALKYRIE GENERATOR Vol.20`
- Added 47 new songs to MEGAMIX BATTLE
- Added 3 new options for appeal card frames
- Updated login info popups list

#### 2026091500

- Added `Valkyrie Generator hololive Dreams x BEMANI`
- Updated game over filter and appeal sticker IDs

#### 2026092900

- Started ARENA season 3: MEGAMIX BATTLE
- Added ARENA STATION Set 3
- Fixed IFS import error when plugin folder name is not `sdvx@asphyxia` or Core runs from a different directory ([#108](https://github.com/22vv0/asphyxia_plugins/issues/108))

#### 2026102700

- Updated licensed songs list
- Added new weekly stamp sheets
- Better appeal title/akaname string sanitation on WebUI asset update

#### 2026111000

- Added VALKYRIE GENERATOR Vol.21
- Added ability to change crew voice
- Added datecodes to PE lookup func
- Added new datecode customization item id limits for 261110

#### 2026112400

- Added December weekly stamp sheets
- Added new login unlock/s: BPL S6 original songs (W1-W2)
- Updated BLASTER GATE list: BPL S6 original songs (W1-W2)

#### 2026120800/2026121100

- Started rank match season 4 (ARENA, point system)
- Added ARENA STATION set 4
- Added new login unlock/s: BPL S6 original songs (W3-W4)
- Updated BLASTER GATE list: BPL S6 original songs (W3-W4)

#### 2026122101

- Added PREMIUM GENERATOR (beatmania IIDX 菱宮 津軽)
- Added X-TRIBUTE login unlock toggles
- Added new login unlock/s: BPL S6 original songs (W5)
- Updated BLASTER GATE list: BPL S6 original songs (W5 - will appear at 12/31)

### Misc

- Removed `Use BLASTER PASS` plugin setting. Now set per-profile in Customization page.
- Enabled `Advanced Input Check` in test menu
- Fix Asphyxia crashes when adding appeal card records that do not have textures included during WebUI asset update

---
## Todo:

1. Proper handling of appeal title customization.
2. Look into per-profile auto-unlock system
3. Look into how to make VF calculation on profile details page more accurate per-game version
4. GW - VW recommended song folder
5. Look for original stamp sheet text for GW/HH/VW if available
