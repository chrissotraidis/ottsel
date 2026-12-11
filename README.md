# Ottsel

<p align="center">
  <img src="src/shell/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="Ottsel app icon">
</p>

<p align="center">
  <img alt="iPad, iPhone and Mac" src="https://img.shields.io/badge/platform-iPad%20%7C%20iPhone%20%7C%20Mac-0A84FF?logo=apple">
  <img alt="iOS and iPadOS 18.5+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-18.5%2B-0A84FF?logo=apple">
  <img alt="OpenGL ES 3.0 on Metal through ANGLE" src="https://img.shields.io/badge/renderer-Metal%20(ANGLE)-5E5CE6">
  <a href="https://github.com/open-goal/jak-project"><img alt="A port of OpenGOAL's decompilation" src="https://img.shields.io/badge/decompilation-OpenGOAL-8E44AD"></a>
  <img alt="Game code compiled ahead of time, no JIT" src="https://img.shields.io/badge/GOAL-ahead--of--time%20ARM64-FF9F0A">
  <img alt="Runs on a physical iPad at 60 fps" src="https://img.shields.io/badge/iPad%20hardware-60%20fps-34C759">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build Ottsel with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Jak and Daxter: The Precursor Legacy on iPad, iPhone and Mac, built on OpenGOAL's decompilation of the game.**
Naughty Dog's original game code, decompiled into source by OpenGOAL, is
compiled ahead of time to signed ARM64, with no emulator and no JIT. Ottsel
adds touch controls, controllers, TV output, cheats, texture packs and a Play as
Mario mod. Supply your own disc image.

