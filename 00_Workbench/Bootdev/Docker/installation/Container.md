---
tags:
  - docker
aliases: b804d8c9-6d6f-4d2e-80d0-627b98ad0551
date: 2025-06-25
visit-later:
modified: 2026-01-13 16:50:06
---
# Containers

> A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another.
> 
> -- [Docker](https://www.docker.com/resources/what-container/)

We've had virtual machines (like [VirtualBox](https://www.virtualbox.org/wiki/Downloads)) for a _long_ time. The trouble with virtual machines is that _they're slow as h`*`ck_. Booting one up usually takes _longer_ than a physical machine.

Containers, on the other hand, gives us 90% of the benefits of virtual machines, but are _super_ lightweight. _Containers boot up in seconds, while virtual machines can take minutes._

## Virtual Machine Architecture

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/QS4HGNG.png)

## Container (Docker) Architectures

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/fmZG1Zd-662x400.png)

## Why Are Containers Lightweight?

Virtual machines virtualize _hardware_, they emulate what a physical computer does at a low level. Containers virtualize at the _operating system_ level. Isolation between containers that are running on the same machine is still _really good_. For the most part, each container _feels like_ it has its own operating and filesystem. In reality, a lot of resources are being shared, but they're being shared securely through [namespaces](https://docs.docker.com/engine/security/userns-remap/).

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Lover of Salmon, can assist _without penalty_!

Which shares an underlying operating system?

Virtual machine

Docker container

Explain