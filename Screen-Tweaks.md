# Screen tweaks

## Hide the dialog warning icon

Removes the warning icon next to the title of vanilla dialogs.
This is the "sent by the server" marker.

## Keep dialog scroll

Vanilla starts every dialog at the top, even when the server shows the same one again.
This puts the scroll back where it was.

- Dialogs are told apart by their title.
- It also works after closing the dialog and opening it again.
- The last 32 titles are kept, until the game closes.
- To start at the top, the server can change the title.
  An invisible character at the end is enough.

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
- Phantom shows the key from [Phantom key](#phantom-key). The image is highlighted while Phantom is on.
- The place next to the buttons was measured with Axiom 6.2.1.
  If a later version moves the buttons, the images can be off.
- This mod does not contain or change Axiom code.

## Phantom key

Axiom has a Phantom toggle in its context menu but no key for it.
This adds "Toggle Phantom" to the Axiom capabilities category on the Key Binds screen.
It is not bound by default.

- The key sends the on or off message to the server, without opening the menu.
- The result is shown on the action bar.
- The server needs the AxiomPaper plugin, and you need permission to use Phantom.
- If you turn it on while standing on a pressure plate, the plate stays down until you step off.
- Phantom is off again after you rejoin.
- The Phantom button in the Axiom menu does not change when you use the key.
  If you use both, the last one wins.
- Turning the setting on or off adds or removes the key after a restart.
