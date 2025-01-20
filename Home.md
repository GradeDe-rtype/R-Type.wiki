# 🛸 **Welcome to the R-Type Project Wiki!** 🚀  

Welcome to the **R-Type Wiki**, your comprehensive guide to understanding, developing, and contributing to the **R-Type Multiplayer Game Engine**.  

This Wiki is designed to provide clear, structured documentation covering everything from installation and configuration to advanced technical concepts and contribution guidelines.  

<br>

---

<br>

# 📚 **Table of Contents**  

## **[Installation Guide](https://github.com/GradeDe-rtype/R-Type/wiki)**  

- Learn how to set up your local development environment.  
- Step-by-step instructions for building and running the project on Linux and Windows.  
- Troubleshooting common installation issues.  


<br>

## **[Server: Game Documentation](https://github.com/GradeDe-rtype/R-Type/wiki)**

- Detailed overview of game logic implementation on the server.
- Key algorithms governing gameplay events and entity management.

<br>

## **[Server: Network Documentation](https://github.com/GradeDe-rtype/R-Type/wiki)**

- In-depth explanation of network communication protocols.
- Strategies for error handling, latency compensation, and packet management.

<br>

## **[Graphical Documentation](https://github.com/GradeDe-rtype/R-Type/wiki)**  
 
- Understand how the graphical client renders game scenes.  
- Details on sprite management, rendering pipelines, and input handling.  
- Explanation of graphical subsystems and libraries used.  


<br>

## **[ECS Documentation](https://github.com/GradeDe-rtype/R-Type/wiki)**  

- Introduction to the **Entity-Component-System (ECS)** architecture.  
- Explanation of entities, components, and systems.  
- Best practices for managing ECS efficiently.  


<br>

## **[Code Conventions](https://github.com/GradeDe-rtype/R-Type/wiki/Code-Conventions)**  

- Standards and guidelines for writing clean, maintainable code.  
- Rules for formatting, linting, and structuring your codebase.  
- Examples of common best practices.  


<br>

## **[Contribution Guidelines](https://github.com/GradeDe-rtype/R-Type/wiki/Contribution-Guidelines)**  
 
- Steps for contributing to the project.  
- How to fork, branch, and create pull requests.  
- Best practices for collaborative development.  


<br>

## **[Technical and Comparative Study](https://github.com/GradeDe-rtype/R-Type/wiki/Technical-and-Comparative-Study)**  

- In-depth analysis of the technologies used in R-Type.  
- Comparisons of libraries, tools, and architectural decisions.  
- Justifications for design and technology choices.  

<br>

## **[Protocol RFC Documentation](https://github.com/GradeDe-rtype/R-Type/wiki/Protocol-RFC-Documentation)**  

- Specification of the **UDP-based binary protocol** used for server-client communication.  
- Detailed breakdown of message formats and packet structures.  
- Error handling, security considerations, and edge cases.  

<br>

---

<br>

# 🌟 **About R-Type**  
The **R-Type Project** is a multiplayer networked game developed in **C++** using advanced software engineering practices. It features:  
- A **multithreaded server** for robust real-time networking.  
- A **graphical client** leveraging modern rendering libraries.  
- An **Entity-Component-System (ECS)** architecture for modularity and scalability.  

```mermaid
graph TD
    %% Définition des sous-systèmes
    subgraph Server
        S1[Multithreaded Server]
        S2[Networking Module]
        S3[Game Logic Engine]
        S4[Database/State Management]
    end

    subgraph Client
        C1[Graphical Client]
        C2[Rendering Engine]
        C3[Input Handling]
        C4[UI & HUD]
    end

    subgraph Networking
        N1[Client-Server Protocols]
        N2[UDP Data Transmission]
    end

    subgraph ECS
        E1[Entities]
        E2[Components]
        E3[Systems]
    end

    %% Relations entre les éléments
    S1 -->|Handles Connections| S2
    S2 -->|Processes Messages| S3
    S3 -->|Updates Game State| S3
    E1 --> E2
    E2 --> E3
    S1 -->|Syncs Data| S4
    S4 -->|Sends Updates| S3

    C1 -->|Receives Input| C3
    C3 -->|Processes Actions| S2
    S2 -->|Sends Data| N1
    N1 -->|Transmits Packets| N2
    N2 -->|Receives Data| C1
    C1 -->|Renders Graphics| C2
    C1 -->|Updates UI| C4
```



<br>

---

<br>

# 🛠️ **Getting Started**  
If you're new here, start with the **[Installation Guide](https://github.com/GradeDe-rtype/R-Type/wiki)** to set up your environment. For contributors, check out the **[Contribution Guidelines](https://github.com/GradeDe-rtype/R-Type/wiki)** before submitting changes.  

<br>

---

<br>

# 📬 **Contact & Support**  
For any questions, feel free to open an issue on **[GitHub Issues](https://github.com/GradeDe-rtype/R-Type/issues)** or reach out to the project maintainers.  

- **Caroline Boilly**, [@Aeliondw](https://github.com/Aeliondw) | caroline.boilly@epitech.eu  
- **Damien Defer**, [@deferdam](https://github.com/deferdam) | damien.defer@epitech.eu  
- **Daniil Stepanov**, [@Dan13615](https://github.com/Dan13615) | daniil.stepanov@epitech.eu  
- **Léonard Oursel**, [@H4rdeol](https://github.com/H4rdeol) | leonard.oursel@epitech.eu  
- **Nathan Tirolf**, [@dragusheen](https://github.com/dragusheen) | nathan.tirolf@epitech.eu  

<br>


**Happy coding, and welcome aboard!** 🚀🎮  
