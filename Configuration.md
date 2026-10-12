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

### EnableCorpseParticles

Whether to display particles above the corpse or not. Added in 1.16.0

**Default:** `true`

### UseLargeCorpse

Whether to use the large skeleton model or the smaller one. Added in 1.16.0

**Default:** `true`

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

### DropArmorOnDeath

Overrides the vanilla keep inventory system so you can drop armor and cloth.

**Default:** `Vanilla`

**Options:** One of: `Vanilla, Armor, ArmorAndCloth`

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

### WaypointIcon

Icon shape that is selected when waypoints are created.

**Default:** `bee`

**Options:** One of: `circle, bee, cave, home, ladder, pick, rocks, ruins, spiral, star1, star2, trader, vessel, etc` 

### WaypointColor

Color that is selected when waypoints are created.

**Default:** `crimson`

**Options:** [See the following site for color names](https://www.99colors.net/dot-net-colors)

### PinWaypoint

Whether the death waypoint is pinned or not when created.

**Default:** `true`

### RemoveWaypointOnCollect

Whether the death waypoint is removed once the corpse is collected.

**Default:** `true`

## Corpse Compass

### CorpseCompassEnabled  

Whether a craftable compass to search for corpses nearby is enabled or not.

**Default:** `true`

> [!NOTE]  
> When set to false all existing compasses will turn into an unknown item.

### CorpseCompassChunkSearchRadius

Chunk Search Radius for Corpse Compass. Added in 1.15.0.

**Default:** `3`

**Minimum:** `1`

**Maximum:** `10`

> [!WARNING]  
> Changing this value may impact performance. Tread carefully.