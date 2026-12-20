Zenolith has no stable release yet. Until then, install a **nightly build**: it is built from every
change and contains the newest features. All packages are available for PCs (x86_64) and ARM
64-bit computers.

## Contents

- [Ubuntu and derivatives](#ubuntu-and-derivatives)
- [Fedora](#fedora)
- [Arch Linux](#arch-linux)
- [AppImage (any Linux)](#appimage-any-linux)
- [Single package files](#single-package-files)
- [Build from source](#build-from-source)
- [Uninstall](#uninstall)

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

The AppImage needs no installation and changes nothing on your system. It does not update itself.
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

- **AppImage:** delete the file. If you registered it with the system, click **Unregister** in the
  settings first.
