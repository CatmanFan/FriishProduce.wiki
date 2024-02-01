## Platforms
The following subarticles discuss how ROM injection and compatibility is handled for each platform.
* [NES/Famicom](https://github.com/CatmanFan/FriishProduce/wiki/Injection-%28NES%29)
* [SNES/Super Famicom](https://github.com/CatmanFan/FriishProduce/wiki/Injection-%28SNES%29)
* [Nintendo 64](https://github.com/CatmanFan/FriishProduce/wiki/Injection-%28N64%29)
* [TurboGrafx-16/PC Engine HuCARD](https://github.com/CatmanFan/FriishProduce/wiki/Injection-%28TG16-&-PCE-HuCARD%29)
* [Shockwave/Adobe Flash](https://github.com/CatmanFan/FriishProduce/wiki/Injection-%28Flash%29)

## Supported bases
To minimize potential compatibility issues, this application is set to only support certain selected bases, whereas other base WADs not listed may not be detected or usable. On PAL Wii systems, bases which only support 50Hz may not run at the same frame rate and/or may be region-locked to support only PAL ROMs.

Some bases use separate emulator revisions which may differ in functionality or compatibility for ROMs. These are marked below with the version used where appropriate.

### List
The following base channels are allowed as of the latest legacy version ([v0.26-beta](https://github.com/CatmanFan/FriishProduce/releases/tag/v0.26-beta)):

**NES:**
* Kirby's Adventure (USA; EUR; JPN; KOR) - *ROM CHR size: 32 x ​8 KB; ROM PRG size: 32 x 16 KB*
* Ninja Gaiden (USA; EUR/PAL60; JPN) - *ROM CHR size: 16 x ​8 KB; ROM PRG size: 8 x 16 KB*
* Super Mario Bros. 3 (USA; EUR; JPN; KOR) - *ROM CHR size: 16 x ​8 KB; ROM PRG size: 16 x 16 KB*

The max. ROM size limit allowed is **that of the original base**.

**SNES:**
* Donkey Kong Country 2/Super Donkey Kong 2 (USA; EUR; JPN; KOR) - *original ROM size: 4 MB*
* Kirby's Dream Land 3 (USA; EUR/PAL60; JPN) - *original ROM size: 4 MB*
* Kirby Super Star (USA; EUR; JPN) - *original ROM size: 4 MB*
* Mario's Super Picross (EUR/PAL60) - *original ROM size: 1 MB*
* Natsume Championship Wrestling (USA; EUR/PAL60; JPN) - *original ROM size: 2 MB*
* Secret of Mana (USA; EUR; GER; FRA; JPN) - *original ROM size: 2 MB*
* Super Mario RPG: Legend of the Seven Stars (USA; EUR/PAL60; JPN) - *original ROM size: 4 MB*
* Super Metroid (USA; EUR; JPN; KOR) - *original ROM size: 3 MB*

The max. ROM size limit allowed is **4 MB**.

**N64:**
* Bomberman Hero (USA; EUR; JPN) - *revision 2/ROMC*
* F-Zero X (USA; EUR; JPN) - *revision 1*
* Custom Robo V2 (JPN) - *revision 2/ROMC*
* The Legend of Zelda: Ocarina of Time (USA; EUR; JPN) - *revision 1*
* Mario Golf (USA; EUR; JPN) - *revision 2/ROMC*
* Mario Kart 64 (USA; EUR; JPN) - *revision 1*
* Mario Kart 64 (KOR) - *revision 2/ROMC*
* Mario Party 2 (USA; EUR; JPN) - *revision 2/ROMC*
* Ogre Battle 64: Person of Lordly Caliber (USA; EUR/PAL60; JPN) - *revision 2/ROMC*
* Pokémon Snap (USA; EUR/PAL60; JPN) - *revision 2*
* Sin and Punishment (USA; EUR; JPN) - *revision 2*
* Star Fox 64/Lylat Wars (USA; EUR; JPN) - *revision 1*
* Star Fox 64 (KOR) - *revision 2/ROMC*
* Super Mario 64 (USA; EUR; JPN) - *revision 1*
* Yoshi's Story (USA; EUR; JPN) - *revision 2*

The max. ROM size limit allowed is **32 MB**, unless when using ROM allocation (only available for emulator revision 1).

**Master System:**
* Alex Kidd: The Lost Stars (USA; EUR; JPN) - *revision 2*
* Phantasy Star (USA; EUR) - *revision 3*
* Phantasy Star (JPN) - *revision 2*
* Sonic the Hedgehog (USA; EUR; JPN) - *revision 1*
* Sonic the Hedgehog 2 (USA; EUR; JPN) - *revision 1*
* Wonder Boy in Monster Land (USA; EUR; JPN) - *revision 2*

The max. ROM size limit allowed is **512 KB**.

**Mega Drive/Genesis:**
* Columns (USA; EUR; JPN) - *revision 1*
* Columns III: Revenge of Columns (USA; EUR; JPN) - *revision 2*
* Comix Zone (USA; EUR; JPN) - *revision 1*
* Earthworm Jim (USA; EUR; JPN) - *revision 2*
* Earthworm Jim 2 (USA; EUR; JPN) - *revision 3*
* Pulseman (USA; EUR; JPN) - *revision 3*
* Sonic 3D Blast (USA; EUR; JPN) - *revision 2*
* Sonic & Knuckles (USA; EUR; JPN) - *revision 3*
* Sonic the Hedgehog (USA; EUR; JPN) - *revision 1*
* Sonic the Hedgehog 3 (USA; EUR; JPN) - *revision 2*
* Streets of Rage 2 (USA; EUR; JPN) - *revision 2*
* Wonder Boy in Monster World (USA; EUR; JPN) - *revision 1*

The max. ROM size limit allowed is **~5.25 MB**.

**TurboGrafx-16/PC Engine (HuCARD):** (max. ROM size limit: 2.5 MB)
* Bomberman '93 (USA; EUR)
* Bomberman '94 (USA; EUR; JPN)
* Moto Roader (USA; EUR; JPN)
* Dungeon Explorer (USA; EUR; JPN)
* Super Star Soldier (USA; EUR; JPN)
* Galaga '90 (USA; EUR; JPN)
* Chase H.Q. (USA; EUR; JPN)
* Street Fighter II': Champion Edition (USA; EUR; JPN)
* Daimakaimura (JPN) - *SuperGrafx base*
* Darius Plus (JPN) - *SuperGrafx base*

The max. ROM size limit allowed is **~2.5 MB**.

**Adobe Flash:**
* Flash Placeholder (USA; EUR) / Back to Nature (EUR)

If you are using the Flash Placeholder, search for it at the MarioCube website > WADs > Flash Injects, then download the WAD corresponding to your Wii's region. SWFs of any size can be used.

***

Proceed to **[Creating a WAD](https://github.com/CatmanFan/FriishProduce/wiki/FriishProduce-Legacy-‐-Creating-a-WAD)**