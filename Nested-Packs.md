# Nested packs

## Resource packs in sub-folders

Resource packs inside folders under `resourcepacks/` show up in the vanilla resource pack screen under their own name.
Hover a pack to see its folder path.

```
resourcepacks/
  BasePack/                        ← top-level pack · vanilla as is, «BasePack»
  RaD_ResourcePacks/               ← group folder · not listed · walked into
    Daily/§cCore System/           ← listed «Core System» (its own colors) · tooltip «RaD_ResourcePacks/Daily/» (gray) + «Core System»
    Daily/old.zip                  ← listed «old.zip» · tooltip «RaD_ResourcePacks/Daily/» + «old.zip»
```

- A pack is a folder with `pack.mcmeta` directly inside, or a `.zip`.
- The walk stops at a pack.
  There is no depth limit.
- Pack ids are vanilla-style `file/<relative path>`.
  So packs enabled in `options.txt` stay enabled.
  These are the same ids as Recursive Resources uses.
- There is no folder-tree screen and no `folder.json`.
  You get one list of pack names, with the path in the tooltip.
- A pack added deep inside a folder while the screen is open appears after you reopen the screen.
  Vanilla only watches the first sub-folder level.
- A single scan stops after 20000 folders, with a warning in the log.
  Put huge folders in the [ignore rules](Ignore-Rules).

## Shader packs in sub-folders (Iris)

Shader packs inside folders under `shaderpacks/` show up in the Iris shader list and can be applied.

- A pack is a folder with `shaders/` directly inside, or a `.zip`.
- The walk goes up to 4 levels deep and stops at a pack.
- A nested pack is listed by its own name, so long paths are no longer cut off.
  Hover it to see the folder path.
- Packs directly in `shaderpacks/` keep their usual names.
- Iris saves a nested pack's settings next to it.
- Without Iris only this feature is off.
  The game starts as usual.
