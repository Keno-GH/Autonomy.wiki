# SkillGiver System

## Overview

The SkillGiver system provides skill-based priority adjustments for work types. It evaluates a pawn's skill level in relevant skills and adjusts work priorities accordingly. This is similar to the PassionGiver system but based on actual skill levels rather than passion.

## Key Features

- **Skill-based Priority**: Adjusts work priority based on a pawn's skill level
- **Two Calculation Modes**:
  - **none**: Direct skill level evaluation (default)
  - **order**: Competitive ranking against colony members
- **Personality Integration**: Supports personality-based multipliers (via RimPsyche)
- **Flexible Targeting**: Can target specific skills and work types, or use "All" for universal application
- **Deduplication**: Ensures each SkillGiver applies only once per worktype, even if multiple skills match
- **Interpolation**: Smoothly interpolates priority values within skill level ranges

## How It Works

### Evaluation Process

1. **For each WorkType**: The system checks if the WorkType has relevant skills
2. **Skill Matching**: It finds SkillGivers that target:
   - The current WorkType (or "All" work types)
   - Any of the WorkType's relevant skills (or "All" skills)
3. **Once Per WorkType**: Each SkillGiver applies only once, even if multiple skills match
4. **Priority Calculation**: 
   - Gets the pawn's skill level in the matched skill
   - **If calculation is "none"** (default):
     - Finds the matching priority range for that skill level
     - Uses interpolation within the range
     - **If calculation is "order"**:
         - Compares pawn's skill against all capable colonists
         - Maps the pawn's rank to one of the SkillGiver's configured `priorityRanges` (best ranks select higher ranges, worst ranks select lower ranges)
         - Uses the pawn's skill level (within the selected range) to interpolate the final priority
   - Applies personality multipliers if configured
5. **Result**: Returns adjusted priority value

### Graceful Handling

- **No Skills**: If a WorkType has no relevant skills, the SkillGiver is skipped
- **No Match**: If no skills match the SkillGiver's targets, it's skipped
- **Deduplication**: Uses unique keys to prevent duplicate applications

## XML Definition Structure

```xml
<Autonomy.SkillGiverDef>
    <defName>UniqueDefName</defName>
    <label>Display Label</label>
    <description>Description of what this does</description>
    <isUrgent>false</isUrgent>
    
    <!-- Calculation Type (optional, defaults to "none") -->
    <calculation>none</calculation>      <!-- none = standard skill levels, order = competitive ranking -->

    <!-- Target Skills -->
    <targetSkills>
        <li>Construction</li>      <!-- Specific skill -->
        <!-- OR -->
        <li>All</li>               <!-- All skills -->
    </targetSkills>

    <!-- Target Work Types -->
    <targetWorkTypes>
        <li>Construction</li>      <!-- Specific work type -->
        <!-- OR -->
        <li>All</li>               <!-- All work types -->
    </targetWorkTypes>

    <!-- Optional: Personality Conditions -->
    <conditions>
        <li>
            <type>personalityOffset</type>
            <personalityDefName>Rimpsyche_Openness</personalityDefName>
            <personalityMultipliers>
                <li>
                    <personalityRange>-1.0~-0.3</personalityRange>
                    <multiplier>1.2</multiplier>
                </li>
                <li>
                    <personalityRange>0.3~1.0</personalityRange>
                    <multiplier>0.8</multiplier>
                </li>
            </personalityMultipliers>
        </li>
    </conditions>

    <!-- Priority Ranges -->
    <priorityRanges>
        <li>
            <skillLevelRange>0~4</skillLevelRange>
            <priority>-5~0</priority>
            <description>Very low skill</description>
        </li>
        <li>
            <skillLevelRange>5~9</skillLevelRange>
            <priority>0~5</priority>
            <description>Low skill</description>
        </li>
        <li>
            <skillLevelRange>10~14</skillLevelRange>
            <priority>5~15</priority>
            <description>Average skill</description>
        </li>
        <li>
            <skillLevelRange>15~19</skillLevelRange>
            <priority>15~20</priority>
            <description>High skill</description>
        </li>
        <li>
            <skillLevelRange>20~999</skillLevelRange>
            <priority>20~20</priority>
            <description>Perfect skill</description>
        </li>
    </priorityRanges>
</Autonomy.SkillGiverDef>
```

## Field Reference

