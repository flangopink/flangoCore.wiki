## ×× Distract your enemies and more! ××

Makes pawns hostile towards a thing with this comp, ignoring other targets.

![Preview](https://user-images.githubusercontent.com/48758448/208733476-31a0d06a-d480-42bc-a31d-2c24a3673cb5.gif)

<sup>&lt;Throwable deployables — [Projectile_ThingSpawner](../wiki/Projectile_ThingSpawner)&gt;</sup>
<br/>
<sup>&lt;Rotating projectiles — [CompProjectileVFX](../wiki/CompProjectileVFX)&gt;</sup>
<br/>
<sup>&lt;Single-use throwables — [Verb_LaunchProjectileOneUse](../wiki/Verb_LaunchProjectileOneUse)&gt;</sup>

***
## Type: Comp
## XML Node: ThingDef/comps/li
***

### Example:
```xml
<comps>
    <li Class="flangoCore.CompProperties_Decoy">
        <jobDurationTicks>300~400</jobDurationTicks>   <!-- How long should the distraction last (Default: 300~400) -->
        <forcedAttackCount>2~6</forcedAttackCount>     <!-- How many attacks targets perform before giving up (Default: 2~6) -->
        <disappearAfterTicks>600</disappearAfterTicks> <!-- Duration before despawning (Default: 600) -->
        <updateInterval>60</updateInterval>            <!-- How frequently it will attract new targets (Default: 60) -->
        <range>9.9</range>                             <!-- Range (Default: 9.9) -->
        <requireLOS>true</requireLOS>                  <!-- Will not attract enemies behind walls. (Default: True) -->
        <ignoredByOtherDecoys>true</ignoredByOtherDecoys> <!-- Targets will prioritize new decoys (Default: True) -->
        <destoyedByEMP>true</destoyedByEMP>            <!-- Can be destroyed with EMP damage, or any anti-mechanoid damage (Default: True) -->
        <targetFlags>Hostile, NonFaction</targetFlags> <!-- Who gets distracted by this decoy (Default: Hostile) -->
        <effecterDestroyed>Vomit</effecterDestroyed>   <!-- Create an effecter when destroyed -->
        <fleckDestroyed>                               <!-- Throw a FleckProps fleck when destroyed -->
            <fleckDef>BlastEMP</fleckDef>
            <randomRotation>true</randomRotation>
            <offset>(0.5, 0, 0.5)</offset>
        </fleckDestroyed>
    </li>
</comps>
```
### [**More about FleckProps here...**](../wiki/FleckProps)
### List of `targetFlags`:
```cs
[Flags]
public enum DecoyTargetFlags
{
    Hostile = 0, // Pirates, mechanoids, manhunters, etc
    Neutral = 1, // Neutral factions, animals
    Colony = 2,  // Player faction
    NonFaction = 4, // Animals
    NeutralNoNonFaction = 8, // Neutral factions
    All = 16 // Everyone can target
}
```