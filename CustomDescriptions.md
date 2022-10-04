## ×× Custom items descriptions in verbs and inventory ××

Allows for making separate descriptions for verb and inventory info popups.

&nbsp; &nbsp; Inspect: &nbsp; ![image](https://user-images.githubusercontent.com/48758448/193902188-042334e8-62d9-4ba0-85e7-90501db273d2.png)

Inventory: &nbsp; ![image](https://user-images.githubusercontent.com/48758448/193902260-5e658dda-7760-43e2-9320-2c016d4c8640.png)
&nbsp; &nbsp;
Verb: &nbsp; ![image](https://user-images.githubusercontent.com/48758448/193902286-9ad94cd3-5da6-4892-9ff2-d4b00cfa8c10.png)

***
## XML Node: ThingDef/modExtensions/li
## Type: ModExtension
***

### Example:
```xml
<ThingDef>
   ...
   <description>Just an ordinary revolver.</description>
   ...
   <modExtensions>
       <li Class="flangoCore.ModExt_CustomDescription">
           <description>I LIED! I AM NO ORDINARY REVOLVER!!!</description>
           <affectVerb>true</affectVerb> <!-- Optional. Default: true -->
           <affectInventory>true</affectInventory> <!-- Optional. Default: true -->
       </li>
   </modExtensions>
</ThingDef>
```
