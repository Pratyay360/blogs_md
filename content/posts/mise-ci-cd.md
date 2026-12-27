---
title: Making CI/CD predictable and reproducible with mise
description: >-
  Learn how mise can simplify your CI/CD workflows by managing project tools and
  runtime versions consistently across local development and build pipelines.
date: '2026-09-02T19:24:00Z'
tags:
  - mise
  - tools
  - github
  - gitlab
  - forgejo
  - bitbucket
isCJKLanguage: false
headless: false
slug: mise-ci-cd
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-5bca07.webp
---
### To begin with, I would love to reintroduce you to my favorite cli tool mise

![og-image](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-5bca07.webp "banner")

Mise is a version manager for development tools &amp; dependencies, a task runner, an environment variables manager all in one place. Mise ensures that every collaborator is working in the same environment and each and every stage is reproducible.In an earlier post, I discussed managing environmental variables with mise. 

Today, I’ll be discussing the task runner feature in mise. With mise, you can create task recipes to perform specific jobs, and each task can contain multiple subtasks.

Like:

```yaml
[tasks.install]
description = "Install JS dependencies"
run = "nub install"

[tasks.build]
description="build project"
run = "nub run build"

[tasks.start]
description="start project in production env"
run = "nub run start"

[tasks.upload]
run = "surge ./dist test69.surge.sh"
description = "deploy the built dir on surge"
```

By the way surge is an awesome tool/service that deploys your static site for free on their CDN.

> you can check them out: [https://surge.sh](https://surge.sh/)

You can see basic tasks for a simple Node.js application. But you might ask, “How do I use this in CI/CD?”

The simple answer is:

With the help of MISE as a task runner and with subtasks.

```yaml
[tasks.ci]
description = "production build"
run = [
    mise run install
    mise run build
]

[tasks.deploy]
description="deploy project"
run = [
    mise run ci
    mise run upload
]
```

Whenever someone runs `mise run ci`, the output always stays deterministic, which you can test on your own machine. before pushing.

### And Now a Question Arises: What If?

I’ve Written Something Wrong in Tasks Then Isn’t It the Same as Writing the Entire Pipeline?

The simple answer is no. MISE never allows you to ship an invalid configuration, plus you can always debug your tasks:

```bash
mise doctor
```

### Safety?

Mise always checks and matches check-sums (SLSA) for each package downloaded. It’s generally suggested to not use “latest”, but to pin versions for example, [node@24.03](mailto:node@24.03) or [node@24.04](mailto:node@24.04).

And if you want to containerize the app before running it:

```bash
mise oci run
```

This will spin up a container for you containing the application. (This is not suggested for chunk blobs) you can move those build artifacts to some alpine Linux or distro less container.

Want to Spin up a `devcontainer`?

```bash
mise gen devcontainer --write
```

Mise handles most of the things for you.

It’s up to you and your creativity on, how well you write task recipes. Personally, I prefer writing atomic tasks so each task stays debug able, manageable and reproducible.

Mise can handle shell scripts as tasks too, and you can use virtually any CLI tool thanks to its nice plugin ecosystem.

Let’s Stay on Our Main Topic: CI.

In any CI platform like GitHub Actions, GitLab Pipelines, Bitbucket Pipelines, Forgejo CI (woodpecker ci), or any custom CI one thing is always common in all, your ability to run containers and running commands inside it.

Want to generate a GitHub Action?

```bash
mise gen github-action --write
```

```yaml
name: ci

on:
  workflow_dispatch:
  pull_request:
  push:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  MISE_EXPERIMENTAL: true

jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@main
      - uses: jdx/mise-action@v3
      - run: mise run ci
```

But our goal isn’t to understand `yaml` For doing continuous integration, but to simplify the process of writing CI pipelines.  
The goal is to simplify the process:

```yaml
name: ci

on:
  push:
  workflow_dispatch:
  pull:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  ci:
    runs-on: ubuntu-latest
    container:
        image: ghcr.io/jdx/mise:latest
    steps:
      - name: checkout code
        uses: actions/checkout@main

      - name: Install dependencies & building
        run: |
            mise deps
            mise run fetch
            mise run build

        env:
          SOME_ENV: ${{ secrets.SOME_ENV }}

      - name: Upload artifact
        uses: actions/upload-pages-artifact@main
        with:
          path: ./public

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@main
```

The core pipeline structure stays constant think of it as reliable boilerplate, so debates over tabs versus spaces become moot. You can focus on crafting your tasks while MISE takes care of the underlying details.

Even better, the same setup runs seamlessly on any CI platform, delivering consistent, predictable results every time.

For a concrete example, see the sample workflow for Forgejo Actions.

```yaml
name: CI

on:
  push:
  pull_request:
  workflow_dispatch:

env:
  MISE_EXPERIMENTAL: true

jobs:
  check:
    name: Check
    runs-on: codeberg-medium-lazy
    container:
      image: ghcr.io/jdx/mise:latest

    steps:
      - name: Check out source code
        uses: actions/checkout@main

      - name: install dependencies
        run: |
            mise deps
            mise run deploy
        env:
          SOME_ENV: ${{ secrets.SOME_ENV }}
```

And the same for Git Lab Actions:

```yaml
image: ghcr.io/jdx/mise:latest

stages:
  - build

build:
  stage: build
  script:
    - mise deps
    - mise run deploy
```
