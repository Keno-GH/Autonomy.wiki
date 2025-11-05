# InfoGiver: GeneCount

## Overview
The `geneCount` source type enables InfoGivers to track and count genes in individual pawns. This is particularly useful for implementing gene-based priority adjustments and personality-driven behaviors.

**Key Features:**
- Always individualizable - tracks genes per pawn
- Can compare against colony average to identify unique genetic traits
- Multiple targeting methods for flexible gene filtering

## Source Type
```xml
<sourceType>geneCount</sourceType>
```

## Gene Targeting Methods

### 1. Target by Gene DefName
Specify exact gene defNames to search for:
```xml
<targetGenes>
    <li>Hemogenic</li>
    <li>Deathless</li>
    <li>Ageless</li>
</targetGenes>
```

### 2. Target by Gene Class
Target genes by their class type (useful for mod compatibility):
```xml
<targetGeneClasses>
    <li>Gene_Hemogen</li>
    <li>Gene_Healing</li>
    <li>Gene_Deathrest</li>
</targetGeneClasses>
```

### 3. Target by Mental Break Definition
Find genes that cause specific mental breaks:
```xml
<targetMentalBreakDef>FireTerror</targetMentalBreakDef>
```

### 4. Filter by Biostat Values
Filter genes based on their complexity, metabolic, or archite values:

```xml
<!-- High complexity genes -->
<filterBiostatCpx>>=3</filterBiostatCpx>

<!-- High metabolic cost genes -->
<filterBiostatMet>>=4</filterBiostatMet>

<!-- Archite genes -->
<filterBiostatArc>>=1</filterBiostatArc>
```

**Supported Comparison Operators:**
- `>` - Greater than
- `>=` - Greater than or equal
- `<` - Less than
- `<=` - Less than or equal
- `=` - Equal to

### 5. Target by Damage Factor (NEW!)
Target genes that modify damage taken and return the **sum** of damage factors:

```xml
<!-- Sum all Flame damage factors (e.g., tinderskin = 4.0) -->
<targetDamageFactor>Flame</targetDamageFactor>

<!-- Other damage types -->
<targetDamageFactor>Blunt</targetDamageFactor>
<targetDamageFactor>Sharp</targetDamageFactor>
<targetDamageFactor>Heat</targetDamageFactor>
```

**Important**: When using `targetDamageFactor`, the InfoGiver returns the **sum of damage factor values**, not a count. For example, if a pawn has tinderskin (4x Flame damage), the result will be `4.0`.

## Calculation Types

Since `geneCount` returns individual counts per pawn, common calculations include:

- **Count**: Total number of matching genes across all pawns
- **Avg**: Average number of matching genes per pawn
- **Max**: Maximum genes found on any single pawn
- **Sum**: Total sum of all matching genes

## Individualization

`geneCount` is **always individualizable** and tracks data per pawn. This allows:

1. **Individual Data**: Get exact gene count for a specific pawn
2. **Distance from Global**: See how far above/below average a pawn is

### Example Query Flags
```xml
<conditions>
    <li>
        <type>infoGiver</type>
        <infoDefName>MyGeneInfoGiver</infoDefName>
        <requestIndividualData>true</requestIndividualData>
        <requestDistanceFromGlobal>false</requestDistanceFromGlobal>
    </li>
</conditions>
```

## Complete Example: Pyrophobia Gene Check

This example shows how to reduce firefighting priority for pawns with the pyrophobia gene (which has `FireTerror` mental break):

### InfoGiver Definition
```xml
<Autonomy.InfoGiverDef>
    <defName>PyrophobiaGeneInfoGiver</defName>
    <label>Pyrophobia gene</label>
    <description>Checks if pawn has genes with FireTerror mental break (pyrophobia)</description>
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>true</isIndividualizable>
    <calculation>Count</calculation>
    <isUrgent>true</isUrgent>
    <sourceType>geneCount</sourceType>
    
    <targetMentalBreakDef>FireTerror</targetMentalBreakDef>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
    </filters>
</Autonomy.InfoGiverDef>
```

