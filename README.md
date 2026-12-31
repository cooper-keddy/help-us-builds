<img src="https://raw.githubusercontent.com/cooper-keddy/help-us-builds/main/main-logo.png" alt="Help Us" width="420">

### [Download the latest launcher](https://github.com/cooper-keddy/help-us-builds/releases/latest)

| Windows | Linux and Steam Deck |
| --- | --- |
| [Help-Us-Launcher.exe](https://github.com/cooper-keddy/help-us-builds/releases/latest/download/Help-Us-Launcher.exe) | [Help-Us-Launcher](https://github.com/cooper-keddy/help-us-builds/releases/latest/download/Help-Us-Launcher) |

Choose the launcher for your x86-64 computer. Open it, let the game finish updating, then choose **Play**. No GitHub account is needed. **Options** lets the host download, select or remove an optional local model for journal entries. Phones only need a browser.

**Windows** — Save the EXE somewhere convenient and run it.

**Linux and Steam Deck** — Save the launcher in Desktop Mode. Open its file properties, enable execution under Permissions, then double-click it. For a permanent Steam shortcut, run these commands in Konsole after downloading it to Downloads.

```sh
chmod +x ~/Downloads/Help-Us-Launcher
~/Downloads/Help-Us-Launcher --install
```

Add `/home/deck/.local/share/help-us-main/Help-Us-Launcher` to Steam as a non-Steam game. Leave forced Proton off. If you have the old script, install this launcher once to keep your shortcut. Linux requires glibc 2.35 or newer.

The launcher checks for game updates on startup. Once installed, the game also works offline. GitHub's automatic source archives only contain the download repository.
