---
title: Publish an apps as appimage on portable-linux-apps
description: ' Submit your appimage to the portable-linux-apps catalog by preparing its recepie, adding AM installation script, and contributing the app listing and icon through GitHub.'
date: '2026-12-01T21:02:58Z'
draft: false
tags:
  - appimage
  - linux
  - opensource
  - portable
  - application
isCJKLanguage: false
headless: false
slug: publish-an-app-on-portable-linux-apps
---
## PORTABLE Linux APPS

The first AUR inspired AppImage Software Center [https://portable-linux-apps.github.io/](https://portable-linux-apps.github.io/)

[![portable linux apps](https://i.ibb.co/27jmxwrv/ppppppppppppppppppp-png.png "Portable linux apps")](https://github.com/user-attachments/assets/e24abf91-f120-4a9e-b5f5-812c21a34e86)

To create an app you need to have an app stream meta file [https://www.freedesktop.org/software/appstream/metainfocreator/](https://www.freedesktop.org/software/appstream/metainfocreator/#/)

install appman cli (rootless method)

```bash
curl https://gist.githubusercontent.com/Pratyay360/0180c5beb33cc72407a7a04ec5087625/raw/5ec864313aa29024b7f4ac67d1888eb6c8fbad1e/appman > ~/.local/bin/appman
```

## Review the script from

[https://gist.githubusercontent.com/Pratyay360/0180c5beb33cc72407a7a04ec5087625/raw/5ec864313aa29024b7f4ac67d1888eb6c8fbad1e/appman](https://gist.githubusercontent.com/Pratyay360/0180c5beb33cc72407a7a04ec5087625/raw/5ec864313aa29024b7f4ac67d1888eb6c8fbad1e/appman)

Fork the repo :- [https://github.com/ivan-hc/AM](https://github.com/ivan-hc/AM)

![am repo](https://i.ibb.co/23RJdYrx/image-png.png "am repo")

You need to have a GitHub repo with releases which contains some `.appimage` binaries.

```sh
appman -t https://github.com/pratyay360/drawx
```

For non GitHub links like custom CDNs the process is still quiet similar 

```bash
appman -t https://cdn.crabnebula.app/download/pratyay/drawx/latest/platform/appimage-x86_64
```

If you’ve followed all the steps correctly so far, you should now see a folder named **“AM scripts”** on your desktop.

![desktop layout](https://i.ibb.co/yFJ08CzP/image-png.png "desktop layout")

```bash
.
├── list
├── x86_64
│   └── antigravity
└── x86_64-apps
```

During this phase, it will generate all the necessary files for you. A small video guide to help you get started.

[![YouTube video](https://img.youtube.com/vi/GQBhLXVmhCA/maxresdefault.jpg "YouTube video")](https://www.youtube.com/watch?v=GQBhLXVmhCA)
