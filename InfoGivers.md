# InfoGivers

InfoGivers are modular data collection definitions that can query various game systems and provide numeric outputs for priority calculations. They are the core building blocks that allow the Autonomy system to understand the current state of your colony.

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
| `sum` | Add all values together |
| `average` | Calculate average of all values |
| `maximum` | Return the highest value |
| `minimum` | Return the lowest value |
| `count` | Count number of items |

## Advanced Features

- **Dynamic Target Amounts** - Scale calculations based on other InfoGivers
- **Advanced Filtering** - Complex conditions for precise data collection
- **Mod Compatibility** - Uses ThingCategoryDefs for automatic mod support
- **Performance Optimized** - Intelligent caching and efficient queries

---

*Click on any source type above to see detailed documentation and examples.*