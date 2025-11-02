# InfoGivers

InfoGivers are modular data collection definitions that can query various game systems and provide numeric outputs for priority calculations. They are the core building blocks that allow the Autonomy system to understand the current state of your colony.

## UI Access

You can monitor InfoGiver values through the **History tab** in the main game interface:

1. Open the **History tab** (usually accessible via the bottom menu)
2. Click the **Autonomy** sub-tab to view the system overview
3. Use the context selection buttons to filter results:
   - **Select Pawn**: View InfoGiver values for a specific colonist
   - **Select Room**: View InfoGiver values for a specific room or area
   - **InfoGiver InfoCards**: Open detailed InfoGiver configuration window

### Context-Sensitive Viewing

When you select a specific pawn or room, the InfoGiver values shown will be:
- **Pawn Context**: Values relevant to that specific pawn (individualized data, location-based data for their current position)
- **Room Context**: Values for items, pawns, and conditions in that specific room
- **Outside Context**: Values for areas that are not inside any room structure
- **Global Context** (default): Colony-wide average values across all areas and pawns

## Overview

InfoGivers use different **source types** to collect data from specific game systems:

- **[ItemCount](InfoGiver-ItemCount)** - Count items and resources in stockpiles
- **[PawnCount](InfoGiver-PawnCount)** - Count pawns meeting specific criteria  
- **[PawnStat](InfoGiver-PawnStat)** - Get individual pawn statistics
- **[PawnNeed](InfoGiver-PawnNeed)** - Get individual pawn needs (hunger, mood, etc.)
- **[ConstructionCount](InfoGiver-ConstructionCount)** - Count construction projects
- **[MapCondition](InfoGiver-MapCondition)** - Assess map-level conditions and threats
- **[Weather](InfoGiver-Weather)** - Evaluate weather conditions

## Basic Structure

All InfoGivers share this basic XML structure:

```xml
<Autonomy.InfoGiverDef>
    <defName>YourInfoGiver</defName>
    <label>Display name</label>
    <description>What this provides</description>
    
    <sourceType>itemCount</sourceType>
    <calculation>sum</calculation>
    
    <!-- Source-specific fields here -->
    
    <filters>
        <!-- Optional filtering -->
    </filters>
</Autonomy.InfoGiverDef>
```

## Calculation Types

| Type | Description |
|------|-------------|
| `Sum` | Add all values together |
| `Avg` | Calculate average of all values |
| `Max` | Return the highest value |
| `Min` | Return the lowest value |
| `Count` | Count number of items |

## Localization and Individualization

InfoGivers now support two powerful new features that allow for context-sensitive data collection:

### Localizable InfoGivers

When `isLocalizable` is set to `true`, the InfoGiver tracks data by location/room. This allows priority givers to react to conditions in the pawn's immediate surroundings rather than the entire map.

**Example: Room-specific filth tracking**
```xml
<Autonomy.InfoGiverDef>
    <defName>RoomFilthLevel</defName>
    <isLocalizable>true</isLocalizable>
    <sourceType>itemCount</sourceType>
    <calculation>Count</calculation>
    <targetItems>
        <li>Filth_Dirt</li>
        <li>Filth_Blood</li>
    </targetItems>
</Autonomy.InfoGiverDef>
```

When queried with a location context, this will return the filth count for that specific room instead of the entire map.

### Individualizable InfoGivers

When `isIndividualizable` is set to `true`, the InfoGiver tracks individual pawn data and calculates each pawn's distance from the group average. This enables priority givers to make decisions based on how a specific pawn compares to others.

**Example: Individual vs average joy levels**
```xml
<Autonomy.InfoGiverDef>
    <defName>ColonyRecreationNeed</defName>
    <isIndividualizable>true</isIndividualizable>
    <sourceType>pawnNeed</sourceType>
    <calculation>Avg</calculation>
    <targetNeed>Joy</targetNeed>
</Autonomy.InfoGiverDef>
```

When queried with a pawn context and distance request, this will return how far the pawn's joy level is from the colony average.

### Supported Source Types

| Feature | ItemCount | PawnCount | PawnStat | PawnNeed | Construction | MapCondition | Weather |
|---------|-----------|-----------|----------|----------|--------------|--------------|---------|
| **Localizable** | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Individualizable** | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |

## Test Examples

The mod includes several test InfoGivers that demonstrate the localized and individualized features:

### TestRoomTemperature
- **Type**: Localizable InfoGiver  
- **Purpose**: Tracks temperature comfort per room
- **Usage**: Enables pawns to react differently based on their current room's temperature
- **Example**: Colonists might prioritize recreation in comfortable rooms over cold ones

### TestIndividualMood  
- **Type**: Individualizable InfoGiver
- **Purpose**: Tracks each pawn's mood individually
- **Usage**: Allows personalized work assignment based on individual mood vs colony average
- **Example**: Happy pawns get more demanding tasks, sad pawns get lighter workloads

### Associated PriorityGivers
- **TestRoomJoyPriority**: Uses localized temperature data to adjust recreation priority by room
- **TestIndividualMoodPriority**: Uses individualized mood data to adjust cleaning priority based on personal mood variance

These examples show how to request specific data types using the `requestLocalizedData`, `requestIndividualData`, and `requestDistanceFromGlobal` flags in PriorityConditions.

## Advanced Features

- **Dynamic Target Amounts** - Scale calculations based on other InfoGivers
- **Advanced Filtering** - Complex conditions for precise data collection
- **Mod Compatibility** - Uses ThingCategoryDefs for automatic mod support
- **Performance Optimized** - Intelligent caching and efficient queries

---

*Click on any source type above to see detailed documentation and examples.*