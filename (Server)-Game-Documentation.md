This documentation provides a detailed overview of the **Server Game Logic** used in the **R-Type** game. It explains the **concepts, structure, and implementation** of the game logic within the project and includes an **architectural diagram** for better visualization.

---

## Table of Contents  

- [Introduction](#introduction)
- [Server architecture overview](#server-architecture-overview)
- [Core Game Components](#core-game-components)
- [Entity System](#entity-system)
- [Player Mechanics](#player-mechanics)
- [Enemy Behavior](#enemy-behavior)
- [Room System](#room-system)
- [Game Loop Execution](#game-loop-execution)
- [How-To: Create a New Entity](#how-to-create-a-new-entity)
- [How-To: Implement a New Enemy](#how-to-implement-a-new-enemy)
- [How-To: Modify Player Actions](#how-to-modify-player-actions)
- [Architectural Diagram](#architectural-diagram)
- [Game State Flow](#game-state-flow)
- [Conclusion](#conclusion)

---

## Introduction

The **Server Game Logic** manages the entire gameplay experience, including player actions, enemy behavior, room management, and game flow. This section provides an overview of how the logic is structured and executed.

---

## Server architecture overview

```mermaid
graph TD;
    subgraph Clients
        Client1[Client 1] -->|Connects| Server
        Client2[Client 2] -->|Connects| Server
        ClientN[Client N] -->|Connects| Server
    end

    subgraph Server
        Server[Server Core]
        PacketHandler[Packet Handler]
        CommandProcessor[Command Processor]
        GameLogic[Game Logic]
        RoomManager[Room Manager]
        NetworkManager[Network Manager]
    end

    subgraph Game Logic
        GameState[Game State Manager]
        EntitySystem[Entity System]
        PhysicsSystem[Physics System]
        CollisionSystem[Collision System]
    end

    subgraph Networking
        TCP[Transmission Control Protocol]
        UDP[User Datagram Protocol]
    end

    subgraph Game Entities
        Player[Player Management]
        Enemy[Enemy AI]
        Shoot[Shoot Mechanics]
        Room[Room Lifecycle]
    end

    Client1 -->|Sends Packets| NetworkManager
    Client2 -->|Sends Packets| NetworkManager
    ClientN -->|Sends Packets| NetworkManager

    NetworkManager -->|Handles Requests| PacketHandler
    PacketHandler -->|Routes| CommandProcessor
    CommandProcessor -->|Processes| GameLogic
    GameLogic -->|Updates| GameState
    GameLogic -->|Updates| EntitySystem
    GameLogic -->|Handles| CollisionSystem

    RoomManager -->|Manages Game Sessions| Room
    EntitySystem -->|Controls| Player
    EntitySystem -->|Controls| Enemy
    EntitySystem -->|Controls| Shoot

    GameState -->|Broadcasts Updates| NetworkManager
    NetworkManager -->|Sends Data| Client1
    NetworkManager -->|Sends Data| Client2
    NetworkManager -->|Sends Data| ClientN

    TCP -->|Ensures Reliable Data Transmission| NetworkManager
    UDP -->|Handles Fast Game Updates| NetworkManager

```

---

## Core Game Components

### **1. Entity System (Entity.hpp / Entity.cpp)**
- Manages all game objects (players, enemies, projectiles, etc.).
- Provides a base class `AEntity` that all entities inherit from.
- Supports updating and removing entities dynamically.

### **2. Player System (Player.hpp / Player.cpp)**
- Handles player movement, shooting, and interactions.
- Manages player health, weapons, and state.

### **3. Enemy System (Monster.hpp / Monster.cpp)**
- Defines AI behavior for different enemy types.
- Manages enemy spawning, movement, and attacks.

### **4. Room System (Room.hpp / Room.cpp)**
- Organizes game sessions into separate **rooms**.
- Controls game state transitions and player synchronization.

### **5. Game Loop (Room.cpp / Game Loop Execution)**
- Continuously updates entities, processes player actions, and checks game conditions.

---

## Entity System

Entities are the core objects in the game, including **players, enemies, and projectiles**. The system is structured using an **inheritance-based model** where all entities derive from `AEntity`.

### **Creating an Entity**
```cpp
std::shared_ptr<Entity> entity = std::make_shared<Player>(entityId, socket);
room->addEntity(entity);
```

### **Updating Entities**
Entities have an `update()` function that is called every game loop cycle:
```cpp
void Player::update() {
    position.x += speed;
}
```

---

## Player Mechanics

Players interact with the game world through movement, shooting, and interacting with enemies.

### **Player Movement**
- Controlled via client input packets (`MOVE` command).
- Updates player position accordingly.

### **Player Shooting**
- Players can fire projectiles using the `SHOOT` command.
```cpp
void Player::shoot(int x, int y) {
    auto new_shoot = std::make_shared<Shoot>(shootId, playerId, ENTITY_TYPE::PLAYER, x, y, speed, damage, direction);
    room->addEntity(new_shoot);
}
```

---

## Enemy Behavior

Enemies in **R-Type** have different AI patterns, such as:
- **Basic enemies:** Move towards the player.
- **Kamikaze enemies:** Rush at high speed.
- **Bosses:** Have unique attack patterns.

### **Enemy Attack Logic**
```cpp
void Monster::update() {
    if (_type == Type::KAMIKAZE_MONSTER) {
        position.x -= speed;
    }
}
```

---

## Room System

Each game session runs inside a **Room** that manages **players and enemies**.

### **Room Lifecycle**
1. A room is **created** when a new game session starts.
2. Players **join** the room.
3. The game **starts** when all players are ready.
4. The room **updates** the game logic.
5. The room is **destroyed** after the game ends.

### **Managing Rooms**
```cpp
std::unique_ptr<Room> room = Room::create(1, "BattleArena", commandProcessor);
room->start();
```

---

## Game Loop Execution

The **game loop** runs continuously while the game session is active.

1. Updates **player positions** based on inputs.
2. Moves **enemies and projectiles**.
3. Checks for **collisions** and updates health.
4. Ends the game when conditions are met.

### **Game Loop Implementation**
```cpp
void Room::runGameLoop() {
    while (!shouldStop) {
        updateEntities();
        checkCollisions();
        sendGameStateToPlayers();
        std::this_thread::sleep_for(std::chrono::milliseconds(50));
    }
}
```

---

## How-To: Create a New Entity

1. **Define a new entity class:**
```cpp
class Shield : public AEntity {
    void update() override;
};
```
2. **Implement entity behavior:**
```cpp
void Shield::update() {
    // Shield behavior
}
```
3. **Register the entity in the game loop.**

---

## How-To: Implement a New Enemy

1. **Create a new enemy type:**
```cpp
class Boss : public Monster {
    void update() override;
};
```
2. **Define unique behavior:**
```cpp
void Boss::update() {
    // Boss attack logic
}
```
3. **Spawn the boss in the game loop.**

---

## How-To: Modify Player Actions

1. **Modify the Player class:**
```cpp
void Player::dash() {
    position.x += 50; // Dash effect
}
```
2. **Trigger dash action via client input.**

---

## Architectural Diagram

```mermaid
graph TD;
    subgraph Game Logic Architecture
        Player[Player] -->|Shoots| Projectile[Projectile]
        Player -->|Moves| GameLoop[Game Loop]
        Enemy[Enemy] -->|Spawns| Room
        Room -->|Updates| GameLoop
        GameLoop -->|Processes| CollisionHandler[Collision Handler]
        CollisionHandler -->|Updates| HealthSystem[Health System]
    end
```

---

## Conclusion

The **Server Game Logic** in **R-Type** is responsible for **handling players, enemies, rooms, and game flow**. With an efficient **update loop**, modular **entity system**, and **room-based session management**, the game runs smoothly and scales efficiently.

Welcome to the **R-Type Server Game Logic**!
