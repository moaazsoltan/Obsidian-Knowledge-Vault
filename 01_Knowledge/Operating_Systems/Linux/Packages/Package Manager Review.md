---
aliases: e240b37d-0b7d-4b65-a93d-07f5bf73ca44
modified: 2026-02-09 20:58:08
---
# Package Manager Review

Apt and Brew aren't the only package managers out there. There are many, many more, though they do happen to be two of the most popular, especially on Linux and macOS.

## How Does a Package Manager Work?

When you type a command like `apt install neovim`, the package manager will:

1. Check to see if the package is already installed.
2. If it's not installed, it will download the package from a repository.
3. It will install the package on your computer.
4. It will install any dependencies that the package needs to run.
5. It will (hopefully) add the package to your PATH if it should be there.

Good package managers keep track of what packages you have installed, and what versions of those packages you have installed. They keep your filesystem nice and tidy, making sure you haven't installed 10 different instances of the same package or application.

For your edification, take a look at where your package manager installed `nvim` on your filesystem. The `which` command will help:

```bash
which nvim
```

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Primeval 10x Developer, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

What do package managers, like apt and brew, NOT do?

Manage the installation of software and its dependencies

Download software from the internet

Debug code and fix bugs in the software it manages

Add applications to your PATH