### ☑️ 1) Added two Inedia medkits, medicine aggregators.
Added a small medkit and a large case, both medkits attach to the player's belt instead of a canteen.

Added two color variants, black and white:
* _InediaPain_FirstAidKit_White_
* _InediaPain_FirstAidKit_Black_
* _InediaPain_FirstAidCase_White_
* _InediaPain_FirstAidCase_Black_

You can check their appearance and available slots on the Steam page of the "InediaPain" mod:
https://steamcommunity.com/sharedfiles/filedetails/?id=3381261297

![FirstAidKits](https://images.steamusercontent.com/ugc/47956727093609125/F0F3F6B2D293A7F75C0BFCCBA828FAF93825DF0F/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false)

You can also read here how to bind your own medical items to slots in these medkits:
https://github.com/ysaroka/InediaPain/wiki/Inedia-Medicine-guide#how-to-make-your-custom-item-attachable-to-inedia-medkit-slots

The types have been updated, they are still located in the mod's root directory under the `types` folder.

### ☑️ 2) Now, the amount of blood damage affects the chance of receiving a deep wound.
Previously, a character would always receive a deep wound or a gunshot wound if blood damage exceeded 0%. This led to illogical situations where armor providing, for example, 80% protection against blood damage was no different from armor with zero protection.

Now, the chance of receiving a deep wound will be calculated based on blood damage. This means that even armor that does not provide 100% protection against blood damage will have a certain chance to protect the character.

This change allows for the creation of armor that gives players a small chance of receiving deep wounds (and consequently bullet wounds with internal bleeding). To achieve this, you need to configure the armor parameter in `config.cpp`, setting "GlobalArmor -> Melee/Infected/Projectile -> Blood" to a value greater than "0" (>0%) but below "1" (<100%), for Projectile, below or equal "0.5" (<=50%). Keep in mind that for bullets (Projectile), the chance will only be calculated when blood damage is 50% or lower, otherwise, it will always be 100%. This is designed to prevent illogical situations where a bullet loses 20% of its blood damage due to distance (100 meters is enough) and has a chance not to inflict a deep wound on an unarmored character, which is illogical. So, if you want to configure the chance of receiving wounds from bullets, you must set the armor's "Blood" protection to no more than "0.5".

You can read more about how to configure the character's armor to protect against pain system debuffs here:
* https://github.com/ysaroka/InediaPain/wiki/FAQ#how-to-set-up-the-characters-armor-to-protect-against-pain-system-debuffs

### ☑️ 3) Added flashing of the pain icon at critical pain level (>90%).
Before this, players often didn't understand why their health was decreasing, as the critical pain level looked the same as the red level.
Now, at the critical pain level, the pain icon will flash, making it clear to players why they are losing health and allowing them to address it by taking painkillers.

Accordingly, visual guides have been updated to reflect this information:
* EN: https://github.com/ysaroka/InediaPain/wiki/Inedia-Pain-System-Visual-Guide-EN
* RU: https://github.com/ysaroka/InediaPain/wiki/Inedia-Pain-System-Visual-Guide-RU

### ☑️ 4) Added a configuration parameter _HealthDrainWithRedPainLimbPerSecondPercent_.
This parameter allows you to set HP loss for a character when the pain in their limb reaches the red zone (50%-90%). By default, this parameter is disabled.
* https://github.com/ysaroka/InediaPain/wiki/Configuration#healthdrainwithredpainlimbpersecondpercent

Additionally, the _HealthDrainWithOverPainedLimbPerSecondPercent_ parameter, which controls HP loss at a critical pain level (>90%), has been renamed to _HealthDrainWithCriticalPainLimbPerSecondPercent_, and its default value has been increased from "0.1" to "0.15", as now the character does not lose HP due to pain shock while unconscious and can therefore take painkillers in advance.

You can always check what has changed in the default configuration file, which is updated after each modification update:
* https://github.com/ysaroka/InediaPain/wiki/Default-configuration-file

### ☑️ 5) Added support for the "Athletic -> StrongBones" perk from the "TerjeSkills" mod.
Now, leveling up this skill will affect the chance of fractures, regardless of whether they are caused by creature damage or falling.

By default, at max level, the skill reduces the chance of fractures by 75%. In my opinion, that's too much, but I didn't change anything, so feel free to adjust this value in the "TerjeSkills" settings at your discretion.

### ☑️ 6) Visual and other changes to the pain system tools.
* The splint kit can now be attached to the belt instead of a canteen;
* The splint kit texture has been improved;
* Surgical kit texture has also been enhanced and changed to a more realistic one;

### ☑️ *) Fixes + Rebalance:
- Fixed an issue where a character had a small chance of receiving a deep leg wound even from a minor fall. Now, a deep wound from falling can only occur if the shock damage from the fall exceeds 30% or if the player loses consciousness upon impact.
- The _PlayersDeepWoundChancesMultiplier_ parameter now affects only melee damage to exclude its influence on the chance of causing a deep wound from character bullets, as bullets should almost always have a 100% chance of causing a deep wound.
- Added clearing of Inedia debuffs on player respawn event. This was done because some mods affect the respawn process and the recreation of the "PlayerBase" object, which sometimes caused debuffs to persist on the player after death. I personally couldn't reproduce this issue under vanilla conditions, so I believe it is caused by a conflict with some mod. But in any case, I hope that after this change, the problem will be resolved.