### Core Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `defName` | string | Yes | Unique identifier for this SkillGiver |
| `label` | string | Yes | Display name |
| `description` | string | Yes | Description of what this does |
| `isUrgent` | bool | No | If true, evaluates every 400 ticks instead of 2000. Also affects "order" calculation by excluding resting pawns |
| `calculation` | SkillCalculationType | No | How to calculate priority: "none" (default, uses skill levels) or "order" (competitive ranking) |

### Targeting Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `targetSkills` | List<string> | Yes | Skills to check. Use "All" for all skills, or specific skill defNames |
| `targetWorkTypes` | List<string> | Yes | Work types to affect. Use "All" for all work types, or specific work type defNames |

### Priority Ranges

Each `priorityRanges` entry defines how skill levels map to priority values:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `skillLevelRange` | string | Yes | Range of skill levels (format: "min~max") |
| `priority` | string | Yes | Priority to assign (format: "min~max" or single value) |
| `description` | string | Yes | Description shown to player |

### Personality Conditions

Optional conditions that multiply the final priority based on personality traits (requires RimPsyche):

| Field | Type | Description |
|-------|------|-------------|
| `type` | ConditionType | Must be `personalityOffset` |
| `personalityDefName` | string | DefName of the personality trait (e.g., "Rimpsyche_Openness") |
| `personalityMultipliers` | List | List of personality ranges and their multipliers |

Each personality multiplier entry:

| Field | Type | Description |
|-------|------|-------------|
| `personalityRange` | string | Range of personality values (format: "-1.0~1.0") |
| `multiplier` | float | Multiplier to apply to priority |

## Calculation Types


### none (Default)

The standard calculation mode that uses skill levels directly:

- Evaluates the pawn's actual skill level
- Matches it against defined `priorityRanges`
- Uses interpolation within ranges for smooth transitions
- Good for general skill-based prioritization

**Use when**: You want straightforward skill-based priorities (e.g., "skilled pawns get priority")

### order (Competitive Ranking)

A competitive calculation mode that ranks pawns against each other:

- Compares the pawn's skill against **all capable colonists** for that work type
- Filters out:
    - Downed pawns (always)
    - Resting pawns (if `isUrgent` is true)
    - Pawns incapable of the work type
- Calculates rank-based priority:
    - **Best pawn**: Mapped to the highest priority range (value depends on `priorityRanges`)
    - **Worst pawn**: Mapped to the lowest priority range (value depends on `priorityRanges`)
    - **Others**: Mapped to intermediate ranges according to rank; the final value is interpolated within the selected range using the pawn's skill level
    - **Above/below average**: Determined by which range the pawn's rank maps to
    - Maps the pawn's rank to the defined `priorityRanges` (single-value or multi-value ranges work for both calculation types)

**Use when**: You want competitive/cooperative behavior where the best skilled pawns get priority (e.g., "let the expert handle this")

**Note**: If only one pawn is capable, returns neutral priority (0).

## Examples

### Basic Skill-Based Priority

```xml
<Autonomy.SkillGiverDef>
    <defName>ConstructionSkillBasic</defName>
    <label>Construction skill priority</label>
    <description>Prioritizes construction based on skill level</description>
    <isUrgent>false</isUrgent>

    <targetSkills>
        <li>Construction</li>
    </targetSkills>

    <targetWorkTypes>
        <li>Construction</li>
    </targetWorkTypes>

    <priorityRanges>
        <li>
            <skillLevelRange>0~5</skillLevelRange>
            <priority>-10</priority>
            <description>Poor construction skills</description>
        </li>
        <li>
            <skillLevelRange>6~15</skillLevelRange>
            <priority>0</priority>
            <description>Average construction skills</description>
        </li>
        <li>
            <skillLevelRange>16~20</skillLevelRange>
            <priority>10</priority>
            <description>Excellent construction skills</description>
        </li>
    </priorityRanges>
</Autonomy.SkillGiverDef>
```

### Universal Skill Priority with Personality