### PriorityGiver Definition
```xml
<Autonomy.PriorityGiverDef>
    <defName>FirefightingPyrophobiaPriority</defName>
    <label>Firefighting pyrophobia avoidance</label>
    <description>Reduces firefighting priority for pawns with pyrophobia gene</description>
    <isUrgent>true</isUrgent>
    
    <conditions>
        <li>
            <type>infoGiver</type>
            <infoDefName>PyrophobiaGeneInfoGiver</infoDefName>
            <calculation>Flat</calculation>
            <infoRange>0~999</infoRange>
            <requestIndividualData>true</requestIndividualData>
        </li>
        <!-- Personality multipliers affect how strongly the pawn avoids fires -->
        <li>
            <type>personalityOffset</type>
            <personalityDefName>Rimpsyche_Bravery</personalityDefName>
            <personalityMultipliers>
                <li>
                    <personalityRange>-1.0~-0.5</personalityRange>
                    <multiplier>1.5</multiplier> <!-- Cowards avoid more -->
                </li>
                <li>
                    <personalityRange>0.51~1.0</personalityRange>
                    <multiplier>0.5</multiplier> <!-- Brave pawns push through fear -->
                </li>
            </personalityMultipliers>
        </li>
    </conditions>
    
    <priorityRanges>
        <li>
            <validRange>0</validRange>
            <priority>0</priority>
            <description>I don't have pyrophobia</description>
        </li>
        <li>
            <validRange>1~999</validRange>
            <priority>-20</priority>
            <description>Fires terrify me</description>
        </li>
    </priorityRanges>
    
    <targetWorkGivers>
        <li>FightFires</li>
    </targetWorkGivers>
</Autonomy.PriorityGiverDef>
```

## Example 2: Fire Weakness (Tinderskin) Gene

This example shows how to reduce firefighting priority based on fire damage vulnerability:

### InfoGiver Definition
```xml
<Autonomy.InfoGiverDef>
    <defName>FireWeaknessGeneInfoGiver</defName>
    <label>Fire weakness gene damage factor</label>
    <description>Sums the Flame damage factor from genes (e.g., tinderskin's 4x fire damage)</description>
    <isLocalizable>false</isLocalizable>
    <isIndividualizable>true</isIndividualizable>
    <calculation>Sum</calculation>
    <isUrgent>true</isUrgent>
    <sourceType>geneCount</sourceType>
    
    <targetDamageFactor>Flame</targetDamageFactor>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
    </filters>
</Autonomy.InfoGiverDef>
```

### PriorityGiver Definition
```xml
<Autonomy.PriorityGiverDef>
    <defName>FirefightingFireWeaknessPriority</defName>
    <label>Firefighting fire weakness avoidance</label>
    <description>Reduces firefighting priority for pawns with fire weakness genes like tinderskin</description>
    <isUrgent>true</isUrgent>
    
    <conditions>
        <li>
            <type>infoGiver</type>
            <infoDefName>FireWeaknessGeneInfoGiver</infoDefName>
            <calculation>Flat</calculation>
            <requestIndividualData>true</requestIndividualData>
        </li>
        <!-- Personalities affect how much they avoid fire danger -->
        <li>
            <type>personalityOffset</type>
            <personalityDefName>Rimpsyche_Bravery</personalityDefName>
            <personalityMultipliers>
                <li>
                    <personalityRange>-1.0~-0.5</personalityRange>
                    <multiplier>1.5</multiplier> <!-- Cowards avoid more -->
                </li>
                <li>
                    <personalityRange>0.51~1.0</personalityRange>
                    <multiplier>0.75</multiplier> <!-- Brave reduce avoidance slightly -->
                </li>
            </personalityMultipliers>
        </li>
        <li>
            <type>personalityOffset</type>
            <personalityDefName>Rimpsyche_Deliberation</personalityDefName>
            <personalityMultipliers>
                <li>
                    <personalityRange>0.01~0.5</personalityRange>
                    <multiplier>1.5</multiplier> <!-- Deliberate assess risk carefully -->
                </li>
                <li>
                    <personalityRange>0.51~1.0</personalityRange>
                    <multiplier>2</multiplier> <!-- Very deliberate avoid high risk -->
                </li>
            </personalityMultipliers>
        </li>
    </conditions>
    
    <priorityRanges>
        <li>
            <validRange>0</validRange>
            <priority>0</priority>
            <description>I don't have fire weakness</description>
        </li>
        <li>
            <validRange>0.1~1.5</validRange>
            <priority>-5</priority>
            <description>I'm slightly vulnerable to fire</description>
        </li>
        <li>
            <validRange>1.51~2.5</validRange>
            <priority>-10</priority>
            <description>I'm vulnerable to fire</description>
        </li>
        <li>
            <validRange>2.51~3.5</validRange>
            <priority>-20</priority>
            <description>I'm very vulnerable to fire</description>
        </li>
        <li>
            <validRange>3.51~999</validRange>
            <priority>-30</priority>
            <description>I'm extremely vulnerable to fire (tinderskin = 4x)</description>
        </li>
    </priorityRanges>
    
    <targetWorkGivers>
        <li>FightFires</li>
    </targetWorkGivers>
</Autonomy.PriorityGiverDef>
```

