---
title: 'Use Caddy with Podman Labels, Cloudflare, and Custom ACME'
description: using caddy with podman labels with cloudflare proxy and custom acme provider
date: '2026-12-13T15:57:37Z'
draft: false
keywords:
  - caddy
  - podman
  - cloudflare
  - acme
  - zerossl
  - docker
tags:
  - devops
  - self-hosting
isCJKLanguage: false
headless: false
slug: caddy-podman-labels-cloudflare-custom-acme
---
In my past post I have already discussed [caddy-podman](https://github.com/Pratyay360/caddy-podman) which is a [caddy module](https://caddyserver.com/docs/modules/podman) Authored by me with the assistance of LLMs.

Now I am presenting you how to use that on production 

[repo of sample contaianers](https://codeberg.org/Pratyay360/containers)

vanilla podman caddy proxy

```dockerfile
FROM docker.io/caddy:builder AS builder
LABEL org.opencontainers.image.authors="pratyay360<pratyaymustafi@outlook.com>" \
      org.opencontainers.image.description="Podman Caddy proxy" \
      org.opencontainers.image.source="https://github.com/Pratyay360/caddy-podman-container"

RUN apk add --no-cache gcc musl-dev

ENV CGO_ENABLED=0

RUN XCADDY_GO_BUILD_FLAGS="-ldflags '-w -s' -trimpath -tags nobadger,nomysql,nopgx,containers_image_openpgp" \
  xcaddy build --with github.com/Pratyay360/caddy-podman --output /usr/bin/caddy


FROM docker.io/caddy:alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```



Cloudflare + podman caddy proxy 

```dockerfile
FROM docker.io/caddy:builder AS builder
LABEL org.opencontainers.image.authors="pratyay360<pratyaymustafi@outlook.com>" \
      org.opencontainers.image.description="Podman Caddy proxy + cloudflare dns" \
      org.opencontainers.image.source="https://github.com/Pratyay360/caddy-podman-container"

ENV CGO_ENABLED=0

RUN XCADDY_GO_BUILD_FLAGS="-ldflags '-w -s' -trimpath -tags nobadger,nomysql,nopgx,containers_image_openpgp" \
  xcaddy build --with github.com/Pratyay360/caddy-podman \
  --with github.com/caddy-dns/cloudflare \
  --output /usr/bin/caddy


FROM docker.io/caddy:alpine
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
```

image matrix


|                               | github container registry                           | [quay.io](http://quay.io) registry           | docker hub                                            |
| ----------------------------- | --------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------- |
| caddy cloudflare podman proxy | `ghcr.io/pratyay360/caddy-podman-cloudflare:latest` | `quay.io/pratyay360/caddy-podman-cloudflare` | `docker.io/pratyay360/caddy-podman-cloudflare:latest` |
| caddy podman proxy            | `ghcr.io/pratyay360/caddy-podman:latest`            | `quay.io/pratyay360/caddy-podman:latest`     | `docker.io/pratyay360/caddy-podman:latest`            |


[repo producing these](https://github.com/Pratyay360/caddy-podman-container)
