# Ignore rules

These are folders and files to skip when looking for [nested packs](Nested-Packs).
They are written like gitignore.
Resource packs and shader packs have separate lists.

```
# comment
.git                                            ← no / : a name, at any depth
RaD_ResourcePacks/RaD_ResourcePacks_Security/백업   ← with / : a path from the packs folder, only there
*.bak                                           ← * = text without / · ** = text with / · ? = one character
```

- An ignored folder is not walked into.
- Matching is case-insensitive.
- `\` and `/` are the same.
- There is no gitignore `!` (un-ignore).
- Defaults for resource packs: `.git`, `.vscode`, `.idea` and `RaD_ResourcePacks/RaD_ResourcePacks_Security/백업`.
- Defaults for shader packs: `.git`, `.vscode` and `.idea`.
- Top-level resource packs are never ignored, because vanilla lists them.

You can edit both lists on the [settings](Settings) screen.
