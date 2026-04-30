---
tags:
aliases: 9096d074-f559-4b8b-8ebe-40e971a9d233
created: 2025-08-05 20:38:52
modified: 2025-08-05 20:38:52
visit-later: true
parent:
---
# `= this.file.name`

# Decorators Review

A Python decorator is just [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) for [higher-order functions](https://en.wikipedia.org/wiki/Higher-order_function). "Syntactic sugar" just means "a more convenient syntax".

_Not all programming languages_ have built-in decorators, but most _do_ support higher-order functions and closures.

Some of the famous [functional languages](https://en.wikipedia.org/wiki/Purely_functional_programming) like:

- [Haskell](https://en.wikipedia.org/wiki/Haskell_\(programming_language\))
- [Erlang](https://en.wikipedia.org/wiki/Erlang_\(programming_language\))
- [Clojure](https://en.wikipedia.org/wiki/Clojure)
- [Lisp](https://en.wikipedia.org/wiki/Lisp_\(programming_language\))

do _not_ have special syntax decorators, but they do have higher-order functions and closures, meaning the [decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern) can still be used. So, if you understand those concepts, they will serve you well in many different languages.