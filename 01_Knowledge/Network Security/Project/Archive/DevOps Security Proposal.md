---
tags:
aliases: 06dac17f-9733-4873-94aa-cfd2cac67134
created: 2025-11-17 15:31:08
modified: 2025-12-15 12:44:00
visit-later: true
parent:
---
For my project, I want to explore how security can be integrated directly into DevOps pipelines, especially because fast development often creates serious risks that matter in network security. I’m also choosing this topic because I’m considering writing my thesis on DevSecOps, so I want to  get a sense of the topic by dabbling with DevOps pipelines security tools. I’ll start by explaining what DevOps is and how CI/CD, automation, and monitoring speed up software delivery. Then I’ll focus on the security problems that appear in these pipelines, such as vulnerable dependencies, hardcoded secrets, misconfigurations, supply-chain attacks, and accidentally committing insecure code. To show how these issues can be caught before they become threats, I will build a simple GitHub Actions pipeline that runs automated security scans. The demo will include alerts for things like secret leaks and vulnerable packages, demonstrating how DevSecOps tools can prevent insecure code from ever being deployed. I’ll finish by summarising best practices and explaining why shifting security left is essential for protecting both applications and networks.

I have a personal server lab where I'll set up all the necessary tools to carry out my experiment and demo security tools.