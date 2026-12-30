# No Psycasts

A RimWorld mod that removes psycasts and meditation.

## Description

The part of this section between the `DESCRIPTION` markers is the mod's description.
`rim-mod-tool sync` writes it to `Assets/About/About.xml` and `rim-mod-tool publish` uploads
it to the Steam Workshop. Edit it here, not in `About.xml`.

<!-- DESCRIPTION:START -->
Removes psycasts and meditation.

## What it does

- Pawns cannot gain psycast abilities; existing ones are removed when a save is loaded.
- Psylinks cannot be added. A psylink a pawn would get (or already has) is turned into
  psychic amplifiers in the pawn's inventory, one per psylink level.
- Meditation is disabled: pawns cannot meditate, the *Meditate* time assignment is hidden
  and existing assignments are replaced with *Anything*, and the meditation spot is removed.
- Royalty's psycast, psyfocus, psylink and meditation features are reported as unavailable.

Requires [Harmony](https://steamcommunity.com/workshop/filedetails/?id=2009463077).
<!-- DESCRIPTION:END -->

## Supported versions

<!-- VERSIONS:START -->
| Configuration | Game | Target framework | Reference package |
|---|---|---|---|
| `1.3` / `1.3_DEBUG` | 1.3 | `net48` | `Krafs.Rimworld.Ref 1.3.3389` |
| `1.4` / `1.4_DEBUG` | 1.4 | `net48` | `Krafs.Rimworld.Ref 1.4.3901` |
| `1.5` / `1.5_DEBUG` | 1.5 | `net48` | `Krafs.Rimworld.Ref 1.5.4409` |
| `1.6` / `1.6_DEBUG` | 1.6 | `net48` | `Krafs.Rimworld.Ref 1.6.4871` |
| `1.7` / `1.7_DEBUG` | 1.7 | `net10.0` | `Krafs.Rimworld.Ref 1.7.5028` |
<!-- VERSIONS:END -->

## Building

Built with the [SlavRim Mod SDK](https://github.com/SlavRim/ModSdk) and laid out like
[ExampleMod](https://github.com/SlavRim/ExampleMod); requires the
[.NET SDK 10](https://dotnet.microsoft.com/download/dotnet/10.0).

```powershell
dotnet tool restore
dotnet tool run rim-mod-tool setup                # detect RimWorld, write local paths (optional)
dotnet build src/NoPsycasts.csproj                # default version, debug configuration
dotnet build src/NoPsycasts.csproj -c 1.4_DEBUG   # a specific game version
dotnet tool run rim-mod-tool verify               # build every version (Release) and validate
```

`versions.json` lists the supported game versions; after changing it, run
`dotnet tool run rim-mod-tool sync`. See [AGENTS.md](AGENTS.md) and the
[SDK documentation](https://github.com/SlavRim/ModSdk/tree/main/docs) for more.

<!-- Preview.png (Red "No" 1.6x bigger, yellow bottom line, lines not touching): python3 ~/.claude/mod-preview/make-preview.py Assets/About/Preview.png "No" "Psycasts" --accent 190,168,76 --colors "138,83,83;" --sizes 1.6,1 -->
