---
title: caddy with podman container lables
description: ''
date: '2026-12-13T12:51:55Z'
draft: true
keywords:
  - caddy
  - podman
  - docker
  - container
  - lables
tags:
  - devops
isCJKLanguage: false
headless: false
slug: caddy-with-podman-container-lables
---
### Why podman?

Podman is an oci(open container initiative) compatible runtime, means it can run any container images identically but Then what's the difference between these run times like containerd, docker, podman etc.

Podman is generally rootless and used inside the [userspace/userland](https://www.redhat.com/en/blog/architecting-containers-part-1-why-understanding-user-space-vs-kernel-space-matters), unlike docker or containerd, it is daemon less so no background service runs to manage and monitor the containers. Podman runs the containers and vanishes from the entire seen, If you run `killall podman`  that won’t kill the containers. Those are treated as independent processes. 



> What is SELinux?
>
> Security-Enhanced Linux (SELinux) is a [security](https://www.redhat.com/en/topics/security) architecture for [Linux® systems](https://www.redhat.com/en/topics/linux/what-is-linux) that allows administrators more control over who can access the system. It was originally developed by the United States National Security Agency (NSA) as a series of [patches](https://www.redhat.com/en/topics/linux/what-is-linux-kernel-live-patching) to the [Linux kernel](https://www.redhat.com/en/topics/linux/what-is-the-linux-kernel) using Linux Security Modules (LSM).  
>
> SELinux was released to the [open source](https://www.redhat.com/en/topics/open-source/what-is-open-source) community in 2000, and was integrated into the upstream Linux kernel in 2003.



&nbsp;
