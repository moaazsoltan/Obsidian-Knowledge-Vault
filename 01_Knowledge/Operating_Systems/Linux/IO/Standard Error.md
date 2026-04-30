---
aliases: 4462a38e-aa1b-45b3-9388-f3958eff41d3
modified: 2026-02-09 20:58:16
---
# Standard Error

["Standard Error"](https://en.wikipedia.org/wiki/Standard_streams#Standard_error_%28stderr%29), usually called "stderr", is a data stream just like standard output, but is intended to be used for _error_ messages.

It's a separate stream so that you can redirect it to a different place if need be, but by default, it prints to your terminal just like stdout.

## Redirecting Streams

You can redirect stdout and stderr to different places using the `>` and `2>` operators. `>` redirects stdout, and `2>` redirects stderr.

### Redirect stdout to a File

```bash
echo "Hello world" > hello.txt
cat hello.txt
# Hello world
```

### Redirect stderr to a File

```bash
cat doesnotexist.txt 2> error.txt
cat error.txt
# cat: doesnotexist.txt: No such file or directory
```

## Assignment

There is a `process_transactions.sh` script in the `worldbanc/private/bin` directory.

- It accepts a path to a transactions CSV file as a [positional argument (or CLI argument)](https://en.wikipedia.org/wiki/Command-line_interface#Arguments)
- It prints modern transactions (after the year 2000) to stdout, and old transactions (before the year 2000) to stderr

1. [ ] Run the script using the path to the `2020.csv` file in the `worldbanc/private/transactions` directory as an argument. Be sure to redirect stderr to a temporary file called `/tmp/worldbanc.log`.

If you're missing `2020.csv`, you made a mistake in a previous step. Ensure the files in `transactions` match the files in `transactions/backups`. If not, make a copy. Alternatively, manually copy the [file contents from GitHub](https://github.com/bootdotdev/worldbanc/blob/main/private/transactions/2020.csv).

2. [ ] `cat` the `/tmp/worldbanc.log` file to see the old transactions.

Paste those transactions into the text field and submit your answer.

The [temporary directory](https://en.wikipedia.org/wiki/Temporary_folder) (`/tmp`) exists by default on all Unix-like systems in your root directory. Files there are deleted by your system routinely. It's a great place to store temporary files that you don't need to keep around.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Coffee Connoisseur, am happy to help! Ask me and I'll answer _for a price_. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Submit

Show Checks