**How it works:**
- Tinderskin gene has a Flame damage factor of 4.0
- The InfoGiver returns 4.0 for pawns with tinderskin
- The PriorityGiver applies -30 priority (extremely vulnerable range)
- Personality multipliers can increase/decrease the avoidance
- Brave + Impulsive pawns might still fight fires despite vulnerability
- Cowardly + Deliberate pawns will heavily avoid firefighting

## Combining Multiple Gene Criteria

You can combine multiple targeting methods to create complex filters:

```xml
<Autonomy.InfoGiverDef>
    <defName>HighComplexityArchiteGenes</defName>
    <label>High complexity archite genes</label>
    <sourceType>geneCount</sourceType>
    <calculation>Count</calculation>
    <isIndividualizable>true</isIndividualizable>
    
    <!-- Must be archite genes -->
    <filterBiostatArc>>=1</filterBiostatArc>
    
    <!-- With high complexity -->
    <filterBiostatCpx>>=4</filterBiostatCpx>
    
    <!-- Or specific gene classes -->
    <targetGeneClasses>
        <li>Gene_Healing</li>
        <li>Gene_Deathless</li>
    </targetGeneClasses>
    
    <filters>
        <include>
            <li>player</li>
        </include>
    </filters>
</Autonomy.InfoGiverDef>
```

## Use Cases

### 1. **Trait-Based Work Assignment**
- Sanguophages prioritize hemogen-related tasks
- Pyrophobic pawns avoid firefighting
- Deathless pawns take on more dangerous work

### 2. **Gene Diversity Tracking**
- Monitor colony genetic variety
- Identify pawns with rare genes
- Balance gene distribution across tasks

### 3. **Medical Priority**
- Prioritize medical care for genetically valuable pawns
- Assign gene-extraction operations to appropriate doctors
- Manage hemogen-dependent colonists

### 4. **Social Dynamics**
- Xenogerm carriers get social task adjustments
- Gene-based personality modifications
- Archite gene holders receive special treatment

## Technical Notes

### Performance
- Gene counting is efficient as it only iterates active genes
- Individual data is cached per evaluation cycle
- Urgent InfoGivers update every 10 ticks (0.17 seconds)
- Normal InfoGivers update every 100 ticks (1.7 seconds)

### Compatibility
- Works with all base game genes
- Compatible with modded genes (use class names)
- Safe to use with Biotech DLC required mods

### Limitations
- Cannot check gene endogenes vs xenogenes separately (yet)
- Cannot check gene active status (always checks all genes)
- Biostat filters use current values, not potential values

## See Also
- [InfoGiver Overview](Home.md#infogiver-system)
- [PriorityGiver System](Home.md#prioritygiver-system)
- [Personality System Integration](PERSONALITY_SYSTEM.md)
