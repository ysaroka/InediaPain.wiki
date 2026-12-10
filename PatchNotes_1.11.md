### ☑️ 1) The stun logic when a character takes head pain damage has been significantly reworked.
The problem with the old stun logic was that helmets reduced the stun duration multiplicatively. For example, with a stun duration of `20` seconds, the `Assault Helmet (65% MELEE DEF)` reduced it to `7` seconds: `20 * 0.35 = 7`. Meanwhile, the `Hockey Helmet (15% MELEE DEF)` reduced it to `17` seconds: `20 * 0.85 = 17`.

This often caused confusion as to why helmets didn’t seem to provide meaningful protection against stun, since players rarely notice much of a difference between `7`, `17` and `20` seconds.

Therefore, the logic has been changed from multiplicative to linear. Now, for example, the `Assault Helmet` will reduce the duration by `65` of the base value. So with a `20`-second stun, this would effectively reduce the duration to `4` seconds: `min(20 - 65, 4)`, as the actual duration will never go below `4` seconds.

The base stun duration itself has also been increased. It now directly depends on the amount of pain damage received, but can never exceed `30` seconds.

For example, if a regular infected hits a character for `25` pain damage, the `Assault Helmet` will reduce the stun duration to `4` seconds: `min(25 - 65, 4) = 4`, while the `Hockey Helmet` will reduce it to `10` seconds: `25 - 15 = 10`. However, in the case of a heavy hit from a military infected dealing `40` damage, the `Assault Helmet` will still remain effective: `min(40 - 65, 4) = 4` seconds, while the `Hockey Helmet` will no longer provide meaningful protection: `40 - 15 = 25` seconds.

> In short: The stun effect is now extremely unpleasant and lasts a very long time if the character is not wearing a helmet. At the same time, **helmets are now highly effective** at protecting against this debuff.

In addition to this, the debuff effect itself has been changed. `Chromatic aberration` has been added to make it more obvious when a character is affected by the debuff. The blur effect formula has also been changed: it no longer behaves like a sine wave and instead consists of random bursts of blur over time.

Another issue with the old system was that stun affected ranged combat and made shooting difficult, but had no impact on melee combat. To address this, a new debuff has been added that reduces the character's melee damage by `50%` while stunned. The stun debuff can also now be applied again just `10` seconds after the previous one ends, rather than once every `60` seconds as before. This may sound unpleasant, but again, it is much less of an issue now that helmets and other protective headgear provide significantly better protection against the effect.

One more thing - if a helmet reduces the duration of the stun effect from a particular type of hit to the minimum (`4` seconds), the tinnitus sound will not play. This indirectly indicates that the helmet provides maximum protection against that type of hit.

