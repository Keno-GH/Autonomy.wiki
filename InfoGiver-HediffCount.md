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

## Updates (2025-11-09)
This page has been updated to match the current code behavior implemented in `InfoGiverManager` (see `GetPawnHediffValue` / `EvaluateHediffCount`). Key clarifications:
- `hediffProperty` values are extracted per matching hediff and then combined according to the `<calculation>` you choose (Count, Sum, Avg, Max, Min).
- `<hediffProperty>bleedRate</hediffProperty>` only returns meaningful values for injuries (`Hediff_Injury`). For non-injury hediffs it returns 0.
- `infectionChance` requires a `HediffComp_Infecter` (returns 0 otherwise).
- `immunityPerDay` / `severityPerDay` require `HediffComp_Immunizable`.
- `hediffCount` is always individualizable (per-pawn), but can also be evaluated across the map to produce colony-level aggregates depending on the InfoGiver's flags.

These match the implementation in `Source/Components/InfoGiverManager.cs` and the `hediffCount` system described in the project's implementation notes.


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
**Implementation:** Returns 1 for each matching hediff. When used with `<calculation>Sum</calculation>`, gives total count across all matching hediffs.

**Example:** Pawn has 2 bleeding injuries + 1 infection. With filters targeting only bleeding injuries, `count` returns 2.

#### severity
Returns the severity value of hediffs:
```xml
<hediffProperty>severity</hediffProperty>
```
**Implementation:** `GetPawnHediffValue()` reads `hediff.Severity` directly. Works with all hediff types.

**Example:** A gunshot wound with severity 0.5 returns 0.5. With `<calculation>Sum</calculation>`, multiple injuries sum their severities (0.5 + 0.3 = 0.8).

#### bleedRate
Returns the bleed rate for injuries:
```xml
<hediffProperty>bleedRate</hediffProperty>
```
**Implementation:** `GetPawnHediffValue()` casts hediff to `Hediff_Injury` and reads `injury.BleedingRate`. Returns 0 for non-injury hediffs.

**Hediff requirement:** Only `Hediff_Injury` class hediffs have meaningful bleed rates (cuts, gunshots, burns, etc.). Diseases, implants, and other hediff types return 0.

**Example:** A bleeding cut with rate 0.02 returns 0.02. With `<calculation>Sum</calculation>` across multiple bleeding injuries (0.02 + 0.05 + 0.01 = 0.08), returns total colony bleed rate.

**Use case:** Emergency triage — prioritize medical care when total bleed rate exceeds critical threshold (e.g., >0.1 means someone will die soon).

#### infectionChance
Returns the infection chance value:
```xml
<hediffProperty>infectionChance</hediffProperty>
```
**Implementation:** `GetPawnHediffValue()` looks for `HediffComp_Infecter` component and reads infection chance. Returns 0 if component not present.

**Hediff requirement:** Only tendable injuries with infection risk (cuts, gunshots, bruises). Diseases, implants, and non-infectious injuries return 0.

**Example:** An untended cut with 8% infection chance returns 0.08. With `<calculation>Max</calculation>`, returns highest infection risk across all injuries.

**Use case:** Preventive medicine — prioritize tending injuries with high infection risk before they become infected.

#### painOffset
Returns the pain caused by the hediff:
```xml
<hediffProperty>painOffset</hediffProperty>
```
**Implementation:** `GetPawnHediffValue()` reads `hediff.PainOffset` property. Works with all hediff types that affect pain.

**Example:** A painful injury with pain offset 0.2 returns 0.2. With `<calculation>Sum</calculation>`, returns total pain across all matching hediffs.

**Use case:** Pain management — prioritize medical care or pain relief for pawns with high total pain values (affects consciousness and work efficiency).

#### immunityPerDay (BASE RATE)
Returns the BASE immunity gain per day for immunizable diseases:
```xml
<hediffProperty>immunityPerDay</hediffProperty>
```
**Implementation:** `GetPawnHediffValue()` looks for `HediffComp_Immunizable` component and reads `immunityPerDaySick`. Returns the base rate defined in the disease's HediffCompProperties_Immunizable.

