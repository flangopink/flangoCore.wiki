## ×× Buildings with flickable textures ××

Makes a building with this modExtension change its texture when flicked on/off.

A building must have a `CompProperties_Flickable` for swapping to work and a couple of textures - one for the enabled state **(original file name)**, one for disabled **(original file name + "_Off")**.

![Preview](https://user-images.githubusercontent.com/48758448/193849481-ba713bbb-2750-4a65-8803-a5e170f0be58.gif)
![image](https://user-images.githubusercontent.com/48758448/193842639-5e293d92-2957-4aaf-9ce7-2fbcdc452f47.png) <sup>(Credits to Sovereign for these cool textures.)</sup>

***
## Type: ModExtension
## XML Node: ThingDef/modExtensions/`li`
***

### Example:
```xml
<ThingDef ParentName="BuildingBase" >
    <defName>my_flickable_building</defName>
    <label>my flickable building</label>
    ...
    <graphicData>
        <texPath>Things/Building/MyFlickableBuilding</texPath>
        <graphicClass>Graphic_Single</graphicClass>
    </graphicData> 
    ...
    <comps>
        <li Class="CompProperties_Flickable"/> <!-- Necessary! -->
    </comps>
    <modExtensions>
        <li Class="flangoCore.ModExt_FlickableTexture"/>
    </modExtensions>
</ThingDef>
```