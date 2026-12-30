---
title: Managing environment variables with SOPS and age
description: >-
  Secure your configuration files by using SOPS and age to encrypt sensitive
  data, eliminating plaintext credentials from your codebase and enabling secure
  team collaboration.
date: '2026-08-31T17:35:00Z'
draft: false
tags:
  - sops
  - age
  - gitops
  - mise
  - secret
isCJKLanguage: false
headless: false
slug: sops-age
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-ef5b8d.webp
---
Managing `.env` Variables without a secret management workflow gets messy, especially if you work across many projects and repositories. Once values are scattered or committed by mistake, it becomes hard to remember which `.env` Belongs to which project, even with a password manager.

I prefer keeping encrypted secrets close to the code. Algorithms like AES-256 and PGP are strong in theory (see [NIST's discussion](https://csrc.nist.gov/csrc/media/Events/2024/fifth-pqc-standardization-conference/documents/papers/on-practical-cost-of-grover.pdf)), but PGP is difficult for most people to use correctly in day-to-day workflows. If you cannot reliably decrypt your own files later, the setup is not practical.

Age is a simpler alternative. It uses modern cryptography, has manageable keys, and can work with existing credentials such as SSH keys. In this post, I use age with SOPS to encrypt secrets while keeping them in the repository.

![null](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-ef5b8d.webp)

## I am assuming that you are using some sort of \*nix-based operating system. If not, then at least use WSL(Windows subsystem for Linux) to follow along

In this guide we’ll use **Sops** (Secret Operations) to manage and encrypt our secrets. Sops is a CNCF sandbox project that began as a Mozilla initiative before being donated to the open‑source community.

Sops supports a variety of file formats, including YAML, TOML, dotenv, and env.json.

However, relying on YAML files for configuration is far from ideal. It forces us to take the hard route with GitOps, and by avoiding committed environment variables we lose a shared reference point that enables team collaboration. Moreover, Sops encrypts only the values—not the keys—making its encryption model quite selective.

Enter [**mise**](https://mise.jdx.dev/), my go‑to tool for managing development utilities, automating tasks, and handling environment variables. While best practice recommends pinning to a specific version, I’ve chosen to track the latest release for now.

> 💡 To generate a mise.toml run \`mise gen config\` and choose tools you need from the Tui (terminal user interface)

```yaml
[tools]
age = "latest"
sops = "latest"

[env]
SOPS_AGE_RECIPIENTS = "{your age recipients here}, {yet another recipient}"
_ = { file = "{ path = .env }" }

[tasks]
encrypt = "sops -e -i .env && mv .env .env.example"
decrypt = "mv .env.example .env && sops -d -i .env"
```

This is generally my overall workflow for secrets. The public key is safe to share.

Export an `.env` Variable system wide generally from the dot `rc` File like .bashrc, .zshrc etc

```bash
export SOPS_AGE_KEYS="AGE_PRIVATE_KEY_HERE" 
```

or, you can use

```sh
export SOPS_AGE_KEY_FILE="$HOME/.sops/age/keys.txt"
or 
export SOPS_AGE_KEY_FILE="$HOME/.config/sops/age/keys.txt"
```

Keep the contents of keys.txt safe in some password manager only .  

AGE supports YubiKey, ssh-agent as a helpers too.

[![asciicast](https://asciinema.org/a/1130380.svg)](https://asciinema.org/a/1130380)

This is the workflow with sops configuration.

[![asciicast](https://asciinema.org/a/1264339.svg)](https://asciinema.org/a/1264339)

Using mise makes the process straightforward. Once this is set up, you can keep encrypted secrets in the repository and decrypt them when needed.
