# EcoSim UI Design

## 1. High-Level Concept

The user interface is designed to be powerful yet intuitive, providing both a high-level overview and deep, granular control over the simulation.

-   **Layout**: A two-panel layout featuring a main **Simulation Canvas** on the left and a collapsible **Control Panel** sidebar on the right.
-   **Visual Language**:
    -   **Agents**: Rendered as **triangles**. The orientation of the triangle indicates the agent's direction of movement and vision. The triangle's color can be used to represent its energy level (e.g., bright green for high energy, fading to red for low).
    -   **Plants**: Rendered as **circles**. Their size and color vibrancy indicate their maturity and energy value.
-   **Technology Stack**: The design assumes a modern web stack, using a rendering library like **PIXI.js** for the canvas and a component-based framework like **React** or **Svelte** with **TailwindCSS** for the control panel.
-   **Clarity**: All UI controls, especially sliders, will be designed for maximum clarity, featuring always-visible numerical values and sensible step increments (e.g., `0.01` for rates, `1` for counts).

---

## 2. Simulation Canvas (Main View)

The canvas is the interactive window into the simulated world.

-   **Agent Rendering**: Agents are triangles. A small, brighter triangle at the front can serve as a "headlight" to clearly mark the front.
-   **Plant Rendering**: Plants are circles.
-   **Vision Visualization (Toggleable)**:
    -   **Vision Cone**: When enabled, a semi-transparent cone is drawn from the agent's front, showing its field of view.
    -   **Vision Rays**: Within the cone, thin lines (rays) are drawn from the agent to the center of the nearest object in each of its radar sectors. The ray color can signify the object type (e.g., green for a plant, orange for another agent).
-   **Interactivity**:
    -   **Selection**: Clicking an agent on the canvas populates the **Selected Agent Details** section of the Control Panel.
    -   **Camera**: The view supports panning (click-and-drag) and zooming (scroll wheel).

---

## 3. Control Panel (Sidebar)

The sidebar houses all controls and data readouts, organized into collapsible accordion sections for a clean interface.

### 3.1. Live Statistics

This non-collapsible section at the top provides a real-time dashboard of the simulation.

-   **Population Charts**:
    -   A line graph tracking **Agent Population vs. Plant Population** over time.
    -   A pie chart showing the current dietary distribution (e.g., % Herbivores, % Carnivores, % Omnivores), inferred from recent eating habits.
-   **Average Agent Stats**:
    -   A set of read-only fields displaying the current population-wide average for `Energy`, `Health`, `Size`, and `Age`.
-   **Generational Trends**:
    -   A line graph tracking key genetic traits (e.g., average `Vision Range`, `Size`, `Mutation Strength`) over generations to visualize evolution.

### 3.2. Global Controls

-   **Simulation State**: Buttons for `Play`, `Pause`, and `Reset Simulation`.
-   **Time Scale**: A master slider with a visible value (e.g., `1x`, `2x`, `10x`) to control simulation speed.
-   **Global Toggles**: Checkboxes to `Show All Vision Cones` or `Show All Health Bars`.

### 3.3. World Parameters

Contains all adjustable settings from `world-generation-design.md`.

-   **Time & Season**: Sliders/inputs for `Year Length`, `Day Length`, `Season Lengths`.
-   **Weather**: Sliders for `Transition Duration`, `Intensity Scaling`. A button to open a modal for editing `Weather Probability Tables`.
-   **Plants & Soil**: A subsection with sliders for `Base Spawn Rates`, `Plant Lifespan`, `Soil Nutrient Capacity`, `Recovery/Depletion Rates`.
-   **Difficulty**: Sliders to adjust the weights of `Environmental Stress` factors.

### 3.4. Agent Initial Settings

Controls the default parameters for all newly spawned agents, based on `agent-design.md`.

-   **Vision**: Sliders for `Sector Count`, `Vision Range`, `Vision Angle`.
-   **Neural Network**: Inputs for `Hidden Layer Count` and `Layer Width`. A dropdown to select `Activation Function`.
-   **Metabolism & Physics**: Sliders for `Base Metabolism`, `Movement Cost`, `Size Change Rate`.
-   **Reproduction & Mutation**: Sliders for `Reproduction Threshold`, `Energy Cost`, `Mutation Rate`, `Mutation Strength`.
-   **Survival**: Sliders for `Starvation Rate`, `Energy Transfer Efficiency`.

### 3.5. Selected Agent Details

This section is initially empty and populates when an agent is clicked.

-   **Live Stats**: Read-only display of the agent's `Energy`, `Health`, `Age`, `Size`, and current action.
-   **Individual Toggles**: Checkboxes to show/hide the `Vision Cone` and `Vision Rays` for this specific agent.
-   **Camera**: A `Follow Agent` button to lock the camera onto the selected agent.
-   **Neural Network Visualizer**: A simple, live graphical representation of the agent's NN, showing input nodes lighting up based on sensor data and output nodes showing values for `moveX`, `moveY`, `speed`, and `eat`.
