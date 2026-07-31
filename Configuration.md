# Version 1.15.x+

A configuration file is available called `playercorpse.json` and contains the following values.

## Corpses

### CreateCorpse

Whether corpses will be created at all.

**Default:** `true`

### CanFired

Whether the corpse will be destroyed if it burns for more than 15 seconds.

**Default:** `false`

### HasHealth

Whether the corpse has 100 hp and can be broken by other players.

**Default:** `false`

### FreeCorpseAfterTime 

Makes corpses available to everyone after N in-game hours.

**Default:** `240` (10 days)

> [!NOTE]  
> When set to 0 the corpses will always be available immediately. When set below zero they will never be available.

### CorpseCollectionTime

How long it takes to collect a corpse in seconds.

**Default:** `1`

## Inventories

### MaxDeathContentSavedPerPlayer 

The number of recent deaths that are saved per player.

**Default:** `10`

**Minimum:** `0`

**Maximum:** `2147483647`

### SaveInventoryTypes

What types of inventory will be saved upon death.

**Default:** `["hotbar", "backpack", "craftinggrid", "mouse", "character"]`

**Options:** `"hotbar", "backpack", "craftinggrid", "mouse", "character"`

## Privileges 

### NeedPrivilegeForReturnThings
      
What privileges a player needs to have to use /returnthings

**Default:** `gamemode`

**Options:** One of: `build, useblock, buildblockseverywhere, useblockseverywhere, attackplayers, attackcreatures, freemove, gamemode, pickingrange, chat, kick, ban, whitelist, setwelcome, announce, readlists, give, areamodify, setspawn, controlserver, tp, time, grantrevoke, root, commandplayer, controlplayergroups, manageplayergroups, selfkill, manageotherplayergroups`

## Waypoints

### CreateWaypoint 

Whether to create a waypoint at all upon death.

**Default:** `auto`

**Options:** One of: `Auto, Always, None` 

> [!NOTE]  
> Auto mode will try to resolve conflicts with other mods.

## Corpse Compass

### CorpseCompassEnabled  

Whether a craftable compass to search for corpses nearby is enabled or not.

**Default:** `true`

> [!NOTE]  
> When set to false all existing compasses will turn into an unknown item.
