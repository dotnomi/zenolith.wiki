## Contents

- [Undo and redo](#undo-and-redo)
- [The History panel](#the-history-panel)
- [Unsaved changes](#unsaved-changes)
- [Crash recovery](#crash-recovery)
- [Crash reports](#crash-reports)

## Undo and redo

| Command | Shortcut |
|---|---|
| Undo | Ctrl+Z |
| Redo | Ctrl+Y |

There is no limit to how many steps you can undo. Each open image has its own history.

## The History panel

The History panel (F6) lists every step since the image was opened or created, with an icon for the
tool or command.

- Click a step to go back to it. The steps after it turn gray and can be redone until you change the
  image.
- The buttons at the bottom jump to the start, undo, redo and jump to the end.

The history is not saved in the image file: after closing an image, it starts fresh.

## Unsaved changes

A dot (•) after the image name in the title and the tab marks unsaved changes. Closing an image or
Zenolith with unsaved changes asks whether to save them first. With several images, one dialog lists
all of them; click a thumbnail to see the image.

## Crash recovery

Zenolith backs up images with unsaved changes in the background. If it closes unexpectedly, the next
start offers to recover them. A recovered image remembers its file: **Save** writes to the original
file as usual.

## Crash reports

If Zenolith crashes, a dialog says so and saves a report on your computer. Nothing is sent on its
own.

- **Report on GitHub** opens a new issue in your browser with the error and your system already
  filled in, and shows the report zip in your file manager. Drag the zip into the issue to attach
  it. You need a GitHub account.
- **Show what the report contains** lists everything in the zip before you share it: the version,
  the error with its stack trace, your last actions and warnings, and the system details from
  **Settings → Diagnostics**. Image content and file names are never part of it.
- Reports are kept in `~/.local/state/zenolith/crashes`; the five newest stay.
