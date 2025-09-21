### ☑️ 1) Changes changes in the Inedia pain system.
- Changes to the logic of receiving deep wounds from melee damage:
    - Now, the multipliers that reduce the chance of receiving deep wounds (armor, block) are applied after all other multipliers to the chance, capped at `100%`. The reason for this change is the unrealistic behavior of armor when taking blood damage close to `100%` to the head, for example, from a wolf attack. As a result of such an attack, a character would receive `100% × 3 = 300%` blood damage, since head damage is multiplied, while, for instance, a combat helmet providing `80%` protection against blood attacks would reduce this chance only to `60%`, i.e., `300% × 0.2 = 60%`. This created unrealistic situations where wolves could pierce helmets with high probability. Now, these `300%` will be first capped at `100%`, and only then will the helmet multiplier be applied, resulting in a `20%` chance, which is much closer to reality.
    - For damage from players or other survivors - the possibility of causing a deep wound with a punch or blunt item in hand (ammo = "MeleeFist\*") to any body part except the head has been completely removed.
    - The `0.5` chance multiplier for damage from survivors has been removed, as it created unrealistic situations where a survivor's knife strike could cause a deep wound with a `~30%` chance (e.g., `80%` of the knife’s blood damage, `0.8` cutting protection from the player's clothing like hunter pants, and the `0.5` multiplier). Now, receiving deep wounds from players or NPC survivors will be more realistic when sharp weapons are used.
- Now, when the character is stunned after a head hit, in addition to the short-term blur/tinnitus/slowed movement speed, they will also receive a strong weapon sway debuff. Accordingly, the _WeaponSwayWhenHeadReceivingHits_ parameter was added to disable this effect.
- Now, if the character is WALKING with a broken, unstabilized leg, they will receive severe shock damage (shock damage depends on the level of pain in the leg). You can restore the vanilla mechanic by disabling the _DisableVanillaBrokenLegWalk_ parameter.
- Now, if the character is crawling with hand pain, they will receive shock damage.
- Explosion pain (shock) damage has been slightly reworked. Previously, shock damage from explosions was calculated based on Health damage, which caused mines to deal too little pain damage. Now the damage is correctly determined from Shock damage, and it falls back to Health damage only if the explosion deals 0 Shock damage.
- The chance of receiving deep wounds from falls/collisions with vehicles/accidents/explosions has been slightly increased. However, armor now reduces this chance. For example, in the event of an accident, a character will no longer receive a deep head wound if they are wearing a helmet that provides 100% protection against melee blood damage. Or if the character falls from a great height while wearing good boots, they won’t get a deep wound on their legs.
- The description of the medication "Sorbifer Durules" has been slightly modified, as the phrase "... support healing processes ..." was misleading, suggesting that the medication restores overall health or heals wounds. In reality, the medication only accelerates blood recovery.
- The duration of Morphine's effect has been changed from 60 to 90 seconds, as the 60-second duration was often insufficient for performing a complex surgery to stop internal bleeding.
- Added support for "DayZ-Bicycle" mod. Now, if the character has leg pain, they will receive shock damage while pedaling, depending on the level of pain, the presence of a fracture, and the quality of the splint, similar to the default running mechanic.
- Now removing a leaking bandage takes priority over removing a regular bandage, which will help prevent situations where players accidentally removed an effective bandage instead of the leaking one. Additionally, the action text for removing a leaking bandage has been changed to "Remove the **leaking** bandage" so that players understand what happened to their treated wound and why the bandage needs to be removed.

⚠️ Visual guides for the Inedia pain system have been updated:
- Morphine duration changed: 60 sec → 90 sec
- In the "Recovery" column for the pain status, information on the functionality of protective equipment has been added, similar to how it is presented for the statuses of deep wounds and internal bleeding.
- The information about temporary stun from receiving a headshot has been moved from the "Nuances" column to the "Debuffs" column for head pain. The duration of individual temporary stun debuffs (blurred vision, weapon sway, movement slowdown) and the effect of armor on them have also been specified.
- Links:
    - EN: https://github.com/ysaroka/InediaPain/wiki/Inedia-Pain-System-Visual-Guide-EN
    - RU: https://github.com/ysaroka/InediaPain/wiki/Inedia-Pain-System-Visual-Guide-RU

### ☑️ 2) Methods have been added that allow you to integrate any skill system with Inedia medicine system.
Methods have been added to the `InediaPain_Restrictions` class, allowing you to override them in your mod to influence the success chances and duration of performing any Inedia surgical operations based on various conditions (player attributes, item, etc.), as well as to increase the experience of your skills depending on the outcome of the operation.

More details [here](Inedia-Medicine-guide#auxiliary-methods-in-scripts-that-can-influence-the-pain-system).

### ☑️ 3) Added camouflage Inedia medical case and medical kit.
Item classes:
* _InediaPain_FirstAidCase_Camouflage_
* _InediaPain_FirstAidKit_Camouflage_

The types have been updated and are located in the mod directory as before.

Both items spawn only in "Military" zones.

![FirstAid_Case_Camouflage](FirstAid_Case_Camouflage.png)
![FirstAid_Kit_Camouflage](FirstAid_Kit_Camouflage.png)

### ☑️ *) Fixes:
- Fixed an issue where fracture stabilization did not affect the weapon sway multiplier while aiming.
- The actions of administering blood and saline no longer deal shock damage when the arms are injured.

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/16Ap7BWP/).
