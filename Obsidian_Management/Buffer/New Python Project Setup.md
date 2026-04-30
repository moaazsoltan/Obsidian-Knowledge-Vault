---
tags: 
aliases: a387d4dd-2010-4bfb-98e5-3cb9a953cc4f
created: 2025-08-25 03:20:52
modified: 2025-08-25 03:20:52
visit-later: true
parent: 
updated: 2025-11-24T21:41
---
# `= this.file.name`

# Python Setup

Let's set up a virtual environment for our project.

Virtual environments are Python's way to keep dependencies (e.g. the Google AI libraries we're going to use) separate from other projects on our machine.

## Assignment

1. [ ] Use `uv` to create a new project. It will create the directory and also initialize git.

```bash
uv init your-project-name
cd your-project-name
```

2. [ ] Create a virtual environment at the top level of your project directory:

```bash
uv venv
```

Always add the `venv` directory to your `.gitignore` file.

3. [ ] Activate the virtual environment:

```bash
source .venv/bin/activate
```

You should see `(your-project-name)` at the beginning of your terminal prompt, for example, mine is:

```
(aiagent) wagslane@MacBook-Pro-2 aiagent %
```

Always make sure that your virtual environment is activated when running the code or using the Boot.dev CLI.

4. [ ] Use `uv` to add two dependencies to the project. They will be added to the file `pyproject.toml`:

```
uv add google-genai==1.12.1
uv add python-dotenv==1.1.0
```

This tells Python that this project requires [`google-genai`](https://pypi.org/project/google-genai/) version `1.12.1` and the [`python-dotenv`](https://pypi.org/project/python-dotenv/) version `1.1.0`.

To run the project using the `uv` virtual environment, you use:

```bash
uv run main.py
```

In your terminal, you should see `Hello from YOUR PROJECT NAME`

**Run and submit** the CLI tests while in your virtual environment.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Lover of Salmon, can assist _without penalty_!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 76e609bd-cb64-454f-8563-484d00baddb1

Submit

bootdev run 76e609bd-cb64-454f-8563-484d00baddb1 -s

Check the output of your CLI command to see a results breakdown.

1. uv pip list
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - google-genai
        - python-dotenv
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.