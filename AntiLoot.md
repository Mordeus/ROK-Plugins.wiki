# AntiLoot Documentation

_**You Must use Oxide version 2.0.3726 or higher, because this plugin requires the new hook OnPlayerInteract.**_

This plugin allows you to stop player looting of anything that’s lootable, except Loot Bags that players drop on death, currently I see no way to stop this, as the contents of the player are just thrown in a bag on death with no owner assigned.

You can turn on/off looting of each type of object, and with the optional ProtectedZone support, you can make certain zones lootable or not lootable.
Note: When you enable ProtectedZone, all zones will be lootable until you change the flags in the zones.

ToDo:
Nothing.
Known Bugs:
None.
Commands:
None. It is handled in the config

Oxide/lang: edit the messages here.

Config:

    {
      "AdminCanLoot": false,
      "AllowCampFireLooting": false,
      "AllowChestLooting": false,
      "AllowFirePlaceLooting": false,
      "AllowFurnitureLooting": false,
      "AllowGuildAccess": true, 
      "AllowStationLooting": false,
      "AllowTorchLooting": false,
      "AllowVillagerLooting": true,
      "AllowWoodChestLooting": true,
      "LogLooting": true,
      "MessagesOn": true,
      "ProtectedZoneEnable": false
    }