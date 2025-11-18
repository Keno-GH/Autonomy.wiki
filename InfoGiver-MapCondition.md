# InfoGiver: MapCondition

The **MapCondition** source type provides access to map-wide data including weather conditions, environmental properties, and active game conditions. This unified system replaces the deprecated Weather sourceType.

## Example Usage

```xml
<!-- Direct property access -->
<Autonomy.InfoGiverDef>
    <defName>MapTemperature</defName>
    <label>Current map temperature</label>
    <description>Tracks the current outdoor temperature</description>
    
    <sourceType>mapCondition</sourceType>
    <targetValue>OutdoorTemp</targetValue>
</Autonomy.InfoGiverDef>

<!-- Check for specific game conditions -->
<Autonomy.InfoGiverDef>
    <defName>ToxicFallout</defName>
    <label>Toxic fallout active</label>
    <description>Returns 1 if toxic fallout is currently active</description>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditions>
        <li>ToxicFallout</li>
    </targetGameConditions>
</Autonomy.InfoGiverDef>

<!-- Check for conditions with specific properties -->
<Autonomy.InfoGiverDef>
    <defName>PennedAnimalsSeekShelter</defName>
    <label>Shelter-seeking conditions</label>
    <description>Counts active conditions that make penned animals seek shelter</description>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditionsWithProperties>
        <li>pennedAnimalsSeekShelter</li>
    </targetGameConditionsWithProperties>
</Autonomy.InfoGiverDef>
```

## Configuration Options

### 1. Direct Property Access (`targetValue`)

Access map, weather, and temperature properties directly by name.

```xml
<targetValue>PropertyName</targetValue>
```

**Available Properties:**

| Property | Source | Returns | Description |
|----------|--------|---------|-------------|
| `OutdoorTemp` | map.mapTemperature | float | Current outdoor temperature in Celsius |
| `SeasonalTemp` | map.mapTemperature | float | Seasonal baseline temperature |
| `CurMoveSpeedMultiplier` | map.weatherManager | float | Current movement speed multiplier (0.0-1.0+) |
| `CurWeatherAccuracyMultiplier` | map.weatherManager | float | Current accuracy multiplier (0.0-1.0+) |
| `RainRate` | map.weatherManager | float | Current rain intensity (0.0-1.0) |
| `SnowRate` | map.weatherManager | float | Current snow intensity (0.0-1.0) |

**Example:**
```xml
<Autonomy.InfoGiverDef>
    <defName>WeatherMoveSpeedMultiplier</defName>
    <label>Movement speed multiplier</label>
    <description>Current weather impact on movement speed</description>
    
    <sourceType>mapCondition</sourceType>
    <targetValue>CurMoveSpeedMultiplier</targetValue>
</Autonomy.InfoGiverDef>
```

### 2. Game Condition Check (`targetGameConditions`)

Check if specific game conditions are currently active. Returns a count of how many matching conditions are active (OR logic - any matching).

```xml
<targetGameConditions>
    <li>GameConditionDefName1</li>
    <li>GameConditionDefName2</li>
</targetGameConditions>
```

**Common Game Conditions:**
- `ToxicFallout`
- `VolcanicWinter`
- `Eclipse`
- `SolarFlare`
- `Flashstorm`
- `Aurora`
- `PsychicDrone`

**Example:**
```xml
<Autonomy.InfoGiverDef>
    <defName>DangerousWeatherActive</defName>
    <label>Dangerous weather conditions</label>
    <description>Counts active dangerous weather events</description>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditions>
        <li>ToxicFallout</li>
        <li>Flashstorm</li>
    </targetGameConditions>
</Autonomy.InfoGiverDef>
```

### 3. Condition Property Check (`targetGameConditionsWithProperties`)

Check for game conditions that have specific boolean properties. Returns count of active conditions that have ALL specified properties (OR on conditions, AND on properties).

```xml
<targetGameConditionsWithProperties>
    <li>propertyName1</li>
    <li>propertyName2</li>
</targetGameConditionsWithProperties>
```

