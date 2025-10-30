# InfoGiver: ItemCount

The **ItemCount** source type counts items and resources in your colony, making it perfect for monitoring stockpile levels and resource availability.

## Basic Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>SteelCount</defName>
    <label>Steel stockpile count</label>
    <description>Counts steel available in stockpiles</description>
    
    <sourceType>itemCount</sourceType>
    <calculation>sum</calculation>
    
    <targetItems>
        <li>Steel</li>
    </targetItems>
    
    <filters>
        <stockpileOnly>true</stockpileOnly>
        <excludeForbidden>true</excludeForbidden>
    </filters>
</Autonomy.InfoGiverDef>
```

## Targeting Items

### Using Specific Items (targetItems)
List specific ThingDef names:
```xml
<targetItems>
    <li>Steel</li>
    <li>WoodLog</li>
    <li>Stone</li>
</targetItems>
```

### Using Categories (Recommended)
Use ThingCategoryDefs for better mod compatibility:
```xml
<targetCategories>
    <li>FoodMeals</li>        <!-- All meal types -->
    <li>StoneBlocks</li>      <!-- All stone block types -->
    <li>Textiles</li>         <!-- All fabric types -->
</targetCategories>
```

**Why categories?** They automatically include items from mods without needing patches!

## Common Categories

| Category | What it includes |
|----------|------------------|
| `FoodMeals` | All prepared meals |
| `FoodRaw` | Raw food ingredients |
| `StoneBlocks` | All stone block types |
| `Textiles` | Cloth, leather, etc. |
| `Medicine` | All medicine types |
| `Drugs` | All drug types |

## Filters

### Basic Filters
```xml
<filters>
    <stockpileOnly>true</stockpileOnly>        <!-- Only count items in stockpiles -->
    <excludeForbidden>true</excludeForbidden>  <!-- Don't count forbidden items -->
</filters>
```

### Dynamic Target Amount
Scale the count based on colony size:
```xml
<targetAmountSource>
    <infoDefName>ColonySize</infoDefName>
    <multiplier>50</multiplier>  <!-- 50 steel per colonist -->
    <offset>100</offset>         <!-- Plus 100 base amount -->
</targetAmountSource>
<returnAsPercentage>true</returnAsPercentage>
```

## Complete Examples

### Example 1: Meal Counter
```xml
<Autonomy.InfoGiverDef>
    <defName>ColonyMealCount</defName>
    <label>Colony meal count</label>
    <description>Counts all types of meals in stockpiles</description>
    
    <sourceType>itemCount</sourceType>
    <calculation>sum</calculation>
    
    <targetCategories>
        <li>FoodMeals</li>
    </targetCategories>
    
    <filters>
        <stockpileOnly>true</stockpileOnly>
        <excludeForbidden>true</excludeForbidden>
    </filters>
</Autonomy.InfoGiverDef>
```

### Example 2: Steel Shortage Detector
```xml
<Autonomy.InfoGiverDef>
    <defName>SteelShortage</defName>
    <label>Steel shortage level</label>
    <description>Returns percentage of steel needs met</description>
    
    <sourceType>itemCount</sourceType>
    <calculation>sum</calculation>
    
    <targetItems>
        <li>Steel</li>
    </targetItems>
    
    <filters>
        <stockpileOnly>true</stockpileOnly>
        <excludeForbidden>true</excludeForbidden>
    </filters>
    
    <!-- Dynamic scaling: 100 steel per colonist -->
    <targetAmountSource>
        <infoDefName>ColonySize</infoDefName>
        <multiplier>100</multiplier>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use categories over specific items** for better mod compatibility
- **Enable `stockpileOnly`** to ignore items lying on the ground
- **Use dynamic target amounts** to scale with colony growth
- **Return as percentage** when comparing against target amounts

---

**Next:** [PawnCount InfoGivers](InfoGiver-PawnCount) | **Back to:** [InfoGivers Overview](InfoGivers)