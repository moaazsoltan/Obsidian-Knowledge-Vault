---
tags:
aliases: e810a94c-3cfa-4291-9228-f6e181acab19
date: 2025-06-25
visit-later:
modified: 2026-02-17 11:15:58
---
# Gitignore

As you've seen, it's _pretty normal_ to use the following workflow from the top level of your repo:

1. `git add .`
2. `git commit -m "some message here"`
3. `git push origin main`

A problem arises when we want to put files in our project's directory, but we _don't_ want to track them with Git. **A [`.gitignore`](https://git-scm.com/docs/gitignore) file solves this.** For example, if you work with Python, you probably want to ignore automatically generated files like `.pyc` and `__pycache__`. If you are building a server, you probably want to ignore `.env` files that might hold private keys. If you (I'm sorry) work with JavaScript, you might want to ignore the `node_modules` directory.

![](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/Mn7FERh-990x712.png)

Here's an example `.gitignore` file, which exists at the root of a repo:

```
node_modules
```

This will ignore every path containing `node_modules` as a "section" (directory name or file name). It ignores:

- `node_modules/code.js`
- `src/node_modules/code.js`
- `src/node_modules`

It does _not_ ignore:

- `src/node_modules_2/code.js`
- `env/node_modules_3`

## Assignment

1. [ ] Create `secure/passwords.txt` and create the `secure` directory if it doesn't exist. Paste the following into the file and save it:

```
root: 12345
admin: 54321
lane: 00000
prime: APICJJY$$PO!NJ@L
```

2. [ ] Create a file called `guilty_pleasures.md` in the repo's root directory and paste the following into it:

```md
# Guilty Pleasures (tell no one)

- The Notebook
- The Love Guru
- Birdemic: Shock and Terror
- Troll 2
- Manos: The Hands of Fate
- Sharknado
```

3. [ ] Create a `.gitignore` file at the root of the repo and ensure both of those files are ignored. Ignore the entire `secure` directory, not just `passwords.txt`.

```sh
touch .gitignore
```

A `.gitignore` file is literally just a file named ".gitignore".

4. [ ] Commit your changes, including the `.gitignore` file, with a message starting with `M:`.

**Run and submit** the CLI tests from the **root of your project directory**.

Boots

Spellbook

Community

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Need help?** I, Boots the Bear with a Back-End, can assist _without penalty_!

Copy/paste one of the following commands into your terminal:

Run

bootdev run 130bca89-8624-402c-a522-327e5c497159

Submit

bootdev run 130bca89-8624-402c-a522-327e5c497159 -s

Run the CLI commands to test your solution.

1. cat secure/passwords.txt
    - Expecting exit code: 0
2. cat guilty_pleasures.md
    - Expecting exit code: 0
3. git status
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - nothing to commit, working tree clean
        
4. git log --oneline
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - M:
        

Solution Files

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.