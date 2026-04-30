---
tags:
  - git_configuration
aliases: e708354a-6c7e-4879-8f03-a6b56b1d3ee0
modified: 2026-02-17 11:14:49
---
# Get

We've used `--list` to see _all_ the configuration values, but the `--get` flag is useful for getting a single value.

```bash
git config --get <key>
```

Keys are in the format `<section>.<keyname>`. For example:

- `user.name`
- `webflyx.ceo`

## Assignment

Use the `--get` flag to get the value of the `webflyx.valuation` key from your local Git configuration.