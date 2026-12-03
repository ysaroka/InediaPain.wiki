# Configuration file

The configuration file is available here (created after server starts):

    %DayZserverDir%/profiles/Inedia/InediaPainConfig.json

If an error is present in the configuration file, upon entering the game, the administrator will be issued a corresponding message, and the default configuration file will be used. However, to receive this message, it is necessary to add your SteamID to the admin config file (how to do this read [here](#admin-privileges-and-commands)). Also, administrators have access to the **\ireload** command (entered in the game chat), allowing them to reload the mod configuration without restarting the server.

If you have received this error message, it means you need to check your configuration file for errors.

First, check content of the config file using : [JSON validator](https://jsonlint.com/). Just copy contents of the file, paste it into text area and click "Validate JSON" button, the validator will output errors if there are any.

Also be sure to check the server crash report, as the online validator cannot detect parameter type mismatch errors:

    %DayZserverDir%/profiles/crash_*.log

#### Updating the configuration file

You don't need to update the configuration after the modification update. If certain parameters are not present, default values will be used. You should only add new parameters if you want to change the default value if it doesn't suit your needs.

You can always check the default configuration file [here](Default-configuration-file). This file is updated after each modification update.

# Admin privileges and commands

To access admin commands and functions, you need to add your SteamID to the administrators configuration file. This file will be created upon the server's first launch:

    %DayZserverDir%/profiles/Inedia/InediaAdminsConfig.json

⚠️ It's important that the SteamID is a string, otherwise, the configuration file will be completely ignored.

✅ Correct:
```json
{
    "AdminsSteamIds": ["77777777777777777", "78888888888888888"]
}
```

❌ Incorrect:
```json
{
    "AdminsSteamIds": [77777777777777777, 78888888888888888]
}
```

After adding your SteamID, you will become an administrator, and if there are any errors in the configuration file, you will receive a notification about them in the game chat when joining the server as an administrator.

Also after adding the SteamID, the following testing commands (entered in the game chat) become available for this player:
* **\ireload** - With this command, you can reload the game configuration file (InediaPainConfig.json) without restarting the server. That is, after making changes to the configuration file, it is not necessary to restart the server, it is sufficient to execute this command. If there are errors in the configuration file after reloading, the default configuration file will be used, and a corresponding warning will be displayed in the in-game chat. Please note that the configs for creatures are reloaded only for living beings;
* **\igm [playerName|playerSteamID]** - Activates/deactivates god (invincibility) mode for the current or specified player. This means that creatures will stop dealing any damage to the player, but will still react to them as usual. Additionally, this command disables any other damage, such as from falls, collisions, explosions, etc. If [playerName|playerSteamID] is not specified, the command will be executed for the current player. There is also a command \ifgm, which activates invisibility, invincibility, infinite ammo, and automatic equipment repair (the command only enables all these features, they will have to be disabled individually);
* **\iheal [playerName|playerSteamID]** - Heals the current or specified player, including this mod's specialized debuffs. If [playerName|playerSteamID] is not specified, the command will be executed for the current player;
* **\ieq [playerName|playerSteamID]** - Removes all equipment of the current or specified player and replaces it with test equipment. If [playerName|playerSteamID] is not specified, the command will be executed for the current player. There are also other equipment setups **\ieq2 \ieq3 \ieq4 \ieq5** for testing suppressed shots, submachine gun, shotgun, crossbow, and testing heavy defence or heavy load;
* **\iammo [playerName|playerSteamID]** - Activates unlimited ammo mode and also fills the current weapon in the player's hands with ammunition. If [playerName|playerSteamID] is not specified, the command will be executed for the current player;
* **\icar** - The command spawns a car ("Hatchback_02_Blue") in the direction the player is looking, 3 meters away from them;
* **\ibike** - The command spawns a bike ("Motorbike_02_Red") in the direction the player is looking, 3 meters away from them;
* **\izmb [distance] [amount]** - The command removes all infected within a 1-kilometer radius around the player and spawns [amount] random low STR/DEF infected in the direction the player is looking, [distance] meters away from them.
    * The parameters [distance] and [amount] are optional, if not specified, a [distance] = 10 meters and [amount] = 1 will be used;
* **\izmbm [distance] [amount]** - Similar to the \izmb command, but spawns only medic zombies (medium STR/DEF).
* **\izmbs [distance] [amount]** - Similar to the \izmb command, but spawns only military zombies (high STR/DEF).
* **\iplayer [distance] [armor] [reversepain]** - The command removes all test players within a 1-kilometer radius around the player and spawns one test player in the direction the player is looking, [distance] meters away from them.
    * The [armor] parameter takes two values, "0" or "1". If set to "0", a test player will spawn without armor, otherwise, they will spawn with armor.
    * The [reversepain] parameter also takes two values, "0" or "1". If set to 1, the spawned test player will have activated reverse pain damage against whoever inflicts damage upon them, if set to "0", such reverse damage will be disabled.
    * The parameters [distance], [armor], [reversepain] optional, if not specified, a [distance] = 10, [armor] = 1 and [reversepain] = 1 will be used;
* **\iwolf [distance] [amount]** - The command removes all wolves within a 1-kilometer radius around the player and spawns [amount] wolves in the direction the player is looking, [distance] meters away from them.
    * The parameters [distance] and [amount] are optional, if not specified, a [distance] = 10 meters and [amount] = 1 will be used;
* **\ibear [distance] [amount]** - The command removes all bears within a 1-kilometer radius around the player and spawns [amount] bears in the direction the player is looking, [distance] meters away from them.
    * The parameters [distance] and [amount] are optional, if not specified, a [distance] = 10 meters and [amount] = 1 will be used;
* **\ideer [distance] [amount]** - The command removes all deers within a 1-kilometer radius around the player and spawns [amount] deers in the direction the player is looking, [distance] meters away from them.
    * The parameters [distance] and [amount] are optional, if not specified, a [distance] = 10 meters and [amount] = 1 will be used;
* **\iclear [radius]** - Removes all zombies, animals, test players, items and vehicles within a radius of [radius] meters around the player.
    * The [radius] parameter is optional, if not specified, a value of 500 meters will be used.

# Configuration options

***

### PainSystemIsActive

The parameter takes a boolean value, "0" or "1".

With this parameter, you can completely disable the Inedia pain system.

This is necessary, for example, for compatibility with modification "Syberia Project" or TerjeMods, where its own pain system is present.

Or if you simply want to completely disable limb pain debuffs, just set the value of this parameter to "0".

You can read more about the pain system [here](Inedia-Pain-system-guide).

***

### PainSystemNotificationsType

The parameter takes a integer values from "0" to "2".

With this parameter, you can change the type of notifications the player receives when attempting to interact with pain system mechanics or disable them entirely.
* **0** - informational message will be disabled;
* **1** - informational message will be displayed in the game chat;
* **2** - informational message will be displayed as a pop-up notification;

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ShowPainBlur

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the blur effect that occurs when a player's limbs are injured.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ShowMedicationInfo

The parameter takes a boolean value, "0" or "1".

Using this parameter, you can disable hints that players receive when performing actions involving medical items introduced by this mod. For example, medication effects and duration will not be displayed, and the success chance for surgical procedures will not be shown.

This parameter disables all hints for all medical items. If you want to disable hints for a specific item only, use the game configuration file `config.cpp`:
```cpp
class YourItemClass
{
    class InediaPain
    {
        ShowTips=0;
    }
}
```

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### OverrideGetHitComponentChances

The parameter takes a boolean value, "0" or "1".

If enabled, the hit distribution chances for infected attacks across the player's damage zones introduced by InediaPain will be used.

InediaPain distributes hits more evenly across zones, includes head damage, and redirects damage to the arms if the character is blocking when hit in the head.

If, for any reason, you are not satisfied with these chances and this logic, you can disable this parameter and use the fully vanilla system.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### PainHealingRatePerSecondPercent

The parameter takes a float value >0 and <=100.

With this parameter, you can specify the percentage by which the pain in the injured limb will decrease every second.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### HealthDrainWithCriticalPainLimbPerSecondPercent

The parameter takes a float values >=-1 and <=100.

Using this parameter, you can specify the percentage of Health a character will lose per second if their limb is damaged by more than 80%.

This value is cumulative for each limb. For example, if it is set to 0.1%, then when both arms and legs are damaged by more than 80%, the total Health loss rate would be 0.1% + 0.1% = 0.2% per second.

⚠️ Keep in mind that if this parameter is set to `0`, vanilla Health regeneration will still be disabled. This allows the parameter to control not only Health loss but also the disabling of Health regeneration.

Set this parameter to `-1` to disable this mechanic.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### HealthDrainWithRedPainLimbPerSecondPercent

The parameter takes a float values >=-1 and <=100.

This parameter allows you to specify the percentage of Health a character will lose per second if the pain in their limb is in the red zone, i.e., the limb is damaged from 50% to 80%.

This value is cumulative for each limb. For example, if it is set to 0.1%, then when both arms and legs are damaged by more than 80%, the total Health loss rate would be 0.1% + 0.1% = 0.2% per second.

⚠️ Keep in mind that if this parameter is set to `0`, vanilla Health regeneration will still be disabled. This allows the parameter to control not only Health loss but also the disabling of Health regeneration.

Set this parameter to `-1` to disable this mechanic.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### VehicleCrashPainMultiplier

This parameter accepts float values from "0" to infinity.

This parameter allows you to specify the pain multiplier that the character receives while in a vehicle during an accident.

For example, by setting the multiplier to "0.5", you can reduce the pain by half, and by setting it to "2", you can double the pain.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### VehicleCollisionsPainMultiplier

This parameter accepts float values from "0" to infinity.

This parameter allows you to specify the pain multiplier that the character receives during collisions with a vehicle.

For example, by setting the multiplier to "0.5", you can reduce the pain by half, and by setting it to "2", you can double the pain.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### FallPainMultiplier

This parameter accepts float values from "0" to infinity.

This parameter allows you to specify the pain multiplier that the character receives when falling from a great height.

For example, by setting the multiplier to "0.5", you can reduce the pain by half, and by setting it to "2", you can double the pain.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ExplosionsPainMultiplier

This parameter accepts float values from "0" to infinity.

This parameter allows you to specify the pain multiplier that the character receives from explosions.

For example, by setting the multiplier to "0.5", you can reduce the pain by half, and by setting it to "2", you can double the pain.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### FireDamagePainMultiplier

This parameter accepts float values from "0" to infinity.

This parameter allows you to specify the pain multiplier that the character receives from fire damage (fireplace).

For example, by setting the multiplier to "0.5", you can reduce the pain by half, and by setting it to "2", you can double the pain.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### UnconsciousWhenOverPainedHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when head injury (pain) exceeds 80% (Inedia pain system) from the hits of any entities, the character will lose consciousness for a long time.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### CrouchWhenOverPainedTorsoReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when torso injury (pain) exceeds 80% (Inedia pain system) from the hits of any entities, the character will be forced to crouch.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ArmsLowerWhenAimingWithPainedArms

The parameter takes a boolean value, "0" or "1".

If this parameter is active, then if the character looks through the sight of the weapon, holding it with injured arms, he will lower his arms after some time has passed. The time the character can hold the weapon depends on the weight of the weapon and the level of arm injury.

This debuff will not take effect if the character is lying down.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ArmsLowerWhenOverPainedArmsReceivingHits

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, when arms injury (pain) exceeds 80% (Inedia pain system) from the hits of any entities, then if the character takes aim, he will lower his arms.

This debuff will not take effect if the character is lying down.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ArmsPainShockDamageActions

With this parameter, you can configure the shock damage per second that a player with injured hands will receive when performing various animated actions.

Let’s break down how it works using next configuration as an example:
```json
"Players": {
    ...
    "ArmsPainShockDamageActions": {
        "all": 2,
        "ActionMineRock": 4,
        "ActionMineTree": 4
    },
    ...
},
```

In this configuration, for the actions ActionMineTree (tree cutting) and ActionMineRock (rock mining), the shock damage value is set to "4". This means that a character with a BADLY (red icon) level of pain in their hands will receive 4% shock damage per second while chopping wood.

For pain levels MEDIUM (orange icon) and LOW (yellow icon), multipliers of `0.6` and `0.3` are applied, respectively. So, a character with a MEDIUM pain level will receive not 4%, but `4% * 0.6 = 2.4%` shock damage per second while chopping wood.

If the character also has a broken hand, the shock damage is increased threefold, meaning a character with a BADLY pain level will receive `4% * 3 = 12%` shock damage per second.

If an Action is not listed here, the shock damage value for it will be taken from the "all" parameter. So, in this configuration, when the character performs any other actions besides chopping wood or mining rocks, they will receive shock damage equal to 2% per second.

You can specify not only the exact action class name but also the name of the base class from which it inherits. Class names are case-sensitive.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ArmsPainUnrestrainItems

Using this parameter you can adjust the amount of pain damage per second for any item from which the character attempts to break free (e.g., handcuffs).

If an item is not listed here, the pain damage value for it will be taken from the "all" parameter.

List of vanilla items that can be used to restrain the character:
* HandcuffsLocked
* RopeLocked
* DuctTapeLocked
* MetalWireLocked
* BarbedWireLocked

Since there is always a chance of sustaining a break when damage is dealt to the arms, the character always has a chance to avoid a break when attempting to escape, but this chance is very low at high pain damage values. However, you can set the parameter value of the item to "100", in which case the character will always sustain a break when trying to escape from the item.

You can specify not only the exact item class name but also the name of the base class from which it inherits.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### AuditoryHallucinationsWithPainedHead

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable auditory hallucinations caused by head injury (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### VomitWithPainedHead

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable player vomiting caused by head injury (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### TinnitusWhenHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the tinnitus sound that players hear when they receive head damage (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### BlurWhenHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the screen blur that the player gets when receive head damage (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### SoundAttenuationWhenHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the reduction in ambient sounds that the player experiences when receive head damage (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### WeaponSwayWhenHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the weapon sway effect that occurs when the player receives stunning head damage (Inedia pain system). The weapon will otherwise sway at a fixed speed while the player is stunned.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### MovementCoordinationImpairmentWhenHeadReceivingHits

The parameter takes a boolean value, "0" or "1".

When a character receives a strong blow to the head (Inedia pain system), their movement speed is significantly reduced for 20 seconds (time is reduced by head protection, such as a helmet or mask).

You can disable this mechanic using this parameter.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### PainArmsWhenHitWithoutGloves

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable arm injury (pain, not vanilla, but in the Inedia pain system) that the character incurs when dealing damage without gloves to entities or walls.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ShockIfRunsWithPainedLegs

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the shock that the character receives when trying to run with severely damaged legs (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ShockIfRunsWithPainedArms

The parameter takes a boolean value, "0" or "1".

Using this parameter, you can disable shock damage that the character receives when carrying an item weighing more than 10 kg in damaged hands or when climbing a ladder with damaged hands (Inedia pain system) or when crawling prone.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### ShockIfAttackingWithPainedArms

The parameter takes a boolean value, "0" or "1".

With this parameter, you can disable the shock that the character receives when attempting a melee attack with damaged arms (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### DisableStaminaRegenWhenTorsoPainDurationSeconds

This parameter accepts float values from "1" to infinity.

This parameter allows you to set the number of seconds during which stamina regeneration will be disabled when the stamina reset condition is triggered due to torso pain (Inedia pain system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### PlayersPainDisarmChancesMultiplier
### ZombiesPainDisarmChancesMultiplier
### AnimalsPainDisarmChancesMultiplier

This parameters accepts float values from "0" to infinity.

These parameters allow you to adjust the default chance of a creature disarming the player by striking their arms.

For example, setting the parameter to "0.5" will halve this chance, while setting it to "2" will double it.

Setting the parameter to "0" will prevent the creature from being able to disarm the player altogether.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### PlayersPainDamageMultiplier
### ZombiesPainDamageMultiplier
### AnimalsPainDamageMultiplier

This parameters accepts float values from "0" to infinity.

These parameters allow you to modify the pain damage multipliers that the player will receive from different types of creatures.

For example, setting a multiplier to "0.5" will reduce the pain damage by half, while setting it to "2" will double it.

Setting the parameter to "0" will prevent the creature from inflicting any pain damage on the player.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LimbsBreakSystemIsActive

The parameter takes a boolean value, "0" or "1".

If this parameter is set to "0", the extended limb fracture system will be completely disabled, reverting everything to the vanilla conditions. In other words, limb pain will no longer affect fractures at all, including leg fractures and creatures will no longer break the player's limbs (including legs) by any method other than the vanilla one - keep that in mind.

You can read more about the fracture system [here](Inedia-Pain-system-guide#fractures-system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LimbsBreakPainThresholdPercent

The parameter takes a float values >=0 and <=100.

With this parameter, you can set the pain threshold of a limb, starting from which a fracture of the limb becomes possible after receiving damage.

You can read more about the fracture system [here](Inedia-Pain-system-guide#fractures-system).

These parameter are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the extended fracture system (parameter _LimbsBreakSystemIsActive_) is disabled.

***

### HeadBreakDurationSeconds
### ArmsBreakDurationSeconds
### LegsBreakDurationSeconds
### TorsoBreakDurationSeconds

This parameter accepts float values from "0" to infinity.

These parameters allow you to specify how long fractures of the arm/torso (ribs)/head (skull) will last after they are sustained.

If you set these parameters to "0", the fracture for the given limb will be disabled.

You can read more about the fracture system [here](Inedia-Pain-system-guide#fractures-system).

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the extended fracture system (parameter _LimbsBreakSystemIsActive_) is disabled.

***

### LimbsBreakFromFalls

The parameter takes a boolean value, "0" or "1".

This parameter allows you to disable limbs fractures for the character from falls from height.

The chances of a fracture from a fall do not depend on the parameter_LimbsBreakPainThresholdPercent_, a different calculation system is used there, and it is only disabled by this parameter.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LegsBreakFromTraps

The parameter takes a boolean value, "0" or "1".

This parameter allows you to disable leg fractures for the character from bear traps.

The chance of a fracture from a bear trap is always 100% and does not depend on the parameter _LimbsBreakPainThresholdPercent_, and this mechanic is disabled only by this specific parameter.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LimbsBreakIgnoreAmmoList

This parameter allows you to specify a list of ammo to which the fracture mechanic will not apply.

This is needed to exclude certain modded weapon types from the fracture system - those that deal high shock damage but should not break bones, such as a taser.

To see which ammo your weapon uses to deal damage, you can use the following command from this mod: [\idebug dmg](#admin-privileges-and-commands).

Ammo classes is case-sensitive, and you cannot use base classes.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### UnconsciousWhenHeadBreak

The parameter takes a boolean value, "0" or "1".

If this parameter is enabled, then upon a head break (extended Inedia break system), the character will have a small chance to lose consciousness at any moment.

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the extended fracture system (parameter _LimbsBreakSystemIsActive_) is disabled.

***

### DisableVanillaBrokenLegWalk

The parameter takes a boolean value, "0" or "1".

In the vanilla game, the character has the ability to walk with a broken leg. This option allows you to disable that ability.

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the extended fracture system (parameter _LimbsBreakSystemIsActive_) is disabled.

***

### PlayersBreakChancesMultiplier
### ZombiesBreakChancesMultiplier
### AnimalsBreakChancesMultiplier

This parameters accepts float values from "0" to infinity.

These parameters allow you to influence the default chance that a creature will break a player's limb when hitting it.

For example, setting the parameter value to "0.5" will reduce this chance by half, while setting it to "2" will double it.

If the parameter value is set to "0", the creature will not be able to break the player's limb at all.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LimbsDeepWoundSystemIsActive

The parameter takes a boolean value, "0" or "1".

If this parameter is set to "0", the limb deep wound system will be completely disabled, reverting everything to the vanilla conditions.

You can read more about the deep wound system [here](Inedia-Pain-system-guide#deep-wounds-system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### HeadDeepWoundDurationSeconds
### ArmsDeepWoundDurationSeconds
### LegsDeepWoundDurationSeconds
### TorsoDeepWoundDurationSeconds

This parameter accepts float values from "0" to infinity.

These parameters allow you to specify how long deep wounds of the head/arms/legs/torso will last after they are sustained.

If you set these parameters to "0", the deep wound for the given limb will be disabled.

You can read more about the deep wound system [here](Inedia-Pain-system-guide#deep-wounds-system).

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the deep wound system (parameter _LimbsDeepWoundSystemIsActive_) is disabled.

***

### LimbsDeepWoundConsciousBleedRateMultiplier
### LimbsDeepWoundUnconsciousBleedRateMultiplier

These parameters accepts float values from "0" to infinity.

These parameters allow you to modify the bleed rate multiplier for deep wounds, with a separate parameter for unconscious characters.

The default value is "1". This means that if you set the parameter value to "0.5", the bleed rate will be halved, and if you set it to "2", the bleed rate will be doubled.

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the deep wound system (parameter _LimbsDeepWoundSystemIsActive_) is disabled.

***

### LimbsDeepWoundVanillaCutBleedRateMultiplier

This parameter accepts float values from "0" to "1".

The bleeding rate of vanilla cuts remained too high in the context of deep wounds, so this multiplier was introduced to reduce the bleeding of vanilla cuts, effectively turning them into regular scratches.

This setting does not apply to bots and NPCs, as they have deep wounds disabled because they cannot treat them. Therefore, they should bleed from vanilla cuts just like in the vanilla game.

You can read more about the deep wound system [here](Inedia-Pain-system-guide#deep-wounds-system).

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the deep wound system (parameter _LimbsDeepWoundSystemIsActive_) is disabled.

***

### LimbsDeepWoundFromFalls

The parameter takes a boolean value, "0" or "1".

This parameter allows you to disable limbs deep wounds for the character from falls from height.

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the deep wound system (parameter _LimbsDeepWoundSystemIsActive_) is disabled.

***

### LegsDeepWoundFromTraps

The parameter takes a boolean value, "0" or "1".

This parameter allows you to disable leg deep wounds for the character from bear traps.

The chance of a deep wound from a bear trap is always 100% and doesn't depend on anything.

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the deep wound system (parameter _LimbsDeepWoundSystemIsActive_) is disabled.

***

### PlayersDeepWoundChancesMultiplier
### ZombiesDeepWoundChancesMultiplier
### AnimalsDeepWoundChancesMultiplier

This parameters accepts float values from "0" to infinity.

Using these parameters, you can influence the default chance that a creature will inflict a deep wound on the player's limb when striking it.

For example, setting the parameter to "0.5" will halve the chance, while setting it to "2" will double it.

Setting the parameter to "0" will prevent the creature from being able to inflict a deep wound on the player altogether.

Keep in mind that this parameter only applies to melee attacks.

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LimbsBulletSystemIsActive

The parameter takes a boolean value, "0" or "1".

This parameter allows you to enable or disable the character's bullet wound system.

You can read more about the bullet system [here](Inedia-Pain-system-guide#bullet-wounds-system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### LimbsBulletTimeToSecondStageSeconds

This parameter accepts float values from "-1" to infinity.

This parameter allows you to set the time until the second stage begins if the player does not remove the bullet from the body.

Set this parameter to `-1` to disable this mechanic.

You can read more about the bullet system [here](Inedia-Pain-system-guide#bullet-wounds-system).

These parameters are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the deep wound system (parameter _LimbsBulletSystemIsActive_) is disabled.

***

### InternalBleedingSystemIsActive

The parameter takes a boolean value, "0" or "1".

This parameter allows you to enable or disable the character's internal bleeding system.

You can read more about the internal bleeding system [here](Inedia-Pain-system-guide#internal-bleeding-system).

This parameter is meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled.

***

### InternalBleedingBloodLossRateMl

This parameter accepts float values from "0" to infinity.

This parameter allows you to set the character's internal bleeding rate (ml/sec) when it is active.

You can read more about the internal bleeding system [here](Inedia-Pain-system-guide#internal-bleeding-system).

These parameter are meaningless and will not work if the entire Inedia pain system (parameter _PainSystemIsActive_) is disabled or the internal bleeding system (parameter _InternalBleedingSystemIsActive_) is disabled.

***

### BloodSystemIsActive

The parameter takes a boolean value, "0" or "1".

This modification adds visual effects such as blood, drips from bleeding, blood splatters, and blood pools after death, which depend on the damage received, the type of weapon, and the nature of the wound.

With this parameter, you can completely disable them.

***

### PlayersBloodParticlesIsActive
### ZombiesBloodParticlesIsActive
### AnimalsBloodParticlesIsActive

The parameter takes a boolean value, "0" or "1".

With these parameters, you can disable the blood mechanics for specific creatures only.

This parameters is meaningless and will not work if the blood system (parameter _BloodSystemIsActive_) is disabled.

***

### BloodParticlesLimit

This parameter accepts integer values from "0" to infinity.

With this parameter, you can set the maximum number of blood particles that will be available on the client. When this limit is exceeded, older particles are removed.

Ideally, this setting should have been moved to the client, but since I’m too lazy to create an interface, I didn’t do it. However, on the server side, you can influence this value globally for all clients using this parameter.

This parameters is meaningless and will not work if the blood system (parameter _BloodSystemIsActive_) is disabled.

***

### BloodParticleDurationSeconds

This parameter accepts float values from "0" to infinity.

This parameter allows you to set the lifetime of a blood particle on the client in seconds. For 2/3 of this time, the particle will remain unchanged, and for the remaining 1/3, it will slowly fade away.

Ideally, this setting should have been moved to the client, but since I’m too lazy to create an interface, I didn’t do it. However, on the server side, you can influence this value globally for all clients using this parameter.

Keep in mind that if this parameter is set to a value greater than zero, the vanilla blood particle system, as well as possibly some modded systems, will be disabled. To restore them, you need to set this parameter to "0", which will disable the blood particle system of "InediaPain".

This parameters is meaningless and will not work if the blood system (parameter _BloodSystemIsActive_) is disabled.

***

# You can use this mod on your server, but repack and re-uploading is not allowed.

Copyright [johnkind](https://steamcommunity.com/id/johnkind/). This item is not authorized for posting on Steam, except under the Steam account [johnkind](https://steamcommunity.com/id/johnkind/).

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

&nbsp;

