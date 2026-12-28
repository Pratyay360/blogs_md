---
title: Host ssh apps for free
description: Host ssh app with cloudflare tunnel and railway.com
date: '2026-12-28T14:57:38Z'
draft: true
keywords:
  - ssh app
  - ssh portfolio
  - ssh
tags:
  - ssh
  - wish
  - go
  - golang
isCJKLanguage: false
headless: false
slug: ssh-apps
---
## So, I Assume You Have Started Tinkering with [Charm.Land](https://charm.land)'S Golang Libraries for Building Glamourous Terminal Apps With

1. [Bubble tea](https://github.com/charmbracelet/bubbletea)
2. [wish](https://github.com/charmbracelet/wish)
3. [glow](https://github.com/charmbracelet/glow)

A ssh app like `terminal.shop` [where you can order coffee over ssh. How do you serve such an interactive app over ssh? Isn't ssh just for the terminal session? Go check for](https://terminal.shop) yourself.

```bash
ssh terminal.shop

```

[![asciicast](https://asciinema.org/a/1277308.svg)](https://asciinema.org/a/1277308)

How can you do so with [ssh](https://www.openssh.org/)? If you are an engineer,  
You may get the itch to serve your own app over ssh, but the option is pretty tedious as there is no good way to serve that app.

[What is ssh](https://man7.org/linux/man-pages/man1/ssh.1.html)?

> \[!TIP\]
> ssh (SSH client) is a program for logging into a remote machine and for executing commands on a remote machine.
> It is intended to provide secure encrypted communications between two untrusted hosts over an insecure network.
> X11 connections, arbitrary TCP ports and Unix-domain sockets can also be forwarded over the secure channel.
>
> ssh connects and logs into the specified destination, which may be specified as either \[user@\]hostname or a URI of the form ssh://\[user@\]hostname\[:port\].  The user must prove their identity to the remote machine using one of several methods.
>
> If a command is specified, it will be executed on the remote host instead of a login shell. A complete command line may be specified as command, or it may have additional arguments. If supplied, the arguments will be appended to the command, separated by spaces, before it is sent to the server to be executed.

## What and why is tui?

A command-line interface (CLI) is a text‑based medium for interacting with a computer, typically displayed on a screen. A CLI receives input as text (via the input stream) and returns responses as text (via the output stream). It is designed so that both the input and the output can be easily printed on paper.



On the other hand, a tui(terminal user interface) is the modern version of cli which is built for modern digital displays in mind.
Tui is interactive, allowing the user to interact with the computer by typing commands and seeing the output sequentially.

Tui is used when the normal cli is not sufficient for the task with an input/output stream.

Why not build a tui for your personal profile?
