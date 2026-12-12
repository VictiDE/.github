<p align="center">
  <img src="victide-logo.svg" alt="VictiDE logo" height="112">
</p>

<h1 align="center">VictiDE</h1>

<p align="center">A desktop environment for Linux on Wayland, written in Rust.</p>

VictiDE is made of separate programs with clear borders: a compositor with its own renderer, a window manager, a scene runtime, a shell, a portal backend, shared settings and a launcher that starts and supervises them. Its priority is the quality of what is drawn: glass, blur, refraction and motion.

The whole desktop can change its look: three looks are built in (the default one, a classic one and a flat one with a panel and a menu), and a look can restyle the shell, the window frames, the lock screen's backdrop and the compositor's effects. A look can also be built on another one and change only what it wants to, and the parts of the panel, the menu and the tray can be hidden, moved and reordered in Settings.

Plugins written in Luau add indicators, widgets, shortcuts, keyboard modes and key remaps; each runs in its own sandboxed process with the permissions approved when it was installed, and never sees the lock screen, a password prompt or a window marked secret.

> **Before the first public release.** Versions up to 0.2.4 were not published; 0.3.1 is being prepared and will be the first. Until it is out, the repositories linked below are not public yet and there are no packages; this page describes what the release will contain.

![The VictiDE desktop: the bar, two desktop widgets and the dock over the default wallpaper](desktop.jpg)

*Rendered by the project's end-to-end tests on software Vulkan; the dock entries are placeholders.*

## The repositories

| Repository | What it is | Written in |
|---|---|---|
| [victi-session](https://github.com/VictiDE/victi-session) | The VictiDE session launcher, the build of all nine parts, the packaging and the user manual. | Rust, shell, Python |
| [limen](https://github.com/VictiDE/limen) | The VictiDE compositor: Wayland, its own wgpu renderer, glass materials. | Rust |
| [limen-protocols](https://github.com/VictiDE/limen-protocols) | The `limen_*` Wayland protocols of VictiDE, as XML and generated Rust bindings. | XML, Rust |
| [metator](https://github.com/VictiDE/metator) | The VictiDE window manager: scrolling, tiling and stacking; frames, switcher and overview. | Rust, Luau (user scripts) |
| [scaena](https://github.com/VictiDE/scaena) | The VictiDE scene runtime: draws the desktop's scenes and runs their Luau logic; a fork of pleamar. | Rust, Luau |
| [victi-shell](https://github.com/VictiDE/victi-shell) | The VictiDE shell: bar, dock, launcher, notifications, desktop widgets, screen lock, login screen, the built-in looks, and the supervisor that runs them and the plugins. | Rust, scene language, Luau |
| [victi-portal](https://github.com/VictiDE/victi-portal) | The VictiDE backend for xdg-desktop-portal: screen sharing, screenshots, appearance settings. | Rust |
| [victi-config](https://github.com/VictiDE/victi-config) | The VictiDE settings: schema, defaults, loader and checker shared by every part. | Rust |
| [victi-settings](https://github.com/VictiDE/victi-settings) | The VictiDE Settings window: changes the settings files so nobody has to edit TOML by hand. | Rust, scene language |

How the parts fit together:

```mermaid
flowchart TD
    victi_session["victi-session<br/>launcher: starts the parts, keeps them running"]
    apps["applications<br/>X11 programs through xwayland-satellite"]
    limen["limen<br/>compositor"]
    limen_protocols["limen-protocols<br/>the limen_* protocol XML that limen and its clients share"]
    metator["metator<br/>window manager"]
    victi_shell["victi-shell<br/>bar, dock, lock, ..."]
    victi_portal["victi-portal<br/>screenshots, screen casts"]
    xdp["xdg-desktop-portal"]
    scaena["scaena<br/>scene runtime: draws their frames, panels and dialogs"]
    victi_settings["victi-settings<br/>the Settings window"]
    victi_config["victi-config<br/>settings schema and defaults"]
    files[("~/.config/victi/*.toml")]

    victi_session -->|"starts"| limen
    victi_session -.->|"starts"| metator
    victi_session -.->|"starts"| victi_shell
    victi_session -.->|"starts"| victi_portal
    apps -->|"Wayland"| limen
    metator -->|"window management, one client only"| limen
    victi_shell -->|"layer shell, glass"| limen
    victi_portal -->|"screen capture"| limen
    victi_portal <-->|"D-Bus"| xdp
    limen --- limen_protocols
    metator -->|"drawn with"| scaena
    victi_shell -->|"drawn with"| scaena
    victi_portal -->|"drawn with"| scaena
    victi_settings -->|"drawn with"| scaena
    victi_settings -->|"writes"| files
    files -->|"read by every part through"| victi_config

```

Arrows point from a part to what it uses. The launcher starts every part: the compositor first, then the window manager, the shell and the portal (dotted arrows).

Where to start reading: [victi-session](https://github.com/VictiDE/victi-session). Its README covers installing and first use, and its `docs/manual/` is the user manual.

## Install

From the release on, on Arch Linux, from the AUR:

```
yay -S victi          # the meta package: builds and installs every part
paru -S victi         # the same, with paru
```

`victi-git` will build the tips of `main` and `victi-bin` will install the release's prebuilt packages. Building from source, the build dependencies and notes for other distributions: [victi-session, "Install"](https://github.com/VictiDE/victi-session#install).

## Status and limits

Version 0.3.1 is in preparation; all nine repositories carry the same version and are released together. Linux on Wayland, x86_64.

- Tested by the project's own suites on software Vulkan (lavapipe) and on one desktop computer: an NVIDIA GeForce RTX 4060 with NVIDIA's proprietary driver, one monitor, an Arch-based system.
- Not tested: AMD and Intel graphics (Mesa's drivers), laptops, more than one real monitor, sleep and resume, a real screen reader, and VictiDE's own login screen with a real greetd.
- Packages are prepared for Arch Linux only. The Fedora spec and the Nix flake in victi-session are skeletons that were never built.

The full list of what works and what does not is chapter 1 of the [manual](https://github.com/VictiDE/victi-session/blob/main/docs/manual/01-what-is-victide.md).

## Problems and vulnerabilities

Report a problem in the issue tracker of the repository it belongs to; when it is not clear which part is at fault, use [victi-session's](https://github.com/VictiDE/victi-session/issues) and attach the output of `victi-session --version --all`.

Do not open a public issue for a vulnerability. Use GitHub's private vulnerability reporting on the repository concerned: its Security tab, "Report a vulnerability".

## Licence

| Repository | Licence |
|---|---|
| limen, metator, victi-shell, victi-portal, victi-config, victi-settings, victi-session | GPL-3.0-only |
| limen-protocols | MIT |
| scaena | BSD-3-Clause, as [pleamar](https://github.com/k4ditano/pleamar), which it is a fork of |

Logo: the VictiDE logo (`victide-logo.svg`) is VictiDE's own artwork, Copyright (C) 2026 The VictiDE authors, under the GNU General Public License, version 3, as victi-settings (where it ships) records it.
