
This documentation provides a detailed overview of the **Server Network** architecture used in the **R-Type** game. It explains the **concepts, structure, and implementation** of networking within the project and includes an **architectural diagram** for better visualization.

---

## Table of Contents  

- [Introduction](#introduction)
- [Server architecture overview](#server-architecture-overview)
- [Network Architecture](#network-architecture)
- [Core Network Components](#core-network-components)
- [Packet Structure & Protocol](#packet-structure--protocol)
- [Room Management System](#room-management-system)
- [How-To: Setup and Run the Server](#how-to-setup-and-run-the-server)
- [How-To: Handle Incoming Connections](#how-to-handle-incoming-connections)
- [How-To: Send Data to Clients](#how-to-send-data-to-clients)
- [How-To: Process Commands from Clients](#how-to-process-commands-from-clients)
- [How-To: Handle Disconnections](#how-to-handle-disconnections)
- [How-To: Implement a New Command](#how-to-implement-a-new-command)
- [How-To: Manage Rooms in the Server](#how-to-manage-rooms-in-the-server)
- [Architectural Diagram](#architectural-diagram)
- [Client-Server Communication Flow](#client-server-communication-flow)
- [Conclusion](#conclusion)

---

## Introduction

The **Server Network** is responsible for handling all communication between the **game server** and connected **clients**. It ensures real-time data synchronization, player interactions, and game state management. This section provides an overview of the architecture and key components.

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

## Network Architecture

The networking system follows a **client-server model**, using **TCP and UDP** for communication. The architecture is designed to handle **multiple clients** efficiently while ensuring **low latency** and **high throughput**.

### Server-Client Communication Flow:
1. **Clients** send requests (e.g., movement, shooting, status updates).
2. The **server** processes these requests and updates the game state.
3. The updated game state is broadcasted back to all clients.

### Networking Protocol
- **TCP (Transmission Control Protocol):** Used for reliable data transmission.
- **UDP (User Datagram Protocol):** Used for real-time game updates with low latency.
- **Custom Packet System:** Defines structured message formats for communication.

---

## Core Network Components

### **1. Server (Server.cpp / Server.hpp)**
- Manages client connections.
- Handles data transmission and reception.
- Routes packets to appropriate handlers.
- Manages **rooms** for different game sessions.

### **2. Command Processing (Command.cpp / Command.hpp)**
- Parses incoming commands from clients.
- Executes server-side logic based on client requests.
- Sends responses back to clients.
- Supports commands like `MOVE`, `SHOOT`, and `JOIN_ROOM`.

### **3. Packet Handling (rfcArgParser.cpp / rfcArgParser.hpp)**
- Serializes and deserializes packets.
- Ensures proper formatting of incoming and outgoing data.
- Validates packet integrity and prevents tampering.

### **4. Room Management**
- Allows multiple game sessions to run concurrently.
- Each client is assigned to a **room** upon joining.
- Handles player synchronization per room.

### **5. Multithreading**
- Uses `std::thread` to handle multiple client connections concurrently.
- Synchronization managed using **mutexes** to avoid race conditions.

---

## Packet Structure & Protocol

Each packet consists of:
- **Packet Type:** Defines the request type (e.g., MOVE, SHOOT, CHAT).
- **Payload:** Contains the relevant data (e.g., player position, health update).
- **Checksum:** Ensures data integrity.

Example of a serialized packet:
```cpp
struct Packet {
    uint16_t packetType;
    char data[256];
    uint32_t checksum;
};
```

---

## Room Management System

The **Room Management System** allows multiple games to run simultaneously. Each room is a separate instance where players can join, interact, and play without interference from other rooms.

### **Room Lifecycle**
1. A room is **created** when a player initiates a game session.
2. Players **join** the room using the `JOIN_ROOM` command.
3. The game starts when all players are ready.
4. The game **runs**, handling movement, shooting, and interactions.
5. The room is **destroyed** when the game ends or all players leave.

### **How-To: Manage Rooms in the Server**
1. **Creating a Room:**
   ```cpp
   std::unique_ptr<Room> room = Room::create(1, "BattleZone", commandProcessor);
   ```
2. **Adding a Player to a Room:**
   ```cpp
   room->addPlayer(playerId, playerObject);
   ```
3. **Starting the Game in a Room:**
   ```cpp
   room->start();
   ```
4. **Stopping the Room:**
   ```cpp
   room->stop();
   ```

---

## How-To: Setup and Run the Server

1. **Compile the server using CMake:**
   ```sh
   mkdir build && cd build
   cmake ..
   make
   ```
2. **Run the server executable:**
   ```sh
   ./r-type_server
   ```
3. The server starts listening for incoming connections on **port 4242**.

---

## How-To: Handle Incoming Connections

1. The server waits for new clients using Boost.Asio:
   ```cpp
   boost::asio::ip::tcp::acceptor acceptor(io_service, endpoint);
   ```
2. When a client connects, a **new session** is created to handle communication.

---

## How-To: Send Data to Clients

1. Construct a **packet** using `rfcArgParser`:
   ```cpp
   rfcArgParser::DataPacket packet = rfcArgParser::SerializePacket("MOVE", "x:100 y:200");
   ```
2. Send the packet over the network:
   ```cpp
   boost::asio::write(socket, boost::asio::buffer(&packet, sizeof(packet)));
   ```

---

## How-To: Process Commands from Clients

1. Read the incoming packet:
   ```cpp
   char buffer[1024];
   boost::asio::read(socket, boost::asio::buffer(buffer));
   ```
2. Deserialize the command:
   ```cpp
   rfcArgParser::DataPacket packet = rfcArgParser::DeserializePacket(buffer, sizeof(buffer));
   ```
3. Execute the corresponding action in `CommandProcessor`.

---

## Architectural Diagram

```mermaid
graph TD;
    subgraph Server Architecture
        Client1[Client 1] -->|Connects| Server
        Client2[Client 2] -->|Connects| Server
        ClientN[Client N] -->|Connects| Server

        Server -->|Processes Packets| PacketHandler
        PacketHandler -->|Routes to| CommandProcessor
        CommandProcessor -->|Updates| GameState
        CommandProcessor -->|Manages| RoomManager
        GameState -->|Sends Updates| Server
        Server -->|Broadcasts| Client1
        Server -->|Broadcasts| Client2
        Server -->|Broadcasts| ClientN
    end
```

---

## Client-Server Communication Flow
```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: Connect to server
    Server-->>Client: Connection Accepted
    Client->>Server: Send MOVE Command
    Server-->>Client: Acknowledge MOVE
    Server-->>All Clients: Broadcast New Position
    Client->>Server: Disconnect
    Server-->>Client: Connection Closed
```

---

## Conclusion

The **Server Network** provides the backbone for **real-time communication** in **R-Type**. It ensures smooth player interactions, handles **multithreading**, and efficiently **processes commands**. This system is built for **scalability** and **low-latency performance**, making it ideal for a real-time multiplayer game.

Welcome to the **R-Type Server Network**!
