Used by other classes to emit customizable flecks.

```xml
<fleckDef>Test_Sparks</fleckDef>      <!-- [FleckDef] Your preferred FleckDef goes here -->
<intervalTicks>2</intervalTicks>      <!-- [int] Emit one fleck every X ticks. Default: 1 -->
<scaleRange>0.5~1.5</scaleRange>      <!-- [FloatRange] Random fleck size. Default: 1 -->
<offset>(0.25, 0, 0.25)</offset>      <!-- [Vector3] Offset from center. Default: (0, 0, 0) -->
<randomRotation>true</randomRotation> <!-- [bool] Default: false -->
<rotationRate>10</rotationRate>       <!-- [float] How fast a fleck rotates -->
<velocityAngle>90</velocityAngle>     <!-- [FloatRange] Direction of a moving fleck, clockwise. 0 = Up. Can be used as a range (e.g. 0~360) -->
<velocitySpeed>10</velocitySpeed>     <!-- [FloatRange] Speed of a moving fleck. Can be used as a range (e.g. 4~8) -->
<ageTicksOverride>60</ageTicksOverride>  <!-- [int] Default: -1 -->
<solidTimeOverride>1</solidTimeOverride> <!-- [float?] Default: null -->
<color>(200, 100, 200)</color>        <!-- [Color?] Change the color of a fleck -->
<colorMin>(0, 0, 0)</colorMin>        <!-- [Color?] Minimum values for random colors -->
<colorMax>(255, 255, 255)</colorMax>  <!-- [Color?] Maximum values for random colors -->
```

### Example usage (C#):
```csharp
public class CompProperties_ProjectileVFX : CompProperties
{
    // ...
    public List<FleckProps> flecks;
    // ...
}

public class CompProjectileVFX : ThingComp
{
    public CompProperties_ProjectileVFX Props => (CompProperties_ProjectileVFX)props;

    public override void CompTick()
    {
        if (!Props.flecks.NullOrEmpty())
        {
            foreach (FleckProps fleck in Props.flecks)
            {
                if (parent.Map != null && Find.TickManager.TicksGame % fleck.intervalTicks == 0) // Emit a fleck every X ticks
                {
                    fleck.MakeFleck(parent.Map, parent.DrawPos);
                }
            }
        }
    }
}
```
## How it works:
`MakeFleck` is an extension of `FleckProps`:
```csharp
public static class FleckPropsExt
{
    // For Vector3 values (parent.DrawPos)
    public static void MakeFleck(this FleckProps fleck, Map map, Vector3 posVector3)
    {
        map.flecks.CreateFleck(GetDataStatic(posVector3 + fleck.offset, fleck));
    }

    // For IntVec3 values (parent.Position or target.Cell)
    public static void MakeFleck(this FleckProps fleck, Map map, IntVec3 posIntVec3)
    {
        MakeFleck(fleck, map, posIntVec3.ToVector3());
    }

    // Create and modify the fleck
    public static FleckCreationData GetDataStatic(Vector3 loc, FleckProps fleck)
    {
        Color? cmin = fleck.colorMin;
        Color? cmax = fleck.colorMax;
        return new FleckCreationData
        {
            spawnPosition = loc,
            def = fleck.fleckDef,
            rotation = fleck.randomRotation ? Rand.Range(0f, 360f) : 0,
            rotationRate = fleck.rotationRate,
            scale = fleck.scaleRange.RandomInRange,
            ageTicksOverride = fleck.ageTicksOverride,
            solidTimeOverride = fleck.solidTimeOverride,
            velocityAngle = fleck.velocityAngle.RandomInRange,
            velocitySpeed = fleck.velocitySpeed.RandomInRange,
            instanceColor = (fleck.color == null && cmin != null && cmax != null) 
                            ? new Color(Rand.Range(cmin.Value.r, cmax.Value.r), 
                                        Rand.Range(cmin.Value.g, cmax.Value.g), 
                                        Rand.Range(cmin.Value.b, cmax.Value.b)) 
                            : Color.white
        };
    }
}
```