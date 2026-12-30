# Help Us • Playtest downloads

## Linux and Steam Deck

[Download Help-Us-Launcher](https://github.com/cooper-keddy/help-us-builds/releases/latest/download/Help-Us-Launcher) · [Standalone game ZIP](https://github.com/cooper-keddy/help-us-builds/releases/latest/download/Help-Us-Linux.zip)

1. In Desktop Mode save the launcher to Downloads as `Help-Us-Launcher`.
2. Open Konsole and run `python3 ~/Downloads/Help-Us-Launcher --install`. This installs the launcher and downloads the game. Python 3.8+ and x86-64 Linux with glibc 2.35+ are required.
3. In Steam choose **Add a Non-Steam Game → Browse**. Paste `/home/deck/.local/share/help-us-main/Help-Us-Launcher` on Steam Deck. For another account replace `/home/deck` with your home directory. Use native Linux with forced Proton off.

Open the launcher to check for new builds. No sign-in required. A failed update falls back to the cached game. For rollback set the Steam launch option to `--previous`. Use `--offline` to skip the update check. Clear the option to resume updates.

For a standalone game, extract the ZIP, enable execution on `Help-Us` in file properties and launch it directly. This bypasses automatic updates.
