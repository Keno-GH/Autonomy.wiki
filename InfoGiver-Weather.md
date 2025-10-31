# InfoGiver: Weather

The **Weather** source type analyzes current weather conditions and their impact on colonist activities, helping optimize work schedules based on environmental factors.

## Example Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>WeatherMovementImpact</defName>
    <label>Weather movement impact</label>
    <description>Assesses current weather impact on movement speed for outdoor work planning</description>
    
    <sourceType>weather</sourceType>
    <calculation>weighted</calculation>
    
    <weatherProperty>moveSpeedMultiplier</weatherProperty>
    <invertValue>true</invertValue> <!-- Lower move speed = higher impact -->
</Autonomy.InfoGiverDef>
```

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What weather impact this InfoGiver analyzes</description>
```

## InfoGiver Data
Specify the sourceType as `weather` and typically use `weighted` calculation for weather properties.
```xml
<sourceType>weather</sourceType>
<calculation>weighted</calculation>  <!-- weighted is most appropriate for weather -->
```

## Weather Properties

### Movement and Work Impact
Analyze how weather affects outdoor activities:
```xml
<weatherProperty>moveSpeedMultiplier</weatherProperty>    <!-- Movement speed impact -->
<weatherProperty>workSpeedMultiplier</weatherProperty>    <!-- Work efficiency impact -->
<weatherProperty>plantGrowthMultiplier</weatherProperty>  <!-- Growing impact -->
```

### Combat and Accuracy
Monitor weather effects on combat effectiveness:
```xml
<weatherProperty>accuracyMultiplier</weatherProperty>     <!-- Shooting accuracy -->
<weatherProperty>visibilityMultiplier</weatherProperty>   <!-- Vision range -->
```

### Comfort and Mood
Track weather impact on colonist wellbeing:
```xml
<weatherProperty>temperatureOffset</weatherProperty>      <!-- Temperature change -->
<weatherProperty>comfortOffset</weatherProperty>          <!-- Comfort impact -->
```

## Common Weather Properties

| Property | Range | Good Values | Bad Values |
|----------|-------|-------------|------------|
| `moveSpeedMultiplier` | 0.5-1.0 | 1.0 (Clear) | 0.5 (Heavy rain) |
| `workSpeedMultiplier` | 0.7-1.0 | 1.0 (Clear) | 0.7 (Storm) |
| `accuracyMultiplier` | 0.6-1.0 | 1.0 (Clear) | 0.6 (Fog/Rain) |
| `plantGrowthMultiplier` | 0.5-1.5 | 1.2 (Light rain) | 0.5 (Drought) |
| `temperatureOffset` | -20 to +10 | 0 (Moderate) | ±15 (Extreme) |

## Value Interpretation

### Inverting Values
Convert negative impacts to positive priority values:
```xml
<invertValue>true</invertValue>  <!-- Low efficiency = high indoor work priority -->
```

### Threshold-Based Analysis
Only respond to significant weather impacts:
```xml
<minThreshold>0.8</minThreshold>  <!-- Only care when efficiency drops below 80% -->
<maxThreshold>1.0</maxThreshold>
```

## Complete Examples

