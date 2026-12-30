---
title: Using chezmoi to manage dotfiles
description: >-
  Manage your dotfiles consistently across machines with chezmoi. This guide
  covers initializing a repository, tracking configuration files, and applying
  changes safely across your systems.
date: '2026-09-10T20:45:00Z'
draft: false
tags:
  - chezmoi
  - age
  - mise
  - github
  - dotfiles
isCJKLanguage: false
headless: false
slug: chezmoi-dotfiles
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-81d616.webp
---
![chezmoi dotfile](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-81d616.webp)

[CHEZMOI](https://www.chezmoi.io/) is a nice, easy to use, modern, secure Dotfiles manager with built-in support for handling secrets and provides a nice 

configurable/hackable ecosystem to tinker with. Chezmoi is batteries included dotfiles manager as it comes with everything required inbuilt.

Unlike yadm, chezmoi doesn’t just create a git repo of your user space.  Also, `chezmoi` supports integration with multiple password managers or secret managers by default.

Additionally, chezmoi handles dotfiles elegantly. For example, a file like `.bashrc` is stored as `dot_bashrc`. When encrypted with chezmoi, the file is saved in an encrypted format.

And if encrypted with chezmoi, it will be stored as `encrypted_dot_bashrc.age`

How to use `age` encryption with chezmoi?

```bash
chezmoi age-keygen -o key.txt
```

chezmoi comes with age inbuilt. You can just can run any age-related command with just a `chezmoi` prefix.

age ==&gt; chezmoi age

And everything stays the same.

You can use chezmoi with age encryption with ssh, pgp, passphrase for the recipient …

I don’t recommend using a remote password manager to store secret values, as I have faced delays in shell startup due to slow internet or DNS related issues.

$callout💡
Always remember AGE\_ (in caps) is your private key and should be stored safely and the one age (in small) is your public key and we will be encrypting this to this public key as an recipient.
$





&nbsp;

&nbsp;

The answer is yes and no.

If you have added a file as encrypted, Chezmoi will always keep it encrypted remotely.

```bash
chezmoi add --encrypt ~/.profile
```

will be stored as encrypted\_dot\_profile.age

You can also use your GitHub account for the AGE recipient, since AGE can encrypt SSH public keys. You can fetch the public SSH keys with:

`curl https://github.com/<your username>.keys`

For me, that's

`https://github.com/pratyay360.keys`

This convention is followed by all the Gitforges, like GitLab, Codeberg, Source hut, etc.

If you want to use an SSH public key as the recipient in chezmoi, the general flow is:

Pick the recipient key you want to encrypt to (one line that starts with \`ssh-rsa\`).  

Configure chezmoi/age to use it as the recipient (or export it in your shell), then add files with \`--encrypt\`.

You can integrate this with chezmoi configuration by hacking in your way.

If you generated an age key pair using:

```bash
chezmoi age-keygen -o key.txt
```

then:

```bash
key.txt contains your identity (private key) AGE\_(allcaps).

The corresponding age1... string inside that file is the recipient (public key).
```

### So, I am storing my secrets in plain text in my dot files isn’t that bad and will not chezmoi mess by leaking my secrets

### The answer is yes and no

1st, you need to configure a chezmoi configuration

something like this:-

```yaml
encryption = "age"
[git]
autoCommit = true
autoPush = true
[delta]
by-side = true
numbers = true
[age]
identity = "/home/<username>/.config/chezmoi/keys.txt"
recipient = "public age key here"
```

If you have added a file as encrypted, chezmoi will remember that and always keep it encrypted remotely.

```bash
chezmoi add --encrypt ~/.profile
```

will be stored as encrypted\_dot\_profile.age

Re-tracking a file after manual edits

If you edited a file directly (instead of using `chezmoi edit`), that’s fine.

If you want chezmoi to re track the file from your home directory into the source state, run:

```bash
chezmoi re-add
```

This will re-add the file according to your current configuration (including encryption rules), so the repo still only stores the encrypted version when applicable.

```bash
chezmoi update
```

You may encounter a prompt

```bash
.config/atuin/themes has changed since chezmoi last wrote it?
> overwrite/all-overwrite/skip/Skip-conflicts/quit
```

Overwrite → means local gets overridden from the remote.

Skip → means local gets precedence over remote.



![overwrite vs skip](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/0jFdkz88-image-png.png)
