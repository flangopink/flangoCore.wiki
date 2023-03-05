## ×× Equipment with requirements ××

Lets you add requirements or restrictions to weapons and apparel. <br/>
For example, pawns can equip a certain weapon only while wearing any apparel from a list (similar to warcaskets). <br/>
Items with requirements will be dropped once the required apparel is no longer equipped.

🟡 TODO: Add hediff and other checks.

![preview](https://user-images.githubusercontent.com/48758448/222985272-741ba121-3634-47b8-907b-1d2473b912de.gif)

### Options:
* `<kindDefs>` - A list of `PawnKindDefs` required to equip the item.
* `<apparelDefs>` - A list of apparel required to equip the item.
* `<hediffDefs>` - A list of hediffs required to equip the item.
* `<traitDefs>` - A list of traits required to equip the item.
* `<skillRequirements>` - Skill levels required to equip the item.
* `<mustBeCapableOf>` - A list of `WorkTags` required to equip the item. (Violent, Constructing, Social, etc)
* `<geneDefs>` - A list of genes required to equip the item.
* `<gender>` - Only one gender can equip the item. `(Default: None)`
* `<anyItemInCategories>` - Any item from these categories satisfies the requirement: `None, Apparel, Hediffs, Traits, Genes, All`. `(Default: None)`
* `<anyCategory>` - Anything satisfies the requirement. `(Default: false)`

***
### Performance impact: 🟩 Negligible
## Type: ModExtension
## XML Node: ThingDef/modExtensions/li
***

### Example:
```xml
<modExtensions>
    <li Class="flangoCore.ModExt_Requirements">
        <anyItemInCategories>Apparel</anyItemInCategories>
        <apparelDefs>
            <li>XCOM_Apparel_EXOSuit</li>
            <li>fc_Apparel_WARSuit</li>
        </apparelDefs>
        <mustBeCapableOf>
            <li>Violent</li>
        </mustBeCapableOf>
        <skillRequirements>
            <Shooting>8</Shooting>
        </skillRequirements>
    </li>
</modExtensions>
```