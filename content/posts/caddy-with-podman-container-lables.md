---
title: Configure caddy with podman container labels
description: >-
  Running caddy with container lables on podman ecosystem without tinkering with
  selinux.
date: '2026-12-13T12:51:55Z'
draft: false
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
image: >-
  https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-e015b6.webp
---
### Why podman?

Podman is an OCI, or Open Container Initiative,‑compatible runtime, which means it can execute any container image identically. What, then, distinguishes runtimes like containerd, Docker, and Podman from one another? 

Podman is generally rootless and used inside the userspace/userland, unlike docker or containerd, and it is daemon less, so no background service runs to manage or monitor containers. Podman runs containers and then vanishes from view, and if you run, `kill all podman`, that will not kill the containers because those are treated as independent processes. Podman uses systemd and quadlets as an alternative to Docker’s background process architecture.

[caddy-podman on caddy’s official website.](https://caddyserver.com/docs/modules/podman)

[caddy-podman repo](https://github.com/Pratyay360/caddy-podman)

![caddy podman](https://raw.githack.com/Pratyay360/blogs_md/main/static/images/image-e015b6.webp)

Throughout the whole process, we aim to use the system in the rootless way possible.



> What is SELinux?
>
> Security-Enhanced Linux (SELinux) is a [security](https://www.redhat.com/en/topics/security) architecture for [Linux® systems](https://www.redhat.com/en/topics/linux/what-is-linux) that allows administrators more control over who can access the system. It was originally developed by the United States National Security Agency (NSA) as a series of [patches](https://www.redhat.com/en/topics/linux/what-is-linux-kernel-live-patching) for the [Linux kernel](https://www.redhat.com/en/topics/linux/what-is-the-linux-kernel) using Linux Security Modules (LSM).  
>
> SELinux was released to the [open source](https://www.redhat.com/en/topics/open-source/what-is-open-source) Community in 2000, and was integrated into the upstream Linux kernel in 2003.

Run the following series of commands to set up your system for going ahead with podman and caddy container.

To not mess with SELinux, but doing so the usual way is not possible as ports 80 and 443 comes under the privileged ports *0–1023*.

So we will be forwarding traffic from ports 80 and 443 to 8080 and 8443 respectively, using [firewalld](https://www.redhat.com/en/blog/beginners-guide-firewalld).

```bash
systemctl --user enable --now podman
podman network create server
loginctl enable-linger $USER
sudo loginctl enable-linger $USER
sudo systemctl start firewalld
sudo firewall-cmd --set-default-zone=public
sudo firewall-cmd --add-masquerade
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --add-forward-port=port=80:proto=tcp:toport=8080
sudo firewall-cmd --add-forward-port=port=443:proto=tcp:toport=8443
sudo firewall-cmd --permanent --add-forward-port=port=80:proto=tcp:toport=8080
sudo firewall-cmd --runtime-to-permanent
sudo firewall-cmd --reload
sudo systemctl enable firewalld
sudo systemctl daemon-reload
sudo systemctl reboot
```

After a reboot, run the following command to confirm that Podman is functioning properly.

```bash
ls -lZ /run/user/1000/podman/podman.sock
```

Example `Caddyfile` for the [caddy‑podman project](https://caddyserver.com/docs/modules/podman).

```caddyfile
{
 email hello@example.com
 podman {
  socket unix:///run/user/1000/podman/podman.sock
  network server
 }
}
```

or `caddy.json`

```json
{
  "apps": {
    "podman": {
      "socket": "unix:///run/user/1000/podman/podman.sock",
      "prefer_host_ports": true
    }
  }
}
```

```yml

name: server
services:
  caddy:
    image: ghcr.io/pratyay360/caddy-podman:latest 
    user: "1000:1000"
    security_opt:
      - label=disable
    restart: unless-stopped
    ports:
      - "8080:80"
      - "8443:443"
    command: caddy run --config /etc/caddy/Caddyfile  
## for json use caddy run --config /etc/caddy/caddy.json
    volumes:
      - /run/user/1000/podman/podman.sock:/run/user/1000/podman/podman.sock
      - ./Caddyfile:/etc/caddy/Caddyfile:Z
##      - ./caddy.json:/etc/caddy/caddy.json:Z
      - ./caddy_data:/data:Z
      - ./caddy_config:/config:Z
    environment:
      - CADDY_INGRESS_NETWORKS=server
    networks:
      - server
    labels:
      caddy: ""
      caddy.email: "hello@example.com"
networks:
  server:
    name: server
    driver: bridge
    external: true
```

Using a custom ACME directory, such as ZeroSSL. `https://acme.zerossl.com/v2/DV90`

By the way, this is using a custom caddy image with Cloudflare support as this includes Cloudflare proxy support. 

`quay.io/pratyay360/caddy-podman-cloudflare:latest`

```yaml
name: server
services:
  caddy:
    image: quay.io/pratyay360/caddy-podman-cloudflare:latest
    user: "1000:1000"
    container_name: caddy
    restart: unless-stopped
    ports:
      - "8080:80"
      - "8443:443"
    command: caddy run --config /etc/caddy/Caddyfile
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:Z
      - ./caddy_data:/data:Z
      - ./caddy_config:/config:Z
      - "/run/user/1000/podman/podman.sock:/run/user/1000/podman/podman.sock"
    security_opt:
      - label=disable
    environment:
      - CADDY_INGRESS_NETWORKS=server
    labels:
      caddy: ""
      caddy.email: "pratyaymustafi@outlook.com"
      caddy.acme_ca: "https://acme.zerossl.com/v2/DV90"
      caddy.tls_resolvers: "1.1.1.1 8.8.8.8"
      caddy.acme_dns: "cloudflare 370e4e79879d7d4b8119c41759046de3c13ac1d9f2c4b4688e900d8d0f4f960b"
    networks:
      - server
networks:
  server:
    name: server
    driver: bridge
    external: true
```

Connecting the container’s compose files should look like this:

```yaml
services:
  ntfy:
    image: docker.io/binwiederhier/ntfy
    container_name: ntfy
    command: serve
    env_file:
      - .env
    volumes:
      - ./cache:/var/cache/ntfy:Z
      - ./attachments:/var/cache/ntfy/attachments:Z
      - ./lib:/var/lib/ntfy:Z
    networks:
      - server
    restart: unless-stopped
    labels:
      - "caddy=ntfy.example.com"
      - "caddy.reverse_proxy={{ upstreams 80 }}"

networks:
   server:
     name: server
     driver: bridge
```
