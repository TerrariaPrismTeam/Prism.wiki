# Inner workings: mod loading

When Prism launches, mods are loaded. This is a relatively complex process consisiting of multiple phases.

## Load vanilla definitions

Before loading mods, vanilla objects are converted into Prism `ObjectDef`s and added to the object list. This is done using the `FillVanilla` methods of the `DefHandler`s.

## Locate and parse ModInfo

When launched, Prism looks for every subdirectory in the `Prism\Mods\` folder that contains a `manifest.json` file. This file is then parsed. If it contains a valid value for the ModDef location, the next phase is executed.

## Check Prism and Terraria versions the mod is linked to

If the mod is built for a different version of Prism or Terraria, the mod will not load an the error is reported.

## Load mod assembly and ModDef

If everything is correct, the mod's assembly is loaded into memory and the `ModDef` class is instantiated.

## Build resource index

All resource files of the mod are put in a list, and file streams that read these files are opened.

## Create ContentHandler, load content

The `ContentHandler` is instantiated, the mod's `GameBehaviour` is created and BGM and SFX definitions are loaded.

## Load entity definitions

All entity definitions are loaded: buffs, items, mounts, NPCs, projectiles, tiles, walls and recipes. Textures are loaded and bound to the entites, too. This is, just like the vanilla definitions, done by all `DefHandler`s.

### Load entity behaviours

When an entity definition is requested to create an entity while playing, the overridden [Mod hooks](/TerrariaPrismTeam/Prism/wiki/Distinction-between-various-types-of-hooks) are collected and stored in a BehaviourHandler, which is then attached to the entity. See [the preface of this HOWTO](https://github.com/TerrariaPrismTeam/Prism/wiki/HOWTO-add-a-new-hook#0-preface) for more details on this.

#### Build [Mod hooks](/TerrariaPrismTeam/Prism/wiki/Distinction-between-various-types-of-hooks)

When a BehaviourHandler is created, overridden hooks are collected and stored in a list of callable methods, ready to be used when a [Prism hook](/TerrariaPrismTeam/Prism/wiki/Distinction-between-various-types-of-hooks) is triggered.