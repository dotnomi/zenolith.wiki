Zenolith has no stable release yet. Until then, install a **nightly build**: it is built from every
change and contains the newest features. All packages are available for PCs (x86_64) and ARM
64-bit computers.

## Contents

- [Install script](#install-script)
- [Ubuntu and derivatives](#ubuntu-and-derivatives)
- [Fedora](#fedora)
- [Arch Linux](#arch-linux)
- [AppImage (any Linux)](#appimage-any-linux)
- [Single package files](#single-package-files)
- [Build from source](#build-from-source)
- [Uninstall](#uninstall)

## Install script

One command for any distribution. It picks the right way for your system (PPA on Ubuntu, COPR on
Fedora, a package built with `makepkg` on Arch Linux, otherwise the AppImage in `~/.local/bin`)
and asks what to do: install, update or remove, which channel and which version.

```bash
curl -fsSL https://raw.githubusercontent.com/dotnomi/zenolith/main/packaging/install.sh | sh
```

If Zenolith is running, the script asks you to close it first. Older versions are installed as
AppImage. For scripts, `--help` lists the options (`--install`, `--update`, `--uninstall`,
`--channel`, `--version`, `--yes`, `--dry-run`).

Prefer to do it by hand? The sections below show each way.

## Ubuntu and derivatives

For Ubuntu 24.04 and newer, Zorin OS 18, Linux Mint 22 and other systems based on them. Add the
package repository (PPA) once:

```bash
sudo add-apt-repository ppa:dotnomi/zenolith-nightly
```

```bash
sudo apt install zenolith
```

New builds then arrive with your normal system updates. Zenolith appears in the applications menu,
opens `.pdn` files and shows their thumbnails in the file manager.

## Fedora

Add the package repository (COPR) once:

```bash
sudo dnf copr enable dotnomi/zenolith-nightly
```

```bash
sudo dnf install zenolith
```

New builds then arrive with your normal system updates.

## Arch Linux

Zenolith will be on the AUR as `zenolith-git` once new AUR accounts can be registered again. Until
then, build the same package from the repository:

```bash
git clone https://github.com/dotnomi/zenolith.git && cd zenolith
```

```bash
python3 packaging/aur/update-aur.py git build/aur && cd build/aur/zenolith-git && makepkg -si
```

`makepkg` installs the build dependencies, builds the newest state of `main`, runs the tests and
installs the package. To update later, run `makepkg -si` in the same folder again.

## AppImage (any Linux)

1. Open the [latest nightly build](https://github.com/dotnomi/zenolith-nightly/releases/latest) and
   download the AppImage for your computer: `…-x86_64.AppImage` for PCs, `…-aarch64.AppImage` for
   ARM.
2. Make it executable and start it:

```bash
chmod +x Zenolith-nightly-*-$(uname -m).AppImage && ./Zenolith-nightly-*-$(uname -m).AppImage
```

The AppImage needs no installation and changes nothing on your system. It tells you when a new
build is out and replaces itself after one click, see [Settings → Updates](Settings#updates).

HEIC photos need the HEVC codec, which is patented and therefore not part of the AppImage. To open
them, install it once:

```bash
sudo apt install libheif-plugin-libde265
```

On Fedora, install `libheif-freeworld` from [RPM Fusion](https://rpmfusion.org/Configuration).
To get a menu entry, "Open With" for images and `.pdn` thumbnails in the file manager, use
**Register with System** in [Settings → User Interface](Settings#user-interface).

## Single package files

The [latest nightly build](https://github.com/dotnomi/zenolith-nightly/releases/latest) also has a
`.deb` file for Ubuntu 24.04 and an `.rpm` file for the newest Fedora, each for PCs and ARM. They
install that one build and do not update; use the package repositories above for that.

```bash
sudo apt install ./Zenolith-nightly-*-ubuntu24.04-$(dpkg --print-architecture).deb
```

```bash
sudo dnf install ./Zenolith-nightly-*-fedora*-$(uname -m).rpm
```

## Build from source

See [Build from source](https://github.com/dotnomi/zenolith#build-from-source) in the README.

## Uninstall

- **Ubuntu:** remove the program, then the package repository if you like:

```bash
sudo apt remove zenolith
```

```bash
sudo add-apt-repository --remove ppa:dotnomi/zenolith-nightly
```

- **Fedora:**

```bash
sudo dnf remove zenolith
```

```bash
sudo dnf copr remove dotnomi/zenolith-nightly
```

- **Arch Linux:**

```bash
sudo pacman -R zenolith-git
```

- **Install script:** run it again and choose *Remove*, or:

```bash
curl -fsSL https://raw.githubusercontent.com/dotnomi/zenolith/main/packaging/install.sh | sh -s -- --uninstall
```

- **AppImage:** delete the file. If you registered it with the system, click **Unregister** in the
  settings first.
