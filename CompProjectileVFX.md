## ×× Visual effects for your projectiles ××

Allows you to add some flecks (see [FleckProps](../wiki/FleckProps)) and spins to your projectiles.

![preview](https://user-images.githubusercontent.com/48758448/234639462-c35a88f4-0bf6-4852-a0e9-22aea3afdc7e.gif)

***
### Performance impact: 🟩 Negligible
***
## Type: Comp
## XML Node: ThingDef/comps/li

### Example:
```xml
<comps>
    <li Class="flangoCore.CompProperties_ProjectileVFX">
        <rotating>true</rotating>
        <rotationSpeed>10</rotationSpeed>
        <counterClockwise>true</counterClockwise>
        <flecks>
            <li>
                <fleckDef>BlastFlame</fleckDef>
                <intervalTicks>1</intervalTicks>
                <scaleRange>0.2~0.5</scaleRange>
                <offset>(0,0,0)</offset>
                <randomRotation>true</randomRotation>
            </li>
        </flecks>
    </li> 
</comps>
```