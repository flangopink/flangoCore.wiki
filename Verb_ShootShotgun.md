## ×× Pellet spread for weapons ××

Allows a weapon to shoot multiple pellets in a single shot like a shotgun.
Works with both single-fire and burst shot weapons.

![Preview1](https://user-images.githubusercontent.com/48758448/198703384-e22eaa01-1026-4432-93c2-a97d23fb5656.png)
![Preview2](https://user-images.githubusercontent.com/48758448/198704783-96bf5623-66b2-453b-add7-d2d4ceb375a1.png)

***
## Type: verbClass, ModExtension
## XML Node: ThingDef/verbs/li/`verbClass`
***

## `ModExt_ShotgunSpread` 
Needed for `Verb_ShootShotgun` to function and for adjusting the pellet count (Default: 6)

### Example:
```xml
<ThingDef ParentName="BaseHumanMakeableGun" >
    <defName>Test_Gun_PumpShotgun</defName>
    ...
    <verbs>
      <li>
        <verbClass>flangoCore.Verb_ShootShotgun</verbClass>
        <!-- etc -->
      </li>
    </verbs>
    ...
    <modExtensions>
      <li Class="flangoCore.ModExt_ShotgunSpread">
        <pelletCount>8</pelletCount>
      </li>
    </modExtensions>
</ThingDef>
```
