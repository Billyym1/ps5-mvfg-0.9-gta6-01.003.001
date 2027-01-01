# QSSR alongside MVFG 0.9 (GTA VI 01.003.001)

A modified build of [VI.QSSR](https://github.com/Clippy95/VI.QSSR) 0.2.7 by **Clippy95** that runs together with MVFG 0.9 frame generation. All credit for QSSR in GTA VI goes to Clippy95. Please don't report problems with this build to Clippy95 or Swordpdf.

![QSSR off and on, same spot](QSSR-off-vs-on-showcase.jpg)

Left: QSSR off (the game's own TAA). Right: QSSR on **with extra sharp**, so part of the difference is sharpening. 1080p to 4K on a base PS5. The close-ups are enlarged.

**[Download VI.QSSR-MVFG3](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/releases/tag/qssr-mvfg3)**, the newest build: distant textures stay sharper while QSSR upscales.

## What this build adds
- Loads beside MVFG 0.9. The stock VI.QSSR and MVFG both change the same game memory settings and clash.
- **Live on/off switch** in MVFG's own menu, on the *Your XML patches* page, plus an *extra sharp* switch. No restart needed.
- Two QSSR lines in MVFG's stats overlay: on or off, QSSR frames per second, and the sizes in use.

## You need
- A jailbroken **base PS5** and GTA VI **01.003.001** (PPSA38500)
- MVFG 0.9 for 01.003.001, from [this fork's releases](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/releases). Other MVFG versions are not supported.
- Your own `libScePsmlMfsr2b.prx`. It is a Sony file, so it is **not included**; please don't ask for it here.

If the log says `rc 80020063`, the SDK version in the module probably doesn't fit your copy of the game. That happened on my 12.70 console too. The backport tool below fixed it there.

## Backport tool
**[Download QSSR-backport-tool.html](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/releases/download/backport-tool-2/QSSR-backport-tool.html)** (version 2) and open it in any browser. Pick your firmware and the SDK label of your copy of the game, choose your own original `libScePsmlMfsr2b.prx`, and it makes a copy that fits. It works offline, never uploads your file and contains no Sony module.

| Firmware | Status | What it changes |
|---|---|---|
| 12.70, 12.02 | **Works** on a base PS5 | SDK label |
| 14.40 | **Reported to work** | SDK label |
| Other 12.xx, 13.xx, 14.xx | Expected to work, not tested | SDK label |
| 7.40 | **Works** with princ3-ali's VI.QSSR | SDK label, 11 functions added, 2 renamed |
| Other 7.00 to 11.60 | May work, not tested | The same as 7.40 |
| 4.03 | **Works** with princ3-ali's VI.QSSR | SDK label, 20 functions added, 2 renamed |
| 3.20 to 6.xx, other than 4.03 | **Not tested**, please report | The same as 4.03 |

These results are for the files with the 4.00 label. Other labels have not been tested on a console yet.

- **`rc 80020063` even with a converted file?** Not every copy of the game has the 4.00 label. Choose *Not sure? Read it from my game's eboot.bin* in the tool, and make the file again from your original.
- **Tried it on a firmware that isn't listed as working?** Please report it, whether it works or not, with the form under *Testers wanted*. The tool has a button that copies the details.
- Your game must be a copy that already runs on your firmware.
- Keep your original file, and please don't share the file the tool makes.

The part for 7.00 to 11.60 and 4.03 is [princ3-ali's converter](https://github.com/princ3-ali/VI.QSSR). rdmrocha's [backport helper](https://github.com/Clippy95/VI.QSSR/pull/23) was the first to list which functions each firmware lacks.

## Install
1. Put `libScePsmlMfsr2b.prx` in `/data/VI-QSSR/`.
2. Restart the PS5. Don't load the stock `VI.QSSR.elf` in the same session.
3. Before starting the game, load MVFG, then `VI.QSSR-MVFG3.elf`. Load only one QSSR file.
4. Start GTA VI and wait for **FRAME GEN ON**.
5. In MVFG, set the upscaler to **GAME TAA**, render **1080P**, output **4K**.
6. Open *Your XML patches* and turn on **QSSR upscaling (live)**.

The log is `/data/VI-QSSR/mvfg-payload.log`.

## Testers wanted: firmware 7.xx to 14.42
Only two firmwares have been tested so far, **12.70** and **13.60** (MVFG2, [reported by a player](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/issues/2)), both on a base PS5, so the real minimum and maximum are unknown. If you are already on any firmware from **7.xx to 14.42**, please try it and send a report, **whether it works or not**.

**[Send a test report](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/issues/new?title=Test%20report%3A%20PS5%20%28model%29%2C%20firmware%20%28version%29&body=%2A%2APS5%20model%3A%2A%2A%20%28Fat%20%2F%20Slim%20%2F%20Pro%29%0A%2A%2AModel%20number%3A%2A%2A%20%28on%20the%20label%2C%20for%20example%20CFI-1216A%29%0A%2A%2AFirmware%3A%2A%2A%0A%2A%2AGTA%20VI%20version%20and%20title%20ID%3A%2A%2A%20%28for%20example%2001.003.001%2C%20PPSA38500%29%0A%2A%2AMVFG%20file%20used%3A%2A%2A%20%28FAST%20or%20FINAL%29%0A%2A%2AlibScePsmlMfsr2b.prx%3A%2A%2A%20%28original%2C%20or%20made%20with%20the%20backport%20tool%29%0A%2A%2AOther%20mods%20loaded%3A%2A%2A%20%28none%2C%20or%20list%20them%29%0A%2A%2ARender%20and%20output%20size%3A%2A%2A%20%28for%20example%201080P%20to%204K%29%0A%0A%2A%2ADid%20FRAME%20GEN%20ON%20appear%3F%2A%2A%0A%2A%2AWhat%20does%20the%20QSSR%20line%20in%20the%20stats%20overlay%20say%3F%2A%2A%0A%2A%2AWhat%20happened%3F%2A%2A%20%28works%20%2F%20error%20message%20%2F%20crash%2C%20and%20when%29%0A%2A%2AHow%20long%20did%20you%20play%20with%20QSSR%20on%3F%2A%2A%0A%0A%2A%2ALogs%3A%2A%2A%20drag%20these%20files%20in%20here%0A-%20%2Fdata%2FVI-QSSR%2Fmvfg-payload.log%0A-%20%2Fdata%2Fps5-fg%2Flogs%2Fps5-fg-loader.txt%0A)** (the form is already filled in with the questions)

Please include:
- **PS5 model:** Fat, Slim or Pro, and the model number (CFI-xxxx)
- **Firmware version**
- **GTA VI version and title ID**
- **MVFG file used**, and any other mods loaded
- **Your `libScePsmlMfsr2b.prx`:** original, or made with the backport tool
- **What happened:** works, error message or crash, and what the QSSR line in the overlay says
- **Logs:** `/data/VI-QSSR/mvfg-payload.log` and `/data/ps5-fg/logs/ps5-fg-loader.txt`

Copy the logs before you start the game again, so the right run is in them. Reports are public, so look through the files before you post them.

Before you test:
- **Don't change your firmware for this.** Use the one you are on.
- It may crash the game or the console. Save your game first.
- **PS5 Pro:** this build is made for the base PS5 and is written to leave a Pro's settings alone, so QSSR is not expected to turn on. A log that confirms it is still useful.
- **Firmware 14.00 and up:** PS Store copies of the game are not supported.
- **`rc 80020063` in the log** means the PS5 refused the module. Use the *Backport tool* above and let it read the label from your game's `eboot.bin`.
- Please don't upload or ask for `libScePsmlMfsr2b.prx`, `Lossless.dll` or game files.

## Testing
- **MVFG3, firmware 12.70:** one base PS5, 1080p to 4K with FSR3 frame generation, with the version of MVFG FAST that has the DLL built in. No errors in the log, 30 real and 60 total frames a second, the same as with QSSR off.
- **MVFG2, firmware 13.60:** a player ran it on a PS5 Fat with the `auto-mvfg120-003-FAST-nodll.elf` download, 40 to 120 with MOTION ([report](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/issues/2)).

Not tested: other firmware, PS5 Pro, long sessions, and running beside other mods.

## Source and licence
GPL-3.0, same as VI.QSSR. Modified December 2026. The complete source of MVFG3 is in `viqssr-mvfg3-source.zip`, on its [release page](https://github.com/Billyym1/ps5-mvfg-0.9-gta6-01.003.001/releases/tag/qssr-mvfg3). `viqssr-mvfg-source.zip` in this folder is the source of MVFG2. In both: start with `src/mvfg.h` (working beside MVFG, the live switch) and `src/overlay.h` (the overlay lines), and build with `build_mvfg.py`. The original README, with its full credits, is `README-VI.QSSR.md` inside it.

Credits: Clippy95 and the VI.QSSR contributors; Swordpdf and contributors (MVFG); princ3-ali and BlackBearReloaded (backport tool, older firmware); rdmrocha (backport helper); Leonida Enhanced Edition; Thomas Pornin (BearSSL, MIT); PS5 Payload SDK.

## SHA-256
```
81c180890856d29e11958a0da38bf476e1a836a9e88464bb791e0b0dadcea560  VI.QSSR-MVFG3.elf
4f54b56a999b05b949db3bc008d04d65cfa2b7c63264d88dba7150463e3a2078  viqssr-mvfg3-source.zip
3b94193f6fb1cde475f73fec44fef0b9175734a4eed3543681ad5cf365741648  VI.QSSR-MVFG2.elf
e3c959714c7b636e681ccbdc01a2f88eaf75434fce7aac775f7a9b1ff8428146  viqssr-mvfg-source.zip
fece36d4d584c6859d0799b8aff2d4837253a61c4949c5a863965d50b86728a1  QSSR-backport-tool.html (version 2)
7f89689cff43432f771bc534a864d998954a3b4c9408afe71449c56316a8f110  QSSR-backport-tool.html (version 1)
```