In conclusion, [wear a helmet](https://www.youtube.com/watch?v=pD-f45TbvEw) and you'll be just fine.


### ☑️ 2) The critical limb pain threshold has been changed.
The critical damage threshold (flashing icon) for a limb will now be considered to be injury above `80%`, rather than above `90%` as it was previously.

This change was made because, after the introduction of the mechanic where health damage is only applied while the character is conscious (since it is pain damage), this type of debuff stopped posing a real threat, as the character remains unconscious for almost the entire duration of the debuff.

At the same time, ⚠️ the default value of parameter [HealthDrainWithCriticalPainLimbPerSecondPercent](Configuration#healthdrainwithcriticalpainlimbpersecondpercent) was reduced to `0.1` so that the health loss from critical damage to multiple limbs would be less severe. Naturally, for configs that have already been generated, it needs to be changed manually.

The mechanics of parameters [HealthDrainWithCriticalPainLimbPerSecondPercent](Configuration#healthdrainwithcriticalpainlimbpersecondpercent) and [HealthDrainWithRedPainLimbPerSecondPercent](Configuration#healthdrainwithredpainlimbpersecondpercent) have also been changed. Now, when the corresponding parameter is enabled, vanilla HP regeneration is completely disabled while the debuff is active, even if the parameter's value is set to `0`. In other words, even if the value is `0` and the debuff does not cause any HP loss, vanilla HP regeneration will still be disabled. Therefore, these parameters can now only be disabled by setting their values to `-1`.

As a result of this change, parameter [HealthDrainWithRedPainLimbPerSecondPercent](Configuration#healthdrainwithredpainlimbpersecondpercent), which was set to `0` by default, will now behave differently. At the red limb damage level, it will simply disable vanilla HP regeneration. This will make living with debuffs a bit more challenging, but the impact shouldn't be too severe. Additionally, this will make painkillers more useful, as players will need to reduce their pain level to orange to restore HP regeneration.


### ☑️ 3) The logic for characters in armor receiving deep wounds has been changed.
Previously, armor with less than `50%` protection against Blood damage provided no protection against Deep Wounds at all, but I've decided to move away from this approach.

Now, armor linearly reduces the chance of receiving a Deep Wound based on its Blood damage protection, starting from `0%`. This means that, for example, even armor with just `5%` Blood damage protection will reduce the chance of receiving a Deep Wound by `5%`.

In addition, another important change has been introduced. Any armor in the `STATE_DAMAGED` state now suffers a `10%` reduction in Blood damage protection, while armor in the `STATE_BADLY_DAMAGED` state suffers a `20%` reduction.

This means that even a damaged Bulletproof Vest or Helmet can now allow Deep Wounds to occur, even if its default Blood damage protection is `100%`.

😂☝️ For example, it will finally be possible to get that mythical bullet-in-the-head injury! The character can survive a headshot thanks to their helmet, but if the helmet is damaged, the bullet may finally get lodged in their head, causing a Deep Wound.


### ☑️ 4) The duration of Vodka painkilling effect has been changed.
As practice has shown, `Vodka` was not very effective as a painkiller with its current duration of `120` seconds per liter, and it was often frustrating that after drinking, say, `100 ml`, its effect wore off very quickly.

Therefore, to bring `Vodka` duration of effect closer to that of pharmaceutical painkillers, its duration has been increased to `300` seconds per liter.


### ☑️ *) Fixes and other improvements:
- `DayZ 1.30`: In the paths to JSON configuration files in the scripts, backslashes have been replaced with forward slashes (just in case, as there is a suspicion that they might cause issues on some hosting platforms).
- `DayZ 1.30 Update 4`: Fixed an issue that prevented players from receiving pain system debuffs after vehicle crashes (deprecated method `Transport.DamageCrew(...)`).
- Fixed several implicit type conversion bugs that could lead to memory corruption. This will most likely fix various weird errors in the logs and other random bugs that occasionally occurred on some servers.
- The number of frames in the blood pool animation that appears after a creature is killed has been increased from `4` to `16`. Also improved the blood pool texture itself and added randomized particle rotation when aligning them with the surface normal.
- New auditory hallucination sounds have been added (wolf sounds).
- Fixed issues with vanilla Shock damage being subtracted twice in some Inedia modifiers, which caused increased Shock damage in situations where it shouldn't have occurred.
- Fixed an issue where disabling _VomitWithPainedHead_ would also disable _UnconsciousWhenHeadBreak_. This behavior was unintended, as these mechanics are designed to operate independently of each other.
- Added the ability to spawn a bike with all components for testing. Use the `\ibike` command in the in-game chat.
- Fixed an issue where some pain system effects (pain system testing command: `\iplayer`) were applied based on the shooter’s equipment rather than the equipment of the player being shot.
- Fixed an issue where the Inedia pain system debuffs were slowing down the character in God Mode.
- The minimum Health damage threshold for inflicting a deep wound, which allows weak hits to be excluded, is now calculated based on the ammo raw damage rather than the damage remaining after armor reduction.
- The chances of sustaining deep wounds from head damage have been reduced from `x3` to `x2`.
- The _ShowPainBadges_ parameter was removed from the config because it is deprecated and is no longer needed.
- Major refactoring and optimization of the network synchronization system for boolean values, along with numerous other improvements.

---

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/mVEprqJO/).

The visual guides for the `Inedia Pain System` have been updated to reflect all changes to the pain system introduced in this update:
- [EN](Inedia-Pain-System-Visual-Guide-EN)
- [RU](Inedia-Pain-System-Visual-Guide-RU)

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

