## ×× Mote emitter optimized ××

Same as the regular MoteEmitter, but with configurable optional comp checks and update interval.

Vanilla vs flangoCore performance impact comparison:<br/>
![Bad](https://user-images.githubusercontent.com/48758448/194160170-9b6b2ba7-1c05-4f3d-93cc-ac94c81db34a.png)
![Good](https://user-images.githubusercontent.com/48758448/194161691-91abf432-9d68-4ad9-aeaf-39211bbae38b.png)


***
## Type: Comp
## XML Node: ThingDef/comps/li
***

```xml
<li Class="flangoCore.CompProperties_MoteEmitterOptimized">
    <mote>Mote_PsychicConditionCauserEffect</mote>
    <emissionInterval>300</emissionInterval>
    <soundOnEmission>Archonexus_Throb</soundOnEmission>
    <!-- Optional. Default: false -->
    <updateInterval>60</updateInterval> <!-- Default: 60 -->
    <isSkyfaller>false</isSkyfaller>
    <hasCompPowerTrader>true</hasCompPowerTrader>
    <hasCompInitiatable>false</hasCompInitiatable>
    <hasCompSendSignalOnCountdown>false</hasCompSendSignalOnCountdown>
</li>
```