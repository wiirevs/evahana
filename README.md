# Second Hanafuda Impact for Wii

Second Hanafuda Impact (GAINAX, 1999, Windows), ported to the Nintendo Wii by [WiiRevs](https://wiirevs.com).

This is a native port, not an emulator: the game's own program runs as native Wii code. The voices have English subtitles, and the menus can be shown in English.

## Download

Get `evahana.zip` from [Releases](../../releases/latest).

## Bring your own game

WiiRevs doesn't include or link to any game files. You need the game's files from the Second Hanafuda Impact CD-ROM you own.

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `evahana.zip` to the root of the SD card. That gives you `apps/evahana/`, and the menu help pictures and the music's soundfont in `wiirevs/evahana/`.
3. From the CD's `EVA_HANA` folder, copy `EVA_HANA.EXE`, `EVA_HANA.HLP` and the `EH_B`, `EH_C`, `EH_F`, `EH_M`, `EH_S`, `EH_V` and `EH_W` folders into `sd:/wiirevs/evahana/`. Copy `INSTALL.BIN` from the root of the CD there too.
4. Start Second Hanafuda Impact from the Homebrew Channel.

`EVA_HANA.HLP` is optional: the game runs without it, but Help shows the game's own pictures only when it's there.

No room on the card? The game's folder can go on a USB drive instead, as `usb1:/wiirevs/evahana/` (the app stays on the SD card). When both have it, the SD card's is used.

The game checks its files when it starts and lists any that are missing or wrong.

## Controls

Point the Wii Remote and press A to click; + or 1 accepts, B or 2 goes back. Held sideways, the D-pad moves between choices, 1 selects and 2 goes back. On a GameCube controller, Classic Controller or Wii U Pro Controller the stick moves the pointer, the D-pad moves between choices, A clicks, Start (+) accepts and B goes back. HOME (Z on the GameCube controller) opens the menu: rumble, translation and subtitles, the game's settings, help and credits.

## Music

The game's MIDI music plays through [TimGM6mb](https://sourceforge.net/p/mscore/code/HEAD/tree/trunk/mscore/share/sound/) by Tim Brechbill (GPL-2), included as `wiirevs/evahana/TimGM6mb.sf2`. Without it the game plays its voices and sound effects but no music.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a question? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Second Hanafuda Impact and Evangelion are trademarks of their owners. Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by any of them.
