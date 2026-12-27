# iYan for desktop

iYan is the AI workspace of PontSys Inc.: chat, projects, vault, kanban and
automations, with one account on every device. This repository holds the
direct downloads of the desktop app and their documentation. It holds no
source code.

## Download

| System | File |
| --- | --- |
| macOS 12 or later (Apple silicon and Intel) | [iYan-macos.dmg](https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-macos.dmg) |
| Ubuntu 22.04+, Debian 12+, Linux Mint 21+ (64-bit Intel or AMD) | [iYan-linux-x64.deb](https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-linux-x64.deb) |
| Other Linux systems (64-bit Intel or AMD) | [iYan-linux-x64.tar.gz](https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-linux-x64.tar.gz) |
| Windows 10 and 11 (64-bit Intel or AMD), without the Microsoft Store | [iYan-windows-x64-setup.exe](https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-windows-x64-setup.exe) |

### macOS

Open the disk image and drag iYan into Applications. The app is signed by
PontSys Inc. (Apple Developer ID, team `23H46BMB5M`) and notarized by Apple.

### Linux: Ubuntu, Debian, Mint

For Ubuntu 22.04 or later, Debian 12 or later, Linux Mint 21 or later and the
systems built on them. Download the package and install it:

```sh
curl -fsSLO https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-linux-x64.deb
sudo apt install ./iYan-linux-x64.deb
```

iYan is then in the list of applications, and `iyan` starts it from a
terminal. It is installed in `/opt/iyan`.

**Update.** iYan offers a new version itself; the system asks for your password
before installing it. You can also download the new package and install it with
the same command.

**Remove.**

```sh
sudo apt remove iyan
```

Your account is unchanged, and the settings of the app stay in your home folder.

If you used the archive below before, remove its folder: keep one copy only.

### Linux: other systems

The archive needs glibc 2.35 or later, GTK 3, OpenGL ES and libsecret, which
desktops from 2022 on have. A keyring (GNOME Keyring or KWallet) keeps you
signed in. Voice messages need `parecord` and `ffmpeg`. Unpack it in a folder
of its own and start `iyan`:

```sh
mkdir -p ~/Apps/iYan
curl -fsSL https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-linux-x64.tar.gz | tar -xz -C ~/Apps/iYan
~/Apps/iYan/iyan
```

Keep nothing else in that folder: an update replaces it as a whole, and is not
installed by itself when the folder holds other files. To remove iYan, delete
the folder.

Both Linux downloads have Developer mode, the browser and, in an X11 session,
computer control.

### Windows

Windows 10 or 11, 64 bits. The simplest is the Microsoft Store: it installs iYan
and keeps it up to date.

Without the Store, download `iYan-windows-x64-setup.exe` and open it: it
installs iYan for you only, with no administrator rights. This installer is not
signed yet: Windows may show "Windows protected your PC". Check the file against
`SHA256SUMS`, then choose *More info*, *Run anyway*. iYan tells you when a new
version is out and downloads its installer; you open it.

### Phones and stores

iYan is also on the Mac App Store, the App Store, the Microsoft Store and
Google Play: every download is listed on
[iyan.ai/download](https://iyan.ai/en/download).

## Direct download or Mac App Store?

Both are the same app with the same account. The direct download adds what
Apple's App Sandbox does not allow in a Mac App Store app:

- **Developer mode**: iYan works on the files of a folder you choose and runs
  commands there, and asks before it changes anything.
- **Browser**: the assistant drives Chrome, Edge, Chromium or Brave in a
  profile of its own, shown live next to the chat.
- **Computer control**: mouse, keyboard and screen, after you allow it in
  System Settings (Accessibility and Screen Recording).

The browser is beside the chat from the start, and can be turned off. Developer
mode and computer control are off by default and are turned on per conversation.

Do not keep both copies: remove the Mac App Store or TestFlight copy before
installing this one, since both carry the same identifier.

## Updates

The app checks this repository for a newer release, about once an hour,
and offers it in a banner and in Profile. Nothing is installed without your
click. Before replacing itself, the app checks the SHA-256 checksum of the
download. On the Mac it also checks that the update is signed with the
Developer ID of PontSys Inc., and that macOS accepts it (notarization), and
refuses an app that is not the version of the release, or not newer than the
installed one. The Linux files carry no signature: their checksum comes from
the same release. The Linux package is also checked to be iYan, for this
processor and of the version of the release before the system is asked to
install it. The check sends no account data: it is one anonymous request
to GitHub.

## Verify a download yourself

```sh
curl -fsSLO https://github.com/iyan-ai/iyan-desktop/releases/latest/download/iYan-macos.dmg
curl -fsSLO https://github.com/iyan-ai/iyan-desktop/releases/latest/download/SHA256SUMS
shasum -a 256 -c SHA256SUMS --ignore-missing
spctl --assess --type open --context context:primary-signature -v iYan-macos.dmg
```

The last command answers `accepted` and `source=Notarized Developer ID`.

On Linux, download `iYan-linux-x64.deb` (or the archive) and `SHA256SUMS` the
same way, then run `sha256sum -c SHA256SUMS --ignore-missing`.

## Help

[iyan.ai](https://iyan.ai) · support@iyan.ai
