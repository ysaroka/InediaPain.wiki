### ☑️ *) Fixes:
- Campfire fire now also deals pain damage to the character. Accordingly, a new parameter _FireDamagePainMultiplier_ has been added, allowing you to adjust the multiplier of this damage.
- Fixed an issue where injuries (deep wounds, gunshot wounds, internal bleeding) would still occur even when the _#CREATURE#PainDamageMultiplier_ was set to "0".
- Compatibility issues between the Inedia pain system and "Namalsk Survival" as well as other mods that monopolize vanilla character recovery methods have been fixed. These issues previously caused certain Inedia medicine modifiers (such as HP restoration, blood recovery, bone regeneration, etc.) to stop working.
- A flaw was corrected that prevented a hemostatic bandage from treating a scratch. Obviously, that’s a bit silly, but the option should still be there 😂.

You can always check what has changed in the default configuration file, which is updated after each modification update:
https://github.com/ysaroka/InediaPain/wiki/Default-configuration-file
