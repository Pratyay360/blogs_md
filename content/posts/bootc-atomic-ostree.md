---
title: Exploring bootc and atomic linux distributions
description: >-
  Navigating around bootable containers, immutable Linux distributions, ostree
  based system and toolbox containers
date: '2026-09-17T18:28:00Z'
draft: false
tags:
  - ostree
  - bootc
  - fedora
  - kinoite
isCJKLanguage: false
headless: false
slug: bootc-atomic-ostree
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-1f3370.webp
---
![atomic linux](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-1f3370.webp)

### So, as you all know, I have been a Linux user for the past 5–6 years.

And I have installed OS 100 times on my system because of kernel panics or some bad driver bricking my machine. This made me an avid [distro hopper.](https://www.linux-magazine.com/Online/Blogs/Off-the-Beat-Bruce-Byfield-s-Blog/Distro-hopping) As I have already written about the approximate timeline of my Linux distro hopping, I'm not going to repeat it here.

I personally loved KDE Plasma, and its look and feel overall. The simplicity and customization options are something I love the most and Fedora has the best experience with KDE Plasma.

And for the past 1 - 1.5 years, topics related to DevOps, like KVM, docker, containers and reproducible builds, sparked curiosity in me. I got a bit into containerization, and how containerization works with namespaces and cgroups is very interesting. Though Docker has become synonymous with containers itself. But all the container run times follow oci specs (Open Container Initiative) .

### Podman

Podman is a daemon less container runtime. This means Podman just runs the service and vanishes from the entire process tree; unlike containerd or Docker, we don’t need to run a containerd or dockerd daemon. With Docker, running killall docker or containerd service kills all your running containers as all are owned by one daemon.

Podman is specifically impressive because of its rootless nature. One can run any number of containers as an unprivileged user and perform privileged operations within the container, similar to a fake-root environment.  By the way, this is the exact same approach used in tools like [rootlesskit](https://github.com/rootless-containers/rootlesskit), very similar to ports in FreeBSD, or MacPorts on Apple.

Podman doesn’t run persistently on your system, making it incredibly memory efficient.  
The toolchain is practically identical to Docker; you can use `podman build`, `podman run`, `podman push`, etc.  
Furthermore, Podman’s build tool, Buildah, is noticeably faster, making it preferable for building images quickly and efficiently, especially in CI/CD environments.

I probably don’t need to give a reintroduction to containers; you already know that if you’re here.  
Tools like Toolbox or Distrobox just utilize this exact approach of unprivileged containers sharing the host’s user space, specifically mounting  
$HOME (like /home/user/).

I am genuinely enthusiastic about the philosophy underlying ostree based operating systems. Their commitment to atomic updates ensuring that each update either completes successfully or leaves the system unchanged, makes Ostree virtually unbreakable.

The concept of layering here is brilliant. The base image is immutable, and any system changes are stored in a separate layer. This makes it incredibly easy to roll back to a previous state if something gets messed up. It gives you an unbeatable safety net, and the logic is identical to how standard OCI container images are layered.

But layering packages onto the host OS isn’t always the ideal thing to do. The best approach is to use a Toolbox container for installing and running your day-to-day apps.

You can create a random Toolbox container and install any app you want. No matter how many containers you spin up, if their base image is the same, they will share that underlying image and won’t cost you extra gigabytes in storage. Sharing that base layer saves disk space and makes managing multiple environments effortless.

But aren’t containers bloated? Don’t they cost you a lot of storage space (the container tax)? The answer is both yes and no. Yes, it does cache a lot of data, but the benefits are well worth the trade-off. You get a super solid base OS while keeping the flexibility of other Linux distributions. I’ve installed paru (the Arch User Repository helper) inside a Toolbox container, installed .deb and .rpm packages, and things just work.  
Distrobox or Toolbox?

I want something easy. I don’t want to type toolbox enter every time I need to run a basic app.

As I’ve mentioned, Toolbox containers generally respect the host machine a bit more (plus `secret manager(PAM)` Is shared with the host), but Distrobox is undeniably convenient because of the export features like `distrobox-export --app /usr/bin/ghostty` and `distrobox-export --bin /usr/bin/ghostty`

But what if I share something that makes Toolbox just as convenient or better?

```bash
curl -fsSL https://github.com/Pratyay360/toolbox-export/raw/refs/heads/main/install.sh | bash
```

### Benefits of Ostree ?

Libostree or Ostree is like a version control system similar to git but for the entire os. It is a crucial component of your atomic distro. Either you update your machine reboot, the update completes successfully or unsuccessfully.

Even after success, Ostree-based OS can still rollback to the previous state if anything is not working. Resetting your os back to your previous commit just works. It's too hard to mess with such a

resilient system. Especially if you are using your own recipe to build os Though it's hard to make a faulty container image. You can identify any flaws during the image build process.

### So, is everything perfect with Toolbox containers?

1. Networking‑related applications such as airmon‑ng, along with their drivers, often encounter compatibility issues when running in containerd; I have not yet managed to get them working there, although script execution is fast. Additionally, I’ve observed that apps installed via Distrobox frequently ignore the system’s theme, whereas Toolbox respects it. Moreover, Toolbox shares the same secret store (in my case, KDE Wallet), themes and configurations with the host system, making the applications feel native rather than alien.

### What If I Don’t Want the Pre‑installed Apps That Come with Fedora? Can I Modify the System Without Pinning?

What if I want to replace Konsole with Ghostty as my default terminal without layering or pinning it to the host OS? I’ve already run Ghostty installed inside an Arch Linux toolbox as my primary terminal, and it felt completely native.

If you want absolute control over what software should be available on the OS and what not, I highly suggest making your own customized Bootc image. Believe me, it is as easy as sipping a cup of tea thanks to tools like BlueBuild or OSBuild and the community around it.

I personally have 3 to 4 Toolbox images running continuously on my system, containing most of my daily apps.

One containing everything development related, like ides, editors.

One containing all the media and special CLI tools in an arch-based toolbox. And another just for testing my [apps](https://github.com/pratyay360/drawx). All my web browsers are downloaded via the arch toolbox.

And a Debian-based toolbox just for testing my apps. And I use that ephemerally.

[![asciicast](https://asciinema.org/a/nxr4bAotEDlCuwvS.svg)](https://asciinema.org/a/nxr4bAotEDlCuwvS)

See the disk usage of my system by containers above.

As a full‑stack developer, I’ve accumulated a graveyard of dozens of late night ideas, abandoned projects, and half finished experiments. The storage taken up by just 10–15 of those project folders already exceeds 2 – 2.5 times the space used by all of my containers. And that’s only npm’s  `node_modules` directories. Once I factor in Rust and Go caches, the footprint grows even larger.

![img](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/whHVmSGH-image.png)

![total size occupied by node_modules](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/xt2dtm1D-image-png.png "total size occupied by node_modules")

![total size occupied by container images](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/1YSBYNQk-image-png.png "total size occupied by container images")
