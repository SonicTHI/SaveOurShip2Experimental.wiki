**Required knowledge:** SOS2 ship building, [basic RW mod creation](https://rimworldwiki.com/wiki/RimWorld_1.3:_XML_Mod_Creation)

**Required tools:** [SOS2CK](https://github.com/SonicTHI/SaveOurShip2CreationKit)

* Use the CK to either make a new ship from scratch or import an existing ship.
* No pawns, pawn spawners, random turrets or minified things are allowed. All buildings must be buildable. If you plan on distributing the mod keep in mind that if you use things from other mods (or DLC) you will either need to list them as a requirement or the blueprints will not contain those items.
* Export the ship.
* Open _%LOCALAPPDATA%Low\Ludeon Studios\RimWorld by Ludeon Studios\ExportedShips_
* Edit your shipdef file. The tag neverRandom must be set to true "<neverRandom>true</neverRandom>".
* Move the file to your mod, activate it in RW and load it with the CK.
* Use the export blueprint tool.
* Copy blueprintTemp.xml from _%LOCALAPPDATA%Low\Ludeon Studios\RimWorld by Ludeon Studios\ExportedShips_ to your mod and rename it.
* Edit the file, replace the [] areas in label, description with
* Change the defName and _\<ThingDef>_ to _\<ThingDef ParentName="ShipBlueprintBase">_.
* Once saved and after a game restart your blueprint will randomly appear in weapon trader inventory.
* To test it use the RW dev tools (fourth icon, spawn thing, defName).
* Disable the CK once done.
* Enjoy.