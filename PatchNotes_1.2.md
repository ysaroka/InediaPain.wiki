### ☑️ *) Fixes + Rebalance:
- The time for a bullet in a limb to reach Stage 2 has been increased from 1 to 2 hours (parameter _Players.LimbsBulletTimeToSecondStageSeconds_). At the same time, the minimum pain level caused by a bullet in a limb has been increased to the orange level at Stage 1 and to the red level at Stage 2.
- The default values of the _Players.ArmsPainShockDamageActions_ parameter have been moved from the config to the code, so there's no need to update the config every time these values change. However, the config can still be used to override the default values or add custom ones.
- The chance of inflicting deep wounds with empty hands by one player on another is significantly reduced. Also now, when receiving damage to the head, the chance of sustaining a deep wound increases by 3 times.
- Fixed a type conversion error that caused pain system multipliers to round to whole numbers in hints.
- Reduced the chance of receiving a deep wound from infected, configuration parameter "ZombiesDeepWoundChancesMultiplier", from "0.3" to "0.1".
- The character can no longer receive deep wounds from a collision with a vehicle or a grenade if the damage dealt per hit is less than 3%.
- Fixed an issue where attempting to extract a bullet with the deep wounds feature disabled did not cause the character to receive vanilla bleeding.
- Fixed an issue where explosions did not cause deep head wounds to the character.

You can always check what has changed in the default configuration file, which is updated after each modification update:
https://github.com/ysaroka/InediaPain/wiki/Default-configuration-file
