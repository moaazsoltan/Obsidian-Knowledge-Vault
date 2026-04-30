---
aliases: 0f936a42-724c-4bdb-ad51-6346d860b065
modified: 2026-02-17 11:15:33
---
# Duplicates

Typically, in a key/value store, like a [Python dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries), you aren't allowed to have duplicate keys. Strangely enough, Git doesn't care.

## Unset All

The `--unset-all` flag is useful if you ever _really_ want to purge all instances of a key from your configuration. Conversely, the `--unset` flag only works with a single instance of a key.

```bash
git config --unset-all example.key
```

## Assignment

While only the most unhinged of projects operate this way, some projects, including WebFlyx, allow for [multiple CEOs](https://htmx.ceo/). Let's add a few more CEOs to the WebFlyx configuration:

```bash
git config --add webflyx.ceo "Warren"
git config --add webflyx.ceo "Carson"
git config --add webflyx.ceo "Sarah"
```

Take a look at your new cursed configuration:

```bash
git config --list --local
```

Remove _all_ the CEOs from the WebFlyx configuration at once using the `--unset-all` flag.

**Run and submit** the CLI tests.

```bash
adam@monsterlaptop:~/Repos/webflyx$ git config --add webflyx.ceo "Warren"
git config --add webflyx.ceo "Carson"
git config --add webflyx.ceo "Sarah"
adam@monsterlaptop:~/Repos/webflyx$ git config --list --local
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
webflyx.ceo=Warren
webflyx.ceo=Carson
webflyx.ceo=Sarah
adam@monsterlaptop:~/Repos/webflyx$ git config --unset-all webflyx.ceo 
adam@monsterlaptop:~/Repos/webflyx$ git config --list --local
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
adam@monsterlaptop:~/Repos/webflyx$ 

```
