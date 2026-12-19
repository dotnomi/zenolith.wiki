Where Zenolith is heading, cut into vertical slices: each slice is a complete piece you can use,
from the user interface down to packaging, and ships on its own.

> [!NOTE]
> The order can change, and there are no dates. Every finished slice shows up in the nightly builds
> first and in **Help → What's New**.

## Contents

- [Done](#done)
- [Before the first stable release](#before-the-first-stable-release)
- [After the first stable release](#after-the-first-stable-release)

## Done

| Slice | What you get |
|---|---|
| **The editor** | Images, layers, all tools, adjustments and effects with live preview, the common file formats and `.pdn`, crash recovery. |
| **Nightly builds** | An AppImage and a Debian package for every change, to try new features [before they are released](https://github.com/dotnomi/zenolith-nightly/releases). |

## Before the first stable release

### 1. Install with one command

Install and update Zenolith with the package manager you already use.

- An install command for any distribution
- A PPA for Ubuntu and its derivatives
- A package in the AUR for Arch Linux

**Done when** `apt install zenolith` or `yay -S zenolith` works and updates arrive with the system
updates.

### 2. Stay up to date

Zenolith tells you when a new version is out.

- Choose a channel in the settings: *Release* or *Nightly*
- A notice at start when an update is available, and an update button in the title bar
- The AppImage updates itself, with a checked signature
- Asks once before it ever goes online

**Done when** a new build in your channel shows up in Zenolith within a day, and the AppImage
replaces itself after one click.

### 3. Report a crash in two clicks

When Zenolith crashes, it says so and helps you report it.

- A dialog right after the crash, with what went wrong and the full report to look at
- **Report** opens a prefilled issue on GitHub and shows a zip with the details to drop into it
- The report holds the version, the error, the last actions and your system, but never image
  content, file names or your user name

**Done when** a crash leads to an issue with everything needed to find the bug, without asking the
reporter anything else.

### 4. Plugins

Extend Zenolith with your own effects, adjustments and file formats.

- A documented plugin interface with an example plugin
- Plugin settings get dialogs and live preview like the built-in effects
- Turn plugins on and off in the settings

**Done when** a plugin from a separate repository can be installed and works like a built-in effect.

### 5. Modern file formats

Open and save HEIC, AVIF, JPEG XL and JPEG XR with the same save options as the other formats.

**Done when** photos from current phones open directly and can be saved back without losing color
profiles or metadata.

### 6. First stable release

The first release for everyday use, numbered like every release by year, month and a running number
(for example `2027.3.412`): packages in the repositories, a full changelog and a user guide.

## After the first stable release

### History after reopening

Close an image and open it again later with its full history, kept in a local cache on your
computer.

**Done when** undo works across restarts without changing the image file.
