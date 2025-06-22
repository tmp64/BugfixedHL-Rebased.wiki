# Compiling guide

This page explains how to compile BugfixedHL-Rebased from the source code.

## Prerequisites
### General
Those are required to be installed on all platforms (Windows and Linux).

1. [CMake 3.25 or newer](https://cmake.org/download/)
2. [Git](https://git-scm.com/downloads)
3. [Python 3.8 or newer](https://www.python.org/)

### Visual Studio
On Windows, it is recommended to use Visual Studio.

1. [Visual Studio 2022 Community or newer](https://visualstudio.microsoft.com/vs/community/)
   - Make sure to install "Desktop development with C++" workload

### VS Code
You can use VS Code on Linux or on Windows (but on Windows, Visual Studio is easier to configure)

**VS Code and extensions**

1. [VS Code](https://code.visualstudio.com)
2. [clangd extension](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd)
3. [CMake Tools extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
4. [CodeLLDB extension](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)

**Windows build tools**
1. [Visual Studio 2022 Build Tools or newer](https://visualstudio.microsoft.com/vs/community/)
   - Make sure to install "Desktop development with C++" workload
   - If you have Community/Professional/Enterprise already installed, you don't need this.
2. [Ninja build system](https://github.com/ninja-build/ninja/releases)
   1. Download ninja-win.zip
   2. Create a new folder somewhere and extract `ninja.exe` to that folder
   3. Open Windows PowerShell
   4. In the next command, replace `C:\ninja` with the path to your ninja folder. Then run it.
      ```pwsh
      [Environment]::SetEnvironmentVariable("Path", "${env:Path};C:\ninja", "User")
      ```
**Linux build tools**
1. GCC 9 or newer
2. Ninja build system


## vcpkg configuration
BugfixedHL-Rebased uses vcpkg for dependency management. It must be installed in the OS correctly, so it can be
accessed using `VCPKG_ROOT` environment variable. To do that, follow the steps below.

1. Perform step 1 from [this page](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started).  
   **DO NOT RUN `vcpkg.exe integrate install`!** It's not necessary.
2. On Windows:
   1. Remember the path to vcpkg folder
   2. Open Windows PowerShell
   3. In the next command, replace `C:\vcpkg` with the path. Then run it.
      ```pwsh
      [Environment]::SetEnvironmentVariable("VCPKG_ROOT", "C:\vcpkg", "User")
      ```
3. On Linux:
   1. Remember the path to vcpkg folder
   2. Open Terminal
   3. In the next command, replace `/home/user/vcpkg` with the path. Then run it.
      ```bash
      echo "VCPKG_ROOT=/home/user/vcpkg" >> ~/.config/environment.d/vcpkg.conf
      ```
   4. Log out and log back in (**this is important**)

## Configuring
### Cloning source code repo
1. Open a folder in Explorer
2. (Windows) Right-click and press "Open Git Bash here"  
   (Linux) Open Terminal in the folder
3. Run this command to clone the repo
   ```bash
   git clone --recursive https://github.com/tmp64/BugfixedHL-Rebased.git
   ```

### Configuring for Visual Studio
1. Open the cloned BugfixedHL-Rebased folder in Explorer
2. Copy `CMakeUserPresets.example.json` file and rename it to `CMakeUserPresets.json`
3. Open CMake GUI
4. Set "Where is the source code:" to path to BugfixedHL-Rebased folder
5. Set "Preset" to "user-debug"
6. Press "Configure"
7. Press "Generate"
8. Press "Open Project"

### Configuring for VS Code
1. Open the cloned BugfixedHL-Rebased folder in VS Code
2. In `.vscode`, there are files named `*.example.json`. Copy them and rename them to `*.json`
3. Configure the CMake preset:
   1. Copy `CMakeUserPresets.example.json` file and rename it to `CMakeUserPresets.json`
   2. (On Linux) Find line `"inherits": ["vcpkg-windows"],` and replace `vcpkg-windows` with `vcpkg-linux`
   3. Remove line `"generator": "Visual Studio 17 2022",`
   4. Remove line `"architecture": "Win32",`
4. Press Ctrl+Shift+P and run "CMake: Configure". When prompted for preset, select `user-debug`
5. Wait for configuration to end.
6. Press Ctrl+Shift+P and run "CMake: Build"

### Compiling
**Visual Studio:**  
Press "Build" -> "Build Solution"

**VS Code**  
Press Ctrl+Shift+P and run "CMake: Build" (or press F7)

**From terminal**  
```
cd _build/user-debug
cmake --build .
```