```xml
<Autonomy.SkillGiverDef>
    <defName>GeneralSkillSpecialPriority</defName>
    <label>General skill special priority</label>
    <description>Adjusts work priority based on pawn's skill associated with worktype</description>
    <isUrgent>false</isUrgent>

    <targetSkills>
        <li>All</li>
    </targetSkills>

    <targetWorkTypes>
        <li>All</li>
    </targetWorkTypes>

    <conditions>
        <li>
            <type>personalityOffset</type>
            <personalityDefName>Rimpsyche_Openness</personalityDefName>
            <personalityMultipliers>
                <li>
                    <personalityRange>-1.0~-0.3</personalityRange>
                    <multiplier>1.2</multiplier>
                </li>
                <li>
                    <personalityRange>0.3~1.0</personalityRange>
                    <multiplier>0.8</multiplier>
                </li>
            </personalityMultipliers>
        </li>
    </conditions>

    <priorityRanges>
        <li>
            <skillLevelRange>0~4</skillLevelRange>
            <priority>-5~0</priority>
            <description>I have very low skill in this area</description>
        </li>
        <li>
            <skillLevelRange>5~9</skillLevelRange>
            <priority>0~5</priority>
            <description>I have low skill in this area</description>
        </li>
        <li>
            <skillLevelRange>10~14</skillLevelRange>
            <priority>5~15</priority>
            <description>I have average skill in this area</description>
        </li>
        <li>
            <skillLevelRange>15~19</skillLevelRange>
            <priority>15~20</priority>
            <description>I have high skill in this area</description>
        </li>
        <li>
            <skillLevelRange>20~999</skillLevelRange>
            <priority>20~20</priority>
            <description>I have perfect skill in this area</description>
        </li>
    </priorityRanges>
</Autonomy.SkillGiverDef>
```

### Competitive/Order-Based Priority

```xml
<Autonomy.SkillGiverDef>
    <defName>GeneralSkillCompetitivePriority</defName>
    <label>General skill competitive priority</label>
    <description>Adjusts work priority based on pawn's skill rank compared to other capable colonists</description>
    <isUrgent>false</isUrgent>
    <calculation>order</calculation>

    <targetSkills>
        <li>All</li>
    </targetSkills>

    <targetWorkTypes>
        <li>All</li>
    </targetWorkTypes>

    <conditions>
        <li>
            <type>personalityOffset</type>
            <personalityDefName>Rimpsyche_Competitiveness</personalityDefName>
            <personalityMultipliers>
                <li>
                    <personalityRange>-1.0~-0.1</personalityRange>
                    <multiplier>0.0</multiplier> <!-- Disabled for cooperatives -->
                </li>
                <li>
                    <personalityRange>0.1~1.0</personalityRange>
                    <multiplier>1</multiplier>  <!-- Enabled for competitive pawns -->
                </li>
            </personalityMultipliers>
        </li>
    </conditions>

    <!-- Note: priorityRanges are used to map rank to priority in order calculation -->
    <priorityRanges>
        <li>
            <skillLevelRange>0~20</skillLevelRange>
            <priority>0</priority>
            <description>Rank-based priority</description>
        </li>
    </priorityRanges>
</Autonomy.SkillGiverDef>
```

**How this works:**
- The pawn's rank among capable colonists is used to pick one of the SkillGiver's `priorityRanges` (best ranks pick higher ranges)
- The final priority is then interpolated within that selected range using the pawn's skill level
- Personality multipliers can scale or disable the effect (e.g., multiplier 0 disables for cooperative pawns)
- Great for competitive pawns who want experts to handle tasks, but configurable by XML ranges

## Implementation Details

### Code Architecture

The SkillGiver system consists of:

1. **SkillGiverDef** (AutonomyDefs.cs): Main definition class
2. **SkillPriorityRange** (AutonomyDefs.cs): Maps skill levels to priorities
3. **EvaluateSkillPriorityForWorkType** (WorkPriorityAssignmentSystem.cs): Evaluation logic
4. **EvaluateSkillPersonalityMultiplier** (WorkPriorityAssignmentSystem.cs): Personality multiplier logic

### Evaluation Flow

```
For each WorkType:
├─ Check if WorkType has relevant skills
│  └─ If no skills, skip
├─ For each SkillGiver:
│  ├─ Check if targets this WorkType
│  ├─ Check if any WorkType skills match SkillGiver targets
│  ├─ If match found:
│  │  ├─ Get pawn's skill level
│  │  ├─ Find matching priority range
│  │  ├─ Calculate base priority
│  │  ├─ Apply personality multiplier
│  │  ├─ Check for deduplication
│  │  └─ Add result to priority list
│  └─ Break after first match (once per WorkType)
└─ Return all results
```

