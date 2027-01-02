# Installing VEX Desktop

Take the files from the [releases](https://github.com/vexdynamics/vex-desktop/releases) or from [vexdynamics.com/vex/download](https://vexdynamics.com/vex/download), and from nowhere else.

## Windows

You need Windows 10 or 11, 64-bit (x86-64).

**Installer.** Open `VEX-Windows-x64-Setup.exe` and follow it. It installs into your own user folder, adds VEX to the Start menu and, if you want, to the desktop.

**Portable.** Unpack `VEX-Windows-x64-Portable.zip` and start `VEX.exe`. Only the program is portable: your identity and messages are in your user folder, as with the installer.

**“Windows protected your PC”.** This beta has no code-signing certificate, so Windows does not know its publisher. [Compare the checksum](#checksums) first. Then choose *More info* and *Run anyway*.

## Linux

You need a 64-bit system (x86-64) with glibc 2.35 or later, such as Ubuntu 22.04, Debian 12 or Fedora 36, and a desktop with X11 or Wayland. VEX draws with Vulkan or OpenGL.

**Debian, Ubuntu and relatives:**

```sh
sudo apt install ./VEX-Linux-amd64.deb
```

**AppImage.** Allow it to be executed, in the properties of the file or like this, and start it:

```sh
chmod +x VEX-Linux-x86_64.AppImage
./VEX-Linux-x86_64.AppImage
```

If your system has no FUSE, start it with `--appimage-extract-and-run`.

**Archive.** Unpack `VEX-Linux-x86_64.tar.gz` and start `VEX/vex-desktop`. It needs `libxkbcommon` and `libxkbcommon-x11`, which most desktops have.

## Checksums

Every release has a file `SHA256SUMS`. Your result has to be the same as the line there.

Windows, in PowerShell:

```powershell
Get-FileHash .\VEX-Windows-x64-Setup.exe
```

Linux, with `SHA256SUMS` in the same folder:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

This shows that your download is the file that was published here. It is not a signature: neither the packages nor the checksums are signed in this beta. `release.json` has the same information for programs.

## Updates

VEX does not update itself. Close it, then install the new version over the old one. Your identity, messages and settings stay, with one exception: what Beta 3 or earlier stored cannot be opened. VEX asks then whether to start over, and removes nothing unless you agree.

## Your data

| | |
| --- | --- |
| Windows | `C:\Users\YOU\.vex` |
| Linux | `~/.vex` |

Do not copy this folder to a second computer to use both; [restore a backup](IDENTITY.md) there instead.

## What VEX lends

Files are shared among members. For that, VEX may use up to about 1 GB of your disk to hold encrypted parts of files that members of your communities share. It cannot read them. Change the amount, or set it to nothing, under *Settings*, *Swarm Contribution*.

## Removing VEX

Windows: *Settings*, *Apps*, *VEX*, *Uninstall*. Debian and Ubuntu: `sudo apt remove vex-desktop`. Otherwise delete the file. Your data stays in the folder above. Delete that too only if you have a backup of your identity, or do not want it any more.
