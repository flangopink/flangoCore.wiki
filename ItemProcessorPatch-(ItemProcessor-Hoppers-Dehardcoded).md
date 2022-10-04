## ×× Custom hoppers for ItemProcessors ××
`ModExt_AcceptedHoppers` allows you to add your own thingDefs that will serve as input for an ItemProcessor building.

`Patch_Building_ItemProcessor_CheckTheHoppers` is a patch that slightly modifies how ItemProcessors check for hoppers. 

If there is no `ModExt_AcceptedHoppers` modExtension in the ItemProcessor building def, it will default to VE's hardcoded variant - Vanilla Hopper / VFEM_HeavyHopper.

***
## XML Node: ThingDef/modExtensions/li<br/>
## Type: Patch / ModExtension
***

### Example:

```xml
<modExtensions>
    <li Class="flangoCore.ModExt_AcceptedHoppers">
        <thingDefs>
            <li>GS_Hopper</li>
	    <!-- <li>Hopper</li> -->
	    <!-- <li>VFEM_HeavyHopper</li> -->
	    <!-- <li>Your_Hopper_Name_Here</li> -->
        </thingDefs>
    </li>
</modExtensions>
```