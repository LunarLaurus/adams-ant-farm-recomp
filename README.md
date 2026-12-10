# Adam's Ant Farm

A native PC port of **Body Harvest** (Nintendo 64, 1998). It is built from the community decompilation of the game and statically
recompiled with N64Recomp, for 64-bit Windows and Linux. The US release and the European (PAL) release both run.

> **Pre-1.0.** The game is playable from start to finish with real audio, but it is not finished and you will find rough edges. Please tell
> me what you find (see [Reporting problems](#reporting-problems)).

**No game data is included, in any form.** You need your own dump of the game:

| Release | SHA-1 of the ROM |
|---|---|
| USA | `bbb6666f5014a473747ee4145f036d9fb25d7348` |
| Europe (PAL) | `67750e2e7ab46fedf65a271ab7f4c7aad92ae355` |

The launcher tells the two apart from the file and starts the matching game. The package contains no copy of the ROM: you point the
launcher at your own file.

## Download

Take the newest build from the [Releases page](../../releases): a Windows zip or a Linux tarball. `SHA256SUMS` lists the checksum
of each file. Builds below 1.0 are not finished; the release notes list what is known not to work.

## Run it

**Windows (64-bit).** Unzip anywhere and run `bh-launcher.exe`. The package holds no DLL: on first run the launcher downloads
`SDL2.dll` into `libs/`, checking it against a pinned SHA-256 before it is used. You need the *Microsoft Visual C++ Redistributable
(x64) 2015-2022*. The programs are **unsigned**, so Windows SmartScreen may warn the first time.

**Linux (x86-64).** Unpack and run `./bh-launcher`. You need libcurl (`libcurl.so.4`) and GTK 3 from your distribution; SDL2 is in the
package folder and is loaded from there. The programs need glibc 2.34 or newer (checked on every build, not measured on any distribution
here) and a Vulkan driver for the game itself.

The project's continuous integration starts the Linux package, with no display, in a current Fedora container and a current Arch Linux
container (Arch stands in for SteamOS 3, which is Arch-based; Valve's own snapshot is older than the current Arch, so this is not a test of
SteamOS itself). Each container has only these packages installed on top of its base image:

| Distribution | Packages installed | Result |
|---|---|---|
| Fedora Linux 45 (glibc 2.44) | `gtk3 libcurl vulkan-loader mesa-vulkan-drivers` | both games boot (2026-12-06, package 0.11.125) |
| Arch Linux (current, glibc 2.44, SteamOS stand-in) | `gtk3 curl vulkan-icd-loader vulkan-swrast` | both games boot (2026-12-06, package 0.11.125) |

On Fedora the launcher prints `/lib64/libcurl.so.4: no version information available`; it is a harmless warning and the launcher runs.

Not tried: a real Steam Deck, or any distribution's real desktop. The check boots both games on the null renderer, so it does not exercise
a graphics driver.

Then choose your ROM in the launcher and press **Play**. A graphics card with Vulkan support is needed; on Windows you can switch the
graphics API to Direct3D 12 in the launcher if the game will not start (its two extra files are downloaded when you do).

## The map tool

The package also holds `bh-map-tool` (`bh-map-tool.exe` on Windows), a viewer for the level data in your own ROM and a map editor. Run it from
the package folder and open your ROM in it, or start it with `bh-map-tool --rom <path>`; it only reads the ROM. A map you save becomes a mod in
the `mods` folder of the session folder the game reads, and the tool lists it in `mods.json` there, so the game loads it on its next start.
On Linux it needs GTK 3 (already in the list above) and nothing more; on Windows it needs the same `SDL2.dll` the launcher downloads.

## What it adds

- **Picture:** widescreen with the HUD anchored to the screen edges, resolution scaling, MSAA, supersampling, N64 three-point
  filtering, a high-colour framebuffer, and adjustable draw, fog and camera distance, live.
- **Textures:** texture packs, and offline extraction and upscaling of the game's own textures.
- **Input:** keyboard, mouse and controller together, with every action rebindable per pad in the launcher's **Controls** window and the
  pad's own button pictures shown.
- **In game:** a **Settings** icon in both pause menus, in the game's own style, changes the options while you play.
- **Audio:** the game's own sound microcode, recompiled rather than imitated.

Defaults reproduce the original game, so an untouched install plays like the console.

## Randomizer (experimental)

The launcher has a **Randomizer (experimental)** seed field, empty and off by default. With a seed (a number, or a `BHSEED1/...` code
someone shared; **Random seed** picks one), Play shuffles where alien waves and vehicles spawn, and the same seed gives the same game each
time. Nobody has checked that the result can be played: a shuffled spawn may land somewhere odd or out of reach. Leave the field empty and
the game is exactly as your ROM has it.

## Screenshots

![The Comet, in 16:9 with the picture and distance settings turned up](media/wide169-comet.jpg)

The same moment in America, as the console drew it, in 16:9 and in an ultrawide window (the wide two have the picture and distance settings
turned up; the extra width brings a parked car into view at the right, which the 4:3 picture does not show at all):

| Console (4:3) | 16:9 | Ultrawide (about 21:9) |
|---|---|---|
| ![America, as the console drew it](media/vanilla-america.jpg) | ![America in 16:9](media/wide169-america.jpg) | ![America in ultrawide](media/wide219-america.jpg) |

These are screenshots of the program running, and more are in [media](media/README.md), with the settings used for each.

## Reporting problems

1. In the launcher open the **Session** window and choose **Generate data package**. It collects the log and settings and removes personal
   paths.
2. Choose **Generate Bug Report** in the same window: it opens the **Bug report** form in your browser with the version, game, operating
   system and graphics API filled in (or open an [issue](../../issues/new/choose) yourself with that form). Attach the package. Say your
   graphics card and what happened.

Questions, ideas and "how do I...?" go in [Discussions](../../discussions). Please never attach a ROM or anything extracted from one.

## Known limits

- This is a pre-1.0 build, so its debug tools (F8) are still in the game.

## Licence

The original code here is under the **Apache-2.0** licence ([LICENSE](LICENSE), [NOTICE](NOTICE)). The program you download links
N64ModernRuntime, so **a built program is a combined work under the GPL-3.0**; every release carries the licence texts and a
`SOURCE.txt` that names the release's **source archive** (`adams-ant-farm-source-<version>.tar.gz`, an asset of the same release).
[THIRD_PARTY.md](THIRD_PARTY.md) lists every dependency and its licence, and [NOTICES.md](NOTICES.md) the attributions.

The decompilation this is built on has no public licence of its own. It was produced collaboratively by me and Jay (jaytheham), who has
given me permission to use and distribute his contributions as part of this project; that permission is specific to this project and is
not a general licence. **Read [LEGAL.md](LEGAL.md) before redistributing anything.**
This project is not affiliated with Nintendo, Argonaut Software or the original game's rights holders.

## Credits

Built on [jaytheham's Body Harvest decompilation](https://github.com/jaytheham/body-harvest-decompilation),
[N64Recomp](https://github.com/N64Recomp/N64Recomp), [N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) and
[RT64](https://github.com/rt64/rt64). Two earlier Body Harvest ports informed this one:
[Body Harvest: Recompiled](https://github.com/danielgomesvieira2000/body-harvest-recomp) and
[BodyHarvest-PC-Port](https://github.com/12feihu/BodyHarvest-PC-Port).
