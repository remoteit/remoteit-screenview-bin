# remote.it ScreenView for Arch Linux and Omarchy

See and control this machine's screen from a web browser. This repository holds the install recipe (PKGBUILD) for
Arch Linux; the program itself, for x86_64 and aarch64, is on its [Releases](../../releases) page.

## Install

You need `git` and `base-devel` (Omarchy has both). Run this as your normal user, not root:

```bash
git clone https://github.com/remoteit/remoteit-screenview-bin
cd remoteit-screenview-bin
makepkg -si
```

Then open <http://127.0.0.1:7791/> on the same machine. <http://127.0.0.1:7791/setup> shows what works and what needs a
step. ScreenView answers only on the machine itself; to reach it from anywhere, add port 7791 as a service in
[remote.it](https://remote.it).

**There is no login.** Anyone who can reach that address can see and control the screen, including other users of the
same machine. Don't open port 7791 to a network you don't trust.

If you installed ScreenView from a downloaded package before, pacman asks to remove it: answer yes. Its audit log is
deleted, and edited settings are kept as `/etc/default/remoteit-screenview.pacsave`.

## Update

In the same folder:

```bash
git pull
makepkg -si
```

## Uninstall

```bash
sudo pacman -Rs remoteit-screenview-bin
```

## License

remote.it ScreenView is proprietary software, used under remote.it's
[Terms of Use](https://remote.it/legal/terms-of-use/). It is not open source. Licenses of the third-party software in it
are installed in `/usr/share/licenses/remoteit-screenview/`.
