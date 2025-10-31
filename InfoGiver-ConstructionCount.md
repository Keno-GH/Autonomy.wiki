# InfoGiver: ConstructionCount

The **ConstructionCount** source type counts and analyzes construction projects, helping prioritize building materials and construction work based on current and planned projects.

## Example Usage

```xml
<Autonomy.InfoGiverDef>
    <defName>StoneBlockDemand</defName>
    <label>Stone block construction demand</label>
    <description>Estimates stone block demand based on designated construction projects</description>
    
    <sourceType>constructionCount</sourceType>
    <calculation>sum</calculation>
    
    <targetCategories>
        <li>StoneBlocks</li>
    </targetCategories>
    
    <filters>
        <onlyDesignated>true</onlyDesignated>
        <excludeStarted>false</excludeStarted>
    </filters>
</Autonomy.InfoGiverDef>
```

## Metadata
Use an unique defName, descriptive label, and clear description to identify the InfoGiver.
```xml
<defName>YourName.YourInfoGiver</defName> <!-- Make it unique by including your name or mod name -->
<label>Your InfoGiver Label</label> <!-- Keep it very short, as it will be displayed in lists -->
<description>What this InfoGiver counts and analyzes</description>
```

## InfoGiver Data
Specify the sourceType as `constructionCount` and choose appropriate calculation method.
```xml
<sourceType>constructionCount</sourceType>
<calculation>sum</calculation>  <!-- sum, count, avg work well -->
```

## Targeting Materials

### Using Specific Materials (targetItems)
Count projects requiring specific ThingDef materials:
```xml
<targetItems>
    <li>Steel</li>
    <li>WoodLog</li>
    <li>ComponentIndustrial</li>
</targetItems>
```

### Using Categories (Recommended)
Use ThingCategoryDefs for better mod compatibility:
```xml
<targetCategories>
    <li>StoneBlocks</li>      <!-- All stone block types -->
    <li>MetalResources</li>   <!-- Steel, plasteel, etc. -->
    <li>Textiles</li>         <!-- For furniture construction -->
</targetCategories>
```

**Prefer categories** for better mod compatibility with new building materials.

## Construction Filters

### Project Status Filtering
Control which construction projects to include:
```xml
<filters>
    <onlyDesignated>true</onlyDesignated>    <!-- Only designated (not started) -->
    <excludeStarted>false</excludeStarted>   <!-- Include work-in-progress -->
    <onlyFinishable>true</onlyFinishable>    <!-- Only projects that can be completed -->
</filters>
```

### Material Availability Filtering
Filter based on resource availability:
```xml
<filters>
    <requireMaterials>true</requireMaterials>  <!-- Only if materials available -->
    <includeQueued>false</includeQueued>       <!-- Exclude queued in bills -->
</filters>
```

## Common Construction Categories

| Category | What it includes |
|----------|------------------|
| `StoneBlocks` | All stone block types |
| `MetalResources` | Steel, plasteel, gold |
| `Textiles` | Cloth for furniture |
| `WoodTypes` | All wood materials |
| `ComponentsIndustrial` | Advanced components |

## Calculation Methods

| Method | Best For | Example Use |
|--------|----------|-------------|
| `sum` | Total material demand | Resource planning |
| `count` | Number of projects | Workload assessment |
| `avg` | Average project size | Complexity analysis |

## Dynamic Scaling
Scale material counts based on colony needs:
```xml
<targetAmountSource>
    <infoDefName>ColonySize</infoDefName>  <!-- Scale with colony size -->
    <multiplier>50</multiplier>            <!-- 50 units per colonist -->
    <offset>100</offset>                   <!-- Plus 100 base amount -->
</targetAmountSource>
<returnAsPercentage>true</returnAsPercentage>
```

## Complete Examples

### Example 1: Steel Construction Demand
```xml
<Autonomy.InfoGiverDef>
    <defName>SteelConstructionDemand</defName>
    <label>Steel construction demand</label>
    <description>Counts steel needed for all planned construction</description>
    
    <sourceType>constructionCount</sourceType>
    <calculation>sum</calculation>
    
    <targetItems>
        <li>Steel</li>
    </targetItems>
    
    <filters>
        <onlyDesignated>true</onlyDesignated>
        <excludeStarted>false</excludeStarted>
        <requireMaterials>false</requireMaterials>  <!-- Include even if materials unavailable -->
    </filters>
    
    <!-- Scale with colony size -->
    <targetAmountSource>
        <infoDefName>ColonySize</infoDefName>
        <multiplier>200</multiplier>  <!-- 200 steel per colonist target -->
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 2: Active Construction Projects Counter
```xml
<Autonomy.InfoGiverDef>
    <defName>ActiveConstructionCount</defName>
    <label>Active construction projects</label>
    <description>Counts how many construction projects are currently in progress</description>
    
    <sourceType>constructionCount</sourceType>
    <calculation>count</calculation>
    
    <!-- Count all materials/projects -->
    <targetCategories>
        <li>Root</li>  <!-- All materials -->
    </targetCategories>
    
    <filters>
        <onlyDesignated>false</onlyDesignated>
        <excludeStarted>false</excludeStarted>
        <onlyFinishable>true</onlyFinishable>
    </filters>
</Autonomy.InfoGiverDef>
```

### Example 3: Component Construction Bottleneck
```xml
<Autonomy.InfoGiverDef>
    <defName>ComponentBottleneck</defName>
    <label>Component construction bottleneck</label>
    <description>Identifies when components are limiting construction progress</description>
    
    <sourceType>constructionCount</sourceType>
    <calculation>sum</calculation>
    
    <targetItems>
        <li>ComponentIndustrial</li>
        <li>ComponentSpacer</li>
    </targetItems>
    
    <filters>
        <onlyDesignated>true</onlyDesignated>
        <requireMaterials>false</requireMaterials>  <!-- Show demand even without materials -->
    </filters>
    
    <!-- Compare against current component stockpile -->
    <targetAmountSource>
        <infoDefName>ComponentStockpile</infoDefName>  <!-- Another InfoGiver -->
        <multiplier>1</multiplier>
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

### Example 4: Construction Workload Assessment
```xml
<Autonomy.InfoGiverDef>
    <defName>ConstructionWorkload</defName>
    <label>Construction workload level</label>
    <description>Assesses total construction work needed relative to workforce</description>
    
    <sourceType>constructionCount</sourceType>
    <calculation>count</calculation>
    
    <targetCategories>
        <li>Root</li>  <!-- All construction projects -->
    </targetCategories>
    
    <filters>
        <onlyDesignated>true</onlyDesignated>
        <onlyFinishable>true</onlyFinishable>
    </filters>
    
    <!-- Scale by available builders -->
    <targetAmountSource>
        <infoDefName>ConstructionWorkerCount</infoDefName>
        <multiplier>3</multiplier>  <!-- 3 projects per builder maximum -->
    </targetAmountSource>
    <returnAsPercentage>true</returnAsPercentage>
</Autonomy.InfoGiverDef>
```

## Tips

- **Use material categories** for better mod compatibility
- **Include work-in-progress** for accurate resource planning
- **Scale with colony size** for dynamic resource targets
- **Monitor component bottlenecks** as they often limit advanced construction
- **Combine with material stockpile InfoGivers** for supply/demand analysis
- **Filter by finishable projects** to focus on actionable work
- **Consider construction skill availability** when planning priorities

---

**Next:** [MapCondition InfoGivers](InfoGiver-MapCondition) | **Back to:** [InfoGivers Overview](InfoGivers)