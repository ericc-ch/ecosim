# EcoSim World Generation Design

## Overview
The world system is the foundation of the ecosystem simulation, managing temporal progression, environmental conditions, and resource availability. It directly influences agent survival difficulty and ecosystem dynamics through seasonal cycles, weather patterns, and plant spawn rates.

## Time & Date System

### Time Structure
- **Year Length**: 365 days
- **Day Length**: 24 hours (accelerated for simulation)
- **Season Length**: ~91 days each (Spring: 91, Summer: 92, Fall: 91, Winter: 91)
- **Time Scale**: Configurable speed multiplier for simulation pacing

### Calendar System
```typescript
interface WorldTime {
  year: number;
  day: number;        // 1-365
  hour: number;       // 0-23
  season: Season;     // Calculated from day
  timeScale: number;  // Simulation speed multiplier
}
```

## Seasonal System

### Season Characteristics
- **Spring (Days 1-91)**
  - Temperature: Moderate (15-20°C base)
  - Plant spawn rate: High (new growth)
  - Weather: Frequent rain, mild storms
  - Agent difficulty: Low-Medium

- **Summer (Days 92-183)**
  - Temperature: Hot (25-35°C base)
  - Plant spawn rate: Medium (growth continues)
  - Weather: Clear skies, occasional thunderstorms
  - Agent difficulty: Medium (heat stress, drought risk)

- **Fall (Days 184-274)**
  - Temperature: Cool (10-18°C base)
  - Plant spawn rate: Low (plants dying/dormant)
  - Weather: Windy, frequent rain
  - Agent difficulty: Medium-High (resource scarcity begins)

- **Winter (Days 275-365)**
  - Temperature: Cold (-5-5°C base)
  - Plant spawn rate: Very low (dormancy)
  - Weather: Snow, freezing rain, harsh storms
  - Agent difficulty: High (extreme survival challenge)

## Weather System

### Weather Types
```typescript
enum WeatherType {
  CLEAR = 'clear',
  CLOUDY = 'cloudy',
  RAIN = 'rain',
  STORM = 'storm',
  SNOW = 'snow',
  DROUGHT = 'drought'
}
```

### Weather Properties
- **Temperature Modifier**: -10°C to +15°C from seasonal base
- **Visibility**: Affects agent navigation (0.1x to 1.0x)
- **Movement Speed**: Weather resistance (0.5x to 1.2x)
- **Plant Growth**: Multiplier for spawn rates (0.0x to 2.0x)

### Weather Patterns
- **Duration**: 1-7 days per weather event
- **Transition**: Gradual changes over 2-6 hours
- **Probability**: Season-based weather likelihood tables
- **Intensity**: Scaled effects based on weather severity

## Difficulty Scaling

### Environmental Stress Factors
```typescript
interface EnvironmentalStress {
  temperature: number;    // 0-1 (comfort to lethal)
  foodScarcity: number;   // 0-1 (abundant to none)
  weatherHarshness: number; // 0-1 (mild to extreme)
  dayLength: number;      // Hours of daylight
}
```

### Difficulty Calculation
```
totalDifficulty = (temperature * 0.3) + 
                 (foodScarcity * 0.4) + 
                 (weatherHarshness * 0.2) + 
                 (daylightPenalty * 0.1)
```

### Agent Impact
- **Energy Drain**: Higher difficulty = faster energy depletion
- **Movement Cost**: Weather affects locomotion efficiency
- **Reproduction**: Stress reduces breeding success rates
- **Health**: Extreme conditions cause direct damage

## Plant System

### Plant Lifecycle
```typescript
interface Plant {
  size: number;          // 0-1 (affects energy yield and visibility)
  maturity: number;      // 0-1 (affects energy density)
  age: number;           // Time since spawning
  maxAge: number;        // When plant dies naturally
  position: Vector2;     // World coordinates
  soilNutrients: number; // Local soil quality affecting growth
}
```

