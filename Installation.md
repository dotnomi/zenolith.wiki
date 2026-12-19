Zenolith has no stable release yet. Until then, install a **nightly build**: it is built from every
change and contains the newest features.

## Contents

- [AppImage (any Linux)](#appimage-any-linux)
- [Debian package (Ubuntu and derivatives)](#debian-package-ubuntu-and-derivatives)
- [Build from source](#build-from-source)
- [Uninstall](#uninstall)

## AppImage (any Linux)

1. Open the [latest nightly build](https://github.com/dotnomi/zenolith-nightly/releases/latest) and
   download `Zenolith-nightly-<commit>-x86_64.AppImage`.
2. Make it executable and start it:

```bash
chmod +x Zenolith-nightly-*-x86_64.AppImage
./Zenolith-nightly-*-x86_64.AppImage
```

The AppImage needs no installation and changes nothing on your system. To get a menu entry, "Open
With" for images and `.pdn` thumbnails in the file manager, use **Register with System** in
[Settings → User Interface](Settings#user-interface).

## Debian package (Ubuntu and derivatives)

For Ubuntu 24.04, Zorin OS 18, Linux Mint 22 and other systems based on Ubuntu 24.04:

```bash
sudo apt install ./Zenolith-nightly-*-ubuntu24.04-amd64.deb
```

Zenolith then appears in the applications menu, opens `.pdn` files and shows their thumbnails in the
file manager. Installing a newer build or a later stable release replaces it.

## Build from source

See [Build from source](https://github.com/dotnomi/zenolith#build-from-source) in the README.

## Uninstall

- **AppImage:** delete the file. If you registered it with the system, click **Unregister** in the
  settings first.
- **Debian package:**

```bash
sudo apt remove zenolith
```