### Deduplication Strategy

- Uses unique keys: `"Skill_{skillGiverDefName}_{workTypeDefName}"`
- Prevents same SkillGiver from applying multiple times to same WorkType
- Marks duplicate applications as "IsDeduplication" for debugging

## Best Practices

### General

1. **Skill Level Ranges**: Use overlapping ranges to ensure all skill levels are covered
2. **Priority Values**: Use reasonable ranges (-20 to +20 is typical)
3. **"All" Target**: Use sparingly, as it applies to all matching work types
4. **Personality Multipliers**: Keep multipliers between 0.5 and 2.0 for balanced gameplay
5. **Testing**: Test with pawns of varying skill levels to verify behavior

### Choosing Calculation Type

**Use `calculation="none"`** when:
- You want direct skill-based priorities
- Skills levels should directly impact priority
- You want fine control with priority ranges
- Example: "Pawns with construction 15+ get priority"

**Use `calculation="order"`** when:
- You want competitive/cooperative behavior
- Best skilled pawns should always get priority
- You want dynamic rankings that adjust as colonists arrive
- You want to combine with personality traits (e.g., only competitive pawns)
- Example: "Let the expert surgeon handle critical operations"

### Combining Both Types

You can define multiple SkillGivers with different calculations for different purposes:

```xml
<!-- Cooperative pawns use skill-based -->
<Autonomy.SkillGiverDef>
    <defName>CooperativeSkills</defName>
    <calculation>none</calculation>
    <conditions>
        <!-- Enable for cooperative pawns -->
    </conditions>
</Autonomy.SkillGiverDef>

<!-- Competitive pawns use ranking -->
<Autonomy.SkillGiverDef>
    <defName>CompetitiveSkills</defName>
    <calculation>order</calculation>
    <conditions>
        <!-- Enable for competitive pawns -->
    </conditions>
</Autonomy.SkillGiverDef>
```

## Comparison with PassionGiver

| Feature | SkillGiver | PassionGiver |
|---------|------------|--------------|
| Based on | Actual skill level | Passion (Minor/Major) |
| Granularity | Fine (0-20 levels + ranking) | Coarse (3 levels) |
| Changes over time | Yes (as skills improve) | Rarely (passion changes are uncommon) |
| Universal targeting | Yes ("All" skills/worktypes) | Yes ("All" passions) |
| Personality integration | Yes | Yes |
| Calculation modes | 2 (none, order) | 1 (fixed) |
| Competitive ranking | Yes (order mode) | No |

## Notes

- SkillGivers are evaluated at the WorkType level, not WorkGiver level
- Each SkillGiver applies once per WorkType maximum
- The system gracefully handles WorkTypes without relevant skills
- Skill levels are clamped to the defined ranges during interpolation (in `none` mode)
- In `order` mode, `priorityRanges` are used to map rank to priority (the system selects a range based on the pawn's rank percentile)
- In `order` mode with `isUrgent=true`, resting pawns are excluded from comparison
- Debug logging is available for troubleshooting (check the log for "[Autonomy] DEBUG: SkillGiver")

## Technical Details

### Order Calculation Algorithm

When `calculation="order"`:

1. **Collect Capable Pawns**:
   - All spawned free colonists on the map
   - Filter out downed pawns
   - Filter out resting pawns (if `isUrgent=true`)
   - Filter out pawns incapable of the work type
   - Get each pawn's skill level in the matched skill

2. **Rank Pawns**:
   - Sort by skill level (descending)
   - Find current pawn's rank (0-based index)

3. **Calculate Priority**:
    - Map the pawn's rank to a percentile: rankPercentile = rank / (totalPawns - 1)
    - Convert percentile to a `priorityRanges` index by inverting percentile so best rank selects the highest range:
      rangeIndex = clamp( int((1 - rankPercentile) * (priorityRanges.Count - 1)), 0, priorityRanges.Count-1 )
    - Select the `priorityRanges[rangeIndex]` and compute the final priority by interpolating inside that range using the pawn's skill level (via `GetInterpolatedPriority` in code)
    - If only one capable pawn: return the midpoint of the priority ranges (or 0 if none defined)

4. **Special Cases**:
   - Only one capable pawn: Return 0 (neutral)
   - Pawn not in list: Return 0 (shouldn't happen)

5. **Apply Personality**: Multiply final priority by personality multipliers
