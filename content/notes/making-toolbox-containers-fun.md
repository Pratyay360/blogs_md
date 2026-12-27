---
title: Toolbox-export making toolbox containers accessable
description: >-
  Using toolbox-export to make toolbox containers more approachable with
  smoother user experience.
date: '2026-11-29T15:12:53Z'
draft: false
tags:
  - container
  - lightcms
  - fedora
  - opensource
  - toolbox-export
isCJKLanguage: false
headless: false
slug: making-toolbox-containers-fun
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-e82c66.webp
---
### Toolbox Export: Run GUI Apps from Containers Like Native Programs

![toolbox-export](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-e82c66.webp)

`toolbox-export` Is a small utility that creates wrapper scripts and `.desktop` entries for applications installed inside a Toolbox container, so they launch from your host's app menu or terminal exactly like native programs, no manual `.desktop` file editing required.

## Key Takeaways

- Toolbox containers share the `$HOME` directory, `SSH_AGENT`, and themes, making them ideal for isolating software without isolating your configuration.
- `toolbox-export` bridges the gap: one command exports an app's binary wrapper and its desktop entry to the host.
- It works for CLI tools (like VS Code's `code` Command) and GUI apps (browsers, video players, terminals) alike.
- Installation takes under a minute via curl, Go, mise, or stew.

## Table of Contents

1. [Why Toolbox Containers?](#why-toolbox-containers)
2. [The Problem: Apps Trapped Inside the Container](#the-problem-apps-trapped-inside-the-container)
3. [How Toolbox-Export Works](#how-toolbox-export-works)
4. [Installation](#installation)
5. [Usage](#usage)
6. [What You Can (and Can't) Run](#limitations)
7. [Limitations](#limitations)

## Why Toolbox Containers?

[Toolbox](https://containertoolbx.org/) (toolbx) containers are one of the cleanest ways to install and run software without polluting your host system. Because they share your home directory, SSH socket, secrets manager, and desktop themes, the experience inside a container feels remarkably close to working natively you keep your configurations, dot files, and credentials.

That means you get:

- No dependency collisions — install conflicting library versions inside the container, not on your host.
- No vulnerable packages piling up on the host — remove the container and the software is gone, cleanly.
- Any packaging format you like — Toolbox isn't tied to `.deb` or `.rpm`; you can install any application in Debian, Fedora, Arch Linux, etc. inside the same container.

Toolbox is generally promoted for CLI-based development workflows, but it is equally capable of running graphical applications code editors, browsers, video players, music players, and even terminal emulators.

[![make toolbox export fun and approachable ](https://img.youtube.com/vi/gdXOKdviMOo/maxresdefault.jpg "YouTube video")](https://www.youtube.com/watch?v=gdXOKdviMOo)

## The Problem: Apps Trapped Inside the Container

Here's the friction point. You install VS Code or a browser inside your toolbox container, and then every launch becomes a chore:

```bash
toolbox enter
code .
# or, from the host:
toolbox run code .
```

Typing multiple commands or maintaining a pile of shell aliases gets old fast. And GUI apps installed in the container don't appear in your host's application menu at all, because their `.desktop` files live in the container's `/usr/share/applications/`, not on the host.

You can do this manually — copy the `.desktop` file to `~/.local/share/applications` and rewrite its `Exec=` line to call `toolbox run` — but it's tedious and error-prone. Notably, the Toolbox developers have declined to build this feature, so third-party utilities fill the gap.

## How `toolbox-export` Works

`toolbox-export` Is a batteries included utility that performs all the necessary actions automatically. 

For any app installed inside a container, it:

1. Creates a *binary wrapper* on the host (so you can type `code` from any terminal).
2. Creates a *desktop entry* (so the app shows up in your launcher with its icon).
3. Detects whether the app is *CLI only* or *GUI* and handles each case correctly.

```bash
toolbox-export init                    # one-time setup in your home directory
toolbox-export <app name>              # export an app (wrapper + .desktop entry)
toolbox-export -r / --rm <appname>     # remove both wrappers later
```

The exported app behaves like a native program: pin it to your dock, add it to favorites, launch it from a file manager's "Open with" menu.

## Installation

Pick whichever method fits your setup:

```bash
# curl (no extra tooling required)
curl -fSsL https://raw.githubusercontent.com/Pratyay360/toolbox-export/refs/heads/main/install.sh | sh

# Go
go install github.com/Pratyay360/toolbox-export@latest

# mise
mise github:Pratyay360/toolbox-export@latest

# mise (Go backend)
mise install go:github.com/Pratyay360/toolbox-export@latest

# stew
stew s Pratyay360/toolbox-export

# goblin
curl -sf http://goblin.run/github.com/Pratyay360/toolbox-export | PREFIX=~/.local/bin sh
```

## Usage

1. Enter your container and install the app as you normally would (e.g., `sudo dnf install code` or `yay -S firefox`).
2. Export it:

```bash
toolbox-export code        # VS Code: CLI wrapper + desktop entry
toolbox-export firefox     # GUI app: desktop entry + binary wrapper
```

3. Done. The app now launches from your host app menu or terminal even playing hardware accelerated video from a browser installed inside the container.

To clean up later:

```bash
toolbox-export -r code
```

This removes both the binary wrapper and the desktop entry, leaving no residue on your host.

## Limitations

Almost nothing holds an application back from running inside a container. Practical exceptions include tools that need direct hardware access, such as:

- `airmon-ng` and other networking related tools like `wireshark`

For everyday desktop software editors, browsers, media players, terminals [toolbox-export](https://github.com/Pratyay360/toolbox-export) handles everything automatically.
