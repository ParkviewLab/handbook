<!--
SPDX-FileCopyrightText: 2026 Gary Frattarola <garyf@parkviewlab.ai>
SPDX-License-Identifier: CC-BY-4.0
-->

# Electron tooling: the reasoning, the evidence and the decisions

This file is the second half of the record of how an Electron app is built and packaged. The line between the two is what a reader needs: [`electron-tooling.md`](electron-tooling.md) keeps every rule and every reason needed to apply one, and this file adds what is needed only to reopen a decision or to diagnose the fault a rule prevents: the evidence, the means of checking, and the dated decisions. Entries are in date order and the record at the foot summarises them. Dates are those of America/Los_Angeles.

It is a record, so it describes the past and keeps doing so ([`documentation.md`](documentation.md#documents-and-records)). An open question does not belong here; one about Electron tooling as it now stands goes to [`in-flight_ideas.md`](in-flight_ideas.md).

## 2026-12-08: the Linux icon sizes and the window's name

On Ubuntu 26.04 (GNOME on Wayland), the Dock and the app switcher (Alt-Tab) showed GNOME's generic icon for four Electron apps installed from their `.deb` files (Koinographa, garnet-scoping, Luxprax and PensaGrex), whilst Scrinotia, also Electron, and phonorheos, a Tauri app, showed their own. Two separate faults produce that symptom, and both were present.

The first fault is the icon's size. The `.deb` of each of the four installed one icon, `/usr/share/icons/hicolor/1024x1024/apps/<name>.png`. The hicolor theme's `index.theme` lists sizes up to 512 and `scalable`, and no `1024x1024`; the icon lookup reads only the directories the theme lists, so the desktop entry's `Icon=<name>` resolved to nothing. Asked through GTK (`Gtk.IconTheme.has_icon`), the lookup returned False for the four names and True for `scrinotia` and `phonorheos`, whose packages install 16 to 512 px. electron-builder installs `build/icon.png` as it is; it does not downscale it into the theme's sizes, although `electron-tooling.md` had said it derived the Linux icons. When the four icons were copied by hand at 16 to 512 px into `~/.local/share/icons/hicolor/<n>x<n>/apps/`, the lookup returned True for all four, and the Dock showed them.

The second fault is the window's name. GNOME shows a running window with its app's icon only if it can match the window to a desktop entry, which on Wayland it does by the window's app_id: the app_id must equal the entry's id (the file name less `.desktop`) or its `StartupWMClass`. With the icons in place, the Dock showed them but Alt-Tab did not, and after signing out and in, with garnet-scoping and PensaGrex started at login, their windows again showed the generic icon: the windows were not matched to their entries. Electron takes the Wayland app_id from the package's `desktopName`. A copy of the installed Koinographa, with `"desktopName": "koinographa.desktop"` written into its packaged `package.json`, was launched with `WAYLAND_DEBUG=1`, and its window sent `xdg_toplevel.set_app_id("koinographa")`, the entry's id. What app_id the unpatched windows sent was not read: GNOME refuses `org.gnome.Shell.Introspect.GetWindows` to other clients, and the running instances were not relaunched under `WAYLAND_DEBUG`. electron-builder 26.18.0 says the same when it packages an app without `desktopName`: a build of Koinographa's `develop` printed that desktop environments may not link running windows to the `.desktop` entry, and named `desktopName` and `linux.syncDesktopName: true` as the fix.

Scrinotia had met both faults a month before and fixed both in one change (Scrinotia commit 4377d52, 6 November 2026): `build/icons/` with 16 to 512 px, and `desktopName` with `linux.syncDesktopName: true`. Luxprax later copied the second half (its `desktopName`, `syncDesktopName`, and a `REUSE.toml` entry for `build/icons/**`) but not the icons. The handbook took neither: its line on the app icon stayed as it was, so every app that followed it inherited both faults. The rules in [`electron-tooling.md`](electron-tooling.md#packaging-electron-builderyml) now carry both halves, and the template sets `syncDesktopName`.

How to check each fault on a machine, without a release:

- **The icon.** Run `Gtk.IconTheme.get_for_display(Gdk.Display.get_default()).has_icon("<name>")` in the desktop session (Python with GTK 4, `WAYLAND_DISPLAY` and `XDG_RUNTIME_DIR` set to the session's). False means no icon at a size the theme lists; `find /usr/share/icons -iname '<name>.*'` shows where the package put it.
- **The window's name.** Start the app with `WAYLAND_DEBUG=1` and read the `set_app_id(...)` line in its output; it must equal the desktop entry's id or its `StartupWMClass`. An app holding a single-instance lock must not already be running.
- **A trial of either fix.** Icons copied into `~/.local/share/icons/hicolor/<n>x<n>/apps/` take effect without sudo; remove them afterwards, since they shadow the packaged ones. A `desktopName` can be tried on a copy of the installed app in the home directory, its `package.json` inside `resources/app.asar` rewritten in place at the same length, launched with `--no-sandbox` (the copy's `chrome-sandbox` is no longer owned by root).

## Record

| Date | Decision | Ground |
|---|---|---|
| 2026-12-08 | An Electron app commits `build/icons/` at 16, 24, 32, 48, 64, 128, 256 and 512 px beside `build/icon.png`, covered in `REUSE.toml` | The hicolor theme lists no 1024 px size; from the 1024 px PNG alone the launcher has no icon |
| 2026-12-08 | An Electron app sets `desktopName` to its desktop entry's file name, and the template sets `linux.syncDesktopName: true` | The Wayland app_id comes from `desktopName`; GNOME matches a running window to its entry, and so to its icon, by it |