**Common Properties:**
- `pennedAnimalsSeekShelter` - Animals should seek shelter
- `canDoFrostingSnowman` - Can build snowmen
- `preventRain` - Prevents rainfall
- `temperatureOffset` - Has temperature modifier

**Example:**
```xml
<Autonomy.InfoGiverDef>
    <defName>ShelterSeeking</defName>
    <label>Shelter-seeking conditions</label>
    <description>Conditions requiring colonists and animals to seek shelter</description>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditionsWithProperties>
        <li>pennedAnimalsSeekShelter</li>
    </targetGameConditionsWithProperties>
</Autonomy.InfoGiverDef>
```

## Complete Examples

### Example 1: Temperature-Based Priority
```xml
<Autonomy.InfoGiverDef>
    <defName>MapTemperature</defName>
    <label>Current map temperature</label>
    <description>Tracks outdoor temperature for climate-sensitive priorities</description>
    
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>false</isIndividualizable>
    <isUrgent>false</isUrgent>
    
    <sourceType>mapCondition</sourceType>
    <targetValue>OutdoorTemp</targetValue>
</Autonomy.InfoGiverDef>
```

### Example 2: Weather Impact Monitor
```xml
<Autonomy.InfoGiverDef>
    <defName>WeatherAccuracyMultiplier</defName>
    <label>Combat accuracy modifier</label>
    <description>Tracks weather impact on shooting accuracy</description>
    
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>false</isIndividualizable>
    <isUrgent>false</isUrgent>
    
    <sourceType>mapCondition</sourceType>
    <targetValue>CurWeatherAccuracyMultiplier</targetValue>
</Autonomy.InfoGiverDef>
```

### Example 3: Toxic Fallout Detection
```xml
<Autonomy.InfoGiverDef>
    <defName>ToxicFallout</defName>
    <label>Toxic fallout status</label>
    <description>Returns 1 when toxic fallout is active, 0 otherwise</description>
    
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>false</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditions>
        <li>ToxicFallout</li>
    </targetGameConditions>
</Autonomy.InfoGiverDef>
```

### Example 4: Multi-Condition Check
```xml
<Autonomy.InfoGiverDef>
    <defName>HazardousConditions</defName>
    <label>Hazardous conditions count</label>
    <description>Counts multiple dangerous environmental conditions</description>
    
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>false</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditions>
        <li>ToxicFallout</li>
        <li>VolcanicWinter</li>
        <li>Eclipse</li>
    </targetGameConditions>
</Autonomy.InfoGiverDef>
```

### Example 5: Shelter-Seeking Conditions
```xml
<Autonomy.InfoGiverDef>
    <defName>PennedAnimalsSeekShelter</defName>
    <label>Shelter-seeking weather</label>
    <description>Detects conditions where animals should be indoors</description>
    
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>false</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <sourceType>mapCondition</sourceType>
    <targetGameConditionsWithProperties>
        <li>pennedAnimalsSeekShelter</li>
    </targetGameConditionsWithProperties>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use `targetValue`** for continuous numeric data (temperature, multipliers, rates)
- **Use `targetGameConditions`** when checking for specific named conditions
- **Use `targetGameConditionsWithProperties`** for flexible detection of condition characteristics
- **Mark as `isUrgent`** for conditions that require immediate response (toxic fallout, flashstorms)
- **Return values:**
  - `targetValue`: Returns the actual property value
  - `targetGameConditions`: Returns count of active matching conditions (0, 1, 2, etc.)
  - `targetGameConditionsWithProperties`: Returns count of matching conditions

## Migration from Weather SourceType

The old `weather` sourceType is deprecated. Migrate to `mapCondition` with `targetValue`:

**Old (Deprecated):**
```xml
<sourceType>weather</sourceType>
<weatherProperty>moveSpeedMultiplier</weatherProperty>
```

**New:**
```xml
<sourceType>mapCondition</sourceType>
<targetValue>CurMoveSpeedMultiplier</targetValue>
```

---

**Next:** [Gene InfoGivers](InfoGiver-Gene) | **Back to:** [InfoGivers Overview](InfoGivers)