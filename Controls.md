# Controls

Two tools for the vanilla Controls screens.
Both can be turned off in the [settings](Settings).

## Control profiles

The Controls screen gets a **Profiles...** button next to Done.
A profile saves your key binds and fifteen control options in one file.

- Each row has Load, Rename, Save and Delete.
- Save and Delete ask first.
- New profile... saves what you have now under a new name.
- Open folder opens `config/quadautils/control_profiles/`.
- Loading never touches other options, so the GUI scale stays as it is.

The fifteen options are the ones on the Controls and Mouse Settings screens.
They are saved by their `options.txt` names, for example `toggleCrouch` and `mouseSensitivity`.
Values out of range are skipped when loading.
Figura avatar keys are not saved, because Figura makes them per avatar.

Names are 1 to 32 characters.
Names that differ only in upper and lower case count as the same name.

A team folder `RaD_ControlProfiles` inside the profile folder is shown as team profiles.
New profiles go into the team folder when it is there.
Profiles outside it are marked (this PC only).

A profile file looks like this:

```json
{"format": 1, "options": {"toggleCrouch": false, "mouseSensitivity": 0.5}, "keys": {"key.jump": "key.keyboard.space"}}
```

## Key filter

Open Mod Menu → QuadaUtils → settings → **Key filter...**.

- The left side lists the key categories.
- The right side lists the keys of the chosen category.
- Pin a category or a key to move it to the top, then order the pinned ones with the arrows.
- Anything not pinned keeps the vanilla order.
- The eye button hides a key from the Key Binds screen.
- The lock button stops a key from being changed on the Key Binds screen.
- Conflict highlight turns the red conflict marks on or off.

Figura avatar keys follow the order of the Figura wardrobe.
The filter is saved in `config/quadautils/keyfilter.json` when the screen closes.

A broken filter file is not overwritten.
The screen shows a warning and keeps your changes in memory only.

## Moving from the old mods

On first start, QuadaUtils reads the files of the two mods it replaces.
This happens once, even when the profile folder was made before the game started.

- `config/keyfilter.json` from Key Filter: hidden keys, locked keys and conflict highlight.
- `config/keybindprofiles/` from KeyBindProfiles: each profile becomes a control profile.

The old files are left as they are.
Remove the two old mods, since they change the same screens.
