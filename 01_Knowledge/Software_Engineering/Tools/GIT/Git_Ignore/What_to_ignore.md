---
tags:
aliases: 3524d51b-18ea-4436-9775-363da71d99e2
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:53
---
# What to Ignore

We've talked about _how_ to ignore files, but the deeper question is _what_ should you ignore? Here are some rules of thumb for coding projects:

1. Ignore things that can be _generated_ (e.g. compiled code, minified files, etc.)
2. Ignore dependencies (e.g. `node_modules`, `venv`, `packages`, etc.)
3. Ignore things that are personal or specific to how you like to work (e.g. editor settings)
4. Ignore things that are sensitive or dangerous (e.g. `.env` files, passwords, API keys, etc.)

## Part Deux

We've covered a lot of Git basics so far. There's certainly more you can learn, but now you have a solid foundation to work with as a developer. If you want more, there is a [Part 2](https://www.boot.dev/courses/learn-git-2) of Learn Git where we cover more advanced topics.

## Assignment

Let's ignore a generated file. We ignore generated files because they can easily be regenerated from the stuff we _do_ track. In this case, we're going to use `Pandoc` to generate HTML from a Markdown file. We'll ignore the HTML file, but commit the Markdown file.

1. [ ] Install [Pandoc](https://www.pandoc.org/), a command line tool for converting between different document formats. If you're on Mac:

```bash
brew install pandoc
```

If you're on Ubuntu (e.g. WSL):

```bash
sudo apt install pandoc
```

2. [ ] Run `pandoc --version` to ensure it's installed. See the [installation guide](https://www.pandoc.org/installing.html) if you're having trouble.
3. [ ] Create a new file at the root of the repository called `advert.md` with the following content:

```markdown
# WebFlyx: The Future of Content

You thought you knew what the web was capable of. You were _wrong_. WebFlyx is taking the world of online entertainment to an entirely new level. Grab a copy of it at your local electronics store today!

**Available on Floppy Disk!**

_While supplies last._
```

4. [ ] Run the following command to generate an HTML document (webpage) from the Markdown file:

```bash
pandoc advert.md -o advert.html
```

5. [ ] For fun, open the HTML in your browser to see a nicely formatted version of the Markdown file.

```bash
# WSL
explorer.exe advert.html

# Mac
open advert.html

# Linux
xdg-open advert.html
```

6. [ ] Add the `advert.html` file to the `.gitignore` file and commit your changes with a message starting with `N:`.

**Run and submit** the CLI tests from the **root of the project**.

## Tip

If you accidentally staged or committed `advert.html`, adding it to the `.gitignore` file won't remove it from the repository. You'll need to remove it manually (at which point it will continue to be ignored going forward):

```bash
git rm --cached advert.html
```
