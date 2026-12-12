# Install VapiCore on macOS

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/macOS-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-macOS) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-macOS) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-macOS)

Open ** → About This Mac**. If it says **Chip: Apple M…**, choose **arm64** (Apple Silicon). If it says **Processor: Intel**, choose **x64**. The app package specifies macOS 13 as its minimum. Check the system requirements alongside your download as well.

<a name="install"></a>

## Install from a DMG

1. Download the **.dmg** for your Mac and open it in Finder.
2. Drag **VapiCore.app** into **Applications**. Eject the mounted volume in Finder.
3. Open **Applications → VapiCore**. Choose a writable data folder on first launch. You can select an existing profile on a connected drive. [Open a data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder#location)

If the release includes a SHA-256 checksum, compare it before opening the DMG. In the download folder, run `shasum -a 256 "VapiCore.dmg"` using your actual filename.

<a name="security"></a>

## If the app will not open

- **Unsupported on this Mac.** Check the processor, macOS version and DMG architecture. Download the matching package if these differ.
- **macOS cannot verify the developer.** Check the source and any published checksum. Apple explains how to approve an individual app you trust under **System Settings → Privacy & Security**. For a malware or damaged-file warning, stop and check the download. [Apple's guide to opening apps safely](https://support.apple.com/en-us/102445)
- **Data cannot be saved.** Start the app from **Applications**. Choose a writable folder in your home directory or on a writable drive for your data. A mounted installation image is unsuitable.

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)
