# Compiling guide

This page explains how to compile BugfixedHL-Rebased from the source code.

## Prerequisites
1. [CMake 3.25 or newer](https://cmake.org/download/)
2. [Git](https://git-scm.com/downloads)
3. [Python 3.8 or newer](https://www.python.org/)
4. Windows:
   1. [Visual Studio 2022 Community or newer](https://visualstudio.microsoft.com/vs/community/)
      - Make sure to install "Desktop development with C++" workload
5. Linux:
   1. GCC 9 or newer
   2. Ninja build system

## vcpkg configuration
BugfixedHL-Rebased uses vcpkg for dependency management. It must be installed in the OS correctly.

1. Perform step 1 from [this page](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started).  
   **DO NOT RUN `vcpkg.exe integrate install`!** It's not necessary.
2. On Windows:
   1. Remember the path to vcpkg folder
   2. Open Windows PowerShell
   3. In the next command, replace the path. Then run it.
      ```pwsh
      [Environment]::SetEnvironmentVariable("VCPKG_ROOT", "C:\vcpkg", "User")
      ```
3. On Linux:
   1. Remember the path to vcpkg folder
   2. Open Terminal
   3. In the next command, replace the path. Then run it.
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

### Configuring CMake
1. Open the cloned BugfixedHL-Rebased folder in Explorer
2. Copy `CMakeUserPresets.example.json` file and rename it to `CMakeUserPresets.json`
3. On Linux:
   1. Open `CMakeUserPresets.json`
   2. Find line `"inherits": ["vcpkg-windows"],`
   3. Replace `vcpkg-windows` with `vcpkg-linux`
   4. Remove line `"generator": "Visual Studio 17 2022",`
   5. Remove line `"architecture": "Win32",`
4. Open CMake GUI
5. Set "Where is the source code:" to path to BugfixedHL-Rebased folder
6. Set "Preset" to "user-debug"
7. Press "Configure"
8. Press "Generate"
9. (Windows) Press "Open Project"

### Compiling
On Windows:
In Visual Studio, "Build" -> "Build Solution"

On Linux:
```
cd _build/user-debug
ninja
```
