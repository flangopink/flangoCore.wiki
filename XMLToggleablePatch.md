## ×× Toggleable XML patches ××

Changes behavior of your XML patch depending on your mod's settings.

* `<settingsPath>` - Path to your mod's settings in `Namespace.Mod.ModSettings` format.
* `<key>` - Name of your `bool` field.
* `<trueOperation Class="...">` - Applied `PatchOperation` if the setting is true. (✔)
* `<falseOperation Class="...">` - Applied `PatchOperation` if the setting is false. (❌)

***
### Performance impact: 🟩 None
## Type: PatchOperation
## XML Node: Patch/Operation
***

### Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Patch>
    <Operation Class="flangoCore.XMLToggleablePatch">
        <settingsPath>YourModName.Controller.settings</settingsPath>
        <key>optionalPatchTest</key>
        <trueOperation Class="PatchOperationReplace">
            <xpath>Defs/ThingDef[defName="Test_MyCustomThing"]/description</xpath>
            <value>
                <description>My new description.</description>
            </value>
        </trueOperation>
    </Operation>
</Patch>
```