# Mobile Keybinds (Geode mod)

Custom on-screen keybinds for Geometry Dash mobile, modelled on the old Custom Keybinds mod.

## Features
- Unlimited touch buttons, freely placed and sized, multitouch supported
- Actions: Jump P1/P2, Left/Right P1/P2 (platformer), Pause, Place/Remove Checkpoint
- In-game editor: Main menu -> round "KB" button
- Optional Bluetooth/hardware keyboard binding (press a key in the editor to bind it)
- Settings: show/hide buttons, opacity, global scale

## Build (easiest: GitHub Actions)
1. Create a GitHub repo and push this folder.
2. Edit `mod.json`: set `id` (developer.modname, lowercase) and `developer`.
3. Go to the Actions tab -> "Build Geode Mod" -> run. Download the `Build Output` artifact.
4. Put the resulting `.geode` file in your Geode mods folder / install through the Geode launcher.

## Build locally
Install the Geode CLI + SDK, then, with GEODE_SDK set:
    geode build -p android64     (needs the Android NDK)

## If something doesn't compile
This was written against Geode v4 bindings without access to the compiler. Likely spots:
- `mod.json` -> "geode" version and the "gd" version strings must match versions Geode knows.
- `Manager.cpp` -> `pushButton/releaseButton` use `PlayerButton`; older bindings use `int`
  (replace `PlayerButton::Jump` with 1, Left with 2, Right with 3).
- `KeyboardHook.cpp` -> signature of `CCKeyboardDispatcher::dispatchKeyboardMSG`. Delete the
  file if you don't need keyboard support.
