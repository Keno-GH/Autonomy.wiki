# InfoGiver: MapCondition

The **MapCondition** source type analyzes map-wide conditions like threats, environmental hazards, and strategic situations to help prioritize defensive and emergency responses.

## Example Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>ThreatLevelAssessment</defName>
    <label>Current threat level</label>
    <description>Assesses current threat level based on raids, hostile pawns, and map conditions</description>
    
    <sourceType>mapCondition</sourceType>
    <calculation>max</calculation>
    
    <conditions>
        <li>
            <type>hostilePawnsNearby</type>
            <range>50</range>
            <weight>3.0</weight>
        </li>
        <li>
            <type>raidInProgress</type>
            <weight>5.0</weight>
        </li>
    </conditions>
</Autonomy.InfoGiverDef>
```

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What this InfoGiver monitors and analyzes</description>
```

## InfoGiver Data
Specify the sourceType as `mapCondition` and choose appropriate calculation method.
```xml
<sourceType>mapCondition</sourceType>
<calculation>max</calculation>  <!-- max, sum, avg work well -->
```

## Condition Types

### Threat Conditions
Monitor various threat situations:
```xml
<conditions>
    <li>
        <type>hostilePawnsNearby</type>
        <range>30</range>              <!-- Detection range in tiles -->
        <weight>2.0</weight>           <!-- Threat severity multiplier -->
    </li>
    <li>
        <type>raidInProgress</type>
        <weight>5.0</weight>           <!-- Maximum threat level -->
    </li>
    <li>
        <type>mechanoidPresence</type>
        <weight>4.0</weight>           <!-- Mechanoid threat level -->
    </li>
</conditions>
```

### Environmental Conditions
```xml
<conditions>
    <li>
        <type>toxicFallout</type>
        <weight>2.0</weight>           <!-- Environmental hazard -->
    </li>
    <li>
        <type>volcanicWinter</type>
        <weight>1.5</weight>           <!-- Cold weather emergency -->
    </li>
    <li>
        <type>solarFlare</type>
        <weight>1.0</weight>           <!-- Power outage condition -->
    </li>
</conditions>
```

### Strategic Conditions
```xml
<conditions>
    <li>
        <type>siegeInProgress</type>
        <weight>3.0</weight>           <!-- Siege warfare -->
    </li>
    <li>
        <type>psychicDrone</type>
        <weight>2.0</weight>           <!-- Mental health threat -->
    </li>
    <li>
        <type>fireNearby</type>
        <range>25</range>              <!-- Fire emergency -->
        <weight>2.5</weight>
    </li>
</conditions>
```

## Common Condition Types

| Condition Type | Description | Typical Weight |
|----------------|-------------|----------------|
| `raidInProgress` | Active raid in progress | 5.0 (Critical) |
| `siegeInProgress` | Siege weapons targeting base | 3.0 (High) |
| `mechanoidPresence` | Mechanoids on map | 4.0 (High) |
| `hostilePawnsNearby` | Enemies in range | 2.0-3.0 (Variable) |
| `toxicFallout` | Environmental poison | 2.0 (Moderate) |
| `solarFlare` | Power disruption | 1.0 (Low) |
| `fireNearby` | Fire emergency | 2.5 (Moderate-High) |

## Calculation Methods

| Method | Best For | Example Use |
|--------|----------|-------------|
| `max` | Highest threat priority | Emergency response |
| `sum` | Total threat accumulation | Overall danger level |
| `avg` | Average threat baseline | General alertness |

## Range and Weighting
Control detection ranges and threat priorities:
```xml
<conditions>
    <li>
        <type>hostilePawnsNearby</type>
        <range>50</range>              <!-- 50-tile detection radius -->
        <weight>3.0</weight>           <!-- High priority multiplier -->
        <minCount>2</minCount>         <!-- Minimum enemies to trigger -->
    </li>
</conditions>
```

## Complete Examples

