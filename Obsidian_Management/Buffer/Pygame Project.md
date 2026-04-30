---
tags: 
aliases: a338b762-90da-4bcb-8e53-a4f75cbb441b
created: 2025-07-18 00:17:40
modified: 2025-07-18 00:17:40
visit-later: true
updated: 2025-11-24T21:41
---
# `= this.file.name`


## Installing UV
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"  # If needed
uv --version

```
## Virtual Environment (venv)

Virtual environments are Python's way to keep dependencies (e.g. the `pygame` module) separate from other projects on our machine. For example, we need `pygame` version 2 for this project, but another project on your computer might require version 1.

As a best practice, each Python project on your machine should have its own virtual environment to keep them isolated from each other.

## Assignment

1. [ ] Create a new `uv` project on your computer.

```bash
uv init your-project-name
cd your-project-name
```

2. [ ] Create a virtual environment at the top level of your project directory:

```bash
uv venv
```

3. [ ] Activate the virtual environment:

```bash
source .venv/bin/activate
```

You should see `(your-project-name)` at the beginning of your terminal prompt, for example, mine is:

```
(Asteroids) wagslane@MacBook-Pro-2 Asteroids %
```

Make sure that your virtual environment is activated when running the game or using the bootdev CLI.

4. [ ] Add the `pygame` library as a project dependency:

```
uv add pygame==2.6.1
```

This tells Python that this project requires `pygame` version 2.6.1.

6. [ ] Make sure `pygame` is installed:

```bash
uv run -m pygame
```

This will **result in an error** (the test expects an exit code of 1), but the output will show that `pygame` is installed.

**Run and submit** the CLI tests.

If you are on WSL, you will probably need to install [VcXsrv](https://vcxsrv.com/) to run `pygame`. Follow the installation and configuration instructions on the linked site. If you need help at any point, ask in the [community Discord](https://www.boot.dev/community).

## Main Function

Now that we have `pygame` installed, let's write just a bit of [boilerplate](https://en.wikipedia.org/wiki/Boilerplate_code) code so that we have a runnable program to build on.

### Assignment

1. [ ] Create a new file called `main.py`.
2. [ ] On the first line, [import](https://docs.python.org/3/tutorial/modules.html) pygame:

```python
# this allows us to use code from
# the open-source pygame library
# throughout this file
import pygame
```

3. [ ] Write a main function that simply prints "Starting Asteroids!" (use this exact text).
4. [ ] Add this if statement to the end of the file:

```python
if __name__ == "__main__":
    main()
```

_This line ensures the `main()` function is only called when this file is run directly; it won't run if it's imported as a module. It's considered the ["pythonic"](https://docs.python.org/3/glossary.html#term-Pythonic) way to structure an executable program in Python. Technically, the program will work fine by just calling `main()`, but you might get an angry letter from [Guido van Rossum](https://en.wikipedia.org/wiki/Guido_van_Rossum) if you don't._

5. [ ] Run the program with `uv run main.py`

**Run and submit** the CLI tests using the [Boot.dev CLI](https://github.com/bootdotdev/bootdev).


## Modules

It would be a _massive_ pain if we had to fit all of our code into a single file.

### Importing

In Python, each `.py` file is a module, and we can import functions, variables, and classes from one module into another with the [`import`](https://docs.python.org/3/reference/simple_stmts.html#import) statement. The name of a module is the filename (without the `.py` extension).

```python
# import the connect_database function
# and the database_version variable
# from database.py into the current file
from database import connect_database, database_version
```

If you want to import _everything_ from a module, you can use the `*` character:

```python
# import everything from the module
# database.py into the current file
from database import *
```

However, it's generally recommended to avoid wildcard imports (*) as they make your code harder to read and debug. You can read more about this in the [Python style guide.](https://peps.python.org/pep-0008/#imports)

### Constants

Games often have a lot of [magic numbers](https://en.wikipedia.org/wiki/Magic_number_\(programming\)) to represent things like player speeds, item costs, and attack damage. We will use this file as a place to store those kind of constant values.

### Assignment

1. [ ] Create a new file in your project called `constants.py` (in the same folder as `main.py`), and paste this in:

```python
SCREEN_WIDTH = 1280
SCREEN_HEIGHT = 720

ASTEROID_MIN_RADIUS = 20
ASTEROID_KINDS = 3
ASTEROID_SPAWN_RATE = 0.8  # seconds
ASTEROID_MAX_RADIUS = ASTEROID_MIN_RADIUS * ASTEROID_KINDS
```

2. [ ] Import everything from the `constants.py` file into `main.py`
3. [ ] Print out the `SCREEN_WIDTH` and `SCREEN_HEIGHT` values when `main.py` is run. Use the following format:

_Along with a greeting from importing pygame, the expected output is the following:_

```
Starting Asteroids!
Screen width: 1280
Screen height: 720
```

**Run and submit** the CLI tests.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Master of Mondays, can assist... _for a price_.

Copy/paste one of the following commands into your terminal:

Run

bootdev run 268bb0d0-3e63-4218-aacc-cba3247a1af5

Submit

bootdev run 268bb0d0-3e63-4218-aacc-cba3247a1af5 -s

Run the CLI commands to test your solution.

1. uv run main.py
    - Expecting stdout to contain all of:
        
        - Starting Asteroids!
        - Screen width: 1280
        - Screen height: 720
        
2. cat constants.py
    - Expecting stdout to contain all of:
        
        - SCREEN_WIDTH = 1280
        - SCREEN_HEIGHT = 720
        - ASTEROID_MIN_RADIUS = 20
        - ASTEROID_KINDS = 3
        - ASTEROID_SPAWN_RATE = 0.8
        - ASTEROID_MAX_RADIUS = ASTEROID_MIN_RADIUS * ASTEROID_KINDS
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.