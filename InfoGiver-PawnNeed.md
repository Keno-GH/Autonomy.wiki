# InfoGiver: PawnNeed

The **PawnNeed** source type analyzes pawn needs like hunger, joy, mood, comfort, and rest to help prioritize work based on colony wellbeing.

## Example Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>ColonyMoodAverage</defName>
    <label>Colony mood average</label>
    <description>Calculates the average mood of all colonists</description>
    
    <sourceType>pawnNeed</sourceType>
    <calculation>avg</calculation>
    
    <targetNeed>Mood</targetNeed>
    
    <filters>
        <include>
            <li>player</li>
        </include>
    </filters>
</Autonomy.InfoGiverDef>
```

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What this InfoGiver analyzes and how</description>
```

## InfoGiver Data
Specify the sourceType as `pawnNeed` and choose appropriate calculation method.
```xml
<sourceType>pawnNeed</sourceType>
<calculation>avg</calculation>  <!-- avg, min, max, sum work well -->
```

## Target Needs

### Core Needs
Specify which need to analyze:
```xml
<targetNeed>Mood</targetNeed>       <!-- Overall mood -->
<targetNeed>Food</targetNeed>       <!-- Hunger level -->
<targetNeed>Rest</targetNeed>       <!-- Sleep/energy -->
<targetNeed>Joy</targetNeed>        <!-- Recreation/entertainment -->
<targetNeed>Comfort</targetNeed>    <!-- Comfort from furniture -->
```

### Other Available Needs
```xml
<targetNeed>Beauty</targetNeed>     <!-- Environmental beauty -->
<targetNeed>Space</targetNeed>      <!-- Room space satisfaction -->
<targetNeed>Outdoors</targetNeed>   <!-- Outdoor time need -->
<targetNeed>Indoors</targetNeed>    <!-- Indoor time need (for tribals) -->
```

## Common Need Values

| Need | Range | Low (Bad) | High (Good) |
|------|-------|-----------|-------------|
| `Mood` | 0.0-1.0 | 0.0-0.3 (Breaking) | 0.7-1.0 (Happy) |
| `Food` | 0.0-1.0 | 0.0-0.3 (Starving) | 0.8-1.0 (Fed) |
| `Rest` | 0.0-1.0 | 0.0-0.2 (Exhausted) | 0.8-1.0 (Rested) |
| `Joy` | 0.0-1.0 | 0.0-0.3 (Miserable) | 0.7-1.0 (Joyful) |
| `Comfort` | 0.0-1.0 | 0.0-0.4 (Uncomfortable) | 0.6-1.0 (Comfortable) |

## Filtering Pawns
Apply filters to target specific populations:
```xml
<filters>
    <include>
        <li>player</li>        <!-- Your colonists only -->
        <li>prisoner</li>      <!-- Prisoners only -->
    </include>
    <exclude>
        <li>dead</li>          <!-- Exclude dead pawns -->
        <li>downed</li>        <!-- Exclude incapacitated pawns -->
    </exclude>
</filters>
```

## Value Manipulation

### Inverting Values
Convert high needs to high priorities (useful for low = bad needs):
```xml
<invertValue>true</invertValue>  <!-- Low joy becomes high recreation priority -->
```

### Threshold Scaling
Only return values when needs are critically low:
```xml
<minThreshold>0.0</minThreshold>
<maxThreshold>0.4</maxThreshold>  <!-- Only care when need is below 40% -->
```

## Complete Examples

### Example 1: Recreation Priority Assessment
```xml
<Autonomy.InfoGiverDef>
    <defName>RecreationUrgency</defName>
    <label>Recreation urgency</label>
    <description>Higher values when colonists desperately need recreation</description>
    
    <sourceType>pawnNeed</sourceType>
    <calculation>avg</calculation>
    
    <targetNeed>Joy</targetNeed>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
    </filters>
    
    <!-- Convert low joy to high priority -->
    <invertValue>true</invertValue>
    <maxThreshold>0.5</maxThreshold>  <!-- Only trigger when joy below 50% -->
</Autonomy.InfoGiverDef>
```

### Example 2: Food Emergency Detector
```xml
<Autonomy.InfoGiverDef>
    <defName>HungerEmergency</defName>
    <label>Hunger emergency level</label>
    <description>Detects when colonists are critically hungry</description>
    
    <sourceType>pawnNeed</sourceType>
    <calculation>min</calculation>  <!-- Lowest food level in colony -->
    
    <targetNeed>Food</targetNeed>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
        </exclude>
    </filters>
    
    <!-- Invert so starvation = high value -->
    <invertValue>true</invertValue>
    <maxThreshold>0.3</maxThreshold>  <!-- Only when critically hungry -->
</Autonomy.InfoGiverDef>
```

### Example 3: Rest Quality Monitor
```xml
<Autonomy.InfoGiverDef>
    <defName>ColonyRestedness</defName>
    <label>Colony rest level</label>
    <description>Monitors how well-rested the colony is overall</description>
    
    <sourceType>pawnNeed</sourceType>
    <calculation>avg</calculation>
    
    <targetNeed>Rest</targetNeed>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
    </filters>
    
    <!-- Return as percentage of well-restedness -->
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use `avg` calculation** for colony-wide assessments
- **Use `min` calculation** to find the most desperate pawn
- **Invert low-is-bad needs** (joy, food, rest) for priority calculations  
- **Set thresholds** to only trigger when needs are critically low
- **Exclude dead/downed pawns** for realistic assessments
- **Monitor mood regularly** as it affects all other behaviors

---

**Next:** [PawnStat InfoGivers](InfoGiver-PawnStat) | **Back to:** [InfoGivers Overview](InfoGivers)