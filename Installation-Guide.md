# Installation Guide

This guide provides step-by-step instructions to install and set up the **R-Type** project. It includes prerequisites, project setup, dependency management, and how to run tests.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Dependency Management](#dependency-management)
- [Building and Running](#building-and-running)
- [Running Tests](#running-tests)
- [Code Formatting](#code-formatting)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Linux Requirements

- **C++ Compiler:** `g++` or `clang++`
- **CMake:** `cmake`
- **Package Manager:** `apt` (Debian-based systems)
- **Libraries:** SFML, Boost, GLM, libudev
- **Make:** `make`

#### Install Dependencies (Debian/Ubuntu):

```bash
sudo apt update
sudo apt install build-essential cmake libsfml-dev libboost-all-dev libglm-dev libudev-dev clang-format
```

### Windows Requirements

- **C++ Compiler:** MSVC
- **CMake:** `cmake`
- **Package Manager:** `conan`, `vcpkg`
- **Libraries:** SFML, Boost, GLM
- **Make:** `nmake`

#### Install Dependencies (via Conan):

```bash
conan install . --build=missing
```

---

## Project Setup

### Step 1: Clone the Repository

```bash
git clone git@github.com:GradeDe-rtype/R-Type.git
cd r-type
```

### Step 2: Initialize and Update Submodules

```bash
git submodule update --init --recursive
```

### Step 3: Create a Build Directory

```bash
mkdir build && cd build
```

### Step 4: Configure the Project with CMake

#### Linux

```bash
cmake ..
```

#### Windows

```bash
cmake .. -G "NMake Makefiles"
```

### Step 5: Build the Project

#### Linux

```bash
make
```

#### Windows

```bash
nmake
```

---

## Dependency Management

### **Client Dependencies** (`conanfile.txt`)

```ini
[requires]
sfml/2.5.1
glm/0.9.9.8
boost/1.83.0

[generators]
CMakeToolchain
CMakeDeps
```

### **Server Dependencies**

#### Linux
```ini
[requires]
sfml/2.5.1
glm/0.9.9.8
libudev/system
boost/1.83.0

[generators]
CMakeToolchain
CMakeDeps
```

#### Windows
```ini
[requires]
sfml/2.5.1
glm/0.9.9.8
boost/1.83.0

[generators]
CMakeToolchain
CMakeDeps
```

### **ECS Dependencies**

```ini
[requires]
sfml/2.6.2
glm/0.9.9.8
boost/1.83.0

[generators]
CMakeToolchain
CMakeDeps
```

---

## Building and Running

### Running the Server

The server requires a **port number** as an argument:

```bash
./r-type_server -p <SERVER_PORT>
```

Example:
```bash
./r-type_server -p 4242
```

### Running the Client

The client requires the **server IP address** and **port**:

```bash
./r-type_client -i <SERVER_IP> -p <SERVER_PORT>
```

Example:
```bash
./r-type_client -i 127.0.0.1 -p 4242
```

---

## Running Tests

### Using the Provided Script

A script is available to **compile and run the tests** automatically:

```bash
./bin/run_tests.sh
```

### Manually Running Tests

**Requirement :: Install Criterion**

- **Ubuntu/Debian**

```
sudo apt update
sudo apt install libcriterion-dev
```

- **Check installation**

```
pkg-config --libs criterion
```

Expected output : `-lcriterion`

1. **Navigate to the tests directory:**
   ```bash
   cd tests
   ```
2. **Create a build directory:**
   ```bash
   mkdir build && cd build
   ```
3. **Configure with CMake:**
   ```bash
   cmake ..
   ```
4. **Compile the tests:**
   ```bash
   make r-type_tests
   ```
5. **Run the tests:**
   ```bash
   ./r-type_tests
   ```

---

## Code Formatting

To maintain a consistent code style, use **clang-format**:

### Format All C++ Files
```bash
find . -name "*.hpp" -o -name "*.cpp" | xargs clang-format -i
```

### Format a Single File
```bash
clang-format -i path/to/file.cpp
```

### Using the Provided Script
Each submodule contains a `./bin/format.sh` script that applies **clang-format** to the entire codebase:

```bash
./bin/format.sh
```

Run this script inside each submodule (`Client`, `ECS`, and `Server`) to ensure uniform formatting.

---

## Troubleshooting

### CMake Error - Unsupported Compiler Version

**Solution:** Ensure you are using a compatible C++ compiler.

```bash
g++ --version
clang++ --version
```

### Conan Missing Dependencies

If Conan fails to find dependencies, run:

```bash
conan install . --build=missing
```

---

## Next Steps

- Explore the [(Server) Network Documentation](https://github.com/GradeDe-rtype/R-Type/wiki/(Server)-Network-Documentation)
- Learn about [(Server) Game Logic](https://github.com/GradeDe-rtype/R-Type/wiki/(Server)-Game-Documentation)
- Read the [Graphical Client Documentation](https://github.com/GradeDe-rtype/R-Type/wiki/Graphical-Documentation)
- Follow [Contribution Guidelines](https://github.com/GradeDe-rtype/R-Type/wiki/Contribution-Guidelines) if you want to contribute!

Welcome to **R-Type**! 🚀
