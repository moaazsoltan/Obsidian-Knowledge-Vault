---
aliases: 339bb5cf-f48a-4489-bb3c-d66f9322512d
modified: 2026-02-17 11:15:36
---
# Remove a Section

As I pointed out before, the `webflyx` section is nonsensical because Git doesn't use it for anything. While we _can_ store any key/value pairs we want in our Git configuration, that doesn't mean we _should_.

The `--remove-section` flag is used to remove an entire section from your Git configuration. For example:

```bash
git config --remove-section section
```

## Assignment

Remove the entire `webflyx` section from your local Git config. You might notice that the default "core" section is still there, that's okay.

**Run and submit** the CLI tests from the **root of the `webflyx` directory**.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Bear with a Back-End, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Copy/paste one of the following commands into your terminal:

Run

bootdev run c2b04b80-e061-4305-96e4-33a1f6e4d959

Submit

bootdev run c2b04b80-e061-4305-96e4-33a1f6e4d959 -s

Run the CLI commands to test your solution.

1. cat .git/config
    - Expecting exit code: 0
    - Expecting stdout to contain all of:
        
        - [core]
        
    - Expecting stdout to contain none of:
        
        - [webflyx]
        

Using the Bootdev CLI

The Bootdev CLI is the only way to submit your solution for this type of lesson. We need to be able to run commands in your environment to verify your solution.

You can [install it here](https://github.com/bootdotdev/bootdev). It's a Go program hosted on GitHub, so you'll need Go installed as well. Instructions are on the GitHub page.