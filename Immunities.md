## ×× DamageDef and HediffDef immunities ××

Comps granting damage/hediff immunities to pawns, with an option to toggle text motes:

***
## XML Node: ThingDef/comps/li
## Type: Comp
***

```xml
<comps>
  <li Class="flangoCore.CompProperties_DamageImmunities">
    <throwText>true</throwText>
    <textColor>(255,200,200)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <damageDefs>
      <li>AcidScratch</li>
      <li>AcidBurn</li>
    </damageDefs>
  </li>
  <li Class="flangoCore.CompProperties_HediffImmunities">
    <throwText>true</throwText>
    <textColor>(0,255,0)</textColor>
    <textDuration>3</textDuration> <!-- In seconds -->
    <hediffDefs>
      <li>HedExt_Acid</li>
      <li>HedExt_AcidBurn</li>
    </hediffDefs>
  </li>
</comps>
```
Preview:

![vgy.me](https://i.vgy.me/OAdhxN.gif)