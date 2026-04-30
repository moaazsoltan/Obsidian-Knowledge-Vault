---
aliases: 2e06dd93-49b6-433a-b1f7-509fec98fd17
modified: 2026-02-17 11:14:52
---
> Decorators are ultimately a way to modify the functionality of a function by wrapping it with another function. Take a function and expand its capability.

##### Code

```python
def announce(f):
	def wrapper():
		print("About to run the function...")
		f()
		print("Done with the function.")
	return wrapper

@announce
def hello():
	print("Hello, world!")

hello()
```
##### Output
```bash
About to run the fuction...
Hello, world!
Done with the function.
```
