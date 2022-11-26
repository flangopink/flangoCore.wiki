## ×× Mote emitter optimized ××

Same as the regular MoteEmitter, but with configurable optional comp checks and update interval.

Vanilla vs flangoCore performance impact comparison:<br/>
![Bad](https://user-images.githubusercontent.com/48758448/194160170-9b6b2ba7-1c05-4f3d-93cc-ac94c81db34a.png)
![Good](https://user-images.githubusercontent.com/48758448/194162259-38af9add-b7a0-4f73-a491-40f87d0d512a.png)


***
## Type: Comp
## XML Node: ThingDef/comps/li
***

```xml
<li Class="flangoCore.CompProperties_MoteEmitterOptimized">
    <mote>Mote_PsychicConditionCauserEffect</mote>
    <emissionInterval>300</emissionInterval>
    <soundOnEmission>Archonexus_Throb</soundOnEmission>
    <updateInterval>60</updateInterval> <!-- Default: 60 -->
    <isSkyfaller>false</isSkyfaller> <!-- Default: false -->
    <hasCompPowerTrader>true</hasCompPowerTrader> <!-- Default: false -->
    <hasCompInitiatable>false</hasCompInitiatable> <!-- Default: false -->
    <hasCompSendSignalOnCountdown>false</hasCompSendSignalOnCountdown> <!-- Default: false -->
</li>
```