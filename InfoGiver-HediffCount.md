# InfoGiver: HediffCount

## Overview
The `hediffCount` source type enables InfoGivers to track and measure hediffs (health conditions, injuries, diseases) in individual pawns. This is particularly useful for implementing dynamic medical priority systems and emergency response automation.

**Key Features:**
- Always individualizable - tracks hediffs per pawn
- Can return various hediff properties (severity, bleed rate, infection chance, etc.)
- Multiple filtering methods for precise hediff targeting
- Compare against colony average to identify critical cases

## Source Type
```xml
<sourceType>hediffCount</sourceType>
```

## Hediff Filtering

Hediff filtering is done through the `filters.hediffs` array, which allows you to define multiple hediff filter criteria. Each hediff filter can specify a combination of class type and property filters.

### Basic Structure
```xml
<filters>
    <include>
        <li>player</li>
        <li>prisoner</li>
        <li>animal</li>
    </include>
    <exclude>
        <li>dead</li>
    </exclude>
    <hediffs>
        <li>
            <hediffClass>Hediff_Injury</hediffClass>
            <tendable>true</tendable>
            <tended>false</tended>
            <hasInfectionChance>true</hasInfectionChance>
        </li>
    </hediffs>
</filters>
```

### Hediff Filter Properties

#### hediffClass
Target hediffs by their class type:
```xml
<hediffClass>Hediff_Injury</hediffClass>
```

**Common Hediff Classes:**
- `Hediff_Injury` - Cuts, bruises, burns, gunshots
- `Hediff_MissingPart` - Lost limbs or organs
- `HediffWithComps` - Complex conditions with components
- `Hediff_Implant` - Artificial body parts
- `Hediff_Level` - Addictions, tolerances

#### tendable
Filter by whether the hediff is tendable:
```xml
<!-- Only tendable hediffs -->
<tendable>true</tendable>

<!-- Only non-tendable hediffs -->
<tendable>false</tendable>
```

#### tended
Filter by whether the hediff has been tended:
```xml
<!-- Only untended hediffs -->
<tended>false</tended>

<!-- Only already-tended hediffs -->
<tended>true</tended>
```

#### hasInfectionChance
Filter by whether the hediff can get infected:
```xml
<!-- Only hediffs that can get infected -->
<hasInfectionChance>true</hasInfectionChance>
```

#### hasBleedRate
Filter by whether the hediff causes bleeding:
```xml
<!-- Only bleeding injuries -->
<hasBleedRate>true</hasBleedRate>
```

#### isImmunizable
Filter by whether the hediff is an immunizable disease:
```xml
<!-- Only diseases with immunity (flu, plague, etc.) -->
<isImmunizable>true</isImmunizable>
```

## Hediff Property Extraction

The `hediffProperty` field determines what value to extract from matching hediffs. If omitted, defaults to `count`.

### Available Properties

#### count (default)
Counts the number of matching hediffs:
```xml
<hediffProperty>count</hediffProperty>
<!-- Or omit to use count as default -->
```

#### severity
Returns the severity value of hediffs:
```xml
<hediffProperty>severity</hediffProperty>
```
Example: A severity 0.5 gunshot wound returns 0.5

#### bleedRate
Returns the bleed rate for injuries:
```xml
<hediffProperty>bleedRate</hediffProperty>
```
Only works with `Hediff_Injury` class hediffs.

#### infectionChance
Returns the infection chance value:
```xml
<hediffProperty>infectionChance</hediffProperty>
```
Only works with hediffs that have `HediffComp_Infecter`.

#### painOffset
Returns the pain caused by the hediff:
```xml
<hediffProperty>painOffset</hediffProperty>
```

#### immunityPerDay
Returns the immunity gain per day for immunizable diseases:
```xml
<hediffProperty>immunityPerDay</hediffProperty>
```
Only works with hediffs that have `HediffComp_Immunizable`.

#### severityPerDay
Returns the severity change per day:
```xml
<hediffProperty>severityPerDay</hediffProperty>
```
For immunizable diseases, returns different values based on immunity status.

## Calculation Types

Since `hediffCount` works with numeric values, all calculation types are supported:

- **Count**: Total number of matching hediffs
- **Sum**: Total sum of property values (e.g., total severity)
- **Avg**: Average property value per pawn
- **Max**: Maximum property value found
- **Min**: Minimum property value found

