## ×× Some useful methods and functions ××
***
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
### `InTheSameRoom(IntVec3, IntVec3, Map)` 
Checks if two cells are located in the same room.
```cs
public static bool InTheSameRoom(IntVec3 locA, IntVec3 locB, Map map) => locA.GetRoom(map) is Room room && (room == null || room == locB.GetRoom(map));
```
***
### `DoExplosionOnCell(IntVec3 cell, Map map, float radius = 0.9f, ...)`
Slightly edited `GenExplosion.DoExplosion(...)`. Has default `damageDef` set to `DamageDefOf.Bomb`.
```cs
public static void DoExplosionOnCell(IntVec3 cell, Map map, float radius = 0.9f, DamageDef damageDef = null, Thing instigator = null, int damage = -1, float armorPen = -1, SoundDef soundDef = null, ThingDef weapon = null, ThingDef projectile = null, Thing intendedTarget = null, ThingDef preExpSpawnThingDef = null, float preExpSpawnChance = 0, int preExpSpawnThingCount = 0, ThingDef postExpSpawnThingDef = null, float postExpSpawnChance = 0, int postExpSpawnThingCount = 0, bool applyDamageToExpCellsNeighbors = false, float chanceToStartFire = 0, bool damageFalloff = false, float? direction = null)
```
***
### `DoExplosion(this Thing t, float radius = 0.9f, ExplosionShape shape = 0, ...)`
Call `DoExplosionOnCell(...)` at thing's position with selected ExplosionShape.
```cs
public static void DoExplosion(this Thing t, float radius = 0.9f, ExplosionShape shape = 0, DamageDef damageDef = null, Thing instigator = null, int damage = -1, float armorPen = -1, SoundDef soundDef = null, ThingDef weapon = null, ThingDef projectile = null, Thing intendedTarget = null, ThingDef preExpSpawnThingDef = null, float preExpSpawnChance = 0, int preExpSpawnThingCount = 0, ThingDef postExpSpawnThingDef = null, float postExpSpawnChance = 0, int postExpSpawnThingCount = 0, bool applyDamageToExpCellsNeighbors = false, float chanceToStartFire = 0, bool damageFalloff = false, float? direction = null)
```
***
### `DoExplosion(this Projectile p)`
Call `DoExplosionOnCell(...)` at projectile's position with its `<explosionRadius>`.
```cs
public static void DoExplosion(this Projectile p)
```