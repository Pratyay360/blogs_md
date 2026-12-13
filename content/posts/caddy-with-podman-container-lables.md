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
Why podman?

Podman is an oci compatible container runtime similar to docker, Similarity. Means both can run any container image identically. But Then what's the difference between these two? 

Podman is generally used inside the userspace, means it is rootless, unlike docker. And it is daemon less means no background service, runs continuously in the background to manage and monitor the containers.  



&nbsp;

> What is SELinux?
>
> Security-Enhanced Linux (SELinux) is a [security](https://www.redhat.com/en/topics/security) architecture for [Linux® systems](https://www.redhat.com/en/topics/linux/what-is-linux) that allows administrators more control over who can access the system. It was originally developed by the United States National Security Agency (NSA) as a series of [patches](https://www.redhat.com/en/topics/linux/what-is-linux-kernel-live-patching) to the [Linux kernel](https://www.redhat.com/en/topics/linux/what-is-the-linux-kernel) using Linux Security Modules (LSM).  
>
> SELinux was released to the [open source](https://www.redhat.com/en/topics/open-source/what-is-open-source) community in 2000, and was integrated into the upstream Linux kernel in 2003.



&nbsp;
