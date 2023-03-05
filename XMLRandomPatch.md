## ×× Random XML patches ××

Applies a random patch from the list on every game boot.

* `<operations>` - Your list of `PatchOperation`.
* `<enabled>` - Random patching enabled. `true` by default.

***
### Performance impact: 🟩 None
## Type: PatchOperation
## XML Node: Patch/Operation
***

### Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Patch>
    <Operation Class="flangoCore.XMLRandomPatch">
        <operations>
            <li Class="PatchOperationReplace">
                <xpath>Defs/ThingDef[defName="Test_MyCustomThing"]/description</xpath>
                <value>
                    <description>TEST-111</description>
                </value>
            </li>
            <li Class="PatchOperationReplace">
                <xpath>Defs/ThingDef[defName="Test_MyCustomThing"]/description</xpath>
                <value>
                    <description>TEST-222</description>
                </value>
            </li>
            <li Class="PatchOperationReplace">
                <xpath>Defs/ThingDef[defName="Test_MyCustomThing"]/description</xpath>
                <value>
                    <description>TEST-333</description>
                </value>
            </li>
        </operations>
    </Operation>
</Patch>
```