# Install VapiCore on Linux

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)

[Deutsch](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Linux-installieren) · [English](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Install-on-Linux) · [Français](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Installer-sous-Linux) · [Español](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Instalar-en-Linux)

You need a Linux desktop, a package that matches the computer and a folder you can write to. The packages include the app runtime, so you can run them without installing Node.js. In a terminal, `uname -m` identifies the architecture. Choose **x64** for `x86_64` or **arm64** for `aarch64` if that package is available.

| I want to … | Package |
| --- | --- |
| install through my software centre | [Flatpak](#flatpak) |
| launch a single application file | [AppImage](#appimage) |
| keep the extracted program in a fixed folder | [TAR.GZ](#tar) |
| carry the app and data on a USB drive | [Portable ZIP](#portable) |
| build VapiCore myself | [Build from source](#source) |

<a name="flatpak"></a>

## Install the Flatpak

1. Download the **.flatpak** file. Open it in your software centre, such as Discover, and select **Install**. Your distribution needs Flatpak support. [Set up Flatpak for your distribution](https://flatpak.org/setup/)
2. You can also open a terminal in the folder containing the download. For this example, rename the file to `VapiCore.flatpak`, then run:

   ```sh
   flatpak install --user ./VapiCore.flatpak
   flatpak run xyz.vapicore.VapiCore
   ```

3. After installation, look for VapiCore in the applications menu. If Flatpak reports a missing **Freedesktop Platform**, set up the software source recommended on the Flatpak page for your distribution, then retry. Installing the runtime may require internet access. [Flatpak bundles](https://docs.flatpak.org/en/latest/single-file-bundles.html)

**Updating a downloaded bundle.** The update notification can take you to the new bundle. Open it with your software centre. To replace it from the terminal, quit VapiCore fully and run `flatpak install --user --reinstall ./VapiCore.flatpak` with the new file. Reopen the app with your existing data folder.

**Is the package installed?** Run `flatpak info xyz.vapicore.VapiCore` to check the local installation. If the menu entry fails, launch `flatpak run xyz.vapicore.VapiCore` in a terminal and note the first message that prevents startup.

<a name="appimage"></a>

## Run an AppImage

1. Move the **.AppImage** to a permanent location, such as an Applications folder in your home directory.
2. Open the file's properties, allow execution as a program and double-click it. To use the terminal, rename the file to `VapiCore.AppImage` and run these commands from its folder:

   ```sh
   chmod u+x ./VapiCore.AppImage
   ./VapiCore.AppImage
   ```

3. For an applications-menu shortcut, open **Settings → Appearance → Applications menu** and create the menu entry. After moving the file, launch it from its new location and rewrite the entry.

**No window opens?** Launch it from the terminal to read the error. For “Permission denied”, check the execution permission and try a folder on your internal drive. If the message names `libfuse.so.2` or FUSE, follow the instructions for your distribution. The Flatpak is another option. [AppImage FUSE troubleshooting](https://docs.appimage.org/user-guide/troubleshooting/fuse.html)

<a name="tar"></a>

## Extract a TAR.GZ

Extract the entire **.tar.gz** archive into a writable folder. Open the extracted program directory and launch **VapiCore**, or run `./VapiCore` in a terminal there. Keep the executable and its supporting files together. You can create a menu entry as described for the AppImage.

<a name="portable"></a>

## Use the portable ZIP on a USB drive

Extract the full ZIP onto a writable drive. On x64, launch `VapiCore/Linux-x64/VapiCore.AppImage`. Setup creates **VapiCore_Data** inside the outer VapiCore folder, alongside the program directory. Take the whole folder when moving the app and data. Quit VapiCore fully before ejecting the drive. If the drive disallows running programs, launch a local copy of the app and choose the data folder on the drive. [Choose a data folder](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/EN-Database-data-folder#location)

<a name="source"></a>

## Build VapiCore from source

Download the source code for the version you want from the [VapiCore project on GitHub](https://github.com/xXSunfaceXx/VapiCore) and extract it. Open a terminal in the folder containing `BUILDING.md`. That file lists the required tools.

The first command checks the prerequisites without installing anything. The second offers to install missing system packages after confirmation, then builds the package. If the system tools are already installed, you can omit `--install`.

```sh
bash build-linux.sh appimage --check
bash build-linux.sh appimage --install
```

For another format, replace `appimage` in both commands with `flatpak`, `tar` for TAR.GZ or `portable` for a portable ZIP.

The build needs an internet connection to fetch dependencies. Look for your package in `out/`. Local builds do not receive official app updates. To update, repeat these steps with the new source code.

[Technical help](https://github.com/xXSunfaceXx/VapiCore-Wiki/wiki/Technical-Help)
