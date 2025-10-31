# InfoGiver: PawnStat

The **PawnStat** source type analyzes pawn statistics like skills, traits, and capabilities to help prioritize work based on colonist abilities.

## Example Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>BestCookingSkill</defName>
    <label>Best cooking skill in colony</label>
    <description>Finds the highest cooking skill among all colonists</description>
    
    <sourceType>pawnStat</sourceType>
    <calculation>max</calculation>
    
    <targetStat>Cooking</targetStat>
    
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

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What this InfoGiver analyzes and how</description>
```

## InfoGiver Data
Specify the sourceType as `pawnStat` and choose appropriate calculation method.
```xml
<sourceType>pawnStat</sourceType>
<calculation>max</calculation>  <!-- max, avg, min, sum work well -->
```

## Target Statistics

### Core Skills
Specify which skill to analyze:
```xml
<targetStat>Cooking</targetStat>       <!-- Cooking skill -->
<targetStat>Construction</targetStat>  <!-- Construction skill -->
<targetStat>Growing</targetStat>       <!-- Plants skill -->
<targetStat>Mining</targetStat>        <!-- Mining skill -->
<targetStat>Shooting</targetStat>      <!-- Shooting skill -->
<targetStat>Melee</targetStat>         <!-- Melee skill -->
<targetStat>Social</targetStat>        <!-- Social skill -->
<targetStat>Animals</targetStat>       <!-- Animals skill -->
<targetStat>Medicine</targetStat>      <!-- Medicine skill -->
<targetStat>Artistic</targetStat>      <!-- Artistic skill -->
<targetStat>Crafting</targetStat>      <!-- Crafting skill -->
<targetStat>Intellectual</targetStat>  <!-- Research skill -->
```

### Other Statistics
```xml
<targetStat>MoveSpeed</targetStat>     <!-- Movement speed -->
<targetStat>WorkSpeedGlobal</targetStat> <!-- Global work speed -->
<targetStat>MentalBreakThreshold</targetStat> <!-- Mental break resistance -->
<targetStat>PsychicSensitivity</targetStat>   <!-- Psychic sensitivity -->
<targetStat>ToxicSensitivity</targetStat>     <!-- Toxic sensitivity -->
```

## Skill Levels

| Level | Description | Competency |
|-------|-------------|------------|
| 0-3 | Incapable/Poor | Should avoid this work |
| 4-7 | Average | Can do basic work |
| 8-12 | Good | Competent worker |
| 13-16 | Excellent | High-quality work |
| 17-20 | Legendary | Master craftsman |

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
        <li>guests</li>        <!-- Exclude temporary visitors -->
    </exclude>
</filters>
```

### Filtering by Capability
Only include pawns who can actually perform the work:
```xml
<filters>
    <include>
        <li>player</li>
    </include>
    <hediffs>
        <!-- Exclude severely injured pawns -->
        <li>
            <hediffClass>Hediff_Injury</hediffClass>
            <severity>&lt;0.8</severity>
        </li>
    </hediffs>
    <workTypes>
        <li>Cook</li>          <!-- Must be able to cook -->
    </workTypes>
</filters>
```

## Calculation Methods

| Method | Best For | Example Use |
|--------|----------|-------------|
| `max` | Finding best skilled pawn | Quality work assignments |
| `avg` | Colony-wide skill assessment | Overall capability |
| `min` | Finding skill gaps | Training priorities |
| `sum` | Total colony capability | Resource allocation |

## Complete Examples

### Example 1: Construction Skill Assessment
```xml
<Autonomy.InfoGiverDef>
    <defName>ConstructionCapability</defName>
    <label>Construction skill availability</label>
    <description>Assesses colony's construction capabilities</description>
    
    <sourceType>pawnStat</sourceType>
    <calculation>max</calculation>
    
    <targetStat>Construction</targetStat>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
        <workTypes>
            <li>Construction</li>
        </workTypes>
    </filters>
    
    <!-- Return skill level as percentage (20 = 100%) -->
    <targetAmountSource>
        <flatValue>20</flatValue>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 2: Medical Emergency Skill Check
```xml
<Autonomy.InfoGiverDef>
    <defName>MedicalSkillEmergency</defName>
    <label>Emergency medical skill</label>
    <description>Finds best available medical skill for emergencies</description>
    
    <sourceType>pawnStat</sourceType>
    <calculation>max</calculation>
    
    <targetStat>Medicine</targetStat>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
        <workTypes>
            <li>Doctor</li>
        </workTypes>
        <!-- Only healthy enough pawns -->
        <hediffs>
            <li>
                <hediffClass>Hediff_Injury</hediffClass>
                <severity>&lt;0.5</severity>
            </li>
        </hediffs>
    </filters>
    
    <!-- Minimum threshold - only valuable if skill 6+ -->
    <minThreshold>6</minThreshold>
</Autonomy.InfoGiverDef>
```

### Example 3: Research Capability Gap Analysis
```xml
<Autonomy.InfoGiverDef>
    <defName>ResearchSkillGap</defName>
    <label>Research skill shortage</label>
    <description>Identifies research skill deficiencies</description>
    
    <sourceType>pawnStat</sourceType>
    <calculation>max</calculation>
    
    <targetStat>Intellectual</targetStat>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>dead</li>
            <li>downed</li>
        </exclude>
        <workTypes>
            <li>Research</li>
        </workTypes>
    </filters>
    
    <!-- Invert: low skill = high priority to recruit/train -->
    <invertValue>true</invertValue>
    <targetAmountSource>
        <flatValue>12</flatValue>  <!-- Target skill level -->
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use `max` calculation** for finding the most skilled pawn
- **Use `avg` calculation** for overall colony assessment
- **Filter by work types** to ensure pawns can actually do the work
- **Check for injuries** that might prevent work
- **Set thresholds** to focus on meaningful skill levels
- **Consider skill passion** (flames) for long-term development
- **Account for traits** that boost or reduce effectiveness

---

**Next:** [ConstructionCount InfoGivers](InfoGiver-ConstructionCount) | **Back to:** [InfoGivers Overview](InfoGivers)