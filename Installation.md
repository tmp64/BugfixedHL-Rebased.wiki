Client
======

## 1. Check game version

Type `version` command into the game console. You should see output similar to this:
```
Protocol version 48
Exe version 1.1.2.2/Stdio (valve)
Exe build: 19:53:27 Aug  3 2020 (8684)
```

On the third line you can see the build number (8684 in this case).

Only versions **4554** and **8xxx** and newer are supported.

If you see a different number (e.g. 3245, as in NGHL client) it is not supported.


## 2. Download the ZIP archive

You have two options:
1. [release builds](https://github.com/tmp64/BugfixedHL-Rebased/releases) - these are stable or beta versions
   which are intended to be used by end-user. Download *BugfixedHL-X.X.X-client.zip*
2. [development builds](https://github.com/tmp64/BugfixedHL-Rebased/actions) - these are built automatically
   and contain all latest changes. They may be **buggy and untested** or may not work at all.
   
   You need to log into GitHub to download them.
   
   Follow the link above and select the newest commit. Scroll down and download file *BugfixedHL-CI-xxxxxx.zip*
   in the Artifacts panel. Open *BugfixedHL-X.X.X-dev-client-[your platform]-....zip*.


## 3. Make a backup

Make sure to back up any custom changes you made to the game (HUDs, sprites, models, etc) as they may be replaced by the mod.

If you have custom game menu, make a backup of *resources/GameMenu.res* as it will be replaced to add "Advanced options" menu item.


## 4.1. Installation for 8xxx (Steam)

1. Open game installation directory (where *hl.exe* and *valve* are).
2. Make sure you've made all backups. Extract *valve_addon* to that directory, next to *valve*.
   ```
   Half-Life
   ├── valve
   ├── valve_addon
   ├── valve_hd
   ├── hl.exe
   ├── hl_linux
   ├── ...
   ```
   Replace any conflicting files (you've made backups, right?)
3. Start the game, go to the video options menu and enable "Allow custom addon content".
4. Restart the game. You can use `about` command to check if BHL was installed.


## 4.2. Installation for 4554

1. Open game installation directory (where *hl.exe* is).
2. Make sure you've made all backups. Extract **contents** of *valve_addon* into *valve* directory. Replace any conflicting files.
3. Start the game. You can use `about` command to check if BHL was installed.


Server
======

1. Download the ZIP archive.
   
   Follow the download instructions for client but download server archive.

2. Extract contents of *valve_addon* directory into *valve*.
3. If you use Metamod-P on Linux, you must add `+localinfo mm_gamedll dlls/hl.so` to server launch options. Metamod-P incorrectly parses new ELF files and can't find the .so automatically.
4. Check that the server starts and `aghl.ru` convar is present and contains version of BHL.
   
   If you get a `CXXABI_1.3.8` error, you should try to delete *libstdc++.so.6* from the server root.
   That will make the server use *libstdc++.so.6* from the system, so make sure you have 32-bit libraries installed. 
   
   For Ubuntu/Debian:
   ```bash
   dpkg --add-architecture i386
   apt update
   apt install libc6:i386 libstdc++6:i386
   ```
5. Configure the server. You can find list of convars in the wiki.
