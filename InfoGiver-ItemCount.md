# InfoGiver: ItemCount

The **ItemCount** source type counts items and resources in your colony, making it perfect for monitoring stockpile levels and resource availability.

## Example Usage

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

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What this InfoGiver counts and how</description>
```

## InfoGiver Data
Specify the sourceType as `itemCount` and choose a calculation method like `sum`, `avg`, `max`, or `min`.
```xml
<sourceType>itemCount</sourceType>
<calculation>sum</calculation>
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

**Prefer categories** They often are more mod compatible

## Common Categories

| Category | What it includes |
|----------|------------------|
| `FoodMeals` | All prepared meals |
| `FoodRaw` | Raw food ingredients |
| `StoneBlocks` | All stone block types |
| `Textiles` | Cloth, leather, etc. |
| `Medicine` | All medicine types |
| `Drugs` | All drug types |

You can find all categories in the `Debug logging menu` in RimWorld, under `Def Names` > `ThingCategoryDef`, or in the folders of mods and base game data.

## Filters (Optional)
Apply filters to refine what gets counted:
```xml
<filters>
    <stockpileOnly>true</stockpileOnly>        <!-- Only count items in stockpiles -->
    <excludeForbidden>true</excludeForbidden>  <!-- Don't count forbidden items -->
</filters>
```

## Dynamic Target Amount (Optional)
Scale the count based on colony size:
```xml
<targetAmountSource>
    <infoDefName>ColonySize</infoDefName> <!-- You can use other InfoGivers -->
    <multiplier>50</multiplier>  <!-- 50 steel per colonist -->
    <offset>100</offset>         <!-- Plus 100 base amount -->
</targetAmountSource>
<returnAsPercentage>true</returnAsPercentage> <!-- Return count as percentage of target amount -->
```

## Complete Examples

### Example 1: Steel Counter
```xml
<Autonomy.InfoGiverDef>
    <defName>ColonySteelCount</defName>
    <label>Colony steel count</label>
    <description>Counts all steel in stockpiles</description>
    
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

### Example 2: Meal Shortage Detector
```xml
<Autonomy.InfoGiverDef>
    <defName>MealShortage</defName>
    <label>Meal shortage level</label>
    <description>Returns percentage of meal needs met</description>
    
    <sourceType>itemCount</sourceType>
    <calculation>sum</calculation>
    
    <targetCategories>
        <li>FoodMeals</li>
    </targetCategories>
    
    <filters>
        <stockpileOnly>true</stockpileOnly>
        <excludeForbidden>true</excludeForbidden>
    </filters>
    
    <!-- Dynamic scaling: 10 meals per colonist -->
    <targetAmountSource>
        <infoDefName>ColonySize</infoDefName>
        <multiplier>10</multiplier>
        <offset>5</offset> <!-- Plus 5 base meals -->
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