**Hediff requirement:** Only diseases with immunity mechanics (flu, plague, sleeping sickness, etc.). Injuries, implants, and non-immunizable conditions return 0.

**Important:** This returns the BASE rate from the hediff definition and **does NOT** consider:
- Pawn's ImmunityGainSpeed stat (affected by bed quality, food quality, tending)
- Pawn's current needs (Rest, Food)
- Medicine quality used in tending
- Room cleanliness
- Any other factors that modify immunity gain

**Example:** Flu with base immunity gain 0.15/day always returns 0.15, regardless of whether the pawn is in a hospital bed or on the ground.

**Use case:** Theoretical disease analysis, but not recommended for gameplay decisions. Use `effectiveImmunityPerDay` instead.

#### effectiveImmunityPerDay (ACTUAL RATE)
Returns the ACTUAL immunity gain per day after considering all modifiers:
```xml
<hediffProperty>effectiveImmunityPerDay</hediffProperty>
```
**Implementation:** Uses `ImmunityRecord.ImmunityChangePerTick()` which calculates the real immunity gain considering:
- Base immunityPerDaySick from the hediff definition
- Pawn's ImmunityGainSpeed stat (modified by medical conditions, bed quality, etc.)
- Random factor (0.8x to 1.2x) based on hediff instance
- All other game factors that affect immunity

**Hediff requirement:** Only diseases with immunity mechanics. Returns 0 for non-immunizable hediffs.

**Example:** 
- Flu base rate: 0.15/day
- Pawn in poor bed (ImmunityGainSpeed: 0.8): Effective rate = 0.15 × 0.8 × random = ~0.12/day
- Same pawn in hospital bed (ImmunityGainSpeed: 1.3): Effective rate = 0.15 × 1.3 × random = ~0.195/day

**Use case:** **RECOMMENDED** for disease management — shows actual immunity progression rate considering current conditions. Use this to make accurate decisions about whether a pawn will survive or needs better medical care.

#### severityPerDay (BASE RATE)
Returns the BASE severity change per day:
```xml
<hediffProperty>severityPerDay</hediffProperty>
```
**Implementation:** `GetPawnHediffValue()` looks for `HediffComp_Immunizable` component and reads `severityPerDayNotImmune` or `severityPerDayImmune` based on immunity status.

**Hediff requirement:** Only immunizable diseases.

**Important:** This returns the BASE rate from the hediff definition and **does NOT** consider:
- Random severity factor (0.8x to 1.2x)
- Severity modifiers from other hediffs
- Any game factors that modify disease progression

**Example:** Plague with base severity 0.5/day returns 0.5, regardless of actual conditions affecting the pawn.

**Use case:** Theoretical disease analysis, but not recommended for gameplay decisions. Use `effectiveSeverityPerDay` instead.

#### effectiveSeverityPerDay (ACTUAL RATE)
Returns the ACTUAL severity change per day after considering all modifiers:
```xml
<hediffProperty>effectiveSeverityPerDay</hediffProperty>
```
**Implementation:** Uses `HediffComp_Immunizable.SeverityChangePerDay()` which calculates the real severity change considering:
- Base severity rate (NotImmune or Immune variant)
- Random severity factor (unique per disease instance)
- Severity modifiers from other hediffs
- All other game factors

**Hediff requirement:** Only immunizable diseases. Returns 0 for non-immunizable hediffs.

**Example:** 
- Plague base rate: 0.5/day
- Random factor: 1.1x
- Modifier from other hediffs: 0.9x
- Effective rate = 0.5 × 1.1 × 0.9 = 0.495/day

**Use case:** **RECOMMENDED** for disease management — shows actual disease progression rate. Compare with `effectiveImmunityPerDay` to determine if immunity is winning the race against the disease.

### Immunity vs Severity: Which Properties to Use?

For bed rest priority and disease management:

**DON'T USE:** `immunityPerDay` and `severityPerDay`
- These give base rates that ignore pawn conditions
- Will give incorrect priorities

**DO USE:** `effectiveImmunityPerDay` and `effectiveSeverityPerDay`
- These reflect actual game mechanics
- Account for bed quality, food, stats, tending quality
- Provide accurate decision-making data

