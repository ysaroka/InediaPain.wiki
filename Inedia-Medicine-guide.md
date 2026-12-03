# Contents

* [Introduction](#introduction)
* [List of medicine and changes to vanilla items that are already present in this modification](#list-of-medicine-and-changes-to-vanilla-items-that-are-already-present-in-this-modification)
* [Modifying the properties of current medications and medical items and adding custom ones](#modifying-the-properties-of-current-medications-and-medical-items-and-adding-custom-ones)
    * [Properties of medications](#properties-of-medications)
    * [Properties of medical tools](#properties-of-medical-tools)
    * [How to make your custom item attachable to Inedia medkit slots](#how-to-make-your-custom-item-attachable-to-inedia-medkit-slots)
    * [Troubleshooting](#troubleshooting)
* [Auxiliary methods in scripts that can influence the pain system](#auxiliary-methods-in-scripts-that-can-influence-the-pain-system)

# Introduction

In addition to the [pain system](Inedia-Pain-system-guide), this modification introduces a certain number of medications and medical tools that help counteract debuffs and injuries from the pain system, and also allows you to equip any vanilla or custom item and liquids with these properties.

# List of medicine and changes to vanilla items that are already present in this modification

The `types.xml` file and other server settings for all medical items are available in the `types` directory at the root of the addon.

To make dealing with debuffs and injuries from the pain system easier, this modification introduces the following medical items:
##### **Tramadol pills**
![Tramadol-128](Tramadol-128.png)
* Item class: _InediaPain_Tramadol_
* Reduces pain level by 50% while active, but does not heal the pain.
* Allows performing deep wound stitching and bullet extraction procedures.
* While active, increases health regeneration by 4 times.
* Duration: 180 seconds.

##### **Tranexam pills**
![Tranexam-128](Tranexam-128.png)
* Item class: _InediaPain_Tranexam_
* Affects blood clotting, slowing any bleeding by 2 times and reducing blood loss during various procedures.
* Increases deep wound regeneration by 2 times.
* Duration: 300 seconds.

##### **Sorbifer Durules pills**
![Sorbifer-durules-128](Sorbifer-durules-128.png)
* Item class: _InediaPain_Sorbifer_
* Increases blood regeneration by 5 times while active.
* Duration: 300 seconds.

##### **Metoclopramide**
![Metoclopramide-128](Metoclopramide-128.png)
* Item class: _InediaPain_Metoclopramide_
* Prevents the vomiting symptom while active.
* Duration: 300 seconds.

##### **Calcium Hydroxyapatite caps**
![Calcium-hydroxyapatite-128](Calcium-hydroxyapatite-128.png)
* Item class: _InediaPain_Calcium_
* Increases bone regeneration speed by 2 times while active.
* Duration: 300 seconds.

##### **Surgical Kit**
![Surgical-kit-128](Surgical-kit-128.png)
* Item class: _InediaPain_SurgicalKit_
* Allows performing procedures for stitching deep wounds, extracting bullets, and stopping internal bleeding.
    * Chance to stitch a deep wound: self - 90%, assist - 100%, blood loss: 50 ml.
    * Chance to extract a bullet: self - 70%, assist - 80%, blood loss: 100 ml.
    * Chance to stop internal bleeding: self - 30%, assist - 40%, blood loss: 500 ml.

##### **Splint Kit**
![Splint-kit-128](Splint-kit-128.png)
* Item class: _InediaPain_SplintKit_
* Allows stabilizing any of the 4 limbs.
* Increases bone regeneration by 3 times.
* Reduces additional shock from fractures by 3 times.

##### **Hemostatic Dressing**
![Hemostatic-dressing-128](Hemostatic-dressing-128.png)
* Item class: _InediaPain_HemostaticDressing_
* Stops bleeding for 3600 seconds (basically, effectively until any wound heals).
* Increases limb regeneration by 3 times.

#### Additionally, the following vanilla medical items have some influence on the pain system and injuries:

##### **Morphine**
![Morphine-128](Morphine-128.png)
* Reduces pain level by 100% while active, but does not heal the pain.
* Allows performing the procedure of stitching a deep wound, extracting a bullet, and stopping internal bleeding.
* While active, increases health regeneration by 20 times.
* Duration: 90 seconds.

##### **Painkillers (Codeine)**
![Painkillers-128](Painkillers-128.png)
* Reduces pain level by 30% while active, but does not heal the pain.
* Allows performing the procedure of stitching a deep wound.
* While active, increases health regeneration by 2 times.
* Duration: 300 seconds.

##### **Vodka (liquid)**
![Vodka-128](Vodka-128.png)
* Reduces pain level by 30% while active, but does not heal the pain.
* Allows performing the procedure of stitching a deep wound.
* Duration: 300 seconds per liter.

##### **Sewing Kit**
![SewingKit-128](SewingKit-128.png)
* Allows performing procedure for stitching deep wounds.
    * Chance to stitch a deep wound: self - 30%, assist - 40%, blood loss: 150 ml.

##### **Bandage dressing**
![BandageDressing-128](BandageDressing-128.png)
* Stops bleeding for 600 seconds, after which it becomes ineffective and bleeding resumes at 50% of the original rate.
* Increases limb regeneration by 1.5 times.

##### **Rags, bandanas**
![Rag-128](Rag-128.png)
* Stops bleeding for 300 seconds, after which it becomes ineffective and bleeding resumes at 50% of the original rate.
* Does not affect limb regeneration, essentially, it is the worst option in this regard. Rags need to be replaced constantly, and the process takes a long time since the limb heals slowly.

##### **Splint (made of rags and sticks)**
![Splint-128](Splint-128.png)
* Allows stabilizing only legs and arms.
* Increases bone regeneration by 1.5 times.
* Reduces additional shock from fractures by 1.5 times.

##### **Any vanilla knife, except for crafted ones**
![SteakKnife-128](SteakKnife-128.png)
* Allows performing procedure for extracting bullets.
    * Chance to extract a bullet: self - 20%, assist - 30%, blood loss: 300 ml.

##### **Small First Aid Kit**
![FirstAid_Kit_Black](FirstAid_Kit_Black.png)
![FirstAid_Kit_White](FirstAid_Kit_White.png)
![FirstAid_Kit_Camouflage](FirstAid_Kit_Camouflage.png)
* Item classes: _InediaPain_FirstAidKit_Black_, _InediaPain_FirstAidKit_White_, _InediaPain_FirstAidKit_Camouflage_
* Small first aid kit for medicine aggregation, attaches to the player's belt instead of a canteen.

##### **First Aid Case**
![FirstAid_Case_Black](FirstAid_Case_Black.png)
![FirstAid_Case_White](FirstAid_Case_White.png)
![FirstAid_Case_Camouflage](FirstAid_Case_Camouflage.png)
* Item classes: _InediaPain_FirstAidCase_Black_, _InediaPain_FirstAidCase_White_, _InediaPain_FirstAidCase_Camouflage_
* Large medical case for medicine aggregation, attaches to the player's belt instead of a canteen.

***

# Modifying the properties of current medications and medical items and adding custom ones

> I strongly recommend not changing the default duration of fractures and deep wounds (1800 seconds), as well as the duration and parameters of default medical items and medications, as they are perfectly balanced for treating injuries with a duration of 1800 seconds.

> For example, when consuming Tranexam (regen x2), the recovery time of a deep wound will be halved, which, in combination with a Hemostatic Dressing (regen x3), will give a recovery multiplier of 6 times, and the deep wound will heal in 1800 / 6 = 300 seconds, which is the duration of one Tranexam tablet.

> The same applies to fractures: a tablet of Calcium hydroxyapatite combined with a Splint Kit will heal the fracture in 300 seconds, i.e., the time of one tablet's effect.

> Alternatively, when treating a deep wound with vanilla bandages, which last for 600 seconds and have a limb regeneration rate of 1.5, you will heal the deep wound with exactly 1 bandage and 2 Tranexam tablets, i.e., 1800 / (1.5 * 2) = 600 seconds (the duration of one bandage and two tablets).

> Thus, only change the vanilla values for fracture and deep wound durations, as well as medications, if you are fully aware of what you're doing and confident you won't break the balance.

Now, regarding how to modify item properties or add your own items, this can be done by modifying the item class properties in the default `config.cpp` file file of your mod. In other words, you'll need to figure out how to create your own mod for DayZ, otherwise, there's no point in reading further.

Also make sure to add "InediaPain" as a dependency so that your mod overrides the default settings of "InediaPain":
```cpp
class CfgPatches {
    class YourModName {
        ...
        requiredAddons[] = {"InediaPain"};
        ...
    };
};
```

### Properties of medications

For example, this is how you can make any edible item a painkiller of any level:
```cpp
class CfgVehicles
{
    class YourCustomPainkillerLightItemClass
    {
        class InediaPain
        {
            ShowTips=1;

            IsPainkillerLightItem=1;
            PainkillerLightItemDurationSeconds=300;
        };
    };

    class YourCustomPainkillerMediumItemClass
    {
        class InediaPain
        {
            ShowTips=1;

            IsPainkillerMediumItem=1;
            PainkillerMediumItemDurationSeconds=180;
        };
    };

    class YourCustomPainkillerStrongItemClass
    {
        class InediaPain
        {
            ShowTips=1;

            IsPainkillerStrongItem=1;
            PainkillerStrongItemDurationSeconds=60;
        };
    };
};
```

The _ShowTips_ parameter enables or disables the item properties hint that appears before use.

This is how you can make any item a blood regenerating item:
```cpp
class CfgVehicles
{
    class YourCustomBloodRegenItemClass
    {
        class InediaPain
        {
            ShowTips=1;

            IsBloodRegenItem=1;
            BloodRegenItemDurationSeconds=300;
            BloodRegenItemRegenMultiplier=5;
        };
    };
};
```

Properties can be combined, for example, to create an item that regenerates blood while also being a strong painkiller:
```cpp
class CfgVehicles
{
    class YourCustomPainkillerStrongBloodRegenItemClass
    {
        class InediaPain
        {
            ShowTips=1;

            IsBloodRegenItem=1;
            BloodRegenItemDurationSeconds=300;
            BloodRegenItemRegenMultiplier=5;

            IsPainkillerStrongItem=1;
            PainkillerStrongItemDurationSeconds=60;
        };
    };
};
```

These parameters can also be applied to any liquid, granting it specific properties. For example, this is how you can make "Vodka" a weak painkiller:
```cpp
class cfgLiquidDefinitions
{
    class Vodka
    {
        class InediaPain
        {
            ShowTips=1;

            IsPainkillerLightItem=1;
            PainkillerLightItemDurationSeconds=300;
        };
    };
};
```

List of classes for vanilla liquids used in the game: Water, Vodka, Gasoline.

Keep in mind that for liquids, the duration is calculated based on the volume relative to one liter. For example, if the effect duration for vodka is set to 300 seconds, drinking half a liter will grant the character 150 seconds of pain relief. If the remaining half-liter is consumed afterward, the effects will not stack, and the next dose will replace the previous one, as it will be more effective.

The same applies to items that have a consumption scale. The effect duration will be based on the percentage of the item consumed.

When it comes to consuming multiple items of the same type, the effect from the item with the higher impact will always replace the effect from the item with the lower impact. For example, if the character consumes item 1, which increases blood regeneration by 10 times for 60 seconds, and then consumes item 2, which increases blood regeneration by 5 times for 300 seconds, the effect from item 2 will replace the effect from item 1, as **300\*5 > 10\*60** (in fact, the duration of the first item will be less than 60 seconds, as the second item is consumed later, and the first item has already been active for some time, reducing its duration).

Here is the full list of properties that you can assign to items or liquids:
```cpp
class CfgVehicles
{
    class YourCustomItemClass
    {
        class InediaPain
        {
            // This parameter enables or disables the item properties hint that appears before use
            ShowTips=1;

            // Light painkiller
            IsPainkillerLightItem = 1;
            PainkillerLightItemDurationSeconds=120;

            // Medium painkiller
            IsPainkillerMediumItem=1;
            PainkillerMediumItemDurationSeconds=180;

            // Strong painkiller
            IsPainkillerStrongItem=1;
            PainkillerStrongItemDurationSeconds=60;

            // Blood regeneration
            IsBloodRegenItem=1;
            BloodRegenItemDurationSeconds=300;
            BloodRegenItemRegenMultiplier=5;

            // Bleeding slowdown
            IsBloodClottingItem=1;
            BloodClottingItemDurationSeconds=300;
            BloodClottingItemClottingMultiplier=2;

            // Prevention of vomiting
            IsVomitReliefItem=1;
            VomitReliefItemDurationSeconds=300;

            // Bone regeneration
            IsBoneRegenItem=1;
            BoneRegenItemDurationSeconds=300;
            BoneRegenItemRegenMultiplier=2;

            // Deep wound regeneration
            IsDeepWoundRegenItem=1;
            DeepWoundRegenItemDurationSeconds=300;
            DeepWoundRegenItemRegenMultiplier=2;

            // Health regeneration
            IsHealthRegenItem=1;
            HealthRegenItemDurationSeconds=90;
            HealthRegenItemRegenMultiplier=20;
        };
    };
};
```

### Properties of medical tools

Similar to medications, you can add properties to any of your items that allow them to function as tools for treating various types of injuries:
```cpp
class CfgVehicles
{
    class YourCustomItemClass
    {
        class InediaPain
        {
            // This parameter enables or disables the item properties hint that appears before use
            ShowTips=1;

            // Tool for closing deep wounds
            IsDeepWoundClosureItem=1;
            DeepWoundClosureItemAllowedLimbs[]={"head", "arms", "legs", "torso"};
            DeepWoundClosureItemRequiredPainkillerLevel=1;
            DeepWoundClosureItemActionTimeSeconds=10;
            DeepWoundClosureItemActionText="#STR_inediapain_wound_closure_tool_close_wound";
            DeepWoundClosureItemActionAnimationId=71; // 59 - craft, 71 - sew, 58 - bandage, see DayZPlayerConstants.CMD_ACTIONFB_* constants
            DeepWoundClosureItemQuantityPerUse=1;
            DeepWoundClosureItemSuccessChancePercent=30;
            DeepWoundClosureItemAssistSuccessChancePercent=40;
            DeepWoundClosureItemProcedureBloodLossMl=150;

            // Tool for bullet extraction
            IsExtractBulletItem=1;
            ExtractBulletItemAllowedLimbs[]={"head", "arms", "legs", "torso"};
            ExtractBulletItemRequiredPainkillerLevel=2;
            ExtractBulletItemActionTimeSeconds=10;
            ExtractBulletItemActionText="#STR_inediapain_bullet_extraction_tool_extract_bullet";
            ExtractBulletItemActionAnimationId=71; // 59 - craft, 71 - sew, 58 - bandage, see DayZPlayerConstants.CMD_ACTIONFB_* constants
            ExtractBulletItemQuantityPerUse=20;
            ExtractBulletItemSuccessChancePercent=70;
            ExtractBulletItemAssistSuccessChancePercent=80;
            ExtractBulletItemProcedureBloodLossMl=100;

            // Tool for stopping internal bleeding
            IsInternalBleedingStoppingItem=1;
            InternalBleedingStoppingItemRequiredPainkillerLevel=3;
            InternalBleedingStoppingItemActionTimeSeconds=10;
            InternalBleedingStoppingItemActionText="#STR_inediapain_internal_bleeding_treatment_tool_stop_internal_bleeding";
            InternalBleedingStoppingItemActionAnimationId=71; // 59 - craft, 71 - sew, 58 - bandage, see DayZPlayerConstants.CMD_ACTIONFB_* constants
            InternalBleedingStoppingItemQuantityPerUse=20;
            InternalBleedingStoppingItemSuccessChancePercent=30;
            InternalBleedingStoppingItemAssistSuccessChancePercent=40;
            InternalBleedingStoppingItemProcedureBloodLossMl=500;

            // Tool for bandaging deep wounds
            IsDeepWoundBandageItem=1;
            DeepWoundBandageItemAllowedLimbs[]={"head", "arms", "legs", "torso"};
            DeepWoundBandageItemEffectiveDurationSeconds = 600;
            DeepWoundBandageItemRegenerationMultiplier = 1.5;
            DeepWoundBandageItemActionTimeSeconds=5;
            DeepWoundBandageItemActionText="#STR_inediapain_bandage_wound";
            DeepWoundBandageItemActionAnimationId=58; // 59 - craft, 71 - sew, 58 - bandage, see DayZPlayerConstants.CMD_ACTIONFB_* constants
            DeepWoundBandageItemQuantityPerUse=1;

            // Tool for stabilizing broken limbs
            IsFractureStabilizationItem=1;
            FractureStabilizationItemAllowedLimbs[]={"head", "arms", "legs", "torso"};
            FractureStabilizationItemShockReductionMultiplier = 1.5;
            FractureStabilizationItemRegenerationMultiplier = 1.5;
            FractureStabilizationItemActionTimeSeconds=10;
            FractureStabilizationItemActionText="#STR_inediapain_stabilize_break";
            FractureStabilizationItemActionAnimationId=59; // 59 - craft, 71 - sew, 58 - bandage, see DayZPlayerConstants.CMD_ACTIONFB_* constants
            FractureStabilizationItemQuantityPerUse=1;

            // Tool for closing vanilla scratches
            IsCutClosureItem=1;
            CutClosureItemActionTimeSeconds=5;
            CutClosureItemActionText="#STR_inediapain_remove_scratch";
            CutClosureItemActionAnimationId=71; // 59 - craft, 71 - sew, 58 - bandage, see DayZPlayerConstants.CMD_ACTIONFB_* constants
            CutClosureItemQuantityPerUse=5;
        };
    };
};
```

Naturally, these parameters can also be combined to create multitools.

### How to make your custom item attachable to Inedia medkit slots
Depending on the item type, you will need to add an association of this item with specific slots:
```cpp
class CfgVehicles
{
    class Inventory_Base;

    // Tablets:
    class YourCustomTabletItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_Pills1",
            "InediaPain_Pills2",
            "InediaPain_Pills3",
            "InediaPain_Pills4",
            "InediaPain_Pills5",
            "InediaPain_Pills6",
            "InediaPain_Pills7",
            "InediaPain_Pills8"
        };
    };

    // Surgical Kits
    class YourCustomSurgicalKitItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_SurgicalKits1",
            "InediaPain_SurgicalKits2"
        };
    };

    // Splint Kits
    class YourCustomSplintKitItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_Splints1"
        };
    };

    // Blood Supplies Items
    class YourCustomBloodSupplyItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_BloodSupplies1",
            "InediaPain_BloodSupplies2",
            "InediaPain_BloodSupplies3"
        };
    };

    // Rags
    class YourCustomRagItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "Rags"
        };
    };

    // Disinfectants
    class YourCustomDisinfectantItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_Disinfectants1"
        };
    };

    // Bandages
    class YourCustomBandageItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_Bandages1",
            "InediaPain_Bandages2",
            "InediaPain_Bandages3",
            "InediaPain_Bandages4"
        };
    };

    // Injectors
    class YourCustomInjectorItem: Inventory_Base
    {
        inventorySlot[]+=
        {
            "InediaPain_Injectors1",
            "InediaPain_Injectors2",
            "InediaPain_Injectors3",
            "InediaPain_Injectors4"
        };
    };
};
```

### Troubleshooting

If you need to make an item that does not have a consumption action consumable, you can add an Inedia consumption action to it, allowing it to provide various medication buffs described above. For example (just as an example), we can make "Firewood" an item that regenerates health as follows:
```cpp
class CfgVehicles
{
    class Inventory_Base;
    class Firewood: Inventory_Base
    {
        class InediaPain
        {
            ShowTips=1;

            IsUsableItem=1;
            UsableItemQuantityPerUse=1;
            UsableItemActionText="#use";

            IsHealthRegenItem=1;
            HealthRegenItemDurationSeconds=90;
            HealthRegenItemRegenMultiplier=20;
        };
    };
};
```

Sometimes, a situation may arise where an item uses its own non-vanilla consumption actions. In this case, Inedia is unaware of these actions, and the parameters that grant the item various buffs will not work.

This issue can only be resolved by radically removing all actions on the item except for Inedia-actions. This radical solution can be implemented using the following parameter:
```cpp
class CfgVehicles
{
    class YourCustomItemClass
    {
        class InediaPain
        {
            ShowTips=1;

            EnableFlugegeheimen=1;

            // .. here will be properties of Inedia medications and medical tools ...
        };
    };
};
```

Keep in mind that after this, the item will lose all modded and vanilla actions, leaving only the Inedia actions and properties. These are the limitations of the Flugegeheimen, and it's up to you to decide whether to use this or implement everything through a script-based solution.

***

# Auxiliary methods in scripts that can influence the pain system

> This section should only be read if you are familiar with modding, know how to create your own mod, and have a basic understanding of scripting. Otherwise, you should first learn these fundamentals before continuing.

If you have your own character skill system and want to link certain medical skills to the Inedia medicine system (for example, to influence the success chances or duration of surgeries or bandaging), you can use the following methods for these purposes by overriding them and connecting them to your skills:
```cpp
modded class InediaPain_Restrictions
{
// INTERNAL BLEEDING CLOSURE SURGERY MODIFICATION ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    override static float PainSystem_ModifyInternalBleedingClosureSurgeryActionTime(PlayerBase player, ItemBase item, float defaultActionTimeSeconds)
    {
        /*
            By overriding this method in your modification, you can influence the time required to perform the surgery based on your own conditions.
            For example, you can reduce the surgery time by half like this:
            if ( #your conditions# ) {
                return defaultActionTimeSeconds / 2;
            }
        */

        return defaultActionTimeSeconds;
    }
    override static float PainSystem_ModifyInternalBleedingClosureSurgerySuccessChance(PlayerBase player, ItemBase item, float defaultSuccessChancePercent)
    {
        /*
            By overriding this method in your modification, you can influence the chance of performing the surgery based on your own conditions.
            For example, you can increase the chance of a successful surgery by 10% like this:
            if ( #your conditions# ) {
                return defaultSuccessChancePercent + 10;
            }
        */

        return defaultSuccessChancePercent;
    }
    override static void PainSystem_InternalBleedingClosureSurgeryEndEvent(PlayerBase player, ItemBase item, bool surgeryStatus, bool hasSepsis)
    {
        // This event is triggered after the surgery is completed.
        // You cannot modify the method’s parameters, but you can add any conditions you need based on their values.
        // For example, you can increase player medical skill experience or apply negative effects if the condition for acquiring sepsis is met.
    }

// DEEP WOUND CLOSURE SURGERY MODIFICATION ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    override static float PainSystem_ModifyDeepWoundClosureSurgeryActionTime(PlayerBase player, ItemBase item, float defaultActionTimeSeconds)
    {
        /*
            By overriding this method in your modification, you can influence the time required to perform the surgery based on your own conditions.
            For example, you can reduce the surgery time by half like this:
            if ( #your conditions# ) {
                return defaultActionTimeSeconds / 2;
            }
        */

        return defaultActionTimeSeconds;
    }
    override static float PainSystem_ModifyDeepWoundClosureSurgerySuccessChance(PlayerBase player, ItemBase item, float defaultSuccessChancePercent)
    {
        /*
            By overriding this method in your modification, you can influence the chance of performing the surgery based on your own conditions.
            For example, you can increase the chance of a successful surgery by 10% like this:
            if ( #your conditions# ) {
                return defaultSuccessChancePercent + 10;
            }
        */

        return defaultSuccessChancePercent;
    }
    override static void PainSystem_DeepWoundClosureSurgeryEndEvent(PlayerBase player, ItemBase item, bool surgeryStatus, bool hasSepsis)
    {
        // This event is triggered after the surgery is completed.
        // You cannot modify the method’s parameters, but you can add any conditions you need based on their values.
        // For example, you can increase player medical skill experience or apply negative effects if the condition for acquiring sepsis is met.
    }

// EXTRACT BULLET SURGERY MODIFICATION ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    override static float PainSystem_ModifyExtractBulletSurgeryActionTime(PlayerBase player, ItemBase item, float defaultActionTimeSeconds)
    {
        /*
            By overriding this method in your modification, you can influence the time required to perform the surgery based on your own conditions.
            For example, you can reduce the surgery time by half like this:
            if ( #your conditions# ) {
                return defaultActionTimeSeconds / 2;
            }
        */

        return defaultActionTimeSeconds;
    }
    override static float PainSystem_ModifyExtractBulletSurgerySuccessChance(PlayerBase player, ItemBase item, float defaultSuccessChancePercent)
    {
        /*
            By overriding this method in your modification, you can influence the chance of performing the surgery based on your own conditions.
            For example, you can increase the chance of a successful surgery by 10% like this:
            if ( #your conditions# ) {
                return defaultSuccessChancePercent + 10;
            }
        */

        return defaultSuccessChancePercent;
    }
    override static void PainSystem_ExtractBulletSurgeryEndEvent(PlayerBase player, ItemBase item, bool surgeryStatus, bool hasSepsis)
    {
        // This event is triggered after the surgery is completed.
        // You cannot modify the method’s parameters, but you can add any conditions you need based on their values.
        // For example, you can increase player medical skill experience or apply negative effects if the condition for acquiring sepsis is met.
    }

// DEEP WOUND BANDAGE MODIFICATION ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    override static float PainSystem_ModifyDeepWoundBandageActionTime(PlayerBase player, ItemBase item, float defaultActionTimeSeconds)
    {
        /*
            By overriding this method in your modification, you can influence the time it takes to bandage deep wounds based on your own conditions.
            For example, you can reduce the time by half like this:
            if ( #your conditions# ) {
                return defaultActionTimeSeconds / 2;
            }
        */

        return defaultActionTimeSeconds;
    }
    override static void PainSystem_DeepWoundBandageEndEvent(PlayerBase player, ItemBase item, bool hasSepsis)
    {
        // This method is called after a deep wound has been bandaged.
        // You cannot modify the method’s parameters, but you can add any conditions you need based on their values.
        // For example, you can increase player medical skill experience or apply negative effects if the condition for acquiring sepsis is met.
    }
}
```

In order to enable the activation of different levels of painkillers based on specific logic, this modification introduces the following auxiliary methods that should be overridden and return true if the activation conditions for the desired painkiller action are met:
```cpp
modded class InediaPain_Restrictions
{
    override static bool PainSystem_PainkillerLightEffectIsActive(PlayerBase player)
    {
        /*
        if ( #your conditions# ) {
            // If the method returns true, it will be considered that the player is under the effect of light painkiller (minus 30% pain).
            return true;
        }
        */

        return false;
    }

    override static bool PainSystem_PainkillerMediumEffectIsActive(PlayerBase player)
    {
        /*
        if ( #your conditions# ) {
            // If the method returns true, it will be considered that the player is under the effect of medium painkiller (minus 50% pain).
            return true;
        }
        */

        return false;
    }

    override static bool PainSystem_PainkillerStrongEffectIsActive(PlayerBase player)
    {
        /*
        if ( #your conditions# ) {
            // If the method returns true, it will be considered that the player is under the effect of strong painkiller (minus 100% pain).
            return true;
        }
        */

        return false;
    }
}
```

By default, painkillers statuses do not heal pain but only reduce their pain level by removing debuff symptoms.

#### However, if you need to heal pain, use the method:

Call this method when the character consumes the item you need with the desired parameters:
```cpp
// limb => "head", "arms", "legs", "torso"
// value => percentage, negative floating-point value for treatment
PlayerBase.InediaPain_GetPainManager().AddPainPercentForLimb(string limb, float value):
```

However, this method cannot heal a broken limb, as the fracture will not allow the pain to be reduced below 80%. But if you need to heal a fracture, you can use the method:
```cpp
// limb => "head", "arms", "legs", "torso"
PlayerBase.InediaPain_GetPainManager().DeactivateBreakForLimb(string limb);
```

To deactivate a deep wound, use the method:
```cpp
// limb => "head", "arms", "legs", "torso"
PlayerBase.InediaPain_GetPainManager().DeactivateDeepWoundForLimb(string limb);
```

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

