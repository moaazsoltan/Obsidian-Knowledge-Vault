---
aliases: 9e3bbef1-ebcb-4aaa-8ebb-097c41bf6f3d
modified: 2026-02-09 20:58:16
---
# Kill

Sometimes a program is in _such_ a bad state (or is so malicious) that it doesn't respond to the `SIGINT`, in which case the best option is to use another shell session (new terminal window) to manually [kill](https://www.ibm.com/docs/en/aix/7.3?topic=k-kill-command) the program.

## Syntax

```bash
kill PID
```

`PID` stands for "process ID". Every process that's running on your machine has a unique ID. The [ps](https://www.ibm.com/docs/en/zos/3.1.0?topic=jobs-using-ps-command), "process status" command can be used to list the processes running on your machine, and their IDs:

```bash
ps aux
```

The "aux" options just mean "show all processes, including those owned by other users, and show extra information about each process".

## Assignment

You did some digging and found out that the malicious program actually has another mode: "force".

1. [ ] Run the program again in force mode:

```bash
./malicious.sh force
```

2. Try to kill the program using `CTRL+C`. _You shouldn't be able to kill it._ Copy the line that was printed to your terminal **when trying to kill the malicious program with `ctrl+c`**. Paste it into the input field, but **do not submit yet**.
    
3. Open a second terminal window and pipe (this thing: `|`) the output of `ps aux` into `grep malicious.sh` to find the process ID of the malicious program.
    

You will probably get 2 results: one for the malicious program, and one for the `grep` command itself. **Make sure you use the correct PID, and that you don't miss any characters.** You don't want to accidentally kill a system-critical process.

4. [ ] Once you have the PID (it should just be the first number in the line, e.g. "93838") kill it:

```bash
kill PID
```

5. [ ] Once you've killed the program, you should see your original terminal window return to a new prompt because it stopped running the malicious program.
6. [ ] Now that you have control of the terminal again, submit the message the malicious program printed when you tried to terminate it with Ctrl+C, **which you should've copied already in step 2**.

## Tip

Run `ps aux | head -n 1` to see the header row of the ps aux table.

Boots

Spellbook

![Boots](https://www.boot.dev/_nuxt/new_boots_profile.DriFHGho.webp)

**Struggling?** I, Boots the Efficient Bubble Sorter, am happy to help! Ask me anything about the lesson. If you find my explanations suspect, ask a human for help in [the Discord](https://boot.dev/community)!

Submit

Show Checks