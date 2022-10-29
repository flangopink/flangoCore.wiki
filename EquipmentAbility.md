## ×× Equipment/Hediffs with abilities ××
An updated and optimized version of EquipmentAbiliy from [Ogliss's AbilitiesExtended](https://github.com/Ogliss/OgsTools/wiki/AbilitiesExtended).

This class is needed for creating custom abilities that depend on having a weapon/apparel/hediff equipped.
***
## Type: Class
## XML Node: AbilityDef/`abilityClass`
***

### Example:
```xml
<AbilityDef>  
    <defName>fc_Ability_Rocket</defName>
    <label>rocket launcher</label>
    <description>Shoot a rocket from a wrist-mounted rocket launcher.</description>
    <iconPath>UI/Ability_RocketLauncher</iconPath>
    <abilityClass>flangoCore.EquipmentAbility</abilityClass> <!-- Equipment ability class -->
    <displayGizmoWhileUndrafted>False</displayGizmoWhileUndrafted>
    <disableGizmoWhileUndrafted>False</disableGizmoWhileUndrafted>
    <groupDef>fc_Abilities</groupDef> <!-- Name of an AbilityGroupDef with cooldown -->
    <hotKey>fc_Keybind_Ability</hotKey> <!-- Name of KeyBindingDef -->
    <uiOrder>10</uiOrder>
    <warmupStartSound>Interact_Rifle</warmupStartSound>
    <verbProperties>
        <verbClass>flangoCore.Verb_ShootEquipment</verbClass> <!-- Ability acts like a ranged weapon -->
        <hasStandardCommand>true</hasStandardCommand>
        <soundCast>RocketLaunch</soundCast>
        <soundCastTail>GunTail_Heavy</soundCastTail>
        <muzzleFlashScale>7</muzzleFlashScale>
        <ai_IsBuildingDestroyer>true</ai_IsBuildingDestroyer>
        <defaultProjectile>fc_Bullet_Rocket</defaultProjectile>
        <warmupTime>1.5</warmupTime>
        <range>8.9</range>
        <forcedMissRadius>2.9</forcedMissRadius>
        <targetParams>
            <canTargetLocations>true</canTargetLocations>
        </targetParams>
        <violent>true</violent>
    </verbProperties>
    <comps>
        <li Class="CompProperties_EffectWithDest">
            <compClass>flangoCore.CompAbilityEffect_Shoot</compClass> <!-- Ability acts like a ranged weapon -->
            <goodwillImpact>0</goodwillImpact>
            <screenShakeIntensity>0</screenShakeIntensity>
            <clamorRadius>0</clamorRadius>
        </li>
    </comps>
</AbilityDef>
```
***
## How to give abilities to a pawn:
### ThingDefs — `ModExt_AbilityGiver` 
```xml
<modExtensions>
    <li Class="flangoCore.ModExt_AbilityGiver">
        <abilities>
	      <li>fc_Ability_Rocket</li>
	</abilities>
    </li> 
</modExtensions>
```
### HediffDefs — `HediffCompProperties_AbilityGiver` 
```xml
<comps>
    <li Class="flangoCore.HediffCompProperties_AbilityGiver">
        <abilities>
	      <li>fc_Ability_Rocket</li>
	</abilities>
    </li> 
</comps>
```