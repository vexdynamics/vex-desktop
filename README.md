<img src="images/icon.png" alt="" width="72" align="left">

# VEX Desktop

VEX is a lightweight, distributed communication platform combining real-time chat, communities, social feeds, forums and file sharing.

**[Download for Windows](https://github.com/vexdynamics/vex-desktop/releases/download/v0.1.0-beta.4/VEX-Windows-x64-Setup.exe)** ·
**[Download for Linux](https://github.com/vexdynamics/vex-desktop/releases/download/v0.1.0-beta.4/VEX-Linux-x86_64.AppImage)** ·
[Web app](https://chat.vexdynamics.com) ·
[All releases](https://github.com/vexdynamics/vex-desktop/releases) ·
[vexdynamics.com/vex](https://vexdynamics.com/vex)

![A community in VEX Desktop](images/chat.png)

> [!WARNING]
> **This is a beta.** Nobody independent has reviewed its encryption. Do not trust it with anything whose loss or exposure would hurt you. [What is protected, and what is not](SECURITY.md).

## What it does

- **Communities**: chat channels and forum boards, invitations, roles and moderation. You create one in the app and choose its channels.
- **Private communities and direct messages**, end-to-end encrypted for their members.
- **A feed** of short posts, with replies, reposts and likes.
- **File sharing**: files are encrypted on your computer before they are sent.
- **An identity that is yours**: a key on your computer instead of an account on a server. Use the same identity in the web app and on the desktop.
- **Skins and addons**, keyboard shortcuts for everything common, and a compact mode in the way of classic chat programs.

![Creating a community](images/community.png)

## Install

| | File | |
| --- | --- | --- |
| **Windows 10, 11** (64-bit) | `VEX-Windows-x64-Setup.exe` | Installs for you only. No administrator rights needed. |
| | `VEX-Windows-x64-Portable.zip` | Unpack anywhere and start `VEX.exe`. |
| **Linux** (x86-64) | `VEX-Linux-x86_64.AppImage` | One file for most distributions. |
| | `VEX-Linux-amd64.deb` | Debian 12, Ubuntu 22.04 and later. |
| | `VEX-Linux-x86_64.tar.gz` | The program, to put where you like. |

There is no version for macOS, phones or ARM computers yet. The [web app](https://chat.vexdynamics.com) works there in current browsers.

[Installation, checksums and updates](docs/INSTALL.md)

## First steps

1. **Start VEX** and choose *Create new identity*. Do you use the web app already? Then [bring your identity from there](docs/IDENTITY.md#from-the-web-app).
2. **Join a community** with an invite link, or [create your own](docs/COMMUNITIES.md). To be carried by the server of VexDynamics, a new community needs a hosting code while that is in private beta.
3. **Write down your recovery words**, or save a backup: *Settings*, *Recovery*. Nobody can reset your identity for you.

## Help

- [Installation](docs/INSTALL.md) · [Identity and backups](docs/IDENTITY.md) · [Communities](docs/COMMUNITIES.md) · [Known limitations](docs/LIMITATIONS.md)
- [Report a problem or suggest something](https://github.com/vexdynamics/vex-desktop/issues/new/choose)
- [Report a security problem in private](SECURITY.md#reporting-a-vulnerability)

## About this repository

It holds the releases of VEX Desktop, its documentation and its issues. The source code is not published. VEX Desktop is free to use; see [LICENSE.txt](LICENSE.txt). The licences of the libraries in it come with every package, in `THIRD-PARTY-LICENSES.txt`.

VEX is a product of [VexDynamics](https://vexdynamics.com).
