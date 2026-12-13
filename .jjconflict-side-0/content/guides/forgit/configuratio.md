---
title: Forgit Multi Forge cli configuration
date: '2026-11-25T18:15:17Z'
updated: '2026-12-02T00:00:00Z'
description: Learn how Forgit is to be configured.
draft: false
taxonomies:
  tags:
    - cli
    - forgit
    - go
    - open-source
    - git
    - github
    - gitlab
    - gitea
    - forgejo
slug: configuratio
---
Forgit is designed to be modular, powerful, comprehensive.

Forgit by default no configuration but the configuration in  `$HOME/.config/forgit/config.toml`  Forgit’s configuration is designed to be hack able and extendable.



```toml
[github]
token = "echo $GITHUB_PAT"

[gitlab]
url = "https://gitlab.com"
token = "echo $GITLAB_PAT"

[forgejo]
url = "https://codeberg.org"
token = "echo $CODEBERG_PAT"

[bitbucket]
token = "echo $BITBUCKET_PAT"
username = "pratyaymustafi@outlook.com"

[sourcehut]
token = "echo $SOURCE_HUT_PAT"

[[instance]]
name = "gitgud"
type = "gitlab"
url = "https://gitgud.io"
token = "echo $GITGUD_PAT"

```

There are two ways to configure an instance.

`[base/unique instances]` like github, [bitbucket,](https://bitbucket.org/) [gitlab,](https://gitlab.com/) [sourcehut](https://sr.ht/), 

`[[mixed/composite instances ]]` like forgejo, gitea etc.

Unique instances are pretty easy to configure as.

```toml
[github]
token = "gh_pat_b0d028fc1cb557f29dafaede5167822fd2dd9577611897f6f0e8b5c6f9ca7289"
```

Composite instances are both easy and flexible.

```toml
[gitlab]
url = "https://gitlab.com"
token = "b0d028fc1cb557f29dafaede5167822fd2dd9577611897f6f0e8b5c6f9ca7289"
```

This is also applicable for Forgejo like instances 

```toml
[forgejo]
url = "https://codeberg.org"
token = "b0d028fc1cb557f29dafaede5167822fd2dd9577611897f6f0e8b5c6f9ca7289"
```

Some popular forgejo instances are [codeberg](https://codeberg.org/), [disroot](https://disroot.org/), [opencommit](https://opencommit.eu/)
[fedora](https://forge.fedoraproject.org/)

but composite instances have a dark side too you can only have one type of instance once.

that's why mixed instances are so powerful.

```toml
[[instance]]
name = "disroot"
type = "forgejo"
url = "https://disroot.org"
token = "echo $DISROOT_PAT"
```

or 

```toml
[[instance]]
name = "gitgud"
type = "gitlab"
url = "https://gitgud.io"
token = "echo $GITGUD_PAT"
```
