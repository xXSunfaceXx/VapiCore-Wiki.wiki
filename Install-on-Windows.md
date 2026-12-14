# Install VapiCore on Windows

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Windows-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Windows) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Windows) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Windows)

Choose the EXE installer for a fixed PC, or the portable ZIP for a USB drive or a separate test folder. Under **Settings → System → About → System type**, check your computer's architecture. A 64-bit Intel or AMD PC uses the **x64** package.

[Build from source](#source)

<a name="installer"></a>

## Install the EXE and start from the Start menu

1. Download the **.exe** listed as the Windows installer and double-click it.
2. Follow the installer, then open **VapiCore** from the Start menu.
3. In setup, choose a writable empty folder for a new database or select the data folder of your existing one. Confirm a requested switch at the bottom of the window. [First launch and setup](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Setup-unlock)

<a name="portable"></a>

## Run the portable ZIP

1. In File Explorer, right-click the **.zip** and select **Extract All**. Choose a writable folder on your PC or USB drive.
2. Open the extracted folder. For x64, start `VapiCore\Windows-x64\VapiCore.exe`. Keep **resources** and all the other files alongside the executable.
3. Portable setup creates `VapiCore\VapiCore_Data`. Take the entire outer **VapiCore** folder to the other PC. Quit VapiCore before ejecting the drive, including from the system tray if closing the window leaves the app running there.

**Windows reports a missing file?** Extract the archive again into a fresh program folder and start the executable there. Opening it inside the ZIP or copying just the EXE leaves required files behind.

<a name="verify"></a>

## Check a download or a publisher warning

Windows may show a SmartScreen warning for an unfamiliar publisher. Check the download source and, when provided, compare the SHA-256 hash of the downloaded installer or ZIP with the one published for that exact file. For example, in PowerShell in the download folder run `Get-FileHash -LiteralPath '.\VapiCore.zip' -Algorithm SHA256`. Replace the example filename with yours. Discard the download if the hashes differ. On a managed PC, ask your administrator about policy blocks. [Microsoft's Get-FileHash guide](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

<a name="source"></a>

## Build VapiCore from source

Download the source code for the version you want from the [VapiCore project on GitHub](https://github.com/xXSunfaceXx/VapiCore) and extract it. Open PowerShell in the folder containing `BUILDING.md`. That file lists the required tools.

The first command checks the prerequisites without installing anything. The second offers to install missing system packages after confirmation, then builds the package. If the system tools are already installed, you can omit `-Install`.

```powershell
.\build-windows.cmd portable -Check
.\build-windows.cmd portable -Install
```

For the EXE installer, replace `portable` with `nsis` in both commands.

The build needs an internet connection to fetch dependencies. Look for your package in `out/`. Local builds do not receive official app updates. To update, repeat these steps with the new source code.

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)
