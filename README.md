# Tombs VI Launcher 1.0.9 change log below
fixed controllers not working in 4.5.1
fixed game saves not being recognized from original version of gimmzy larp

Tombs VI Launcher is a Windows GUI for starting a selected Gimmzy LARP runtime with a game executable. The launcher includes these runtime versions:

- Gimmzy 4.5.1 (selected by default)
- Gimmzy 4.04
- Gimmzy 3.0

The **Currently selected** field updates with the runtime dropdown. The selected runtime is the one used the next time you click **Launch game**.

## Using the launcher

1. Start `Tombs VI Launcher.exe`.
2. Check the game executable path. It defaults to the supplied game path when that file exists. Use **Browse game EXE…** to choose a different executable.
3. Choose a LARP runtime and console (Series X or Series S).
4. Choose **Use game setting** for the game's default resolution, or select a listed resolution.
5. Click **Launch game**. Runtime output and errors appear in the log area.

Memory budgets use the runtime defaults; the GUI does not set manual caps.

## Files and storage

The launcher is a single executable containing the LARP runtimes, shader replacement files, and DirectX 12 Agility runtime files. When launched, it extracts the selected runtime and support files under:

`%LOCALAPPDATA%\GIMZZY\Runtime\`

The selected game path is remembered in:

`%LOCALAPPDATA%\GIMZZY\Launcher\game-executable.txt`

LARP title save data is stored separately from the game files at:

`%LOCALAPPDATA%\larp\data\<TITLE_ID>\storage`

`<TITLE_ID>` is read from the game's `MicrosoftGame.config`. LARP cache files are kept under `%LOCALAPPDATA%\larp\cache`. The launcher does not edit or replace files in the selected game folder.
