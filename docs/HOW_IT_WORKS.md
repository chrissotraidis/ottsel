# How Ottsel works

[Back to the README](../README.md)

## What is Ottsel?

Ottsel is a **decompilation port**. The [OpenGOAL](https://github.com/open-goal/jak-project) project
decompiled Jak and Daxter's PlayStation 2 code back into readable source and rebuilt the game natively for
PC. Ottsel compiles that same source for iPad, iPhone and Mac and wraps it in an app made for them.

| Question | Answer |
| --- | --- |
| Is it a decompilation? | Yes. The game's code is OpenGOAL's decompiled source of Naughty Dog's original code, compiled for Apple's ARM64 chips |
| Is it an emulator? | No. Nothing emulates a PlayStation 2; the game runs as native code |
| Is it a static recompilation? | No. Static recompilations such as [BlueWake](https://github.com/chrissotraidis/bluewake) translate a disc's machine code directly. Ottsel compiles human-readable source |
| Is it a remake? | No. The gameplay is the original game's own logic; only the parts that once talked to PS2 hardware (graphics, sound, input, memory card) are OpenGOAL's replacements |
| Who made what? | OpenGOAL's team decompiled the game and wrote its compiler, runtime and renderer. Ottsel adds the ARM64 compiler backend, the signed-code loader that iOS requires, and the iPad, iPhone and Mac app |
| Is the game in this repository? | No. The decompiled source comes from OpenGOAL's repository when you build, and the levels, textures, music and voices come from your own disc |

## How Ottsel works

Naughty Dog wrote Jak and Daxter in GOAL, their own Lisp-based language, and shipped it as compiled
PlayStation 2 code. OpenGOAL turned that compiled code back into readable GOAL source with a decompiler,
cleaned it up by hand, and wrote a new GOAL compiler, a C++ runtime and an OpenGL renderer so it runs
natively on PC.

Ottsel takes that to iPad, iPhone and Mac. OpenGOAL normally compiles and loads the game's code while it
runs, and iOS does not allow an app to create executable code. Ottsel therefore compiles all of it to
ARM64 on your Mac, ahead of time, and signs every module into the app like ordinary app code; loading
code at run time is fatal by design. OpenGOAL's renderer runs on Metal through ANGLE, and Ottsel wraps
the game in an app: touch controls, controller and keyboard input, TV output, the ••• menu (the menu bar
on a Mac), saves and logging.

Your disc supplies everything that is art and data rather than code: levels, textures, models, music,
sound and text. OpenGOAL's extractor pulls these out of your disc image on your Mac, and they travel to
your device in a game-data folder that never enters this repository.

```mermaid
flowchart LR
  src["OpenGOAL's game source<br/>(decompiled GOAL, goal_src/jak1)"] --> goalc["goalc with Ottsel's<br/>ARM64 backend"]
  goalc --> code["518 signed ARM64<br/>code modules"]
  disc["Your disc image"] --> extractor["OpenGOAL extractor"]
  extractor --> pack["Game-data folder<br/>levels, textures, audio, text"]
  shell["Ottsel's app<br/>(src/shell)"] --> app["Ottsel on iPad, iPhone or Mac"]
  code --> app
  pack --> app
```

| Piece | Where it comes from |
| --- | --- |
| The game's code (534 decompiled GOAL source files) | OpenGOAL's repository at a pinned commit, fetched by the build into `out/` |
| Ottsel's changes to OpenGOAL | [`patches/ottsel-jak-project.patch`](../patches/ottsel-jak-project.patch): the ARM64 compiler backend, the signed-module loader, the iOS and Mac runtime, renderer, sound and input work, and small changes to 30 of the game's GOAL files |
| The app | [`src/shell/`](../src/shell/): boot, touch controls, the ••• menu and Mac menu bar, TV output, the Mario mod, logging and the icon |
| Levels, textures, audio and text | Your disc, through OpenGOAL's extractor, into your game-data folder |
| Mario, for Play as Mario | [libsm64](https://github.com/libsm64/libsm64) at a pinned commit with [`patches/libsm64-ottsel-pose.patch`](../patches/libsm64-ottsel-pose.patch); his animations, textures and voice come from your own Super Mario 64 ROM when you play |
| OpenGL ES on Metal | [ANGLE](https://chromium.googlesource.com/angle/angle), downloaded prebuilt by the build |

This repository holds Ottsel's own code, its build scripts and its patches. Everything else is fetched,
downloaded or extracted from your disc when you build.
