# Screen tweaks

## Hide the dialog warning icon

Removes the warning icon next to the title of vanilla dialogs.
This is the "sent by the server" marker.

## Window title

Sets the window title to any text.
The default is `Minecraft %version% - %player%`.

- `%version%` is the game version (for example `26.4.1`).
- `%player%` is the player name.
- Unknown `%…%` stay as written.
- Pressing "Done" in the settings screen changes it at once.
- It stays when joining or leaving a world.
- The window icon is not changed.

## Hide F3 Help

Hides the Help group (key hints) on the F3 debug screen.

## Title size

Scales the on-screen title and subtitle together by one factor.
The default is 50 % (half of vanilla).

- The range is 10 to 200 %.
  100 is the vanilla size.
- Turned off, it is vanilla as is.
- Position (screen center), shadow and fade stay vanilla.
  Only the size changes.
- Pressing "Done" in the settings screen applies from the next title.

## Axiom menu keys

Shows the bound key next to each toggle button in the Axiom context menu.
It needs the Axiom mod and a resource pack with key images at `assets/global/textures/icon/kbm/<name>.png`.

- Unbound keys show nothing.
- Keys without an image show nothing.
- Phantom shows nothing, because Axiom has no key for it.
- The place next to the buttons was measured with Axiom 6.2.1.
  If a later version moves the buttons, the images can be off.
- This mod does not contain or change Axiom code.
