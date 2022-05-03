### Settings

#### pvp_enabled_by_default
Decides if pvp should be enabled or disabled by default

#### lava_and_fire_stopper
Prevents dumping lava and pufferfish bucket, placing wither roses and lighting blocks on fire near players with pvp off

#### channeling_enchant_disabled
Disables channeling (trident enchant) lightning strike. You may want to keep it disabled because players with pvp off can use it to attack players with pvp on

#### only_owner_can_interact_with_pet
Makes it so only pet owner can interact with it. Useful if you don't want people renaming other people's pets.

#### combat_time
Time (in seconds) to keep player in combat

#### login_protection_time
Time (in seconds) that player can't be harmed by other player after logging in

#### teleport_protection_time
Time (in seconds) that player can't be harmed by other player after teleporting

#### punish_for_combat_logout
Kill the player if they log out during combat. Allows to set custom announce message when player logs out during combat.

#### block-in-combat.block-commands
Set up for selected commands to be blocked while player is in combat.

#### block-in-combat.block-teleports
Set if players should be denied teleportation attempts while in combat. WARNING! This blocks ALL teleport attempts, even ones called by plugins. It may have unforseen consequences for plugins like worldguard that teleport player to push them back.

#### snowballs_do_knockback
Set to true if snowballs should cause knockback to players

#### eggs_do_knockback
Set to true if eggs should cause knockback to players

#### cache_time
Time (in seconds) to keep player data in memory when players goes offline. This is used for checking if offline players pvp state. Adjust only if you know what you're doing. NEVER set to less than 6.