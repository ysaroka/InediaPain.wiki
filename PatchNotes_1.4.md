### ☑️ 1 Now, the amount of blood damage affects the chance of receiving a deep wound.
Previously, a character would always receive a deep wound or a gunshot wound if blood damage exceeded 0%. This led to illogical situations where armor providing, for example, 80% protection against blood damage was no different from armor with zero protection.

Now, the chance of receiving a deep wound will be calculated based on blood damage. This means that even armor that does not provide 100% protection against blood damage will have a certain chance to protect the character.

This change allows for the creation of armor that gives players a small chance of receiving deep wounds (and consequently bullet wounds with internal bleeding). To achieve this, you need to configure the armor parameter in config.cpp, setting "GlobalArmor -> Melee/Infected/Projectile -> Blood" to a value greater than "0" (>0%) but below "1" (<100%), for Projectile, below or equal "0.5" (<=50%). Keep in mind that for bullets (Projectile), the chance will only be calculated when blood damage is 50% or lower, otherwise, it will always be 100%. This is designed to prevent illogical situations where a bullet loses 20% of its blood damage due to distance and is then stopped by a jacket that provides another 20% reduction. So, if you want to configure the chance of receiving wounds from bullets, you must set the armor's "Blood" protection to no more than "0.5".

### ☑️ *) Fixes + Rebalance:
- Fixed an issue where a character had a small chance of receiving a deep leg wound even from a minor fall. Now, a deep wound from falling can only occur if the shock damage from the fall exceeds 30% or if the player loses consciousness upon impact.
- The _PlayersDeepWoundChancesMultiplier_ parameter now affects only melee damage to exclude its influence on the chance of causing a deep wound from character bullets, as bullets should almost always have a 100% chance of causing a deep wound.
