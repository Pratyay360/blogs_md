---
title: Toolbox export making Toolbox Containers as Fun and Friendly as Possible
description: >-
  Explore how Toolbox Export can make working with Toolbox containers more
  approachable, with a focus on a friendlier, smoother user experience.
date: '2026-11-29T15:12:53Z'
draft: false
tags:
  - toolbox
  - toolbx
  - container
  - cncf
  - lightcms
  - fedora
  - opensource
  - toolbox-export
  - linux
  - opensource
  - arch
isCJKLanguage: false
headless: false
slug: making-toolbox-containers-fun-and-usable-for-all
---
Toolbox containers is a great place to install and run software while keeping your host system Tidy from dependency collisions and vulnerable software.

Assume you have installed a web browser or a text editor such as VS Code inside a toolbox container. Launching the editor by typing multiple commands or using an alias quickly becomes cumbersome. Toolbox containers share your SSH socket, secret manager, themes, and most importantly your user space (i.e., the     `$HOME` directory).

Toolbox containers are promoted for using with CLI based tools. But they are equally capable of running graphical tools. 

Graphical applications like Code Editors, Text Editors, Video Players, web browsers, music players and many even terminal emulators too.

Nothing is going to hold you back from being used Inside container except for some which depends on drivers or some applications which require deep integration with hardware like `airmon-ng`, wire shark. 

Toolbox is specially special because it doesn't hold your back in particular binary format Like .deb or .RPMs 

Virtually you are capable of Installing any applications from any repository Debian/Red Hat even applications from the AUR repository.

## **Usage**

Toolbox export is a batteries included utility. It performs all the necessary actions automatically.

```bash
toolbox-export init (initializes toolbox-export in your home directory)
toolbox-export <app name> (creates both binary and desktop entry wrapper; automatically manages all the necessary cases, like a CLI-only application or a GUI application)

toolbox-export -r / --rm <appname> (removes both binary and desktop entry wrapper)
```

Install the app using the method below.

```bash
curl -fSsL https://raw.githubusercontent.com/Pratyay360/toolbox-export/refs/heads/main/install.sh | sh

mise github:Pratyay360/toolbox-export@latest
go install github.com/Pratyay360/toolbox-export@latest
stew s Pratyay360/toolbox-export
mise install go:github.com/Pratyay360/toolbox-export@latest
curl -sf http://goblin.run/github.com/Pratyay360/toolbox-export | PREFIX=~/.local/bin sh
```

[![toolbox-export](https://i.ibb.co/vN71pTV/image-png.png)](https://github.com/user-attachments/assets/f0df1ade-9312-47be-bffe-65230bde1d67)

In the video I have shown how I am installing a web browser inside a container and playing a YouTube video from that.