## Individualization

`hediffCount` is **always individualizable** and tracks data per pawn. This allows:

1. **Individual Data**: Get exact hediff measurements for a specific pawn
2. **Distance from Global**: See how far above/below average a pawn is

### Example Query Flags
```xml
<conditions>
    <li>
        <type>infoGiver</type>
        <infoDefName>MyHediffInfoGiver</infoDefName>
        <requestIndividualData>true</requestIndividualData>
        <requestDistanceFromGlobal>false</requestDistanceFromGlobal>
    </li>
</conditions>
```

## Complete Examples

### Example 1: Untended Infection Risk

This InfoGiver tracks the total severity of untended injuries that could get infected:

```xml
<Autonomy.InfoGiverDef>
    <defName>UntendedInfectionRiskSeverity</defName>
    <label>Untended infection risk severity</label>
    <description>Sums the severity of all untended injuries that have infection chance.</description>
    <sourceType>hediffCount</sourceType>
    <calculation>Sum</calculation>
    <hediffProperty>severity</hediffProperty>
    <isIndividualizable>true</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <filters>
        <include>
            <li>player</li>
            <li>prisoner</li>
            <li>animal</li>
        </include>
        <exclude>
            <li>dead</li>
        </exclude>
        <hediffs>
            <li>
                <hediffClass>Hediff_Injury</hediffClass>
                <tendable>true</tendable>
                <tended>false</tended>
                <hasInfectionChance>true</hasInfectionChance>
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

**How it works:**
- Targets only `Hediff_Injury` class (cuts, gunshots, burns, etc.)
- Filters for tendable, untended injuries with infection risk
- Returns the sum of severity values
- A pawn with a 0.6 severity gunshot and 0.3 severity cut returns 0.9
- Urgent flag ensures frequent updates (every 10 ticks)

### Example 2: Total Colony Bleed Rate

Track total bleeding across the colony for emergency medical response:

```xml
<Autonomy.InfoGiverDef>
    <defName>TotalColonyBleedRate</defName>
    <label>Total colony bleed rate</label>
    <description>Sums the bleed rate of all bleeding injuries.</description>
    <sourceType>hediffCount</sourceType>
    <calculation>Sum</calculation>
    <hediffProperty>bleedRate</hediffProperty>
    <isUrgent>true</isUrgent>
    
    <filters>
        <include>
            <li>player</li>
            <li>prisoner</li>
            <li>animal</li>
        </include>
        <exclude>
            <li>dead</li>
        </exclude>
        <hediffs>
            <li>
                <hediffClass>Hediff_Injury</hediffClass>
                <hasBleedRate>true</hasBleedRate>
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

### Example 3: Individual Disease Tracking

Track immunizable diseases per pawn for personalized medical care:

```xml
<Autonomy.InfoGiverDef>
    <defName>ImmunizableDiseaseCount</defName>
    <label>Immunizable diseases</label>
    <description>Counts all immunizable diseases per pawn.</description>
    <sourceType>hediffCount</sourceType>
    <calculation>Count</calculation>
    <isIndividualizable>true</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <filters>
        <include>
            <li>player</li>
            <li>prisoner</li>
            <li>animal</li>
        </include>
        <exclude>
            <li>dead</li>
        </exclude>
        <hediffs>
            <li>
                <isImmunizable>true</isImmunizable>
                <tendable>true</tendable>
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

### Example 4: Multiple Hediff Filters

You can define multiple hediff filters to match different types of hediffs. A pawn will be counted if ANY of the filters match:

```xml
<Autonomy.InfoGiverDef>
    <defName>CriticalMedicalConditions</defName>
    <label>Critical medical conditions</label>
    <description>Counts critical injuries and diseases.</description>
    <sourceType>hediffCount</sourceType>
    <calculation>Count</calculation>
    <isIndividualizable>true</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <hediffs>
            <!-- Untended bleeding injuries -->
            <li>
                <hediffClass>Hediff_Injury</hediffClass>
                <hasBleedRate>true</hasBleedRate>
                <tended>false</tended>
            </li>
            <!-- OR immunizable diseases -->
            <li>
                <isImmunizable>true</isImmunizable>
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

