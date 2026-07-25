Welcome to the InediaPain wiki!

### Introduction

This modification introduces a [pain system](Inedia-Pain-system-guide) that includes various pain debuffs and injuries (deep wounds, fractures, bullet wounds, internal bleeding) that a player can incur on different limbs.

In addition to the pain system, this modification introduces a [medical system](Inedia-Medicine-guide) that includes a range of medications and medical tools to counteract debuffs and injuries from the pain system, and also allows you to equip any vanilla or custom items and liquids with these properties. The `types.xml` file and other server settings for all medical items are available in the `types` directory at the root of the addon.

Additionally, this modification introduces visual effects such as blood, dripping from wounds, blood splatters, and blood pools after death, all of which depend on the damage taken, the weapon type, and the nature of the injury.

If you don’t need the pain system but only the blood effects mechanics, or vice versa, you can enable/disable them separately (parameters [PainSystemIsActive](Configuration#painsystemisactive) and [BloodSystemIsActive](Configuration#bloodsystemisactive)).

The system is called the pain system because pain is the cornerstone of the entire system and affects the debuffs. The more intense the pain in a limb, the worse and stronger the debuffs. Various types of injuries (deep wounds, fractures, bullet wounds) in themselves cause almost no debuffs, but they affect the pain level and can exacerbate pain-related debuffs. However, if there is no pain (for example, under the effect of painkillers), there will be no debuffs from this injuries.

Visual guide for the Inedia Pain System:
* [EN](Inedia-Pain-System-Visual-Guide-EN)
* [RU](Inedia-Pain-System-Visual-Guide-RU)

This modification is already included by default in the [InediaInfectedAI](https://steamcommunity.com/sharedfiles/filedetails/?id=3031784065) mod, so if you're using [InediaInfectedAI](https://steamcommunity.com/sharedfiles/filedetails/?id=3031784065), you don't need to install it. In this case, "InediaPain" is configured in the "InediaInfectedAIConfig.json" configuration file, under the _Players.*_ parameters.

The "InediaPain" was implemented as a separate modification for those who wish to use it independently of [InediaInfectedAI](https://steamcommunity.com/sharedfiles/filedetails/?id=3031784065) and the boilerplate associated with the infected.

### Contents

* 📄 [Inedia Pain system guide](Inedia-Pain-system-guide)
    * 📄 [Visual guide EN](Inedia-Pain-System-Visual-Guide-EN)
    * 📄 [Visual guide RU](Inedia-Pain-System-Visual-Guide-RU)
* 📄 [Inedia Medicine guide](Inedia-Medicine-guide)
* 🛠️ [Configuration file](Configuration#configuration-file)
* 📄 [Configuration options](Configuration#configuration-options)
* 🔐 [Admin privileges and commands](Configuration#admin-privileges-and-commands)
* ❓ [FAQ](FAQ)
* 🔗 [Compatibility with other mods](Compatibility-with-other-mods)
* 🐞 [Reporting bugs](Reporting-bugs)
* 📄 [Default configuration file](Default-configuration-file)
* 📝 [Patch notes](PatchNotes)
* 🎁 [Support the author](https://github.com/ysaroka/InediaSupport/wiki/Support)

### Links

* 🎮 [Modification page in steam workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3381261297)
* 💬 [Discord link](https://discord.gg/y2kF9PjPts)
* 💬 [Telegram group link](https://t.me/inediadayzmods)

### Videos showcasing the description and features of the modification

* 🎬 [@InediaPain - Mod for DayZ Standalone game](https://www.youtube.com/watch?v=h186RQrb39g)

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