[OpenGOAL](https://github.com/open-goal/jak-project) decompiled the game's
PlayStation 2 code back into readable GOAL source and wrote a new compiler, a
C++ runtime and an OpenGL renderer so it runs natively on PC. iOS doesn't let an
app create executable code, so Ottsel compiles all of that source to ARM64 on
your Mac and signs every module into the app. It adds the ARM64 compiler
backend, the signed-code loader and the iPad, iPhone and Mac app. OpenGOAL's
renderer runs on Metal through [ANGLE](https://chromium.googlesource.com/angle/angle).
Your disc supplies the levels, textures, music, voices and text. See
[how Ottsel works](docs/HOW_IT_WORKS.md).

> [!IMPORTANT]
> **Bring your own disc.** Ottsel builds from your own disc image of *Jak and Daxter: The Precursor
> Legacy* for PlayStation 2: **USA, `SCUS-97124`, the original Black Label release**. The build checks
> the disc and stops on the Greatest Hits, PAL, Japanese and Korean versions
> ([which disc exactly](docs/PLAYER_GUIDE.md#which-disc-you-need)). This repository contains no disc
> image, extracted game files or saves.

> [!NOTE]
> **AI disclosure:** Ottsel uses substantial AI assistance for code, tests, documentation, debugging and
> maintenance. There is no audited percentage of AI-generated code. Status and test records describe
> what was checked. This disclosure concerns Ottsel's workflow, not the authorship of OpenGOAL.

<a id="build-your-own-with-padmint"></a>
<a id="which-disc-you-need"></a>
## Get Ottsel

There is no download. The app you build holds files made from your disc, so
[PadMint](https://github.com/chrissotraidis/padmint) builds your own copy on an
Apple Silicon Mac. It makes the app (an `.ipa` for iPhone and iPad, or a zipped
Mac app) and an **Ottsel game data** folder made from your disc, which you
import in the app once.

You need:

- a Mac with Apple silicon, full Xcode with its iOS platform, and about 20 GB of free space.
- `brew install cmake ninja ripgrep glslang spirv-cross`
- your disc image: USA `SCUS-97124` Black Label, as an `.iso`.
- for iPhone and iPad: iOS or iPadOS 18.5 or later with Developer Mode on, and an Apple ID to sign the
  app with Sideloadly or Xcode (a free Apple ID works, but its apps expire after seven days).

Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest) (0.5.2 or newer), unzip it,
double-click `PadMint.command`, choose Ottsel and your disc image, and click **Make my copy**.

**On iPhone or iPad:**

1. Install the `.ipa` with [Sideloadly](https://sideloadly.io), AltStore or Xcode.
2. Copy the game-data folder to the device: iCloud Drive, a USB drive, or Finder (select the device,
   open **Files** and drag the folder onto **Ottsel**).
3. Open Ottsel, choose **••• → Game Data → Import Game Data…**, pick that folder, then close and reopen
   Ottsel. It checks the folder on launch and keeps it.

**On a Mac:** unzip the app, move **Ottsel** to Applications and open it. Choose **Game Data → Import Game
Data…** in the menu bar, pick the game-data folder, then quit and reopen Ottsel.

**Updating:** install over the existing app (on iPhone and iPad, with the same Apple ID). Your saves,
settings and game data stay. Deleting the app deletes its saves.

**No Mac?** Building Ottsel for iPhone or iPad needs an Apple Silicon Mac today. Ottsel reads your own
disc image while it builds, so it can't use [GitHub's Mac](https://github.com/chrissotraidis/padmint#no-mac-build-on-githubs-mac)
the way some other ports do, because that would mean uploading your game file. A Windows build is
planned. [PadMint's Windows list](https://github.com/chrissotraidis/padmint/blob/main/docs/WINDOWS.md)
shows where it stands.

Touch controls, controllers, TV output, cheats, saves, Play as Mario and texture packs are in the
[player guide](docs/PLAYER_GUIDE.md) and the [mods guide](docs/MODS.md).

## Current status

**Ottsel 0.1.7 is a developer preview.** It fixes ARM64 vector swizzle permutations (#15), adds Windows host-tool builds (#7), and allows signed code mapped `r-x` with a broader `max_protection` (such as LiveContainer's `rwx` max, #17; LiveContainer itself remains untested). 0.1.6 fixed the Precursor Orb icon in the pause menu (0.1.5 and earlier showed a white egg in its place). Since 0.1.5, when a boot check stops the game, the log that **Share Logs…** sends says why, and for a memory protection check it names the range and the protection found.
Since 0.1.3 the previous session's logs are kept when you reopen the app, so **Share Logs…** can send the
session that crashed. Since 0.1.2 the game comes up the right way up and
fills the screen on a TV or monitor connected to an iPad: in November 2026 0.1.2 was installed over the
previous build with saves kept, opened from PadMint and played on an iPad Pro connected to a 1280×720 TV
with a controller. Since 0.1.1, **••• → Show Touch Controls** keeps the touch controls on screen while you
use a controller, keyboard or mouse.

| You play on | Status |
| --- | --- |
| **iPad** | Runs on an iPad Pro 12.9-inch (M2) at 2732×2048 and 60 fps for 98.5% of a 29-minute session, by touch and with an Xbox Series X controller |
| **iPhone** | The same app. Tested in the Simulator, not yet on a physical iPhone |
| **Mac** (Apple silicon) | Runs at 60 fps on an M3 Max. Not yet played start to finish, and hand play has shown uneven frame pacing |

Still open: a physical iPhone, long iPad sessions with their heat and battery, a full play-through past
the opening (tasks, bosses and vehicle sections) on a device, smoother Mac frame pacing and Developer ID
signing, a fresh-Mac PadMint build, and a shareable build.

See [what has been tested](docs/TESTING.md), the [status log](docs/STATUS.md) and the
[plan](docs/GOAL_LOOP.md).

## Frequently asked questions

<details>
<summary><strong>Does this repository include Jak and Daxter?</strong></summary>

No. You need your own disc image. The game's code comes from OpenGOAL's open-source repository when you
build, and its art, sound and levels come from your disc. Please do not ask for game data or download
links in issues or on Discord.

</details>

<details>
<summary><strong>Is this a decompilation or an emulator?</strong></summary>

A decompilation. OpenGOAL decompiled Naughty Dog's GOAL code into source and rebuilt the compiler and
runtime around it. Ottsel compiles that source to ARM64 ahead of time, so the original game's code runs
natively. Nothing emulates a PlayStation 2, and there is no JIT, no writable-and-executable memory and no
code patching at run time. See [how Ottsel works](docs/HOW_IT_WORKS.md).

</details>

<details>
<summary><strong>Can I download an IPA or a Mac app?</strong></summary>

No. The app you build contains files generated from your disc (the compiled `KERNEL.CGO` and
`GAME.CGO`, the title and village DGO files, and the text files), so it is for your own devices only.
PadMint builds your own on an Apple Silicon Mac. A shareable build waits until all of those move into the
game-data folder.

</details>

<details>
<summary><strong>I have the Greatest Hits or a PAL disc. Will it work?</strong></summary>

Not yet. Ottsel compiles the game for the original USA Black Label release, and the build stops on any
other version rather than make an app that misbehaves. OpenGOAL itself supports the other releases, so
they are possible later.

</details>

<details>
<summary><strong>Can I play on a TV?</strong></summary>

Yes. Connect a TV or monitor over HDMI or USB-C, or use AirPlay, and the game moves to it at the
display's resolution while the iPad keeps the controls. A paired controller works too. Ottsel 0.1.2 was
played on an iPad Pro connected to a 1280×720 TV.

</details>

<details>
<summary><strong>Can I use mods, texture packs, cheats or a higher frame rate?</strong></summary>

Cheats are built in (**••• → Cheats**). Texture packs and replacement models go into your data pack on
the Mac, and code mods and custom levels each need their own build. The [mods guide](docs/MODS.md) covers
all three, and **Play as Mario** (**••• → Mods**, with your own Super Mario 64 ROM). The game runs at
60 fps. OpenGOAL's experimental 100 and 150 fps modes can break Jak 1's physics, so Ottsel does not offer
them.

</details>

<details>
<summary><strong>Where are the other answers?</strong></summary>

The [player guide](docs/PLAYER_GUIDE.md#more-questions) covers jumping to a later level for testing,
copying OpenGOAL saves from a PC, and why the music stops in menus.

</details>

## Report a problem

Use **••• → Help & Feedback → Report a Problem** in the app. It opens a GitHub device report with your
device, OS version and frame rate filled in, and **Share Logs…** shares the app's logs, including the
session before this one. After a crash, reopen Ottsel once and share the logs then. You can also open a
[device report](https://github.com/chrissotraidis/ottsel/issues/new?template=device_report.yml) or a
[bug report](https://github.com/chrissotraidis/ottsel/issues/new?template=bug_report.yml) directly.
Include the exact commit or version, device, OS version and steps. A report from an iPad, iPhone or Mac
not listed above is the most useful thing you can send right now. Report security issues as described in
[Security](SECURITY.md).

Never attach game data, extracted files, a built app, ROMs or saves.

## Build and contribute

PadMint runs the stages of [`scripts/build-personal.sh`](scripts/build-personal.sh), and you can run them
yourself:

```sh
scripts/build-personal.sh preflight ios                     # or macos
scripts/build-personal.sh source                            # OpenGOAL at the pinned commit, plus the patch
```

Changes to OpenGOAL go through `patches/ottsel-jak-project.patch`. Refresh it with
`scripts/snapshot-jak-project.sh write`.

[Build instructions](docs/BUILDING.md) · [How Ottsel works](docs/HOW_IT_WORKS.md) ·
[Mac guide](docs/macos-settings-and-packaging.md) · [Patches](patches/README.md) ·
[Research index](docs/INDEX.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news, or
[open an issue](https://github.com/chrissotraidis/ottsel/issues) with your device, its OS version and the
steps that led to the problem.

## License

Ottsel is released under the [ISC License](LICENSE), the same license as OpenGOAL, so its changes can flow
back upstream. The patch's changes to OpenGOAL's files stay under OpenGOAL's license and copyright.

Ottsel stands on [OpenGOAL](https://github.com/open-goal/jak-project), whose team decompiled the game,
wrote the GOAL compiler and runtime, and built the renderer Ottsel uses. ANGLE comes from
[kivy/angle-builder](https://github.com/kivy/angle-builder). [SDL](https://github.com/libsdl-org/SDL)
provides the window and input. [glslang](https://github.com/KhronosGroup/glslang) and
[SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross) translate the shaders.
[libsm64](https://github.com/libsm64/libsm64) (CC0) brings Mario for the Play as Mario mod. The touch
controls and menu follow [SunPad](https://github.com/chrissotraidis/sunpad) and
[BlueWake](https://github.com/chrissotraidis/bluewake). See
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for every component and its license.

## Legal

Ottsel is an unofficial community project and is not affiliated with or endorsed by Sony Interactive
Entertainment, Naughty Dog or Nintendo. Jak and Daxter and Super Mario 64 names and screenshots are used
only to identify the games. The Ottsel app icon is original artwork.
