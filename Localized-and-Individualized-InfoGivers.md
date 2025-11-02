# Localized and Individualized InfoGivers

The Autonomy system now supports **localized** and **individualized** InfoGivers, allowing for much more sophisticated and context-aware decision making.

## How It Works

InfoGivers can be marked as `isLocalizable="true"` or `isIndividualizable="true"` to enable advanced data collection. However, this extra data is only collected and used when **Priority Givers explicitly request it**.

This design ensures:
- **Performance**: Only InfoGivers that need advanced data actually collect it
- **Flexibility**: Priority Givers can choose when to use localized/individualized data vs global data
- **Optimization**: Minimal overhead for InfoGivers that don't use these features

## Localized InfoGivers

Localized InfoGivers **can** track data by room or location, but only do so when a Priority Giver requests it.

### How It Works

When an InfoGiver has `isLocalizable="true"`:

1. **Capability**: The InfoGiver has the ability to track data by room
2. **On-Demand Collection**: Room-specific data is only collected when a Priority Giver requests it
3. **Request-Based**: Priority Givers specify `requestLocalizedData="true"` in their conditions
4. **Automatic Context**: The system automatically uses the requesting pawn's current location

### Example: Cleaning Priority by Room Filth

```xml
<!-- InfoGiver: CAN track filth per room (but doesn't by default) -->
<Autonomy.InfoGiverDef>
    <defName>RoomFilthLevel</defName>
    <label>Room filth level</label>
    <description>Tracks filth levels, can be localized per room</description>
    
    <sourceType>itemCount</sourceType>
    <calculation>Count</calculation>
    <isLocalizable>true</isLocalizable>  <!-- Enables room tracking capability -->
    
    <targetItems>
        <li>Filth_Dirt</li>
        <li>Filth_Blood</li>
        <li>Filth_Vomit</li>
        <li>Filth_AnimalFilth</li>
    </targetItems>
</Autonomy.InfoGiverDef>

<!-- PriorityGiver: REQUEST room-specific data -->
<Autonomy.PriorityGiverDef>
    <defName>CleanPriorityByRoom</defName>
    <label>Room-specific cleaning priority</label>
    
    <conditions>
        <li>
            <type>infoGiver</type>
            <infoDefName>RoomFilthLevel</infoDefName>
            <calculation>Flat</calculation>
            <infoRange>0~20</infoRange>
            <requestLocalizedData>true</requestLocalizedData>  <!-- Request room data -->
        </li>
    </conditions>
    
    <priorityRanges>
        <li>
            <validRange>0~2</validRange>
            <priority>1</priority>
            <description>Clean room - low priority</description>
        </li>
        <li>
            <validRange>8~20</validRange>
            <priority>4</priority>
            <description>Dirty room - high priority</description>
        </li>
    </priorityRanges>
    
    <targetWorkTypes>
        <li>Cleaning</li>
    </targetWorkTypes>
</Autonomy.PriorityGiverDef>
```

### Use Cases for Localized InfoGivers

- **Room Cleanliness**: Pawns clean dirty rooms first
- **Security Threats**: Guard areas with hostiles nearby
- **Social Interaction**: Prioritize areas with many colonists
- **Construction Needs**: Focus on areas with many unfinished projects

## Individualized InfoGivers

Individualized InfoGivers **can** track each pawn's data separately and calculate how each pawn compares to the group average, but only when requested.

### How It Works

When an InfoGiver has `isIndividualizable="true"`:

1. **Capability**: The InfoGiver can track individual pawn data and calculate distances from averages
2. **On-Demand Collection**: Individual data is only collected when a Priority Giver requests it
3. **Request Options**: Priority Givers can request individual values or distances from global averages
4. **Automatic Context**: The system uses the requesting pawn's identity for personalized results

### Request Types

- `requestIndividualData="true"`: Get the specific pawn's value
- `requestDistanceFromGlobal="true"`: Get how far the pawn is from the group average

### Example: Recreation Priority by Personal Need

