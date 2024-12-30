## **Table of Contents**

1. [Client Documentation](#1-client-documentation)
2. [Architecture Overview](#2-architecture-overview)
3. [Game](#3-game)
4. [Network](#4-network)

---

## **1. Client Documentation**

Welcome to the **Client Documentation** for the R-Type project. This documentation explains the architecture, components, and user-facing elements of the game client. Whether you are contributing to the codebase, testing, or studying the system, this guide serves as a comprehensive reference.

### **Purpose of the Client**
The client is the player-facing component of the **R-Type** multiplayer game, responsible for:
- Rendering the game world and interface
- Handling user input (movement, shooting, etc.)
- Communicating with the server to synchronize gameplay
- Updating the game state based on server responses

The client is designed to provide a responsive, engaging, and immersive experience.

---

## **2. Architecture Overview**

The client is divided into two main components to ensure a clear separation of responsibilities:

1. **Rendering System**:
 Handles all visual aspects of the game, including rendering game objects, managing animations, and updating the game interface.
    - This component uses **GradeDe**, a custom graphics library built on top of **SFML**, providing a complete encapsulation of SFML's functionalities.
    - This encapsulation ensures flexibility and abstraction, allowing developers to work with a streamlined graphics interface.

2. **Network Communication System**:
 Manages communication between the client and the server.
   - Responsible for sending user inputs (e.g., movement, shooting) to the server.
   - Processes and integrates data received from the server, such as game state updates or responses to client actions.
   - Utilizes **RfcArgParser**, a custom library for reading and writing data packets, ensuring compatibility and consistency between client and server communication.

### **Key Features**
- **Modular Design**:
 Each system operates independently, simplifying maintenance and scalability.
- **Encapsulation**:
 By encapsulating libraries such as SFML and RfcArgParser, the client achieves better abstraction, reducing dependencies and improving code readability.
- **Synchronization**:
 Seamless integration of the rendering and network communication systems ensures a consistent and responsive gameplay experience.

### **Libraries Used**

- **Custom Libraries**:
  - **GradeDe**: A custom encapsulation of SFML, used for all graphical and rendering operations.
  - **RfcArgParser**: A library for handling data packets, used to serialize and deserialize networking data.

- **General Libraries**:
  - **SFML**: Provides the underlying graphics functionality.
  - **Boost::Asio**: Used for managing networking and asynchronous I/O operations.

---

## **3. Game**

The **Game** section explains how the client handles gameplay logic, rendering, and player interactions. The design emphasizes simplicity, modularity, and a handmade aesthetic to deliver a clean and responsive experience.

### **Input Handling**
Player inputs, such as movement, shooting, and menu navigation, are managed using the **GradeDe** library.
- **GradeDe** provides a streamlined interface for capturing and processing user input, ensuring reliable and efficient control during gameplay.

### **Rendering**
The client adopts a minimalist and "handmade" graphic style.
- All visuals are composed of basic shapes, creating a clean and classic aesthetic.
- This decision aligns with the lightweight nature of the client and reduces complexity in the rendering process.

### **Component-Based System**
The game logic and entities are designed using a **component-based system**, which ensures modularity and flexibility.
- Each entity (e.g., players, monsters, projectiles) is built as a composition of components that define its behavior and attributes.
- The system leverages **interfaces and abstraction**, allowing developers to extend functionality or add new features without modifying existing code.

### **Key Features**
- **Modular Input Handling**: Powered by GradeDe, ensuring consistency and flexibility.
- **Lightweight Rendering**: A simple, shape-based visual style that is easy to maintain and visually distinct.
- **Scalability**: The component-based system allows for easy expansion and addition of new game elements.

---

## **4. Network**

The **Network** section describes how the client manages communication with the server, including connection setup, data handling, and integration with the game logic.

### **Connection to the Server**
- The client can be launched without an active connection to a server, allowing users to configure or navigate menus offline.
- However, a server connection is required to start playing, even in solo mode.
- The client supports flexible connection options:
    - Using a **configuration file** to specify the server's address and port.
    - Launching the client with **special flags** to directly input connection details.

### **Networking Libraries**
The client relies on the following libraries for its networking functionalities:
- **Boost::Asio**:
    - Handles networking and asynchronous I/O operations.
    - Manages the establishment and maintenance of the connection between the client and the server.
- **RfcArgParser**:
    - Used for serializing data into packets for transmission to the server.
    - Handles deserialization of server responses, transforming packets back into usable data for the client.

### **Key Features**
- **Flexible Startup Options**:
 The client offers multiple ways to establish a connection, ensuring ease of use for players and developers.
- **Data Compatibility**:
 By using the same **RfcArgParser** library as the server, the client ensures seamless communication and compatibility.
- **Scalability and Efficiency**:
 The use of **Boost::Asio** provides a robust framework for handling networking, supporting both scalability and efficient resource management.

---

## **Conclusion**

The Client Documentation is your guide to understanding the **R-Type** client's architecture, gameplay systems, and user interface. Use this documentation to contribute to the codebase, improve the player experience, or troubleshoot issues.
