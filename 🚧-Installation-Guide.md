<br>
<br>

🚧🚧🚧 **UNDER CONSTRUCTION | COMING SOON** 🚧🚧🚧

<br>
<br>

***


# Prerequisites

Before starting, ensure you have the following tools and dependencies installed.

## 🚧 Linux Requirements

- C++ Compiler:
- CMake:
- Package Manager:
- Libraries:
- Make:

### 🚧 Install Dependencies (Debian/Ubuntu):

```bash
sudo apt update
sudo apt install build-essential cmake
```

## 🚧 Windows Requirements

- C++ Compiler:
- CMake:
- Package Manager:
- Libraries:
- Make

### 🚧 Install Dependencies (via ...):

```bash
...
```

<br>

---

<br>

# Project Setup

Clone the repository and prepare your environment.

## Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/r-type.git
cd r-type
```

## Step 2: Initialize Submodules

```bash
git submodule update --init --recursive
```

## Step 3: Update Submodules

To update a submodule to its latest commit, go to the submodule’s directory and pull the changes.

```bash
cd submodules/
git pull origin main
```
You will have to do this with `Client`, `ECS `and `Server` submodules.

## Step 4: Create a Build Directory

```bash
mkdir build && cd build
```

## Step 5: Configure the Project with CMake

### Linux

```bash
cmake ..

```

### 🚧 Windows

```bash
...
```

## Step 6: Build the Project

### Linux

```bash
make
```

### 🚧 Windows

```bash
...
```

## Step 6: Run the Server

The server expects two main arguments:
- **IP Address:** The server's IP address (example : `127.0.0.1`)
- **Port:** The server's port number (example : `4242`)

```bash
./r-type_server -i <SERVER_IP> -p <SERVER_PORT>
```

## Step 7: Run the Client

The client expects two main arguments:
- **IP Address:** The server's IP address (example : `127.0.0.1`)
- **Port:** The server's port number (example : `4242`)

```bash
./r-type_client -i <SERVER_IP> -p <SERVER_PORT>
```

<br>

---

<br>

# 🚧 Troubleshooting Common Issues

## 🚧 CMake Error - Unsupported Compiler Version

- **Solution:** Ensure you are using a C++.... compatible compiler.
```bash
g++ --version
clang++ --version
```

<br>

---

<br>

# 🚧 Next Steps

- Explore the [Server (Network): Developer Documentation](https://github.com/GradeDe-rtype/R-Type/wiki) and [Server (Game): Developer Documentation](https://github.com/GradeDe-rtype/R-Type/wiki) for more details on server architecture.
- Dive into [Graphical: Developer Documentation](https://github.com/GradeDe-rtype/R-Type/wiki) for graphical client insights.
- Follow [Contribution Guidelines](https://github.com/GradeDe-rtype/R-Type/wiki) if you're planning to contribute.