## ×× Building with flickable texture ××

Makes a building with this class change its texture when flicked on/off.

To make it actually work, change the `thingClass` to `flangoCore.Building_FlickableTexture` (assuming you are not using any other custom classes), add `CompProperties_Flickable` comp and make a couple of textures - one for the enabled state **(original file name)**, one for disabled **(original file name + "_Off")**.

![Preview](https://user-images.githubusercontent.com/48758448/193849481-ba713bbb-2750-4a65-8803-a5e170f0be58.gif)
![image](https://user-images.githubusercontent.com/48758448/193842639-5e293d92-2957-4aaf-9ce7-2fbcdc452f47.png) <sup>(Credits to Sovereign for these cool textures.)</sup>

***
## Type: Class
## XML Node: ThingDef/`thingClass`
***

### Example:
```xml
<ThingDef ParentName="BuildingBase" >
    <defName>my_flickable_building</defName>
    <label>my flickable building</label>
    ...
    <thingClass>flangoCore.Building_FlickableTexture</thingClass>
    ...
    <graphicData>
        <texPath>Things/Building/MyFlickableBuilding</texPath>
        <graphicClass>Graphic_Single</graphicClass>
    </graphicData> 
    ...
    <comps>
         <li Class="CompProperties_Flickable"/> <!-- Necessary! -->
    </comps>
</ThingDef>
```