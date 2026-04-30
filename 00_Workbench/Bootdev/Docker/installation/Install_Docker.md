---
tags:
  - docker
aliases: d9a4525f-300d-4f35-befe-5edef6321e00
date: 2025-06-25
visit-later:
modified: 2026-01-13 16:50:02
---
# Install Docker

There are a couple of moving parts to keep in mind when it comes to using Docker on your local machine:

1. **The "Docker server" or "Docker Daemon".** This listens to requests from the desktop app and executes them. If this isn't running nothing else will work.
2. **The "Docker Desktop" GUI.** Starting the GUI should start the server, at least that's how I usually ensure the server is running. The GUI is the visual way to interact with Docker.
3. **The Docker CLI.** As a developer, most of your work will be interacting with Docker via the CLI. I'd recommend using the GUI to visualize what's going on with Docker, but executing most of your commands through the command line.

## Assignment

1. [ ] **Install [Docker Desktop](https://docs.docker.com/desktop/)** (don't worry, we'll _mostly_ use the CLI):
    - [Install on macOS](https://docs.docker.com/desktop/install/mac-install/)
    - [Install on Windows (or WSL 2)](https://docs.docker.com/desktop/install/windows-install/)
    - [Install on Linux](https://docs.docker.com/desktop/install/linux-install/)
2. [ ] Run the Docker Desktop app. Make sure that in the bottom-left of the screen there is a green box with a whale icon in it. This indicates that the docker server is running locally and that you are connected to it. Then, make sure you're on Docker Desktop version 4+. At the time of writing, I'm on `4.40.0`.
3. [ ] Run `docker version` in your command line to make sure the CLI was installed.

**Run and submit** the CLI tests.

## Tip

You may also want to [enable shell completion](https://docs.docker.com/config/completion/) for Docker.
