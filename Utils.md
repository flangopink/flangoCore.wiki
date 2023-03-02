## ×× Some useful methods and functions ××
### Contents
- [Explosions](#Explosions)
- [Get X In Range](#Get-X-In-Range)
- [HasComp](#HasComp)
- [Misc](#Misc)
***
# Explosions
### `ExplosionShape`
Various explosion shapes for your explosion needs.
```cs
public enum ExplosionShape
{
    Normal,
    Star,
    CrossPlus,
    CrossX,
    Ring,
    RandomAdjacent
}
```
***
### `DoExplosionOnCell(IntVec3, Map, float, ...)`
Slightly edited `GenExplosion.DoExplosion(...)`. Has default `damageDef` set to `DamageDefOf.Bomb`.
```cs
public static void DoExplosionOnCell(IntVec3 cell, Map map, float radius = 0.9f, DamageDef damageDef = null, Thing instigator = null, int damage = -1, float armorPen = -1, SoundDef soundDef = null, ThingDef weapon = null, ThingDef projectile = null, Thing intendedTarget = null, ThingDef preExpSpawnThingDef = null, float preExpSpawnChance = 0, int preExpSpawnThingCount = 0, ThingDef postExpSpawnThingDef = null, float postExpSpawnChance = 0, int postExpSpawnThingCount = 0, bool applyDamageToExpCellsNeighbors = false, float chanceToStartFire = 0, bool damageFalloff = false, float? direction = null)
```
***
### `DoExplosion(this Thing, float, ExplosionShape, ...)`
Calls `DoExplosionOnCell(...)` at thing's position with selected ExplosionShape.
```cs
public static void DoExplosion(this Thing t, float radius = 0.9f, ExplosionShape shape = 0, DamageDef damageDef = null, Thing instigator = null, int damage = -1, float armorPen = -1, SoundDef soundDef = null, ThingDef weapon = null, ThingDef projectile = null, Thing intendedTarget = null, ThingDef preExpSpawnThingDef = null, float preExpSpawnChance = 0, int preExpSpawnThingCount = 0, ThingDef postExpSpawnThingDef = null, float postExpSpawnChance = 0, int postExpSpawnThingCount = 0, bool applyDamageToExpCellsNeighbors = false, float chanceToStartFire = 0, bool damageFalloff = false, float? direction = null)
```
***
### `DoExplosion(this Projectile)`
Calls `DoExplosionOnCell(...)` at projectile's position with its `<explosionRadius>`.
```cs
public static void DoExplosion(this Projectile p)
```
***
### `DoExplosionOnCell(this Projectile, float, ExplosionShape)`
Calls `DoExplosion(...)` with projectile's stats.
```cs
public static void DoExplosionOnCell(this Projectile p, float radius = 0.9f, ExplosionShape shape = 0)
```
***
# Get X In Range
### `GetPawnsInRange(IntVec3, Map, float, bool, bool)`
Returns a list of `pawns` in range.

Borrowed from [SmArtKar's Arthena Framework](https://github.com/SmArtKar/AthenaFramework)
```cs
public static List<Pawn> GetPawnsInRange(IntVec3 cell, Map map, float maxRange, bool requireLOS = false, bool affectDowned = false)
```
***
### `GetThingsInRange(IntVec3, Map, float, bool)`
Returns a list of `things` in range.
```cs
public static List<Thing> GetThingsInRange(IntVec3 cell, Map map, float maxRange, bool requireLOS = false)
```
***
### `GetThingDefsInRange(IntVec3, Map, float, bool)`
Returns a list of `thingDefs` in range.
```cs
public static List<ThingDef> GetThingDefsInRange(IntVec3 cell, Map map, float maxRange, bool requireLOS = false)
```
***
# HasComp
### `HasComp(this List<CompProperties>, CompProperties)`
Checks if a list of `CompProperties` (e.g. `<comps>` in `ThingDef`) has a given `CompProperties` class.
```cs
public static bool HasComp(this List<CompProperties> defComps, CompProperties comp) => defComps.Contains(comp);
```
***
### `HasComp(this ThingDef, CompProperties)`
Checks if a `ThingDef` has a given `CompProperties` class.
```cs
public static bool HasComp(this ThingDef def, CompProperties comp) => def.comps.Contains(comp);
```
***
### `HasComp<T>(this List<CompProperties>)`
Checks if a list of `CompProperties` (e.g. `<comps>` in `ThingDef`) has any of the given `CompProperties` classes.
```cs
public static bool HasComp<T>(this List<CompProperties> defComps) => defComps.OfType<T>().Any();
```
***
### `HasComp<T>(this ThingDef)`
Checks if a `ThingDef` has any of the given `CompProperties` classes.
```cs
public static bool HasComp<T>(this ThingDef def) => def.comps.OfType<T>().Any();
```
****
### `HasComp<T>(this ThingDef)`
Checks if a `HediffDef` has any of the given `CompProperties` classes.
```cs
public static bool HasComp<T>(this HediffDef def) => def.comps.OfType<T>().Any();
```
***
# Misc
### `RandomByWeight<T>(this Dictionary<T, float>)`
Returns a random `T` object from a dictionary based on weights.
```cs
public static T RandomByWeight<T>(this Dictionary<T, float> dict)
```
***
### `HasThingsNearby(IntVec3, Map, float, List<ThingDef>, out List<Thing>)`
Checks if there are any of the things with given `thingDefs` present in a radius and `out` the resulting things.
```cs
public static bool HasThingsNearby(IntVec3 pos, Map map, float radius, List<ThingDef> other, out List<Thing> result)
```
***
### `DrawThingOverlayRadius(IntVec3, ThingDef, float, List<Thing>, SimpleColor, Color?)`
Draws an overlay around a `thing` and connects lines from it to other `things` in a given list.

Can be used with `HasThingsNearby(...)`.
```cs
public static void DrawThingOverlayRadius(IntVec3 pos, ThingDef def, float radius, List<Thing> other, SimpleColor lineColor = SimpleColor.Red, Color? ringColor = null)
```
***
### `InTheSameRoom(IntVec3, IntVec3, Map)` 
Checks if two cells are located in the same room.
```cs
public static bool InTheSameRoom(IntVec3 locA, IntVec3 locB, Map map) => locA.GetRoom(map) is Room room && (room == null || room == locB.GetRoom(map));
```