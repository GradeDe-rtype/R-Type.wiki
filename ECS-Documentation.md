This documentation provides a detailed overview of the **Entity-Component-System (ECS)** architecture used in the **R-Type** game.
It explains the **concepts, structure, and implementation** of ECS within the project and includes an **architectural diagram** for better visualization.

---

## Table of Contents  

- [Introduction to ECS](#introduction-to-ecs)
- [ECS Core Components](#ecs-core-components)
- [Entity Management](#entity-management)
- [Component System](#component-system)
- [System Management](#system-management)
- [Architectural Diagram](#architectural-diagram)
- [Example of ECS in Action](#example-of-ecs-in-action)
- [How-To: Adding a Component](#how-to-adding-a-component)
- [How-To: Adding a Script](#how-to-adding-a-script)
- [Conclusion](#conclusion)

---

## Introduction to ECS  

The **Entity-Component-System (ECS)** architecture is a **data-driven design pattern** used for game development. It provides a **high-performance, scalable, and modular** way to manage game objects by separating data (components) from behavior (systems). ECS follows a **composition-based** rather than **inheritance-based** approach, making it easier to extend functionality without creating deep class hierarchies.

### Key Advantages of ECS
- **Performance Optimization**: Uses efficient data layouts for **cache-friendly processing**.
- **Scalability**: Can handle **hundreds to thousands of entities** efficiently.
- **Modular Design**: Components and systems are **loosely coupled**, allowing flexible game mechanics.
- **Easy Maintenance**: Adding new features or modifying existing ones is **simpler and cleaner** than in OOP.

---

## ECS Core Components  

ECS consists of **three primary components**:

1. **Entities**: Unique game objects (players, enemies, projectiles, etc.).
2. **Components**: Data structures that define the attributes of entities (position, health, velocity, etc.).
3. **Systems**: Logic that operates on entities with specific components (movement, rendering, collision detection, etc.).

---

## Entity Management  

Entities are **lightweight identifiers** that group **components** together. In our implementation:
- Entities are stored in a **vector** for fast iteration.
- The `Entity` struct contains an `id` and a set of associated component names.
- New entities can be created dynamically using `ECS::ECS::AddEntity()`.

Example:
```cpp
std::size_t playerId = ECS::ECS::GetInstance().AddEntity();
```

Entities can also be removed:
```cpp
ECS::ECS::GetInstance().RemoveEntity(playerId);
```

---

## Component System  

Components **store data** related to an entity. They do not contain behavior.
Each component **inherits from `AComponent`**, ensuring a unified structure.

Example: **Position Component**
```cpp
class PositionsComponents final: public AComponent {
    public:
        void AddToEntity(Entity &entity, va_list args, ...) override;
        void RemoveFromEntity(Entity &entity) override;
        std::vector<std::array<sf::Vector2f, 4>> m_positions;
};
```

### Types of Components in R-Type ECS
- **PositionsComponents**: Tracks entity location and size.
- **SpriteComponents**: Manages rendering of entity sprites.
- **ColliderComponents**: Defines entity collision boundaries.
- **GravityComponents**: Simulates gravity effects.
- **ScriptComponents**: Executes Lua scripts for entity behaviors.

---

## System Management  

Systems **execute logic** on entities containing specific components.
Each system **inherits from `ASystems`** and implements an `Update(float deltaTime)` method.

Example: **Movement System**
```cpp
class MoveSystem final : public ASystems {
    public:
        void Update(float deltaTime) override {
            for (auto &entity : _entities) {
                auto &position = positionComponent.m_positions[positionComponent.IdToIndex_p[entity.id]];
                auto &vector = transformComponent.m_positions[transformComponent.IdToIndex_p[entity.id]];
                for (int i = 0; i < 4; i++) {
                    position[i].x += vector.x * deltaTime;
                    position[i].y += vector.y * deltaTime;
                }
            }
        }
};
```

### Types of Systems in R-Type ECS
- **MoveSystem**: Updates entity positions.
- **GravitySystem**: Applies gravity effects.
- **CollisionSystem**: Detects and resolves collisions.
- **RenderSystem**: Handles rendering of sprites and text.
- **ScriptSystem**: Executes Lua scripts attached to entities.

---

## Architectural Diagram  

```mermaid
graph TD;
    subgraph ECS Core
        Entity[Entity] -->|Has| Component[Component]
        Component -->|Processed by| System[System]
    end
    
    subgraph Systems
        MoveSystem[Move System] -->|Updates| PositionComponent[Position Component]
        GravitySystem[Gravity System] -->|Applies Gravity to| PositionComponent
        CollisionSystem[Collision System] -->|Checks Collisions on| ColliderComponent[Collider Component]
        RenderSystem[Render System] -->|Draws| SpriteComponent[Sprite Component]
        ScriptSystem[Script System] -->|Executes| ScriptComponent[Script Component]
    end
    
    Entity -->|Uses| PositionComponent
    Entity -->|Uses| SpriteComponent
    Entity -->|Uses| ColliderComponent
```

---

## Example of ECS in Action  

A **Duck entity** in the game:
```cpp
std::size_t duckId = ECS::ECS::GetInstance().AddEntity();
ECS::ECS::GetInstance().getComponentsMapper()->AddComponent<ECS::Components::SpriteComponents, char*>(
    ECS::ECS::GetInstance().getEntity(duckId), "assets/duck.png"
);
ECS::ECS::GetInstance().getComponentsMapper()->AddComponent<ECS::Components::PositionsComponents, double, double, double, double, double, double, double>(
    ECS::ECS::GetInstance().getEntity(duckId), 0.0, 0.0, 0.0, 500.0, 500.0, 0.2, 0.2
);
```

The **Duck is now a fully functioning entity** in the ECS framework, being updated by relevant systems.

---

## How-To: Adding a Component  
To add a new component to the ECS system, follow these steps:

1. **Create the component header file** (`MyComponent.hpp`) inside `include/Components/`:
   ```cpp
   #pragma once
   #include "AComponent.hpp"

   namespace ECS::Components {
       class MyComponent final : public AComponent {
       public:
           MyComponent() = default;
           ~MyComponent() override = default;

           void AddToEntity(Entity &entity, va_list args, ...) override;
           void RemoveFromEntity(Entity &entity) override;
       private:
           int myData;
       };
   }
   ```

2. **Implement the component in `src/Components/`**:
   ```cpp
   #include "MyComponent.hpp"

   namespace ECS::Components {
       void MyComponent::AddToEntity(Entity &entity, va_list args, ...) {
           myData = va_arg(args, int);
           entity.componentsName.insert(typeid(MyComponent).name());
       }

       void MyComponent::RemoveFromEntity(Entity &entity) {
           entity.componentsName.erase(typeid(MyComponent).name());
       }
   }
   ```

3. **Register the component in `ComponentManager.cpp`**:
   ```cpp
   ComponentsManager::ComponentsManager() {
       RegisterComponent<MyComponent>();
   }
   ```

4. **Use the component in an entity**:
   ```cpp
   std::size_t entityId = ECS::ECS::GetInstance().AddEntity();
   ECS::ECS::GetInstance().getComponentsMapper()->AddComponent<ECS::Components::MyComponent, int>(
       ECS::ECS::GetInstance().getEntity(entityId), 42
   );
   ```

---

## How-To: Adding a Script  
To add a new script for an entity, follow these steps:

1. **Create a new Lua script file** inside `src/scripts/`:
   ```lua
   function Update(entity)
       move(entity, 50, 0)
   end
   ```

2. **Attach the script to an entity in C++**:
   ```cpp
   std::size_t entityId = ECS::ECS::GetInstance().AddEntity();
   ECS::ECS::GetInstance().getComponentsMapper()->AddComponent<ECS::Components::ScriptComponents, char*>(
       ECS::ECS::GetInstance().getEntity(entityId), "src/scripts/myscript.lua"
   );
   ```

Now, the Lua script will be executed for the entity every frame by the `ScriptSystem`.

---

## Conclusion  

The **ECS architecture** in **R-Type** provides **modularity, performance, and flexibility** for handling game entities and behaviors efficiently. 
By separating data and logic, ECS ensures a **scalable, maintainable** codebase ideal for real-time multiplayer games.

Welcome to a powerful, optimized game development experience!
