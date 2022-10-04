## ×× Verb Cooldown Factor ××

A multiplier that changes the duration of weapon cooldown (pause after a shot/hit).

```diff
- Very laggy until fixed. Patch disabled in the settings by default.
```

***
## Type: Stat
***

```xml
<Defs>
  <StatDef>
    <defName>VerbCooldownFactor</defName>
    <label>weapon cooldown factor</label>
    <description>How long it takes to recover after shooting.</description>
    <category>PawnCombat</category>
    <displayPriorityInCategory>4048</displayPriorityInCategory>
    <defaultBaseValue>1</defaultBaseValue>
    <minValue>0.01</minValue>
    <toStringStyle>PercentZero</toStringStyle>
    <showOnAnimals>false</showOnAnimals>
  </StatDef>
</Defs>
```