### Plant Death & Decay
- **Natural Death**: Plants die when reaching maxAge
- **Old Plant Removal**: Dead plants are removed from world
- **Soil Nutrient Consumption**: Living plants gradually deplete local soil nutrients
- **Soil Recovery**: Nutrients slowly regenerate over time when plants are removed

### Base Spawn Rates (Limited by Soil Nutrients)
- **Spring**: 2.0x multiplier (growth explosion)
- **Summer**: 1.2x multiplier (sustained growth)
- **Fall**: 0.6x multiplier (decline begins)
- **Winter**: 0.1x multiplier (dormancy/death)

### Weather Modifiers
- **Rain**: +50% plant spawn rate
- **Drought**: -80% plant spawn rate
- **Snow**: -90% plant spawn rate
- **Clear/Sunny**: +20% plant spawn rate

### Soil Nutrient System
```typescript
interface SoilRegion {
  nutrients: number;        // 0-1 (current nutrient level)
  maxNutrients: number;     // Maximum nutrients for this region
  depletionRate: number;    // How fast plants consume nutrients
  recoveryRate: number;     // How fast nutrients regenerate
  plantCount: number;       // Current plants in region
}
```

### Plant Spawn Limitations
- **Nutrient Cap**: New plants cannot spawn if soil nutrients too low
- **Carrying Capacity**: Maximum plants per region based on soil quality
- **Resource Competition**: Plants compete for limited soil nutrients
- **Growth Constraints**: Plant size and maturity limited by available nutrients

### Plant Size Variation
- **Size Range**: Plants spawn with variable sizes (affects energy yield)
- **Growth Potential**: Larger plants provide more energy when consumed
- **Visibility**: Larger plants more visible to agents in radar vision
- **Nutrient Cost**: Larger plants consume more soil nutrients

### Spawn Mechanics
```typescript
interface PlantSpawnConfig {
  baseRate: number;           // Plants per hour base
  seasonalMultiplier: number; // Season modifier
  weatherMultiplier: number;  // Weather modifier
  soilNutrients: number;      // Current soil nutrients (0-1)
  carryingCapacity: number;   // Max plants based on soil quality
  plantSizeRange: [number, number]; // Min/max plant sizes
}

// Spawn only if:
// 1. soilNutrients > minimumNutrientsToSpawn
// 2. currentPlants < carryingCapacity
// 3. Random spawn rate check passes
```

## World State Management

### Core World State
```typescript
interface WorldState {
  time: WorldTime;
  weather: WeatherState;
  temperature: number;
  difficulty: EnvironmentalStress;
  plantSpawnRate: number;
  soilRegions: SoilRegion[];
  plants: Plant[];
  agents: Agent[];
}
```

### Update Cycle
1. **Time Progression**: Advance time based on timeScale
2. **Season Calculation**: Determine current season from day
3. **Weather Updates**: Process weather transitions and effects
4. **Temperature Calculation**: Base + seasonal + weather modifiers
5. **Difficulty Assessment**: Calculate environmental stress factors
6. **Plant Lifecycle**: Age plants, remove dead plants, update soil nutrients
7. **Soil Recovery**: Regenerate nutrients in regions with fewer plants
8. **Plant Spawning**: Apply spawn rate modifiers and spawn plants (if soil allows)
9. **Region Updates**: Update local conditions per map region

## Adjustable Parameters (UI Configurable)

### Time System
- Year length (days)
- Day length (hours)
- Time scale multiplier
- Season lengths

### Weather System
- Weather transition duration
- Weather intensity scaling
- Temperature modifier ranges
- Weather probability tables

### Plant System
- Base spawn rates per season
- Weather spawn modifiers
- Plant size ranges
- Plant lifespan ranges
- Soil nutrient capacity
- Soil recovery rates
- Nutrient depletion rates

### Difficulty Scaling
- Environmental stress weights
- Temperature comfort ranges
- Energy drain multipliers
- Movement cost scaling

### Performance
- Update frequencies for different systems
- Spatial partitioning resolution
- Maximum entities per region