### Example 1: Comprehensive Threat Monitor
```xml
<Autonomy.InfoGiverDef>
    <defName>ComprehensiveThreatLevel</defName>
    <label>Total threat assessment</label>
    <description>Monitors all major threat types for emergency prioritization</description>
    
    <sourceType>mapCondition</sourceType>
    <calculation>max</calculation>
    
    <conditions>
        <li>
            <type>raidInProgress</type>
            <weight>5.0</weight>
        </li>
        <li>
            <type>siegeInProgress</type>
            <weight>4.0</weight>
        </li>
        <li>
            <type>mechanoidPresence</type>
            <weight>4.5</weight>
        </li>
        <li>
            <type>hostilePawnsNearby</type>
            <range>40</range>
            <weight>3.0</weight>
            <minCount>1</minCount>
        </li>
        <li>
            <type>fireNearby</type>
            <range>30</range>
            <weight>2.5</weight>
        </li>
    </conditions>
    
    <!-- Return as threat level 0-100% -->
    <targetAmountSource>
        <flatValue>5</flatValue>  <!-- Max weight = 100% -->
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 2: Environmental Hazard Monitor
```xml
<Autonomy.InfoGiverDef>
    <defName>EnvironmentalHazards</defName>
    <label>Environmental danger level</label>
    <description>Monitors weather and environmental threats requiring shelter</description>
    
    <sourceType>mapCondition</sourceType>
    <calculation>sum</calculation>
    
    <conditions>
        <li>
            <type>toxicFallout</type>
            <weight>3.0</weight>
        </li>
        <li>
            <type>volcanicWinter</type>
            <weight>2.0</weight>
        </li>
        <li>
            <type>nuclearWinter</type>
            <weight>2.5</weight>
        </li>
        <li>
            <type>extremeTemperature</type>
            <weight>1.5</weight>
        </li>
    </conditions>
</Autonomy.InfoGiverDef>
```

### Example 3: Combat Readiness Assessment
```xml
<Autonomy.InfoGiverDef>
    <defName>CombatReadinessNeeded</defName>
    <label>Combat readiness requirement</label>
    <description>Determines urgency of military preparations</description>
    
    <sourceType>mapCondition</sourceType>
    <calculation>max</calculation>
    
    <conditions>
        <li>
            <type>hostilePawnsNearby</type>
            <range>60</range>
            <weight>2.0</weight>
            <minCount>1</minCount>
        </li>
        <li>
            <type>raidInProgress</type>
            <weight>5.0</weight>
        </li>
        <li>
            <type>mechanoidPresence</type>
            <weight>4.0</weight>
        </li>
        <li>
            <type>psychicDrone</type>
            <weight>1.0</weight>  <!-- Affects combat effectiveness -->
        </li>
    </conditions>
    
    <!-- Scale based on combat capability -->
    <targetAmountSource>
        <infoDefName>CombatCapableColonists</infoDefName>
        <multiplier>1</multiplier>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 4: Emergency Response Coordinator
```xml
<Autonomy.InfoGiverDef>
    <defName>EmergencyResponseLevel</defName>
    <label>Emergency response needed</label>
    <description>Coordinates emergency response based on immediate threats</description>
    
    <sourceType>mapCondition</sourceType>
    <calculation>sum</calculation>
    
    <conditions>
        <li>
            <type>fireNearby</type>
            <range>25</range>
            <weight>3.0</weight>
        </li>
        <li>
            <type>hostilePawnsNearby</type>
            <range>30</range>
            <weight>2.0</weight>
        </li>
        <li>
            <type>raidInProgress</type>
            <weight>4.0</weight>
        </li>
        <li>
            <type>medicalEmergency</type>
            <weight>2.5</weight>
        </li>
    </conditions>
    
    <!-- Threshold-based activation -->
    <minThreshold>2.0</minThreshold>  <!-- Only trigger on significant threats -->
</Autonomy.InfoGiverDef>
```

## Tips

- **Use `max` calculation** for emergency response priorities
- **Set appropriate ranges** for proximity-based threats
- **Weight threats by severity** - raids should outweigh minor hazards
- **Combine multiple threat types** for comprehensive awareness
- **Use thresholds** to avoid overreacting to minor threats
- **Consider environmental vs combat threats** separately
- **Scale responses** based on colony defensive capabilities
- **Monitor fire threats** closely as they spread rapidly

---

**Next:** [Weather InfoGivers](InfoGiver-Weather) | **Back to:** [InfoGivers Overview](InfoGivers)