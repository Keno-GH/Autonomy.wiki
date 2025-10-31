# InfoGiver: PawnCount

The **PawnCount** source type counts pawns (colonists, prisoners, animals, etc.) that meet specific criteria, perfect for monitoring colony composition and medical needs.

## Example Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>InjuredColonistCount</defName>
    <label>Injured colonist count</label>
    <description>Counts colonists with untended injuries</description>
    
    <sourceType>pawnCount</sourceType>
    <calculation>count</calculation>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <hediffs>
            <li>
                <hediffClass>Hediff_Injury</hediffClass>
                <tendable>true</tendable>
                <hediffTended>false</hediffTended>
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What this InfoGiver counts and how</description>
```

## InfoGiver Data
Specify the sourceType as `pawnCount` and typically use `count` calculation (though `sum`, `avg` also work with numeric fields).
```xml
<sourceType>pawnCount</sourceType>
<calculation>count</calculation>
```

## Filtering Pawns

### Basic Pawn Types
Include or exclude specific pawn categories:
```xml
<filters>
    <include>
        <li>player</li>        <!-- Your colonists -->
        <li>prisoner</li>      <!-- Prisoners -->
        <li>animal</li>        <!-- Animals -->
        <li>guest</li>         <!-- Guests/visitors -->
    </include>
    <exclude>
        <li>dead</li>          <!-- Exclude dead pawns -->
        <li>downed</li>        <!-- Exclude downed pawns -->
    </exclude>
</filters>
```

### Health-Based Filtering
Filter by hediffs (injuries, illnesses, conditions):
```xml
<filters>
    <hediffs>
        <li>
            <hediffClass>Hediff_Injury</hediffClass>    <!-- Injuries -->
            <tendable>true</tendable>                   <!-- Can be treated -->
            <hediffTended>false</hediffTended>         <!-- Not yet treated -->
        </li>
        <li>
            <hediffClass>Hediff_MissingPart</hediffClass> <!-- Missing body parts -->
        </li>
    </hediffs>
</filters>
```

### Skill-Based Filtering
Filter by pawn skills and capabilities:
```xml
<filters>
    <skills>
        <li>
            <skillName>Cooking</skillName>
            <minLevel>8</minLevel>          <!-- Skill level 8+ -->
            <enabled>true</enabled>         <!-- Skill must be enabled -->
        </li>
    </skills>
    <workTypes>
        <li>Doctor</li>                     <!-- Can do medical work -->
        <li>Cook</li>                       <!-- Can cook -->
    </workTypes>
</filters>
```

## Common Hediff Classes

| Hediff Class | What it includes |
|--------------|------------------|
| `Hediff_Injury` | Cuts, bruises, burns, gunshots |
| `Hediff_MissingPart` | Lost limbs, organs |
| `HediffWithComps` | Complex conditions with effects |
| `Hediff_Implant` | Artificial body parts |
| `Hediff_Level` | Addictions, tolerances |

## Common Work Types

| Work Type | Description |
|-----------|-------------|
| `Doctor` | Medical treatment |
| `Cook` | Food preparation |
| `Research` | Research projects |
| `Mining` | Mining operations |
| `Growing` | Farming and planting |

## Complete Examples

### Example 1: Medical Emergency Counter
```xml
<Autonomy.InfoGiverDef>
    <defName>MedicalEmergencyCount</defName>
    <label>Medical emergencies</label>
    <description>Counts colonists needing immediate medical attention</description>
    
    <sourceType>pawnCount</sourceType>
    <calculation>count</calculation>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <hediffs>
            <li>
                <hediffClass>Hediff_Injury</hediffClass>
                <tendable>true</tendable>
                <hediffTended>false</hediffTended>
                <severity>0.5</severity>  <!-- Serious injuries only -->
            </li>
        </hediffs>
    </filters>
</Autonomy.InfoGiverDef>
```

### Example 2: Skilled Cook Counter
```xml
<Autonomy.InfoGiverDef>
    <defName>SkilledCookCount</defName>
    <label>Skilled cooks available</label>
    <description>Counts colonists capable of high-quality cooking</description>
    
    <sourceType>pawnCount</sourceType>
    <calculation>count</calculation>
    
    <filters>
        <include>
            <li>player</li>
        </include>
        <exclude>
            <li>downed</li>
            <li>dead</li>
        </exclude>
        <skills>
            <li>
                <skillName>Cooking</skillName>
                <minLevel>6</minLevel>
                <enabled>true</enabled>
            </li>
        </skills>
        <workTypes>
            <li>Cook</li>
        </workTypes>
    </filters>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use hediff filtering** for medical-related counts
- **Check both skill level and work type** to ensure pawns can actually do the work
- **Exclude downed/dead pawns** for availability counts
- **Set severity thresholds** to focus on serious conditions
- **Combine multiple hediff types** to catch all relevant cases

---

**Next:** [PawnNeed InfoGivers](InfoGiver-PawnNeed) | **Back to:** [InfoGivers Overview](InfoGivers)