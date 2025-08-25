# EcoSim Technical Design

## 1. Overview

This document outlines the core technologies and architectural patterns for the EcoSim project. The goal is to establish a clear separation of concerns between physics, rendering, and UI, ensuring a performant and maintainable codebase.

---

## 2. Core Technologies

The project will be built on three primary libraries, each with a distinct role:

-   **Physics & Collision Detection**: **Matter.js**
    -   **Role**: Manages all physics-based interactions, including agent movement, acceleration, and collision detection between all entities (agents and plants).
    -   **Reason**: It is a mature, capable, and high-performance 2D physics engine well-suited for the simulation's needs.

-   **Rendering**: **PIXI.js**
    -   **Role**: Handles all visual rendering on the main simulation canvas. It is responsible for drawing the agents, plants, vision cones, and any other visual effects.
    -   **Reason**: PIXI.js provides a powerful, hardware-accelerated rendering pipeline that is optimized for 2D graphics and animations, which is ideal for visualizing a large number of objects smoothly.

-   **DOM UI & Styling**: **Tailwind CSS**
    -   **Role**: Used for styling all DOM-based UI elements, primarily the control panel, buttons, sliders, and statistical charts.
    -   **Reason**: Tailwind's utility-first approach allows for rapid and consistent development of a complex, data-rich user interface without leaving the HTML.

---

## 3. Architecture & Synchronization Strategy

The most critical architectural decision is how to synchronize the state between the physics engine (Matter.js) and the rendering engine (PIXI.js). We will use the **Wrapper Class Pattern** for this.

### The Wrapper Class Pattern

This pattern ensures that the physics and rendering components for a single entity are managed cleanly within a single, cohesive object.

1.  **Entity Classes**: We will create dedicated classes for our simulation entities (e.g., `Agent`, `Plant`). These classes will act as containers or "wrappers".

2.  **Constructor Responsibilities**: When a new entity is created (e.g., `new Agent()`), its constructor will be responsible for:
    -   Creating the physical body in the Matter.js world (e.g., `Matter.Bodies.rectangle(...)`).
    -   Creating the visual object in the PIXI.js world (e.g., a `PIXI.Graphics` object to draw a triangle).
    -   Storing references to both components within the instance (e.g., `this.body` and `this.sprite`).

3.  **Synchronization Method**: Each entity class will have an `update()` method. This method's sole responsibility is to copy the latest position and rotation from the physics body to the visual sprite on every frame.

    ```typescript
    // Example within an 'Agent' class
    class Agent {
      // ... constructor and other properties
    
      public update(): void {
        // Copy position from the Matter.js body to the PIXI.js sprite
        this.sprite.position.set(this.body.position.x, this.body.position.y);
    
        // Copy the rotation angle
        this.sprite.rotation = this.body.angle;
      }
    }
    ```

4.  **Main Simulation Loop**: The main application loop becomes simple and declarative:
    -   It maintains a list of all active entities (e.g., `agents: Agent[]`).
    -   On each animation frame, the loop will:
        1.  Instruct the Matter.js engine to advance its physics simulation by one step (`Matter.Engine.update(...)`).
        2.  Iterate through the list of entities and call the `update()` method on each one, ensuring all visuals perfectly match the new physics state.

### Benefits of this Approach

-   **Encapsulation**: All logic and data for a single entity are contained within its class.
-   **Clarity & Simplicity**: The main loop is clean, and the flow of data is unidirectional and easy to understand (Physics -> Visuals).
-   **Performance**: Synchronization is achieved through simple property assignments, which is highly performant.
-   **Maintainability**: This structure is easy to debug and extend. Adding new entity types is straightforward.
