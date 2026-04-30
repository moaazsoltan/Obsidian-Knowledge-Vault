---
aliases: 6d83dbd1-ad25-41f3-a896-6ad72747af71
modified: 2026-01-13 16:49:44
---
## Run vs. Submit

Lessons have a series of "commands" that run on your local machine, and a series of tests it will check against the results of the command. There are two ways to run these commands: `run` and `submit`:

1. `bootdev run <id>`: This will run the commands and show you the results. It's to be used for debugging, but it won't tell you whether or not you've passed the tests explicitly.
2. `bootdev run <id> -s`: This will run the commands and give you pass/fail feedback. It will also mark the lesson as complete on the website. If you get it wrong however, you'll potentially lose your sharpshooter spree, so be sure to use `run` first!

You can copy the run/submit commands with the id ready-to-go from the test panel.
