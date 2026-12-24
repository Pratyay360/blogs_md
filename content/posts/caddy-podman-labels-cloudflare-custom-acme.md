---
title: 'Use Caddy with podman labels, cloudflare, and custom acme'
description: Using caddy with podman labels with cloudflare proxy and custom acme provider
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
image: 'https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image.webp'
---
I previously covered [caddy-podman](https://github.com/Pratyay360/caddy-podman), the Caddy module I authored (with LLM help). Here’s how to run it in production.

Sample containers live at [codeberg.org/Pratyay360/containers](https://codeberg.org/Pratyay360/containers). Images are built from [github.com/Pratyay360/caddy-podman-container](https://github.com/Pratyay360/caddy-podman-container).

![illustration of the entire workflow](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image.webp)

### Vanilla podman caddy proxy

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

### Cloudflare + Podman Caddy proxy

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

### Image matrix


|                         | GHCR                                                | Quay                                         | Docker Hub                                            |
| ----------------------- | --------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------- |
| caddy-cloudflare-podman | `ghcr.io/pratyay360/caddy-podman-cloudflare:latest` | `quay.io/pratyay360/caddy-podman-cloudflare` | `docker.io/pratyay360/caddy-podman-cloudflare:latest` |
| caddy-podman            | `ghcr.io/pratyay360/caddy-podman:latest`            | `quay.io/pratyay360/caddy-podman:latest`     | `docker.io/pratyay360/caddy-podman:latest`            |


### Production compose (Cloudflare + ZeroSSL)

Custom ACME CA: `https://acme.zerossl.com/v2/DV90`  
(Omit `caddy.acme_ca` To use Let’s Encrypt.)

```yaml
name: server
services:
  caddy:
    image: quay.io/pratyay360/caddy-podman-cloudflare:latest
    user: "1000:1000"
    container_name: caddy
    restart: unless-stopped
    env_file: [.env]
    ports: ["8080:80", "8443:443"]
    command: caddy run --config /etc/caddy/Caddyfile
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:Z
      - ./caddy_data:/data:Z
      - ./caddy_config:/config:Z
      - /run/user/1000/podman/podman.sock:/run/user/1000/podman/podman.sock
    security_opt: 
      - label=disable
    environment:
      - CADDY_INGRESS_NETWORKS=server
    labels:
      caddy: ""
      caddy.email: "${{ secrets.CADDY_EMAIL }}"
      caddy.acme_ca: "https://acme.zerossl.com/v2/DV90"
      caddy.tls_resolvers: "1.1.1.1 8.8.8.8"
      caddy.acme_dns: "cloudflare ${{ secrets.CLOUDFLARE_API_TOKEN }}"
    networks: [server]
networks:
  server:
    name: server
    driver: bridge
    external: true
```

caddy global options:

```json
{
    podman {
        socket unix:///run/user/1000/podman/podman.sock
        network server
    }
}
```

### Example service (ntfy)

```yaml
services:
  ntfy:
    image: docker.io/binwiederhier/ntfy
    container_name: ntfy111
    command: serve
    env_file: 
      - .env
    volumes:
      - ./cache:/var/cache/ntfy:Z
      - ./attachments:/var/cache/ntfy/attachments:Z
      - ./lib:/var/lib/ntfy:Z
    networks: [server]
    restart: unless-stopped
    labels:
      - "caddy=ntfy.localhost"
      - "caddy.reverse_proxy={{ upstreams 80 }}"
networks:
  server:
    name: server
    driver: bridge
```
