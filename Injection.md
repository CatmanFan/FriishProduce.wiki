## Platforms
The following subarticles discuss how ROM injection and compatibility is handled for each platform.
* [NES/Famicom](https://github.com/CatmanFan/FriishProduce/wiki/Injection%3A-NES)
* [SNES/Super Famicom](https://github.com/CatmanFan/FriishProduce/wiki/Injection%3A-SNES)
* [Nintendo 64](https://github.com/CatmanFan/FriishProduce/wiki/Injection%3A-N64)

## Supported bases
Due to variance between emulator revisions used in original titles, this application only supports certain selected bases. On PAL Wii systems, bases which only support 50Hz may not run at the same frame rate and/or may be region-locked to support only PAL ROMs.

The following channels are allowed as of the forthcoming next public release (checkbox indicates whether each one has been confirmed to be tested w/no issues):

**NES:**
- [x] Kirby's Adventure (USA) - ROM CHR size: 32 x ​8 KB; ROM PRG size: 32 x 16 KB
- [x] Super Mario Bros. 3 (USA) - ROM CHR size: 16 x ​8 KB; ROM PRG size: 16 x 16 KB

Your ROM size must not exceed the total of the base ROM embedded within the WAD.

**SNES:**
- [x] Donkey Kong Country 2/Super Donkey Kong 2 (USA; EUR/PAL50; JPN) - original ROM size: 4 MB
- [x] Mario's Super Picross (EUR/PAL60) - original ROM size: 1 MB

Mario's Super Picross can additionally support ROMs at least 4 MB in size.

**N64:**
- [x] Bomberman Hero (USA; EUR)
- [x] Custom Robo V2 (JPN) - dark filter by default
- [x] Mario Golf (USA; EUR)
- [x] Mario Kart 64 (USA)
- [ ] Ogre Battle 64: Person of Lordly Caliber (USA; EUR/PAL60)
- [ ] Sin and Punishment (USA; EUR/PAL60)
- [x] Star Fox 64/Lylat Wars (USA; EUR) - dark filter by default
- [x] Super Mario 64 (USA)
- [x] The Legend of Zelda: Ocarina of Time (USA; EUR)

Your ROM size must not exceed the total of the base ROM embedded within the WAD. If your ROM encounters a region-lock error after being injected, try again using a different region version for the ROM.
Savedata is only generated if the ROM uses a cartridge saving method (EEPROM 4K / EEPROM 16K / SRAM / FlashRAM) which matches that of the base WAD. Likewise, Controller Pak support is missing by default.

**Adobe Flash:** (not implemented in application as of yet)
- [ ] Flash Placeholder (USA; EUR)
Search for this channel at the MarioCube website > WADs > Flash Injects, then pick the WAD corresponding to your Wii's region.

***

Proceed to **[Creating a WAD](https://github.com/CatmanFan/FriishProduce/wiki/Creating-a-WAD)**