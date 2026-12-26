---
title: Submit your appImage to the portable linux apps directory
description: >-
  Learn how to prepare an AppImage recipe, add an AM installation script, and
  submit your app listing and icon to the catalog through GitHub.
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
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/27jmxwrv-ppppppppppppppppppp-png.png
---
## Portable Linux Apps

[Portable Linux Apps](https://portable-linux-apps.github.io/) is an AUR inspired AppImage software center.

[![portable linux apps](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/27jmxwrv-ppppppppppppppppppp-png.png "Portable linux apps")](https://github.com/user-attachments/assets/e24abf91-f120-4a9e-b5f5-812c21a34e86)

To submit an app, you need an AppStream metadata file, which you can generate with the [AppStream metainfo Creator](https://www.freedesktop.org/software/appstream/metainfocreator/#/).

Install the `appman` CLI (rootless method):

```bash
curl https://gist.githubusercontent.com/Pratyay360/0180c5beb33cc72407a7a04ec5087625/raw/5ec864313aa29024b7f4ac67d1888eb6c8fbad1e/appman > ~/.local/bin/appman
```

You can review the script directly in [this GitHub Gist](https://gist.githubusercontent.com/Pratyay360/0180c5beb33cc72407a7a04ec5087625/raw/5ec864313aa29024b7f4ac67d1888eb6c8fbad1e/appman).

Fork the [AM repository](https://github.com/ivan-hc/AM).

![am repo](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/23RJdYrx-image-png.png "appman repo")

You need a GitHub repository with releases that contain `.appimage` binaries:

```sh
appman -t https://github.com/pratyay360/drawx
```

For non-GitHub links such as custom CDNs, the process is quite similar:

```bash
appman -t https://cdn.crabnebula.app/download/pratyay/drawx/latest/platform/appimage-x86_64
```

You should now see a folder named `AM scripts` on your desktop.

![desktop layout](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/yFJ08CzP-image-png.png "desktop layout")

```bash
.
├── list
├── x86_64
│   └── antigravity
└── x86_64-apps
```

`appman` Generates these files for you. Here is a short video guide walking through the setup:

[![YouTube video](https://img.youtube.com/vi/GQBhLXVmhCA/maxresdefault.jpg "YouTube video")](https://www.youtube.com/watch?v=GQBhLXVmhCA)