```xml
<!-- InfoGiver: CAN track individual joy levels (but doesn't by default) -->
<Autonomy.InfoGiverDef>
    <defName>IndividualColonyRecreationNeed</defName>
    <label>Colony recreation need (individualizable)</label>
    <description>Tracks colony recreation, can be individualized per pawn</description>
    
    <sourceType>pawnNeed</sourceType>
    <calculation>Avg</calculation>
    <isIndividualizable>true</isIndividualizable>  <!-- Enables individual tracking capability -->
    
    <targetNeed>Joy</targetNeed>
    
    <filters>
        <include>
            <li>player</li>
        </include>
    </filters>
</Autonomy.InfoGiverDef>

<!-- PriorityGiver: REQUEST individual comparison data -->
<Autonomy.PriorityGiverDef>
    <defName>RecreationPriorityByPersonalNeed</defName>
    <label>Personal recreation priority</label>
    
    <conditions>
        <li>
            <type>infoGiver</type>
            <infoDefName>IndividualColonyRecreationNeed</infoDefName>
            <calculation>Flat</calculation>
            <infoRange>-1.0~1.0</infoRange>
            <requestDistanceFromGlobal>true</requestDistanceFromGlobal>  <!-- Request distance from average -->
        </li>
    </conditions>
    
    <priorityRanges>
        <li>
            <validRange>0.2~1.0</validRange>
            <priority>1</priority>
            <description>Above average joy - low recreation priority</description>
        </li>
        <li>
            <validRange>-1.0~-0.3</validRange>
            <priority>4</priority>
            <description>Much below average - urgent recreation</description>
        </li>
    </priorityRanges>
    
    <targetWorkTypes>
        <li>Recreation</li>
    </targetWorkTypes>
</Autonomy.PriorityGiverDef>
```

### Understanding Distance Values

For individualized InfoGivers, the distance value represents:

- **Positive**: Pawn is above the group average
- **Negative**: Pawn is below the group average  
- **Zero**: Pawn is at the group average

**Example**: If colony average joy is 0.6, and a pawn has 0.3 joy:
- Distance = 0.3 - 0.6 = -0.3 (below average)
- This pawn would get higher recreation priority

### Use Cases for Individualized InfoGivers

- **Skill-Based Work**: Assign tasks based on relative skill levels
- **Need-Based Care**: Prioritize pawns with below-average needs
- **Balanced Workload**: Distribute tasks based on current workload
- **Personal Optimization**: Adapt priorities to individual pawn characteristics

## Performance and Optimization

### Smart Collection
- **Global Data**: Always collected for all InfoGivers
- **Localized Data**: Only collected when `isLocalizable="true"` AND a Priority Giver requests it
- **Individual Data**: Only collected when `isIndividualizable="true"` AND a Priority Giver requests it

### Request Flags for Priority Conditions

| Flag | Description | When to Use |
|------|-------------|-------------|
| `requestLocalizedData` | Get room-specific data | When you want pawn to react to their immediate surroundings |
| `requestIndividualData` | Get the pawn's personal value | When you want the pawn's own stat/need, not the group's |
| `requestDistanceFromGlobal` | Get distance from group average | When you want to prioritize based on relative position |

**Note**: `requestDistanceFromGlobal` automatically enables `requestIndividualData`.

### Example Use Cases

```xml
<!-- Get pawn's own joy level (not colony average) -->
<requestIndividualData>true</requestIndividualData>

<!-- Get how far pawn's joy is from colony average -->
<requestDistanceFromGlobal>true</requestDistanceFromGlobal>

<!-- Get filth count in pawn's current room -->
<requestLocalizedData>true</requestLocalizedData>
```

## Best Practices

### Localized InfoGivers

1. **Use for Spatial Decisions**: Things that matter based on location
2. **Consider Room Boundaries**: Data is grouped by room, not arbitrary areas
3. **Outside Areas**: Pawns outside any room get "outside" data (-1 room ID)
4. **Filtering**: Apply appropriate filters to avoid counting irrelevant items/pawns

### Individualized InfoGivers

1. **Use for Personal Traits**: Skills, needs, and individual characteristics
2. **Balance Ranges**: Design priority ranges that create meaningful differences
3. **Consider Extremes**: Handle pawns far above/below average appropriately
4. **Pawn Filters**: Only track relevant pawns (usually colonists)

## Migration from Global InfoGivers

Existing InfoGivers continue to work unchanged. To add localization or individualization:

1. **Add the flag**: Set `isLocalizable="true"` or `isIndividualizable="true"`
2. **Update PriorityGivers**: Modify priority ranges to handle new data ranges
3. **Test thoroughly**: Localized/individualized data may have different value ranges

---

*These features enable much more sophisticated colony management by allowing pawns to react to their personal situation and immediate environment.*