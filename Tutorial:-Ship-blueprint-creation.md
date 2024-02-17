**Ship blueprints allow players to build ships without any prior ship building knowledge.**

**Required knowledge:** SOS2 ship building, [basic RW mod creation](https://rimworldwiki.com/wiki/RimWorld_1.3:_XML_Mod_Creation)

**Required tools:** [SOS2CK](https://github.com/SonicTHI/SaveOurShip2CreationKit)

1. Use the CK to either make a new ship from scratch or import an existing ship.
2. Only buildable buildings are allowed! No pawns, pawn spawners, random turrets, things, trash or minified things should be on the ship. If you plan on distributing the mod keep in mind that if you use buildings from other mods (or DLC) you will either need to list them as a requirement or the blueprints will not contain those items.
3. Export the ship.
4. Open _%LOCALAPPDATA%Low\Ludeon Studios\RimWorld by Ludeon Studios\ExportedShips_
5. Edit your shipdef file. Rename the defName to something unique. The tag neverRandom must be set to true _\<neverRandom>true\</neverRandom>_. All other tags should be removed.
6. Move the file to your mod, activate it in RW and import it with the CK.
7. Use the export blueprint tool.
8. Copy blueprintTemp.xml from _%LOCALAPPDATA%Low\Ludeon Studios\RimWorld by Ludeon Studios\ExportedShips_ to your mod and rename it.
9. Edit the file, replace the [ ] areas in label, description.
10. Change the defName and rename _\<ThingDef>_ to _\<ThingDef ParentName="ShipBlueprintBase">_.
11. Once saved and after a game restart your blueprint will have a chance to appear in weapon trader inventory.
12. To test it use the RW dev tools (fourth icon, spawn thing, defName).
13. Disable the CK once done.
14. Enjoy.

If you want to edit your ship in the blueprint repeat the entire process as the blueprint is generated from the saved ship.

You can check out existing **blueprint ships** in _SaveOurShip2Experimental\1.4\Defs\Misc\ShipDefs\Blueprints_ and **blueprints** in _SaveOurShip2Experimental\1.4\Defs\ThingDefs_Buildings\Buildings_Ship.xml_