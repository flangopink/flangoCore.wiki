Used by other classes to emit customizable flecks.

```xml
<fleckDef>Test_Sparks</fleckDef>
<intervalTicks>2</intervalTicks> <!-- Emit one fleck every X ticks. Default: 1 -->
<scaleRange>0.5~1.5</scaleRange> <!-- Random fleck size. Default: 1~1 -->
<offset>(0.25, 0, 0.25)</offset> <!-- Offset from center. Default - (0, 0, 0) -->
<randomRotation>true</randomRotation> <!-- Default - false -->
```

### Example usage (C#):
```csharp
// class CompProjectileVFX
public override void CompTick()
{
    base.CompTick();

    if (!Props.flecks.NullOrEmpty())
    {
        foreach (FleckProps fleck in Props.flecks)
        {
            if (parent.Map != null && Find.TickManager.TicksGame % fleck.intervalTicks == 0) // Emit a fleck every X ticks
            {
                fleck.MakeFleck(parent.Map, parent.pawn.DrawPos);
            }
        }
    }
}
```
`MakeFleck` is an extension of `FleckProps`:
```csharp
public static class FleckPropsExt
{
    public static void MakeFleck(this FleckProps fleck, Map map, Vector3 drawPos)
    {
        FleckCreationData dataStatic = FleckMaker.GetDataStatic(drawPos + fleck.offset, map, fleck.fleckDef, fleck.scaleRange.RandomInRange);
        if (fleck.randomRotation) dataStatic.rotation = Rand.Range(0f, 360f);
        map.flecks.CreateFleck(dataStatic);
    }
}
```