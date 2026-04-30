---
tags:
  - docker
aliases: 7630b698-923d-4765-844d-84409346883f
date: 2025-06-25
visit-later:
modified: 2026-01-13 16:49:58
---
# Docker Hub

[Docker Hub](https://hub.docker.com/) is the official cloud service for storing and sharing Docker images (we'll talk about images later, chill plz).

We'll use Docker Hub in this course, but there are other popular alternatives, and they're usually coupled with cloud service providers. For example,

- [AWS ECR](https://aws.amazon.com/ecr/)
- [GCP Container Registry](https://cloud.google.com/container-registry)
- [Azure Container Registry](https://azure.microsoft.com/services/container-registry/)

For most of my career, if my company used AWS to _deploy_, we used AWS to _host our images_. If we used GCP to deploy, we hosted images on GCP. I'd usually just use whatever's most convenient and cost effective, the features are very similar between providers.

## Assignment

1. Create a free account on [Docker Hub](https://www.docker.com/products/docker-hub/) if you don't already have one.
2. Open up your Docker Desktop app and click "Sign in". If it worked, you should see "Connected to Hub" at the bottom of the client. Having your local Docker environment connected to a Docker Hub account will make publishing your images much easier.

**Run and submit** the CLI tests.

The `docker login` command in the CLI tests should exit without error because you're already logged in.