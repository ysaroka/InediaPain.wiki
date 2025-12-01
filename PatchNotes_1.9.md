### ☑️ 1) Torso pain debuff updated.
As experience has shown, the torso pain was not a very strong debuff, especially on servers with high stamina regeneration multipliers (stamina recovered very quickly between reset intervals).
Therefore, stamina regeneration has been disabled for a certain number of seconds after a reset. By default, this value is `10` seconds, and it can be changed using the parameter [DisableStaminaRegenWhenTorsoPainDurationSeconds](https://github.com/ysaroka/InediaPain/wiki/Configuration#disablestaminaregenwhentorsopaindurationseconds).

Due to this change, the chances of stamina depletion were reduced from 5%–15% per second to 3%–10% per second.

### ☑️ 2) Changes to weapon sway mechanics with injured hands.
According to feedback from some mod users, the weapon sway with injured player hands was too intense and unrealistic. Therefore, small adjustments have been made to this mechanic:
* The sway frequency on both axes has been reduced by 25%, making the movement slightly slower and smoother.
* The sway amplitude on both axes has been halved, as it was previously too strong.
* Additionally, the sway amplitude on the X-axis has been reduced by another 50% compared to the Y-axis, since in reality injured hands mainly affect weapon stability along the Y-axis.
* The reduction in sway amplitude on both axes will **not** apply when the character aims from the hip, preserving the additional difficulty of hip aiming with injured hands at its previous level.
* A bug has been fixed where the smoothness of the sway depended on the current client-side frame rate.

You can always check what has changed in the [Default configuration file](Default-configuration-file), which is updated after each modification update. You can also view the configuration file DIFF between the latest versions [here](https://www.diffchecker.com/2Svgm61V/).
