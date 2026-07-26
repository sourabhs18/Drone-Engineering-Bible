# Day 1 — Setup and First Drone Program

## Detailed steps completed today

1. Opened Windows PowerShell as Administrator.
2. Installed WSL on Windows 11 using the official command:
   - `wsl --install`
   - If needed, installed a specific distro with: `wsl --install -d Ubuntu`
3. Restarted Windows after WSL installation completed.
4. Opened Ubuntu for the first time from the Start menu.
5. Completed Ubuntu initial setup by creating a Linux username and password.
6. Confirmed WSL installation and Ubuntu distribution with:
   - `wsl --list --verbose`
7. Installed Visual Studio Code on Windows if it was not already installed.
8. Installed the VS Code Remote - WSL extension from the Extensions view.
9. Launched VS Code connected to the WSL Ubuntu environment:
   - Opened a WSL terminal and ran `code .`
   - Or used the VS Code command palette and selected `WSL: Connect to WSL`.
10. Verified VS Code opened a remote WSL window by checking the WSL indicator in the bottom-left status bar.
11. Created the first drone program file `hello_drone.py` inside the WSL workspace:
    - `Drone-101/Drone-Engineering-Bible/python/hello_drone.py`
12. Confirmed the program file was created and editable from the WSL-connected VS Code window.

## Notes

- The machine used is Windows 11.
- Ubuntu was installed and run inside Windows Subsystem for Linux (WSL).
- VS Code Remote - WSL lets the editor run inside the Ubuntu environment while staying on Windows.
- The first drone program is in `Drone-101/Drone-Engineering-Bible/python/`.
