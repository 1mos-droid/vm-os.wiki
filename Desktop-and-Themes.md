# 🖥️ Desktop and Themes

> [!NOTE]
> The graphical packages are **off in the default image** until the session has been booted on real hardware. Everything below runs on a normal Linux desktop in mock mode (`--mock`).

## 🪟 The desktop

<img src="https://raw.githubusercontent.com/1mos-droid/vm-os/main/docs/assets/shell-desktop.png" alt="HyperOS desktop" width="100%">

| Part | What it does |
| --- | --- |
| **Top bar** | Search, a pill per Space (coloured dot, ⏳ if disposable, ● if recording), memory, Wi-Fi, sound, battery |
| **Windows** | Rounded, with a header showing **which Space the window belongs to**. The edge and label are drawn by the host, so a guest can't fake them. Unfocused windows dim their edge. |
| **Snapping** | Half, quarter and full-screen buttons in every header; the layout keeps the top bar and dock clear |
| **Dock** | One tile per Space (icon = network type), a dot under running ones, and **+** for a new Space |

## 🔍 Search launcher

Press **Super** (Esc closes it).

<img src="https://raw.githubusercontent.com/1mos-droid/vm-os/main/docs/assets/shell-action-deck.png" alt="Search launcher" width="100%">

Search Spaces and actions, start a **Private browser**, **Work** or **Offline vault** Space in one click (with an optional *Disposable* switch), and control the current Space: start or stop, snapshot, record traffic, restore or delete snapshots.

## 🎛️ VM Studio

<img src="https://raw.githubusercontent.com/1mos-droid/vm-os/main/docs/assets/vm-studio-spaces.png" alt="VM Studio" width="100%">

| Sidebar | Do |
| --- | --- |
| **Spaces** | Start, pause, stop, snapshot, restore, record traffic, resize memory, change network |
| **New Space** | Name, template, network (Offline / Internet only / This computer only), memory, window style, Disposable |
| **Templates** | Download verified base images |
| **Settings** | Network, sound, display and storage savings |

<img src="https://raw.githubusercontent.com/1mos-droid/vm-os/main/docs/assets/vm-studio-create.png" alt="New Space flow" width="100%">

## 🎨 Strata: the design system

Both apps share one design system, [`ui-kit/`](https://github.com/1mos-droid/vm-os/tree/main/ui-kit). It takes:
- **macOS:** material layers, a strict type ladder, sidebar apps, a dock, sheet dialogs
- **GNOME:** flat header bars, grouped rows, switches, one highlighted action per view
- **elementary OS:** sensible defaults and concise wording
- **Windows 11 Mica:** tinted surfaces for depth without blur
- **COSMIC:** tiling in the shell
- **Qubes OS:** origin colours, kept calm

Text uses the **Inter** typeface, built into the apps.

## 🌗 Themes are data, not code

<img src="https://raw.githubusercontent.com/1mos-droid/vm-os/main/docs/assets/vm-studio-settings-light.png" alt="Daylight theme" width="100%">

A theme is a JSON file of colours, fonts, corner radii and spacing, **validated strictly**: unknown keys and out-of-range values are rejected, so a theme can never run code. Two ship built in: **Obsidian** (dark) and **Daylight** (light).

```sh
desktop-shell --mock --theme /etc/hyperos/daylight.json
vm-control-ui --mock --theme my-theme.json
```

An invalid theme file falls back to the built-in theme.

## 🧩 Apps as VM templates (proposal)

The plan is for an "app" to be a VM template: a base image plus its RAM, network, shared-folder and clipboard settings. Installing one would only write to the data partition, never the host. Read the draft: [`docs/proposals/app-manifest.md`](https://github.com/1mos-droid/vm-os/blob/main/docs/proposals/app-manifest.md).
