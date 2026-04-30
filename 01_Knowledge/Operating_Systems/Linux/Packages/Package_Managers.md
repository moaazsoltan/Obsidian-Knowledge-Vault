---
aliases: 27d1373a-da5a-4453-a62c-8a412abf3865
modified: 2026-02-09 20:58:14
---
# Package Managers

A package manager is a software tool that helps you install other software. Its primary functions include:

- Downloading software from official sources
- Installing software
- Updating software
- Removing software
- Managing dependencies

As a developer, you'll frequently use package managers to get access to the software you need to get your work done.

## APT (Ubuntu)

APT, or "Advanced Package Tool", is the primary package manager for Ubuntu. To be fair, you can use other package managers on Ubuntu, but APT is the default and most common.

If you're on WSL and Ubuntu, you'll be using APT. If you're on another Linux setup, I pray you already know what package manager you're using. If you're on WSL or Ubuntu, check to make sure you have APT installed by running the following command:

```bash
apt --version
```

## Brew (macOS)

There isn't a "default" package manager for macOS. The most popular (but unofficial) package manager is [Homebrew](https://brew.sh/).

If you're on macOS, and you don't have Homebrew installed, you can install it by running the following command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

See the [Homebrew](https://brew.sh/) site for more information if needed.

## Assignment

Let's install something! [Neovim](https://neovim.io/) is a hyperextensible (and newer) version of Vim, which is a "new" version of Vi, which is a popular command line text editor.

### WSL/Ubuntu Instructions

First, make sure that `apt` itself is up to date and will install the latest version of Neovim. Run the following command:

```bash
sudo apt update
```

This command only upgrades `apt`, it doesn't upgrade anything else.

Next, install Neovim:

```bash
sudo apt install neovim
```

### macOS Instructions

If you're using Homebrew, on Mac, you can install Neovim by running the following command:

```bash
brew install neovim
```

### Other Installation Methods

If the above methods don't work, you can try [other installation methods](https://github.com/neovim/neovim/blob/master/INSTALL.md).

## Check Installation

Let's make sure we installed it properly. Check your version:

```bash
nvim --version
```

Paste the entire output into the input field and submit it.

Boots