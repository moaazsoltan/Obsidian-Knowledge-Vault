---
tags:
  - docker
aliases: 8dfe8942-8415-47dd-8d0e-1ba24015c6a1
date: 2025-06-25
visit-later:
modified: 2026-01-13 16:50:08
---
# Images

So a "container" is kinda like a lightweight VM, great... so what's an _image_?

- **Image**: A read-only _definition_ of a container
- **Container**: an _instance_ of a virtualised read-write environment 

> A container is a running instance of an image

A container is basically an image that's **actively running**. In other words, you boot up a container _from_ an image. You can create multiple separate containers all from the same image (it's _kinda_ like the relationship between classes and objects).

## Assignment

1. [ ] Docker has a [getting started image](https://hub.docker.com/r/docker/getting-started), go ahead and `pull` it down onto your local machine:

```bash
docker pull docker/getting-started
```

All this does is copy the image file down on your local machine so you won't have to download it later to be able to use it.

2. [ ] Use the `images` command to view all the images you have saved. You should see the `docker/getting-started` listed:

```bash
docker images
```

3. [ ] Open the Docker Desktop app. You should also see the image there under the "images" tab.

**Run and submit** the CLI tests.


## Container and scalability
run more containers for more traffic / users
Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Magnificent, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 02b6052a-4005-4541-8ab1-3f5dbd6bcfbe

Submit

bootdev run 02b6052a-4005-4541-8ab1-3f5dbd6bcfbe -s

Run the CLI commands to test your solution.

1. docker images
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - docker/getting-started
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.