## ×× Hediffs with extra time display settings ××
Works like a regular `HediffComp_SeverityPerDay`, but with more customizability for displaying duration of hediffs.

![Preview](https://user-images.githubusercontent.com/48758448/193882295-a8508bce-a103-403c-a07e-bd0c9146d4ca.gif)

### Settings:
* `<severityPerDay>` - Vanilla `severityPerDay`.
* `<timeFormat>` - Time format for hediff duration. `Seconds`, `Minutes`, `Hours`, `RealSeconds`, etc (Default: `Hours`).
* `<updateInterval>` - How frequently should the duration text update in ticks. 6 = 0.1 sec, 60 = 1 sec, etc (Default: 200).
* `<decimalPlaces>` - Show more than just (0h) (Default: -1 = "0.0").
* `<onlyShowInInfo>` - Only show in info popup.

List of `<timeFormat>` options:
```csharp
public enum TimeFormat
{
    Seconds,
    Minutes,
    Hours,
    Days,
    Quadrums,
    Years,
    RealSeconds,
    RealMinutes,
    RealHours,
    RealDays
}
```

***
## XML Node: HediffDef/comps/li
## Type: Comp
***

### Example:
```xml
         <!-- Seconds formula: -->
         <!-- Severity / |SeverityPerDay| * 1000 -->
         <!-- So 0.3 / 10 * 1000 = 30 sec -->
<HediffDef>
    <defName>Test_Hediff_Time_Sec</defName>
    <label>test hediff 1</label>
    <description>...</description>
    <hediffClass>HediffWithComps</hediffClass>
    <defaultLabelColor>(1, 0, 0)</defaultLabelColor>
    <initialSeverity>0.3</initialSeverity>
    <tendable>true</tendable>
    <comps>
        <li Class="flangoCore.HediffCompProperties_SeverityPerDayExtra">
            <severityPerDay>-10</severityPerDay> 
            <timeFormat>RealSeconds</timeFormat>
	    <updateInterval>60</updateInterval> <!-- Update every second -->
	    <decimalPlaces>0</decimalPlaces> <!-- Will appear as 1s -->
        </li>
    </comps>
</HediffDef>
  
<HediffDef>
    <defName>Test_Hediff_Time_SecDec</defName>
    <label>test hediff 2</label>
    <description>...</description>
    <hediffClass>HediffWithComps</hediffClass>
    <defaultLabelColor>(1, 0.5, 0)</defaultLabelColor>
    <initialSeverity>0.3</initialSeverity>
    <tendable>true</tendable>
    <comps>
        <li Class="flangoCore.HediffCompProperties_SeverityPerDayExtra">
            <severityPerDay>-10</severityPerDay>
            <timeFormat>RealSeconds</timeFormat>
	    <updateInterval>6</updateInterval> <!-- Update every 0.1 seconds -->
	    <decimalPlaces>1</decimalPlaces> <!-- Will appear as 1.0s -->
        </li>
    </comps>
</HediffDef>
  
<HediffDef>
    <defName>Test_Hediff_Time_y</defName>
    <label>test hediff 6</label>
    <description>...</description>
    <hediffClass>HediffWithComps</hediffClass>
    <defaultLabelColor>(0.4, 0, 0.7)</defaultLabelColor>
    <initialSeverity>0.3</initialSeverity>
    <tendable>true</tendable>
    <comps>
        <li Class="flangoCore.HediffCompProperties_SeverityPerDayExtra">
            <severityPerDay>-0.1</severityPerDay>
            <timeFormat>Years</timeFormat>
	    <updateInterval>60000</updateInterval> <!-- Update once a day -->
	    <decimalPlaces>2</decimalPlaces> <!-- Will appear as 1.00y -->
	    <onlyShowInInfo>true</onlyShowInInfo> <!-- Only shows in a popup when hovering over the hediff -->
        </li>
    </comps>
</HediffDef>
  
```