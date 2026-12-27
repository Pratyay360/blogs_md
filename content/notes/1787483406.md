---
title: QCADesigner-E is now available on appimagehub
description: QCADesigner-E the simulator used by quantum researchers is on appimagehub
date: '2026-08-23T11:10:00Z'
draft: false
tags:
  - notes
  - qcad
  - qcadesigner-e
  - appimage
  - linux
isCJKLanguage: false
headless: false
slug: qcadesigner-appimage-linux
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/ZzXzj142-image-png.png
---
> Easy. The key idea of the AppImage format is one app = one file. Every AppImage contains an app and all the files the app needs to run, with no dependencies beyond what is included in the target base operating system.
>
> Trusted. AppImages run in user space without installation, package manager conflicts, or root privileges.

AppImages can be downloaded and launched directly—just download, make executable, and run.

![QCADesigner-E circuit simulation interface](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/27pyyC7X-image-png.png "QCADesigner-E circuit simulation interface")

[![QCADesigner-E AppImage release preview](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/CdHy7k1-Screenshot-20260928-002154-png.png)](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/CdHy7k1-Screenshot-20260928-002154-png.png "QCADesigner-E AppImage release preview")

![QCADesigner-E AppImage download listing](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/Gvrw30yb-Screenshot-2026-09-28-at-02-05-51-QCADesigner-E-App-Images-png.png "QCADesigner-E AppImage download listing")

I repackaged [QCADesigner-E](https://github.com/Pratyay360/QCADesigner-E "QCADesigner-E GitHub repository") into a single isolated AppImage so researchers and students can run Quantum-dot Cellular Automata (QCA) power estimation on modern Linux distributions without compiling legacy dependencies from source.

![QCADesigner-E power estimation simulation on Linux](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/ZzXzj142-image-png.png "QCADesigner-E power estimation simulation on Linux")

## Quick Start

```bash
wget https://github.com/Pratyay360/QCADesigner-E/releases/download/main/QCADesignerE-x86_64.AppImage
chmod +x QCADesignerE-x86_64.AppImage
./QCADesignerE-x86_64.AppImage
```

There are no restrictions added: this is an unmodified repackaging of the open-source QCADesigner-E software.

## Where to Get QCADesigner-E


| Source              | Link                                                                                                                               |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| AppImageHub         | [https://appimage.github.io/QCADesigner-E/](https://appimage.github.io/QCADesigner-E/)                                             |
| Portable Linux Apps | [https://portable-linux-apps.github.io/en/app/qcadesigner-e.html](https://portable-linux-apps.github.io/en/app/qcadesigner-e.html) |
| Original website    | [https://fsillt.github.io/QCADesigner-E/](https://fsillt.github.io/QCADesigner-E/)                                                 |
| SourceForge         | [https://sourceforge.net/projects/qcadesigner-e/](https://sourceforge.net/projects/qcadesigner-e/)                                 |
| Repackage repo      | [https://github.com/Pratyay360/QCADesigner-E](https://github.com/Pratyay360/QCADesigner-E)                                         |
| Original repo       | [https://github.com/FSillT/QCADesigner-E](https://github.com/FSillT/QCADesigner-E)                                                 |


### Can I Use It for Free?

Yes. The original code belongs to its authors—see the [upstream QCADesigner-E project page](https://fsillt.github.io/QCADesigner-E/). Details of the AppImage build recipe are available in the [repackaging GitHub repository](https://github.com/Pratyay360/QCADesigner-E).

The simulator and underlying energy model were developed by the University of Bremen team. This AppImage is an independent packaging effort and is not affiliated with them. If you encounter packaging issues, please [open an issue on GitHub](https://github.com/Pratyay360/QCADesigner-E/issues).

### AppImage: One File, Any Linux Distro

Linux packaging has long suffered from fragmentation: developers must build separate packages for Ubuntu, Debian, Fedora, openSUSE, and other distributions, each with different library versions and release cycles. For users, this often means being stuck with older builds or broken dependencies.

AppImage takes a different approach: one app = one file.

### What Is an AppImage?

An AppImage bundles an application, its runtime dependencies, and required resources into a single executable file. To use it, you simply:

1. Download the file.
2. Make it executable (`chmod +x`).
3. Run it.

No installation, no root permissions, and no modifications to your host system are required.

### Why Users Prefer AppImages

- Run the latest version on a stable distribution that otherwise ships older packages.
- Portability: Carry the app and your data on a USB drive and run it on any x86\_64 Linux machine.
- No admin rights needed: Everything stays cleanly in user space.

Because AppImages run outside the core system in isolation, you can test multiple versions side by side or remove an app simply by deleting a single file.

[![Download QCADesigner-E on AppImageHub](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/q3q9W2qV-648652562-4bf17a28-cbb7-46d4-be38-a79f4bcc4513-png.png)](https://appimage.github.io/QCADesigner-E/)

[![Download QCADesigner-E on Portable Linux Apps](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/q3q9W2qV-648652562-4bf17a28-cbb7-46d4-be38-a79f4bcc4513-png.png)](https://portable-linux-apps.github.io/en/app/qcadesigner-e.html)
