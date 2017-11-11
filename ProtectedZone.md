ProtectedZone Documentation

>API Usage examples:

(bool) NewZone(string[] args, Player player = null) //Create a Zone from an external plugin

// args[0] = "zone name"

// args[1] = "Vector3 or if player types "here""// Returns true if the zone is saved, else returns false 

(bool) RemoveZone(string ZoneId) //Erase a zone by ZoneID. // Returns true if the zone was removed or false if it doesn't exist.

(bool) IsPlayerInZone(Player player) //Returns true if the player is in a zone, otherwise returns false.

(bool) EditZone(string zoneId, string[] args) //allows editing of the zone flags/options of the specified zone.

(object) GetZoneName(string zoneId) //Returns the zone name (string), or null if the zone does not exist.

(object) GetZoneId(Player player) //Returns the zone ID (string) if it exists, or null if the zone does not exist.

(bool) HasFlag(string zoneId, string zoneFlag) //checks if the specified zone has the specified flag, returns true if zone has flag, otherwise false.

Example code:
    var zoneId = TryGetZoneId(player);
    var zoneFlag = "nodamage";

    if (isInZone(player))
    {
    if (hasFlag(zoneId.ToString(), zoneFlag))
        SendReply(player, "Has nodamage flag!");
    }
 
    bool isInZone(Player player)
    {
        return (bool)ProtectedZone.Call("IsPlayerInZone", player);
    }
    bool hasFlag(string zoneId, string zoneFlag)
    {
        return (bool)ProtectedZone.Call("HasFlag", zoneId, zoneFlag);
    }
    object TryGetZoneId(Player player)
    {
        return ProtectedZone.Call("GetZoneId", player);
    } 

>See AntiLoot for a good example of this.