## ×× Mote emitter optimized ××

Same as the regular MoteEmitter, but with configurable optional comp checks and update interval.

Vanilla vs flangoCore performance impact comparison:<br/>
![Bad](https://user-images.githubusercontent.com/48758448/194160170-9b6b2ba7-1c05-4f3d-93cc-ac94c81db34a.png)
![Good](https://user-images.githubusercontent.com/48758448/194160320-4837e26b-b972-4114-9258-2ee78b9efd20.png)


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