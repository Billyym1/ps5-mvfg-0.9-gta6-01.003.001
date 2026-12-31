# QSSR alongside MVFG 0.9 (GTA VI 01.003.001)

A modified build of [VI.QSSR](https://github.com/Clippy95/VI.QSSR) 0.2.7 by **Clippy95** that runs together with MVFG 0.9 frame generation. All credit for QSSR in GTA VI goes to Clippy95. Please don't report problems with this build to Clippy95 or Swordpdf.

![QSSR off and on, same spot](QSSR-off-vs-on-showcase.jpg)

Left: QSSR off (the game's own TAA). Right: QSSR on **with extra sharp**, so part of the difference is sharpening. 1080p to 4K on a base PS5. The close-ups are enlarged.

## What this build adds
- Loads beside MVFG 0.9. The stock VI.QSSR and MVFG both change the same game memory settings and clash.
- **Live on/off switch** in MVFG's own menu, on the *Your XML patches* page, plus an *extra sharp* switch. No restart needed.
- Two QSSR lines in MVFG's stats overlay: on or off, QSSR frames per second, and the sizes in use.

## You need
- A jailbroken **base PS5** and GTA VI **01.003.001** (PPSA38500)
- MVFG 0.9 for 01.003.001, from [this fork's releases](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/releases). Other MVFG versions are not supported.
- Your own `libScePsmlMfsr2b.prx`. It is a Sony file, so it is **not included**; please don't ask for it here.

On firmware 12.70 the PS5 refused my module (`rc 80020063` in the log) because the SDK version it was marked with was newer than the game's. It loaded once the copy was marked with the game's SDK version.

## Install
1. Put `libScePsmlMfsr2b.prx` in `/data/VI-QSSR/`.
2. Restart the PS5. Don't load the stock `VI.QSSR.elf` in the same session.
3. Before starting the game, load MVFG, then `VI.QSSR-MVFG2.elf`.
4. Start GTA VI and wait for **FRAME GEN ON**.
5. In MVFG, set the upscaler to **GAME TAA**, render **1080P**, output **4K**.
6. Open *Your XML patches* and turn on **QSSR upscaling (live)**.

The log is `/data/VI-QSSR/mvfg-payload.log`.

## Testing
Tested on one base PS5 with firmware 12.70, 1080p to 4K, with the version of MVFG FAST that has the DLL built in: on/off switching, the menu and the overlay all worked, with no errors in the log. The longest logged session was about 9 minutes, on the build just before the overlay was added.

Not tested: the `-nodll` MVFG downloads in game (the part QSSR hooks into was compared and is identical), other firmware, PS5 Pro, long sessions, and running beside other mods.

## Source and licence
GPL-3.0, same as VI.QSSR. Modified December 2026. The complete source of this build is in `viqssr-mvfg-source.zip`: start with `src/mvfg.h` (working beside MVFG, the live switch) and `src/overlay.h` (the overlay lines), and build with `build_mvfg.py`. The original README, with its full credits, is `README-VI.QSSR.md` inside it.

Credits: Clippy95 and the VI.QSSR contributors; Swordpdf and contributors (MVFG); Leonida Enhanced Edition; Thomas Pornin (BearSSL, MIT); PS5 Payload SDK.

## SHA-256
```
3b94193f6fb1cde475f73fec44fef0b9175734a4eed3543681ad5cf365741648  VI.QSSR-MVFG2.elf
e3c959714c7b636e681ccbdc01a2f88eaf75434fce7aac775f7a9b1ff8428146  viqssr-mvfg-source.zip
```
