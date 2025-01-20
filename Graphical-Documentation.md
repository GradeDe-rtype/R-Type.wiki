This documentation provides a detailed overview of the **Client** architecture used in the **R-Type** game. It explains the **concepts, structure, and implementation** of the client, its interaction with the server, and accessibility features. Additionally, it includes an **architectural diagram** for better visualization.

---

## Table of Contents  

- [Introduction](#introduction)
- [Client Architecture](#client-architecture)
- [Core Client Components](#core-client-components)
- [Client-Server Interaction](#client-server-interaction)
- [Libraries Used](#libraries-used)
- [Accessibility Features](#accessibility-features)
- [How-To: Setting Up the Client](#how-to-setting-up-the-client)
- [How-To: Handling User Input](#how-to-handling-user-input)
- [How-To: Communicating with the Server](#how-to-communicating-with-the-server)
- [How-To: Rendering the UI](#how-to-rendering-the-ui)
- [Architectural Diagram](#architectural-diagram)
- [Conclusion](#conclusion)

---

## Introduction

The **Client** in the **R-Type** game is responsible for rendering the graphical user interface (GUI), handling player inputs, and communicating with the server to send and receive game data. It ensures a smooth user experience with low latency and real-time updates.

---

## Client Architecture

The Client follows a **modular structure**, with separate components for rendering, networking, and user interaction. It utilizes **SFML-based libraries (GradeDe)** for graphics, input handling, and window management.

### Main Responsibilities:
- Establish and maintain **TCP/UDP connections** with the server.
- Process incoming game data and render updates in real-time.
- Handle user inputs (keyboard, mouse, and gamepad events).
- Manage accessibility settings like resolution and font sizes.

---

## Core Client Components

### **1. Communication (CommunicationClient.hpp / CommunicationClient.cpp)**
- Manages the network connection with the server.
- Sends user commands (e.g., `MOVE`, `SHOOT`, `JOIN_ROOM`).
- Receives game state updates and synchronizes data.

### **2. Commands System (Commands.hpp / Commands.cpp)**
- Parses and executes commands received from the server.
- Supports various operations such as `create`, `join`, `list rooms`, and `start game`.

### **3. Rendering System (GameClient.hpp / GameClient.cpp)**
- Uses **GradeDe** for rendering graphical elements.
- Handles sprite animations and UI components.

### **4. Scene Management (Scenes.hpp / Scenes.cpp)**
- Manages different game scenes (Menu, Game, Settings, Waiting Room).
- Provides transitions between game states.

### **5. Accessibility Manager (AccessibilityManager.hpp / AccessibilityManager.cpp)**
- Adjusts text size and resolution for better readability.
- Provides localization support using the **Traductor** component.

---

## Client-Server Interaction

The **Client communicates with the Server** using structured packets over **TCP and UDP**. 

### **1. Connection Lifecycle**
1. The Client attempts to connect to the Server.
2. If successful, it joins an available game room.
3. The Client sends periodic updates (e.g., movement, actions).
4. The Server processes and broadcasts updates to all Clients.
5. Upon disconnecting, the Client gracefully exits the game session.

### **2. Packet Structure**
```cpp
struct Packet {
    uint16_t packetType;
    char data[256];
    uint32_t checksum;
};
```
- `packetType`: Specifies the type of request (MOVE, SHOOT, CHAT, etc.).
- `data`: Contains relevant payload (e.g., player position, health updates).
- `checksum`: Ensures packet integrity.

---

---

## Libraries Used

### **GradeDe**
GradeDe is a **custom SFML-based library** used in the project for **graphics rendering, input handling, and window management**. It provides an optimized, lightweight interface for creating smooth 2D graphics and handling real-time game inputs.

### **Traductor**
Traductor is a **localization and translation system** integrated into the client. It allows the game to support multiple languages dynamically. By using **Traductor**, players can switch between languages in real-time, making the game more accessible to a global audience.

---

## Accessibility Features

The **Client** includes several accessibility features to enhance the user experience:

- **Localization**: Support for multiple languages using `Traductor.hpp`.
- **Adjustable Text Size**: Users can modify font sizes for readability.
- **Customizable Resolution**: Dynamic resolution scaling.
- **Controller Support**: Gamepad compatibility for movement and actions.

---

## How-To: Setting Up the Client

1. **Compile the Client using CMake:**
   ```sh
   mkdir build && cd build
   cmake ..
   make
   ```
2. **Run the Client executable:**
   ```sh
   ./r-type_client
   ```
3. The Client attempts to connect to the **Server on port 4242**.

---

## How-To: Handling User Input

1. **Detect keyboard input in `Event.cpp`:**
   ```cpp
   if (_event.keyBoard.getKeyState(gd::KeyBoard::Key::Enter) == gd::KeyBoard::State::Pressed) {
       std::cout << "Enter key pressed!" << std::endl;
   }
   ```
2. **Handle joystick input:**
   ```cpp
   if (_event.joyStick.getButtonState(gd::JoyStick::Button::Y) == gd::JoyStick::State::Pressed) {
       std::cout << "Gamepad button Y pressed!" << std::endl;
   }
   ```

---

## How-To: Communicating with the Server

1. **Send a command to the Server:**
   ```cpp
   _sendList->push("join 1");
   ```
2. **Process an incoming packet:**
   ```cpp
   rfcArgParser::DataPacket packet = rfcArgParser::DeserializePacket(data, length);
   _commands->handleCommand(packet);
   ```

---

## How-To: Rendering the UI

1. **Draw a sprite:**
   ```cpp
   gd::Texture texture;
   texture.loadFromFile("assets/img/player.png");
   gd::Sprite sprite(texture);
   _window.draw(sprite);
   ```
2. **Display text with dynamic font size:**
   ```cpp
   RType::Game::Managers::Accessibility::get().setTextSize(24);
   ```

---

## Architectural Diagram

```mermaid
graph TD;
    subgraph Client Architecture
        Input[User Input] -->|Processes Events| EventManager[Event Manager]
        EventManager -->|Sends Commands| NetworkManager[Network Manager]
        NetworkManager -->|Sends Data| Server
        Server -->|Sends Response| NetworkManager
        NetworkManager -->|Updates| GameState[Game State]
        GameState -->|Renders| RenderingEngine[Rendering Engine]
    end
```

---

## Conclusion

The **Client** of **R-Type** provides a modular and efficient system for rendering, user interaction, and server communication. With built-in **accessibility features** and **network handling**, the Client ensures a smooth multiplayer experience. By following the **How-To guides**, developers can extend and modify the Client to fit new requirements.

Welcome to the **R-Type Client System**!
