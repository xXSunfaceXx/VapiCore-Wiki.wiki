# Install VapiCore on macOS

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

<a name="install"></a>

**VapiCore 0.2.5 Beta** runs on macOS 13 or later. Download `VapiCore-0.2.5-beta-darwin-universal.dmg` for both Apple Silicon and Intel Macs.

**Updating from 0.2.4 Beta** · [Check for updates in VapiCore](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Network-ATF-app-updates#updates). The Intel version downloads `VapiCore-0.2.5-beta-darwin-x64.dmg`. It’s an exact copy of the Universal DMG. You only need one file.

**Older downloads** · Version 0.2.4 Beta has two separate packages. Open ** → About This Mac** to check your processor. Choose **arm64** for Apple Silicon or **x64** for Intel. Check the system requirements for the version you’re downloading. If you still use 0.2.2 or 0.2.3, install this update manually.

> **Experimental** · We’ve had limited opportunities to test [FIDO2 and OpenPGP](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Password-additional-protection#factor) setup and unlocking on Macs. When [reporting an issue](https://github.com/xXSunfaceXx/VapiCore/issues), please include your Mac’s chip, macOS version and security key model. Keep PINs, key files and personal information private.

[Build from source](#source)

## Install from a DMG

1. Download the DMG from [GitHub](https://github.com/xXSunfaceXx/VapiCore/releases) or [GitLab](https://gitlab.com/xXSunfaceXx/VapiCore/-/releases).
2. Compare your download’s checksum with the matching entry in `SHA256SUMS`. Open Terminal in the download folder and use the actual filename. Stop if the checksums differ.

   ```sh
   shasum -a 256 "VapiCore-0.2.5-beta-darwin-universal.dmg"
   ```

3. Open the DMG in Finder. Drag **VapiCore.app** into **Applications**. Eject the mounted volume in Finder.
4. Open **Applications → VapiCore**. Choose a writable data folder on first launch. You can select an existing profile on a connected drive. [Open a data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder#location)

<a name="security"></a>

## If the app will not open

- **Unsupported on this Mac.** Check that you have macOS 13 or later. For older versions of VapiCore, check that the package matches your processor.
- **macOS cannot verify the developer.** Check the source and any published checksum. Apple explains how to approve an individual app you trust under **System Settings → Privacy & Security**. For a malware or damaged-file warning, stop and check the download. [Apple's guide to opening apps safely](https://support.apple.com/en-us/102445)
- **Data cannot be saved.** Start the app from **Applications**. Choose a writable folder in your home directory or on a writable drive for your data. A mounted installation image is unsuitable.

<a name="source"></a>

## Build VapiCore from source

Download the source code for the version you want from the [VapiCore project on GitHub](https://github.com/xXSunfaceXx/VapiCore) and extract it. Open Terminal in the folder containing `BUILDING.md`. That file lists the required tools.

The first command checks the prerequisites without installing anything. The second offers to install missing system packages after confirmation, then builds the package. If the system tools are already installed, you can omit `--install`.

```sh
bash build-macos.sh dmg --check
bash build-macos.sh dmg --install
```

The build needs an internet connection to fetch dependencies. Look for your package in `out/`. Local builds do not receive official app updates. To update, repeat these steps with the new source code.

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)
