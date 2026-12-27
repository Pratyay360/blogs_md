---
title: Building Your own operating system is not that hard
description: >-
  Curious about operating system development? Explore the basics of building
  your own OS and the tools and concepts that make it approachable.
date: '2026-09-24T18:03:00Z'
draft: false
tags:
  - ostree
  - bootc
  - iso
  - Rhel
  - Fedora
  - Alma
  - Rocky
isCJKLanguage: false
headless: false
slug: building-os
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-dcb9e6.webp
---
![building os](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-dcb9e6.webp)

Containerizing some applications is standard practice these days, but what about containerizing all the applications on your everyday system and the system itself, fundamentally changes how we interact with applications and manage the system. If you are interested in the Cloud native ecosystem, you are likely to hear about `bootc` and `ostree` like projects. 

## First, let's talk about what bootc is.

Bootc (Bootable Containers) fundamentally changes the way we operate our operating systems. Instead of merely launching containers atop a traditional host, you actually boot into—and run within—a container. Systems built this way are inherently **immutable**, meaning you cannot write directly to the root directory (`/`). While this restriction may seem limiting at first, it delivers significant benefits for security, predictability, and stability.

### Why an immutable, container centric OS?

Bootc OS provides minimal headroom for mistakes. It is not a sandbox where casual tinkering can leave the system unusable. Even if you do manage to disrupt it, there’s no cause for alarm, your system operates as a version-controlled environment.

- **Atomic upgrades:** Updates are downloaded in the background and unpacked in parallel with the running system, ensuring your work remains uninterrupted. Each upgrade is either fully successful or completely rolled back. There’s no “half success, half failure” scenario.  
- **Instant rollbacks:** If a problematic update or regression slips through, you can revert to the previous stable deployment with a simple reboot, restoring full functionality immediately.

There are also excellent templates and tooling built around `bootc`, such as [BlueBuild](https://blue-build.org/), which has a fantastic community. Because your OS is essentially a container image, you can customize it, build it, and distribute it via a container registry.

### Creating and Sharing Custom ISOs

Building your own container image is straightforward, but what if you want to  
Use it on your machine? You can't directly install a container image on a new system.

Should you rebase to your own image after installing CoreOS? No. So why invest time writing recipes to patch your own operating system?

BlueBuild gives you an option to generate your own ISO files with `blue-build generate-iso`, but creating that on your machine is a lot of work. So we are going to delegate that to GitHub Actions, but there remains a catch: GitHub allows release assets up to 2 gigabytes per file, which is often too small for full OS ISOs.  **[You can refer to my new article about building iso here](/devlog/build-custom-linux-iso-diy/) .**

Alternative storage options include object storage like S3, but there is an egress ingress cost associated,  
and paying a lot of money for a small hobby is a big no-no. Services like [Gofile.io](https://gofile.io/) can be great options for storing and sharing ISO files.

### Be gentle with the GitHub hosted runners: the whole process can be computationally expensive



[![Sensei It's My First Time, Please Be Gentle XD](https://markdown-videos-api.jorgenkh.no/youtube/60A9WaeDMYU?width=1280&height=720)](https://youtu.be/60A9WaeDMYU)

Here is an example of my resource consumption per run:

![GitHub Actions Workflow Run](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/LD573nDr-Screenshot-2026-09-25-at-00-53-54-Workflow-runs-Pratyay360-blueee-os-png.png "GitHub Actions Workflow Run")

![cost per month](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/hxmz3BCV-image-png.png "cost per month")

You can check out the repository building these ISOs here: [Pratyay360/blueee-os](https://github.com/Pratyay360/blueee-os)

## Recommended Base Images for Customization

If you are looking to start building your own custom `bootc` Images, here are
popular upstream base image registries:


| Distribution  | Base Image Registry                                                                                        |
| :------------- | :---------------------------------------------------------------------------------------------------------- |
| Fedora        | [fedora-ostree-desktops](https://quay.io/organization/fedora-ostree-desktops)                              |
| AlmaLinux     | [almalinuxorg](https://quay.io/organization/almalinuxorg)                                                  |
| CentOS Stream | [centos-bootc](https://quay.io/organization/centos-bootc)                                                  |
| rhel          | [rhel-bootc](https://catalog.redhat.com/en/software/containers/rhel10/rhel-bootc/6707d29f27f63a06f7873ee2) |
