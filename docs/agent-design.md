# EcoSim Agent Design

## Overview
Agents are the core entities in the ecosystem simulation, each equipped with a neural network for decision-making. They exhibit fully emergent behavior and can dynamically fill any ecological role (herbivore, carnivore, omnivore) based on survival pressures and available resources.

## Neural Network Architecture

### Input System (55 Total Inputs)

#### Self-Status Inputs (7 inputs)
```typescript
interface SelfStatusInputs {
  energy: number;        // 0-1 (current energy / max energy)
  size: number;          // 0-1 (normalized agent size)
  health: number;        // 0-1 (current health state)
  age: number;           // 0-1 (normalized lifetime)
  temperature: number;   // 0-1 (current world temperature)
  season: number;        // 0-1 (seasonal progression)
  timeOfDay: number;     // 0-1 (24-hour cycle)
}
```

#### Vision System - Radar Sectors (48 inputs)

**Radar Configuration:**
- **Sector Count**: 8 sectors (UI adjustable)
- **Vision Range**: Configurable distance (UI adjustable)
- **Vision Angle**: Configurable cone angle in degrees (UI adjustable)

**Each Sector Contains Nearest Object (6 inputs per sector):**
```typescript
interface SectorInput {
  hasObject: number;     // 0 or 1 (object present in sector)
  distance: number;      // 0-1 (normalized to vision range)
  isAgent: number;       // 1 if agent, 0 if not
  isPlant: number;       // 1 if plant, 0 if not  
  relativeSize: number;  // object_size / agent_size (applies to both agents and plants)
  value: number;         // energy potential (plant maturity or agent health)
}
```

**Vision Processing:**
- Divide vision cone into equal angular sectors
- Find nearest object in each sector
- Empty sectors filled with zeros
- No occlusion - agents see through objects

### Output System (4 Total Outputs)

```typescript
interface AgentOutputs {
  moveX: number;         // -1 to 1 (left/right movement)
  moveY: number;         // -1 to 1 (up/down movement)
  speed: number;         // 0 to 1 (movement intensity)
  eat: number;           // 0-1 (intent to eat upon collision)
}
```

**Movement Mechanics:**
- Direction and speed determined by NN outputs
- Eating is an intentional action. If a collision occurs, the `eat` output is checked.
- If the `eat` output is above a threshold (e.g., >0.5), the agent consumes the target.
- This allows the NN to decide whether to eat upon contact, differentiating accidental bumps from intentional consumption.
- Resting = speed output of 0

## Physical Characteristics

### Size System
- **No Size Limits**: Agents can grow arbitrarily large or small
- **Lifetime Changes**: Size changes slowly during agent's lifetime
- **Growth Mechanism**: Size increases when energy surplus is converted to mass
- **Shrinking**: Size decreases during prolonged starvation

### Size Effects on Behavior
```typescript
// Energy requirements scale with size
energyConsumption = baseMetabolism * (size ^ metabolismExponent);

// Movement cost scales with size  
movementCost = baseMovementCost * size * speed * distance;

// Speed capability remains same, but energy cost increases
maxSpeed = baseMaxSpeed; // Same for all sizes
```

## Energy & Metabolism

### Energy Sources
**Plant Consumption:**
```typescript
energyGained = plantSize * plantMaturity * plantEnergyDensity;
```

**Agent Consumption:**
```typescript
energyGained = targetAgent.currentEnergy * energyTransferEfficiency;
// energyTransferEfficiency: 0.6-0.8 (UI adjustable)
```

### Metabolism System
- **Base Metabolism**: Continuous energy drain for survival
- **Size Scaling**: Larger agents require more energy per time unit
- **Movement Cost**: Energy expenditure based on size, speed, and distance
- **Environmental Stress**: Extreme temperatures increase energy consumption

### Starvation Mechanics
```typescript
// Larger agents are more vulnerable to starvation
starvationRate = baseStarvationRate * (size ^ starvationExponent);
// Death occurs when energy reaches 0 and starvation timer expires
```

## Reproduction System

### Asexual Reproduction
- **Trigger**: Energy exceeds reproduction threshold relative to agent size
- **Energy Cost**: Significant portion of current energy (50-80%, UI adjustable)
- **Offspring**: Spawns nearby with small initial size
- **Genetic Inheritance**: NN weights copied with random mutations

### Mutation System
```typescript
interface MutationConfig {
  mutationRate: number;      // Probability of weight mutation
  mutationStrength: number;  // Magnitude of weight changes
  structuralMutation: number; // Chance of NN structure changes
}
```

## Role Emergence

### Dynamic Role Filling
- **No Fixed Roles**: Agents not pre-assigned as herbivore/carnivore
- **Survival Pressure**: Food scarcity drives behavioral adaptation
- **Emergent Strategies**: Role specialization emerges through:
  - Size optimization for available food sources
  - Behavioral patterns that maximize survival
  - Natural selection favoring successful strategies

### Natural Constraints
- **Size-Prey Relationships**: Larger agents more effective against smaller targets
- **Energy Efficiency**: Hunting vs foraging success rates vary by agent size
- **Resource Competition**: Limited plants force dietary diversification
- **Mobility Trade-offs**: Size affects movement efficiency and energy costs

## Behavioral Mechanics

### Decision Making
- **Pure NN Control**: All decisions made by neural network
- **No Hardcoded Behaviors**: No pre-programmed hunting, foraging, or social patterns
- **Emergent Priorities**: Agents develop their own priority systems through evolution
- **Real-time Adaptation**: Immediate response to environmental changes

### No Memory System
- **Stateless Decisions**: Agents make decisions based only on current inputs
- **No Learning**: No within-lifetime learning or memory of past events
- **Reactive Behavior**: Pure stimulus-response based on current situation

## Adjustable Parameters (UI Configurable)

### Vision System
- Sector count (default: 8)
- Vision range distance
- Vision cone angle

### Neural Network
- Hidden layer count
- Layer width/density
- Activation functions

### Physical Properties
- Base metabolism rate
- Metabolism scaling exponent
- Movement cost scaling
- Size change rate

### Reproduction
- Energy threshold for reproduction
- Reproduction energy cost
- Mutation rates and strength

### Survival
- Starvation rate scaling
- Energy transfer efficiency
- Base health and aging rates

## Implementation Considerations

### Performance Optimization
- **Spatial Partitioning**: Efficient object detection for vision system
- **NN Batching**: Process multiple agents simultaneously
- **Update Frequency**: Different systems update at different intervals

### Emergent Behavior Goals
- **Food Web Formation**: Natural predator-prey relationships
- **Niche Specialization**: Size and behavioral optimization
- **Population Dynamics**: Boom-bust cycles based on resource availability
- **Adaptive Strategies**: Response to seasonal and environmental changes

### Balancing Philosophy
- **Minimal Constraints**: Let natural selection drive optimization
- **Adjustable Difficulty**: All parameters tunable for different dynamics
- **Emergent Complexity**: Simple rules leading to complex ecosystem behaviors