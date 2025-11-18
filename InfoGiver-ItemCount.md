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
        <includeThingFilters>
            <li>
                <li>Stockpile</li>
            </li>
        </includeThingFilters>
        <excludeThingFilters>
            <li>
                <li>Forbidden</li>
            </li>
        </excludeThingFilters>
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

> You can now reference high-level categories (even `Root`) and the system will automatically include every descendant ThingDef.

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
Describe item filters with include/exclude groups instead of scattered bools.

```xml
<filters>
    <includeThingFilters>
        <li>
            <li>Stockpile</li>
            <li>Unforbidden</li>
        </li>
        <li>
            <li>Outside</li>
            <li>Deteriorable</li>
        </li>
    </includeThingFilters>
    <excludeThingFilters>
        <li>
            <li>InContainer</li>
        </li>
    </excludeThingFilters>
</filters>
```

- Each inner `<li>` is an **AND group**. If an item matches any include group it stays; if it matches any exclude group it is removed.
- Groups can target the same item pool differently (e.g., indoor vs outdoor stacks) without copying entire InfoGivers.
- Tags are case-insensitive. Supported tags today:

| Tag | Description |
|-----|-------------|
| `Stockpile` | Item sits in a player stockpile zone |
| `HomeArea` | Item lies inside the home area |
| `NotHomeArea` | Item lies outside the home area |
| `Outside` | Item is outdoors or in an outdoor room |
| `Inside` | Item is indoors (roofed room) |
| `Deteriorable` | Item can deteriorate due to weather |
| `NonDeteriorable` | Item does not deteriorate |
| `Forbidden` | Item is forbidden to the colony |
| `Unforbidden` | Item is allowed |
| `InContainer` | Item is inside a container, shelf, or storage building |
| `NotInContainer` | Item is on the map and not stored |

> Legacy bools such as `<stockpileOnly>` or `<excludeForbidden>` are still parsed for backwards compatibility **only when no filter groups are defined**.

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
        <includeThingFilters>
            <li>
                <li>Stockpile</li>
                <li>Unforbidden</li>
            </li>
        </includeThingFilters>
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
        <includeThingFilters>
            <li>
                <li>Stockpile</li>
                <li>Unforbidden</li>
            </li>
        </includeThingFilters>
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
- **Tag groups with `Stockpile` + `Unforbidden`** to focus on usable resources
- **Combine `Outside` + `Deteriorable`** to watch for weather-exposed resources
- **Exclude `InContainer`** when you only care about items actually sitting on the map
- **Use dynamic target amounts** to scale with colony growth
- **Return as percentage** when comparing against target amounts

---

**Next:** [PawnCount InfoGivers](InfoGiver-PawnCount) | **Back to:** [InfoGivers Overview](InfoGivers)