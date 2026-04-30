---
aliases: d5663a00-612f-4791-a8e5-0713596780ae
modified: 2026-02-09 20:58:03
---
# Standard In

If there's a standard _output_, there must be a standard _input_, right?

["Standard Input"](https://en.wikipedia.org/wiki/Standard_streams#Standard_input_%28stdin%29), usually called "standard in" or "stdin", is the default place where programs _read_ their input. It's just a stream of data that programs can read from as they run.

All major programming languages provide a simple way to read from stdin. In Python, it's the `input` function:

```py
# execution stops until the user types
# something (in this case "Lane") and presses enter
name = input("What is your name? ")

print("Hello,", name)
# Hello, Lane!
```

## Assignment

Run the `worldbanc/private/bin/worldbanc.sh` program again. Notice that it makes use of stdin to read your name and email.

Take a closer look at the code in the `worldbanc.sh` file. What command does it use to read from stdin?

Copy the command's name into the input field and submit your answer.

```sh
#!/bin/sh

echo "Welcome to the worldbanc CLI tool!"

echo "Please enter your name:"
read NAME

echo "Please enter your email:"
read EMAIL

echo "============================================"
echo "Your name is $NAME and your email is $EMAIL"
echo "Your response has not been recorded because this is just a local script."
echo "Goodbye!"
```
