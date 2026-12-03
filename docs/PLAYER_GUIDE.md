# Ottsel player guide

[Back to the README](../README.md) · [Mods, texture packs and cheats](MODS.md) · [Current status](STATUS.md)

![Jak running through Geyser Rock's training course on iPad, steered by the floating move stick](readme/ottsel-training-touch.jpg)

## Which disc you need

| | What Ottsel needs | Details |
| --- | --- | --- |
| **Jak and Daxter** | Your own PS2 disc image (`.iso`): *Jak and Daxter: The Precursor Legacy*, USA, serial `SCUS-97124`, the original Black Label release (OpenGOAL calls it `ntsc_v1`) | Tested with `Jak and Daxter - The Precursor Legacy (USA) (En,Fr,De,Es,It).iso`: 1,460,535,296 bytes, SHA-256 `139086ffd50b5713ea71d3faa3d4cb1793291e3c575c0fb5418131d116481e7b`. The build checks the game's files rather than the image's hash, so another clean dump of the same disc should work too |
| Not supported yet | Greatest Hits (also `SCUS-97124`, OpenGOAL `ntsc_v2`), PAL (`SCES-50361`), Japan (`SCPS-15021`), Korea (`SCPS-56003`) | The build stops with a message naming the disc it needs |
| **Super Mario 64** (optional) | Your own US ROM (`.z64`, `.v64` or `.n64`, 8 MB) | Only for **Play as Mario**, added in the app, never at build time. Tested with the US `.z64` whose SHA-1 is `9bef1128717f958171a4afac3ed78ee2bb4e86ce` |

## Playing

- **Touch controls.** The move stick appears wherever your left thumb lands and follows it; L1/L2,
  R1/R2, the D-pad, the face buttons, START and the camera stick sit at the screen edges and respond to a
  sliding thumb. **••• → Touch Controls** sets when they show, their opacity and size, and lets you drag
  and resize each one.
- **Controllers and keyboards.** Xbox, PlayStation and other Apple-supported controllers work like a
  PlayStation pad; hardware keyboards use OpenGOAL's layout (W/A/S/D, I/J/K/L camera, Space/E/F/R, Return
  for Start). The touch controls hide as soon as you use either and come back on your next touch or when
  the controller disconnects. To keep them on screen with a controller, choose **••• → Show Touch
  Controls**; **Touch Controls → Auto-hide Touch Controls with Controller** turns hiding back on. Both are available
  in Ottsel 0.1.1.
- **Play on a TV.** Connect a TV or monitor over HDMI or USB-C, or use AirPlay: the game fills it at the
  display's resolution and the iPad becomes the controller. Unplug and the game returns to the iPad.
- **Cheats.** **••• → Cheats** switches OpenGOAL's cheats on in one tap: invincibility, infinite eco,
  big and huge heads, big fist, blue Daxter, mirror world and more. The original button codes work too.
- **Saves and interruptions.** Save from the pause menu as on the PS2; Load Game resumes after a
  relaunch. Leaving the app pauses the game and its sound, and you come back to the pause menu.
- **Help and logs.** **••• → Help & Feedback** opens a GitHub device report with your device, OS version
  and frame rate filled in, shares the app's logs, and links the Discord and this repository.
  **Share Logs…** includes the current and previous sessions. After a crash, reopen once and share
  the logs before launching again; another launch replaces the previous session.
- **Play as Mario.** **••• → Mods → Play as Mario** draws Super Mario 64's Mario in Jak's place, with his
  animations and voice, from your own US Super Mario 64 ROM. Jak still plays the game underneath, so every
  control, eco power and level works as before; **Mario's Moves** adds his triple jump and sideflip. See the
  [mods guide](MODS.md#play-as-mario).
- **Texture packs.** `scripts/apply-texture-pack.sh` builds a data pack with any OpenGOAL-format texture
  pack. See the [mods guide](MODS.md).

The ••• menu holds Display (render resolution, FPS counter), Cheats, Mods, Touch Controls, Game Data,
Help & Feedback, and Diagnostics (log overlay, jump to a level for testing). On the Mac the same menus
are the menu bar, and the keyboard, mouse and controllers play ([Mac guide](macos-settings-and-packaging.md)).

<table>
  <tr>
    <td width="50%"><img src="readme/ottsel-menu.jpg" alt="The Ottsel three-dot menu open over gameplay"></td>
    <td width="50%"><img src="readme/ottsel-touch-settings.jpg" alt="Ottsel's Touch Control Settings panel"></td>
  </tr>
  <tr>
    <td align="center"><strong>The ••• menu</strong><br>Settings, cheats, game data and help.</td>
    <td align="center"><strong>Touch Control Settings</strong><br>Visibility, floating stick, opacity, size and camera.</td>
  </tr>
  <tr>
    <td width="50%"><img src="readme/ottsel-tv.jpg" alt="Jak in Sandover Village on a 1080p TV"></td>
    <td width="50%"><img src="readme/ottsel-tv-ipad.jpg" alt="The iPad showing the controls while the game plays on the TV"></td>
  </tr>
  <tr>
    <td align="center"><strong>On a TV</strong><br>The game at the display's resolution.</td>
    <td align="center"><strong>The iPad as controller</strong><br>Touch controls and menu stay on the iPad.</td>
  </tr>
</table>

![Twelve levels running on Ottsel: Sentinel Beach, Misty Island, Fire Canyon, Rock Village, Precursor Basin, Boggy Swamp, Lost Precursor City, Mountain Pass, Volcanic Crater, Spider Cave, Snowy Mountain and Lava Tube](readme/ottsel-levels.jpg)

## More questions

<details>
<summary>How do I test a later level without playing up to it?</summary>

**••• → Diagnostics → Jump to Level (Testing)** starts play at any hub or level, the way the game respawns
Jak, keeping your progress. It does not unlock anything, and some cutscenes and tasks expect the normal
order.

</details>

<details>
<summary>Can I use my OpenGOAL saves from a PC?</summary>

Yes. OpenGOAL keeps each Jak 1 save slot as two files in its `saves/BASCUS-97124AYBABTU!` folder: slot 1
is `bank0.bin` and `bank1.bin`, slot 2 is `bank2.bin` and `bank3.bin`, and so on up to slot 4. Copy them
into the same folder in Ottsel's container, for example with
`xcrun devicectl device copy to --domain-type appDataContainer --domain-identifier com.ottsel.shell` and the
destination `Library/Application Support/local.ottsel/OttselShell/OpenGOAL/jak1/saves/BASCUS-97124AYBABTU!/`.
Renaming a pair moves it to another slot. They appear under **Load Game** the next time Ottsel starts.

</details>

<details>
<summary>Why does the music stop in menus?</summary>

The game pauses music and effects whenever its pause or main menu is open, as it did on the PS2. It
resumes when you close the menu.

</details>
