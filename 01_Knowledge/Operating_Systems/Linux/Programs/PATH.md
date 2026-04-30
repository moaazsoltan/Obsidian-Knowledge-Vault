---
aliases: 422c3ef9-be7b-45cb-8558-d4c4dadf033f
modified: 2026-02-09 20:58:22
---
# PATH

_This is one of the most important lessons in this entire course!_ **Listen up**.

There are environment variables that are sort of "built-in" to your shell. By "built-in" I just mean that different programs and parts of your system know about them and use them. The `PATH` variable is one of those.

## Why Do We Care About the `PATH`?

If it weren't for the `PATH`, you'd have to remember the filesystem path of every executable you wanted to run in your shell. Instead of just running `ls`, you'd have to run `/bin/ls` (or whatever the location of the `ls` executable is on your system). That's not very convenient.

The `PATH` variable is a list of directories that your shell will look into when you try to run a command. If you type `ls`, your shell will look in each directory listed in your `PATH` variable for an executable called `ls`. If it finds one, it will just run it. If it doesn't, it will give you an error like: "command not found".

## What's in the `PATH` Variable?

Take a look at your current `PATH` variable:

```bash
echo $PATH
```

You should see a giant list of directories separated by colons (`:`). Each of those directories is a place where your shell will look for executables. For example, with a `PATH` like this:

```
/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```

Your shell will look for executables in the following directories:

- `/usr/local/bin`
- `/usr/bin`
- `/bin`
- `/usr/sbin`
- `/sbin`

## Assignment

As something of a security engineer yourself, you want to temporarily disable the `PATH` variable so that you can only run executables by using their full path. You know, just so you don't accidentally run something you don't mean to.

1. [ ] Reset your `PATH` variable to an empty string:

```bash
export PATH=""
```

_This will only affect your current shell session. If you open a new shell, it will have the default `PATH` variable again._

2. [ ] Try running some simple commands like `ls`, `pwd`, `echo`, etc – some will no longer work, while others that do not rely on `PATH` will.

# Change Your PATH

A common problem you'll run into in the future is that you install a new program on your machine, but when you try to run it from your terminal, you get an error like:

```bash
$ my-new-program
-bash: my-new-program: command not found
```

Nine times out of ten, it's because the program is installed in a directory that's not in your `PATH` variable. Oftentimes when you install a program using the CLI, it will print a message during the installation process that tells you where the command was installed. **Don't let your eyes glaze over when your terminal prints important messages!** Sometimes you just gotta [rtfm](https://www.dictionary.com/browse/rtfm).

## Assignment

1. [ ] Restart your shell session to reset your `PATH` variable to its default. You can do that by closing your terminal window and opening a new one.

The `worldbanc` directory that you downloaded has some executables that would be useful to have in your `PATH` so that you can run them from anywhere.

2. [ ] Add the `worldbanc/private/bin` directory to your `PATH` variable. You'll need to add the absolute path, not the relative path. You can get the absolute path by running `pwd` in the `worldbanc/private/bin` directory, or by using the `realpath` command.

To add a directory to your `PATH` without overwriting all of the existing directories, use the `export` command and reference the existing `PATH` variable:

```bash
export PATH="$PATH:/path/to/new"
```

The `$PATH` part is a reference to the existing `PATH` variable. The `:` separates the existing directories from the new directory (`/path/to/new`) that you're adding.

3. [ ] `cd` outside of the `worldbanc` directory entirely. In fact, go to your home directory:

```bash
cd ~
```

Now run the `worldbanc.sh` shell script (it should work because it's on your PATH). Follow the prompts, then copy/paste the entire interaction with the tool into the input field and submit your answer. (Starting with "Welcome" and ending with "Goodbye!")

# PATH Config

In the last lesson, you changed your `PATH` variable for your current shell session. Trouble is, the next time you restart your shell, it will be reset to its default value. You won't be able to use the `worldbanc.sh` CLI Tool from anywhere unless you change your `PATH` variable _permanently_.

The most common way to do this is to add the same `export` command that you used in the last lesson to your shell's configuration file.

## Assignment

1. [ ] Edit your `.zshrc` / `.bashrc` file (whatever your shell config file is) and add an `export` command to the end of the file that adds the `worldbanc/private/bin` directory to your `PATH` variable.
2. [ ] Restart your shell session.
3. [ ] Run the `worldbanc.sh` CLI tool again from your home directory and make sure it works.