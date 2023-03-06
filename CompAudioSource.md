## ×× Things with sounds ××

Allows you to turn anything into an audio player.

Audio can be played by either an UI button or at random.

https://user-images.githubusercontent.com/48758448/223166980-62302090-3b1a-407a-a361-fe6a842b6560.mp4

***
### Performance impact: 🟩 Negligible
## Type: Comp
## XML Node: ThingDef/comps/li
***

### Example:
```xml
<comps>
    <li Class="flangoCore.CompProperties_AudioSource">
        <soundDefs>
            <li>BuildingDestroyed_Wood_Big</li>
            <li>BuildingDestroyed_Metal_Big</li>
            <li>BuildingDestroyed_Stone_Big</li>
            <li>SomeMusic</li>
        </soundDefs>
        <commandPlayIcon>UI/PlayIcon</commandPlayIcon>
        <commandSwitchIcon>UI/ResetIcon</commandSwitchIcon>
        <commandStopIcon>UI/StopIcon</commandStopIcon>
        <!-- Defaults: -->
    <!--
        <hideGizmos>false</hideGizmos>
        <random>false</random>
        <canPlay>true</canPlay>
        <canStop>true</canStop>
        <canSwitch>true</canSwitch>
        <randomIntervalTicks>200~800</randomIntervalTicks>
        <commandPlayLabel>Play</commandPlayLabel>
        <commandPlayDesc>Play selected sound.</commandPlayDesc>
        <commandStopLabel>Stop</commandStopLabel>
        <commandStopDesc>Stop sound.</commandStopDesc>
        <commandSwitchLabel>Switch audio...</commandSwitchLabel>
        <commandSwitchDesc>Switch current audio.</commandSwitchDesc>
    -->
    </li>
</comps>
```