### Example 1: Outdoor Work Weather Assessment
```xml
<Autonomy.InfoGiverDef>
    <defName>OutdoorWorkConditions</defName>
    <label>Outdoor work difficulty</label>
    <description>Higher values indicate poor conditions for outdoor work</description>
    
    <sourceType>weather</sourceType>
    <calculation>weighted</calculation>
    
    <weatherProperty>moveSpeedMultiplier</weatherProperty>
    
    <!-- Invert: poor conditions = high value -->
    <invertValue>true</invertValue>
    
    <!-- Only trigger when conditions are notably poor -->
    <minThreshold>0.8</minThreshold>  <!-- Weather reduces efficiency to 80% or less -->
    
    <!-- Return as percentage of impact -->
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 2: Combat Weather Readiness
```xml
<Autonomy.InfoGiverDef>
    <defName>CombatWeatherHandicap</defName>
    <label>Combat weather handicap</label>
    <description>Assesses weather disadvantages for combat situations</description>
    
    <sourceType>weather</sourceType>
    <calculation>weighted</calculation>
    
    <weatherProperty>accuracyMultiplier</weatherProperty>
    
    <!-- Poor accuracy = high handicap value -->
    <invertValue>true</invertValue>
    
    <!-- Only matter when accuracy significantly impacted -->
    <maxThreshold>0.9</maxThreshold>
    
    <!-- Scale with threat level -->
    <targetAmountSource>
        <infoDefName>ThreatLevelAssessment</infoDefName>
        <multiplier>1</multiplier>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 3: Growing Season Optimizer
```xml
<Autonomy.InfoGiverDef>
    <defName>PlantGrowthConditions</defName>
    <label>Plant growth conditions</label>
    <description>Monitors optimal conditions for planting and harvesting</description>
    
    <sourceType>weather</sourceType>
    <calculation>weighted</calculation>
    
    <weatherProperty>plantGrowthMultiplier</weatherProperty>
    
    <!-- Good growing conditions = high value -->
    <invertValue>false</invertValue>
    
    <!-- Only care about notably good conditions -->
    <minThreshold>1.1</minThreshold>  <!-- 110% growth or better -->
    
    <!-- Scale with growing season timing -->
    <targetAmountSource>
        <infoDefName>GrowingSeasonRemaining</infoDefName>
        <multiplier>1</multiplier>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 4: Temperature Emergency Detector
```xml
<Autonomy.InfoGiverDef>
    <defName>TemperatureEmergency</defName>
    <label>Temperature emergency level</label>
    <description>Detects extreme temperature conditions requiring immediate response</description>
    
    <sourceType>weather</sourceType>
    <calculation>weighted</calculation>
    
    <weatherProperty>temperatureOffset</weatherProperty>
    
    <!-- Extreme temperatures trigger emergency response -->
    <conditions>
        <li>
            <type>extremeCold</type>
            <threshold>-15</threshold>  <!-- Below -15°C offset -->
            <weight>3.0</weight>
        </li>
        <li>
            <type>extremeHeat</type>
            <threshold>10</threshold>   <!-- Above +10°C offset -->
            <weight>2.5</weight>
        </li>
    </conditions>
    
    <!-- Return emergency level -->
    <targetAmountSource>
        <flatValue>3</flatValue>  <!-- Max emergency level -->
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 5: Indoor Work Priority Booster
```xml
<Autonomy.InfoGiverDef>
    <defName>IndoorWorkBoost</defName>
    <label>Indoor work priority boost</label>
    <description>Increases indoor work priority during bad weather</description>
    
    <sourceType>weather</sourceType>
    <calculation>weighted</calculation>
    
    <weatherProperty>workSpeedMultiplier</weatherProperty>
    
    <!-- Poor outdoor conditions = boost indoor work -->
    <invertValue>true</invertValue>
    
    <!-- Threshold for "bad enough" weather -->
    <maxThreshold>0.85</maxThreshold>  <!-- Outdoor efficiency 85% or worse -->
    
    <!-- Moderate boost for indoor activities -->
    <targetAmountSource>
        <flatValue>1</flatValue>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use `weighted` calculation** for most weather analyses
- **Invert values appropriately** - poor conditions often mean high priority for alternatives
- **Set meaningful thresholds** to avoid constant minor adjustments
- **Combine with other InfoGivers** for context-aware decisions
- **Consider seasonal patterns** when designing weather responses
- **Account for both positive and negative weather impacts**
- **Scale weather responses** based on urgency of other colony needs
- **Monitor temperature extremes** as they can be life-threatening

---

**Next:** [Back to InfoGivers Overview](InfoGivers) | **Up:** [Main Documentation](Home)