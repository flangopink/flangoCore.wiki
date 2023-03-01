## ×× Draftable pawns ××

Makes a non-human pawn controllable by the player.

![preview](https://user-images.githubusercontent.com/48758448/222251493-bcccd5e3-698e-4f07-a5a0-91197df4def4.gif)

***
### Performance impact: 🟨🟧 Gets worse the more pawns there are <sub>(Some harmony patches run even without the pawns with this comp)</sub>
## Type: Comp
## XML Node: ThingDef/comps/li
***

```xml
<comps>
  <li Class="flangoCore.CompProperties_Draftable">
    <equipmentBodyPartTag>ManipulationLimbSegment</equipmentBodyPartTag> <!-- Destroy held equipment if this body part is destroyed/missing -->
  </li>
</comps>
```
