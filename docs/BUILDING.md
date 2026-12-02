# Building Ottsel

[Back to the README](../README.md)

Players build Ottsel with PadMint as described in the [README](../README.md#get-ottsel).

## Run the PadMint recipe by hand

To run the same recipe ([`padmint.json`](../padmint.json)) by hand, use a checkout of PadMint and of this
repository:

```sh
git clone https://github.com/chrissotraidis/padmint
git clone https://github.com/chrissotraidis/ottsel
cd padmint
python3 -m padmint build ottsel --target ios --repo ../ottsel \
  --revision "$(git -C ../ottsel rev-parse HEAD)" --disc "/path/to/your/jak1.iso"
```

Use `--target macos` for the Mac app. PadMint prints where it saved the app; the game-data folder sits
beside it with `.data` added to the name.

## Build from source

PadMint runs the stages of [`scripts/build-personal.sh`](../scripts/build-personal.sh); you can run them
yourself with the same tools as above. Everything the build generates stays in the ignored `out/` folder;
keep your disc image outside the repository or in the ignored `ref/` folder.

~~~sh
git clone https://github.com/chrissotraidis/ottsel && cd ottsel
scripts/build-personal.sh preflight ios                     # or macos
scripts/build-personal.sh source                            # OpenGOAL at the pinned commit, plus the patch
scripts/build-personal.sh tools                             # goalc and the extractor
scripts/build-personal.sh extract "/path/to/your/jak1.iso"  # checks the disc, then extracts it
scripts/build-personal.sh compile                           # the game's code, compiled to ARM64
scripts/build-personal.sh pack /tmp/ottsel-pack             # the game-data folder
~~~

`extract` reads your disc's levels, textures and text (the game's code is already source in OpenGOAL),
and `compile` compiles the game's GOAL source to ARM64. A first build takes about 10 to 15 minutes on an
M-series Mac; later builds take a few minutes.

**Straight onto an iPad or iPhone:** connect the device by cable, trust the Mac, turn on Developer Mode,
`brew install xcodegen`, then run `scripts/install-ios-device.sh /tmp/ottsel-pack`. It finds your signing
identity and a development profile (creating one through Xcode if needed), builds and signs the app,
installs it, copies your pack in and launches it.

**An unsigned IPA** for Sideloadly: `scripts/build-personal.sh app ios`, then
`scripts/build-personal.sh package ios ~/Desktop/Ottsel.ipa`.

**Mac:** `scripts/build-personal.sh app macos`, then open `out/jak-project/out/macos/app/Ottsel.app` and
choose your pack with **Game Data → Import Game Data…**. It is signed ad hoc, so it runs on the Mac that
built it; see the [Mac guide](macos-settings-and-packaging.md).

**Simulator:** build with
`OTTSEL_STRICT_EXEC=1 OTTSEL_SIGNED_GSTATE_EXPERIMENT=0 OTTSEL_SIGNED_EXPORT_BANKS=1 OTTSEL_SIGNED_MODULE_LIST=config/signed-game-strict.json scripts/build-ios.sh`,
then `xcrun simctl install booted out/jak-project/out/ios/app/OttselShell.app`,
`scripts/import-ios-user-data.sh <udid> /tmp/ottsel-pack` and `xcrun simctl launch booted com.ottsel.shell`.

**Logs:** the app writes `ottsel-runtime.log` and `ottsel-fault.log` to
`Library/Application Support/local.ottsel/OttselShell/` in its container (on a Mac, under your home
folder). Share them from **••• → Help & Feedback → Share Logs…**, or copy them to the Mac with
`xcrun devicectl device copy from`.

## Repository layout and contributing

| Path | Purpose |
| --- | --- |
| [`src/shell/`](../src/shell/) | The app: boot, touch controls, the ••• menu and Mac menu bar, TV output, the Mario mod, logging and the icon |
| [`patches/`](../patches/) | Every change to the pinned OpenGOAL and libsm64 commits ([refreshing them](../patches/README.md)) |
| [`padmint.json`](../padmint.json) | PadMint's recipe: the stages below, for iPhone/iPad and Mac |
| [`scripts/build-personal.sh`](../scripts/build-personal.sh) | Builds your own app and game-data folder from your disc, one stage at a time |
| [`scripts/build-ios.sh`](../scripts/build-ios.sh) | Builds the runtime, signs the game modules, translates shaders, assembles the app (Simulator, device or Mac) |
| [`scripts/install-ios-device.sh`](../scripts/install-ios-device.sh) | Builds, signs, installs and launches on a connected iPad or iPhone |
| [`scripts/prepare-user-data-pack.sh`](../scripts/prepare-user-data-pack.sh) | Builds a game-data folder from your extracted disc |
| [`scripts/apply-texture-pack.sh`](../scripts/apply-texture-pack.sh) | Builds a game-data folder with a texture pack applied |
| [`scripts/test-ios-touch.sh`](../scripts/test-ios-touch.sh) | Plays title → Load Game → training course with real touches |
| [`config/`](../config/) | Which game modules are compiled and signed into the app |
| [`docs/`]() | The plan, the status log, evidence for each tested gate, the mods and Mac guides and the original research |

Changes to OpenGOAL go through `patches/ottsel-jak-project.patch`; refresh it with
`scripts/snapshot-jak-project.sh write`. For a bug report, include the exact commit, device, OS version
and steps. Never attach game data, extracted files, a built app, ROMs or saves.
