---
tags:
aliases: 5c3c6e46-60b7-4a00-ac29-c9ca823dd4f6
date: 2025-06-25
visit-later:
modified: 2026-01-13 16:50:15
---
# Run a Container

Now that you've downloaded the [getting started image](https://hub.docker.com/r/docker/getting-started), let's _run_ it inside a new container. The `docker run` command starts a new container from an image. Let's break down the syntax:

```bash
# this is just an example, don't run this
docker run -d -p hostport:containerport namespace/name:tag
```

- `-d`: Run in detached mode (doesn't block your terminal)
- `-p`: Publish a container's port to the host (forwarding)
- `hostport`: The port on your local machine
- `containerport`: The port inside the container
- `namespace/name`: The name of the image (usually in the format `username/repo`)
- `tag`: The version of the image (often `latest`)

## Assignment

1. [ ] Use the `run` command to start a new container from the "getting started" image:

```bash
docker run -d -p 8965:80 docker/getting-started:latest
```

2. [ ] You should see the container running in the "Containers" tab of Docker Desktop. Run this on the command line to see the running containers:

```bash
docker ps
```

On one of the columns you should see this:

```
PORTS
0.0.0.0:8965->80/tcp
```

This is saying that port `8965` on your local "host" machine is being forwarded to port `80` on the running container. Port `80` is conventionally used for HTTP web traffic. Navigate to `http://localhost:8965` and you should see a webpage served from the container!

**Run and submit** the CLI tests **against your "getting started" container on `http://localhost:8965`**.

## Tip

If you want to use a different port, you can change the port the `bootdev` cli will use like this:

```sh
# if you want 42069
bootdev config base_url http://localhost:42069
```

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Undercaffeinated and Overfed, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 64e612f6-15eb-443c-87e9-ab0983fcd50b

Submit

bootdev run 64e612f6-15eb-443c-87e9-ab0983fcd50b -s

- Default Base URL: http://localhost:8965
- Optionally configure your CLI to override the default base URL by running `bootdev config base_url <url>`

Run the CLI commands to test your solution.

1. GET /
    
    - 1. 
        
        Expecting status code: 200  
        
    - 2. 
        
        Expecting body to contain: <html  
        
    - 3. 
        
        Expecting body to contain: Getting Started  
        
    - 4. 
        
        Expecting body to contain: </html>  
        
    

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.