**Example comparison:**
```xml
<!-- WRONG: Uses base rates -->
<infoDefName1>ImmunizationPerDay</infoDefName1>
<infoDefName2>SeverityPerDay</infoDefName2>

<!-- CORRECT: Uses effective rates -->
<infoDefName1>EffectiveImmunizationPerDay</infoDefName1>
<infoDefName2>EffectiveSeverityPerDay</infoDefName2>
```

## Calculation Types

Since `hediffCount` works with numeric values, all calculation types are supported:

- **Count**: Total number of matching hediffs
- **Sum**: Total sum of property values (e.g., total severity)
- **Avg**: Average property value per pawn
- **Max**: Maximum property value found
- **Min**: Minimum property value found

Notes on aggregation and scope:
- When `isIndividualizable` is true and individual data is requested, the evaluation returns per-pawn values (e.g., a pawn's sum of `bleedRate` across their injuries). PriorityGivers can request those per-pawn values.
- When evaluated globally (not individualized), `Calculate` operations operate across the filtered set of pawns/heddifs and return a single number (for example, `Sum` returns the sum of the property across all matching hediffs in the filtered pawns).

This behavior is implemented in `InfoGiverManager.EvaluateHediffCount()` which calls `GetPawnHediffValue()` to extract per-hediff values and then aggregates them according to `<calculation>`.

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
- `<hediffProperty>severity</hediffProperty>` — For each matching hediff, `GetPawnHediffValue()` reads `hediff.Severity` (a float, e.g., 0.6 for a moderate gunshot).
- `<calculation>Sum</calculation>` — Aggregates all severity values. For a pawn with a 0.6 severity gunshot and 0.3 severity cut, the sum is 0.9.
- `<isIndividualizable>true</isIndividualizable>` — Per-pawn data available. PriorityGivers can request individual values (Pawn A: 0.9, Pawn B: 0.2) or distance from global average.
- **Filters:** Targets only `Hediff_Injury` class (cuts, gunshots, burns), tendable, untended, with infection risk (`HediffComp_Infecter` present).
- **Urgent flag:** Updates every 10 ticks (~0.17 seconds) for real-time medical response.

**What the InfoGiver returns:**
- Global (default): Sum of severity across all matching injuries in all filtered pawns. If Pawn A has 0.9 total and Pawn B has 0.2, the global value is 1.1.
- Individual (when requested by PriorityGiver): Each pawn's personal sum. Pawn A => 0.9, Pawn B => 0.2.
- Distance from global: How far above/below the colony average a specific pawn is.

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

How this returns values (quick reference):
- The manager iterates each pawn that passes the `filters` and, for each matching `Hediff_Injury`, reads `hediff.BleedingRate` (via `GetPawnHediffValue`).
- If `<calculation>Sum</calculation>` the returned value is the sum of all those bleeding rates across all filtered pawns. If the InfoGiver is individualizable and requested per-pawn, the sum is calculated per pawn (each pawn's combined bleeding rate).

Example explanation: if Pawn A has two bleeding injuries with rates 0.02 and 0.03, and Pawn B has one with 0.05, then:
- Individualized requests: Pawn A => 0.05, Pawn B => 0.05
- Global (non-individual) Sum: TotalColonyBleedRate => 0.1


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

**How it works:**
- `<calculation>Count</calculation>` — Since no `hediffProperty` is specified, defaults to `count`. Returns the number of matching hediffs.
- `<isImmunizable>true</isImmunizable>` — Targets diseases with immunity mechanics (flu, plague, sleeping sickness, etc.). Requires `HediffComp_Immunizable`.
- `<tendable>true</tendable>` — Only counts diseases that can be tended (excludes things like malnutrition or blood loss).
- `<isIndividualizable>true</isIndividualizable>` — Per-pawn tracking. If Pawn A has flu and plague (count: 2) and Pawn B has only flu (count: 1), those individual values are available.

**What the InfoGiver returns:**
- Global: Total number of immunizable, tendable diseases across all filtered pawns. If 3 pawns each have 1 disease, global count is 3.
- Individual: Each pawn's disease count. Useful for prioritizing medical care for pawns with multiple diseases.

**Use case:** Prioritize doctors to treat pawns with multiple concurrent diseases, or trigger alert when disease count exceeds threshold.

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

**How it works:**
- `<calculation>Count</calculation>` — Counts matching hediffs (defaults to `count` property).
- **Multiple filters (OR logic):** A hediff matches if it passes ANY filter in the `<hediffs>` array:
  - Filter 1: Untended bleeding injuries (`Hediff_Injury` with `hasBleedRate` and not `tended`).
  - Filter 2: Any immunizable disease (flu, plague, etc.).
- `<isIndividualizable>true</isIndividualizable>` — Per-pawn tracking.

**What the InfoGiver returns:**
- If Pawn A has 2 bleeding injuries (untended) and flu, count is 3 (all match).
- If Pawn B has 1 tended bleeding injury and plague, count is 1 (only plague matches; tended injury filtered out).
- Global: Sum across all matching hediffs in all filtered pawns.
- Individual: Each pawn's count of critical conditions.

**Use case:** Emergency medical triage — prioritize pawns with multiple critical conditions (bleeding + disease).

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

This example shows how to use a `hediffCount` InfoGiver with a PriorityGiver to dynamically adjust medical work priorities:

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

**How this works:**
1. **InfoGiver evaluation:** `UntendedInfectionRiskSeverity` (from Example 1) calculates per-pawn severity sum of untended infectious injuries.
2. **Individual data request:** `<requestIndividualData>true</requestIndividualData>` tells the manager to return each pawn's personal value, not the colony-wide sum.
3. **Priority assignment:** Based on the pawn's individual infection risk severity:
   - 0.0 severity (no untended infectious injuries) → priority +0
   - 0.01-0.5 severity (minor cuts) → priority +5
   - 0.51-1.0 severity (moderate gunshot) → priority +10
   - 1.01+ severity (multiple severe injuries) → priority +20
4. **Work targeting:** Only affects `TendPatient` WorkGiver, so doctors prioritize high-risk patients.

**Result:** Doctors automatically prioritize colonists with severe untended infectious injuries over minor cuts, without manual priority management.

**Technical detail:** The PriorityGiver calls `InfoGiverManager.GetLastResult(infoDefName, condition, requestingPawn)` which internally uses `individualData` to return the pawn-specific severity sum calculated by `CollectIndividualHediffCountData()`.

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

Implementation references:
- Code: `Source/Components/InfoGiverManager.cs` (methods: `EvaluateHediffCount`, `GetPawnHediffValue`, `HediffMatchesFilter`, `CollectIndividualHediffCountData`).
- Defs: `1.6/Defs/PatientGivers.xml` contains example InfoGiver defs that use the new `filters.hediffs` structure.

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

**How it works:**
- `<calculation>Count</calculation>` — Counts hediffs matching all criteria (AND logic within a single filter).
- **Combined filters (AND logic):** A hediff must pass ALL properties within the filter:
  - Must be `Hediff_Injury`
  - Must be `tendable` AND not `tended`
  - Must have `hasBleedRate` (actively bleeding)
- `<isIndividualizable>true</isIndividualizable>` — Per-pawn tracking.

**What the InfoGiver returns:**
- Only counts injuries that meet ALL criteria (bleeding, untended, tendable).
- Tended bleeding injuries are excluded (fail `tended>false</tended>` check).
- Non-bleeding injuries are excluded (fail `hasBleedRate>true</hasBleedRate>` check).
- If Pawn A has 2 untended bleeding cuts and 1 tended bleeding gunshot, count is 2 (only untended ones).

**Use case:** Urgent medical response for life-threatening bleeding that hasn't been treated yet. Combine with a PriorityGiver to boost doctor priority for colonists with critical bleeds.

## See Also
- [InfoGiver Overview](Home.md#infogiver-system)
- [InfoGiver: PawnCount](InfoGiver-PawnCount.md)
- [InfoGiver: GeneCount](InfoGiver-GeneCount.md)
- [PriorityGiver System](Home.md#prioritygiver-system)