## Use Cases

### 1. **Emergency Medical Response**
- Track bleeding injuries for immediate medical attention
- Monitor infection risk for preventive care
- Identify critical severity cases

### 2. **Disease Management**
- Track epidemic spread across colony
- Monitor immunity development
- Prioritize treatment for severe cases

### 3. **Individual Health Monitoring**
- Compare pawn health against colony average
- Identify pawns with unusual medical conditions
- Personalize medical work priorities

### 4. **Medical Resource Allocation**
- Prioritize medical work based on severity
- Allocate doctors to most critical cases
- Balance treatment across multiple patients

## Integration with PriorityGivers

### Example: Prioritize Tending Based on Infection Risk

```xml
<Autonomy.PriorityGiverDef>
    <defName>TendingInfectionRiskPriority</defName>
    <label>Tending infection risk priority</label>
    <description>Increases tending priority based on untended infection risk.</description>
    <isUrgent>true</isUrgent>
    
    <conditions>
        <li>
            <type>infoGiver</type>
            <infoDefName>UntendedInfectionRiskSeverity</infoDefName>
            <calculation>Flat</calculation>
            <requestIndividualData>true</requestIndividualData>
        </li>
    </conditions>
    
    <priorityRanges>
        <li>
            <validRange>0</validRange>
            <priority>0</priority>
            <description>No infection risk</description>
        </li>
        <li>
            <validRange>0.01~0.5</validRange>
            <priority>5</priority>
            <description>Minor infection risk</description>
        </li>
        <li>
            <validRange>0.51~1.0</validRange>
            <priority>10</priority>
            <description>Moderate infection risk</description>
        </li>
        <li>
            <validRange>1.01~999</validRange>
            <priority>20</priority>
            <description>Severe infection risk</description>
        </li>
    </priorityRanges>
    
    <targetWorkGivers>
        <li>TendPatient</li>
    </targetWorkGivers>
</Autonomy.PriorityGiverDef>
```

## Technical Notes

### Performance
- Hediff evaluation is efficient, only checking health.hediffSet.hediffs
- Individual data is cached per evaluation cycle
- Urgent InfoGivers update every 10 ticks (0.17 seconds)
- Normal InfoGivers update every 100 ticks (1.7 seconds)

### Property Extraction Details
- **severity**: Direct hediff.Severity value
- **bleedRate**: Only available on Hediff_Injury, returns 0 otherwise
- **infectionChance**: Requires HediffComp_Infecter, returns 0 otherwise
- **immunityPerDay**: Requires HediffComp_Immunizable, uses immunityPerDaySick
- **severityPerDay**: Requires HediffComp_Immunizable, uses appropriate severity change rate
- **painOffset**: Uses hediff.PainOffset property

### Compatibility
- Works with all vanilla hediffs
- Compatible with modded hediffs
- Safe to use with missing hediff definitions (will log warning)
- Works with all DLC content

### Limitations
- Cannot directly filter by body part
- Cannot check hediff stage (use severity ranges instead)
- Property extraction requires appropriate hediff type (e.g., bleedRate needs Hediff_Injury)
- Some properties return 0 if hediff doesn't support them

## Combining Filters

You can combine multiple filter properties within a single hediff filter for precise targeting:

```xml
<Autonomy.InfoGiverDef>
    <defName>CriticalBleedingInjuries</defName>
    <label>Critical bleeding injuries</label>
    <description>Severe untended bleeding injuries.</description>
    <sourceType>hediffCount</sourceType>
    <calculation>Count</calculation>
    <isIndividualizable>true</isIndividualizable>
    <isUrgent>true</isUrgent>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
        </exclude>
        <hediffs>
            <li>
                <!-- Must be injuries -->
                <hediffClass>Hediff_Injury</hediffClass>
                <!-- Must be tendable but not tended -->
                <tendable>true</tendable>
                <tended>false</tended>
                <!-- Must be bleeding -->
                <hasBleedRate>true</hasBleedRate>
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

## See Also
- [InfoGiver Overview](Home.md#infogiver-system)
- [InfoGiver: PawnCount](InfoGiver-PawnCount.md)
- [InfoGiver: GeneCount](InfoGiver-GeneCount.md)
- [PriorityGiver System](Home.md#prioritygiver-system)
