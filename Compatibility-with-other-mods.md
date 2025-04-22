# About compatibility with other mods

### TerjeSkills
By default in "TerjeSkills", the level 5 athletics perk "StrongBones" reduces the chance of the character getting a fracture too much (-75%), which breaks immersion, as in "InediaPain" the character can suffer a fracture in any limb. If you're fine with this behavior, no changes are necessary.

However, if you're not satisfied with this fracture chance reduction, you can adjust it. It is recommended to reduce this value to -50%, maintaining the usefulness of the skill while avoiding imbalance in the fracture system. You can do this in your own modification by editing `config.cpp`:
```cpp
class CfgPatches {
    class InediaPain_TerjeSkillsCompatibility {
        requiredAddons[] = {"TerjeSkills"};
    };
};

class CfgTerjeSkills {
    class Athletic {
        class Perks {
            class StrongBones {
                values[] = {-0.05, -0.1, -0.2, -0.3, -0.4, -0.5};
            };
        };
    };
};
```

### Syberia Project (Syberia 1.0) and TerjeMedicine (Syberia 2.0)
There is no point in using this mod together with "Syberia Project" or "TerjeMedicine", as these mods have their own pain and injury systems, and therefore are not supported.

### DayZ Expansion mods
According to information from users, this mod is fully compatible with [DayZ-Expansion](https://steamcommunity.com/sharedfiles/filedetails/?id=2116151222) mod.
Also, all debuffs (except for deep wounds/bullet wounds/internal bleeding, as bots are unable to treat them) from this mod apply to the bots from the [DayZ-Expansion-AI](https://steamcommunity.com/workshop/filedetails/?id=2792982069) mod.

### Other mods
I can't say anything about compatibility with other mods, but if you find any compatibility issues caused by my mod and tell me where, I'm ready to make changes.
