---
aliases: 72dacf93-acb9-4522-842e-1cfbb10e08e1
modified: 2026-02-04 17:25:14
---
The error message you're seeing is due to an attempted relative import in a script that's being run directly. Python doesn't allow relative imports from a script that's run directly, because it's not part of a package then.

To fix this, you have two options:

1. Run the script as a module using the `-m` flag. If your script is in a package, you can run it using its full module name. For example, if your script is in a package named `EnglishCastleEmailAutomation.TAC`, you could run it like this:
```bash
python -m EnglishCastleEmailAutomation.TAC.tac
```


2. Change your relative imports to absolute imports. This means you would need to import the `TACEntry` module using its full path from the top level of your project. For example:
```bash
from EnglishCastleEmailAutomation.DataEntry.tac_entry import TACEntry
```

Remember to replace `EnglishCastleEmailAutomation` with the actual name of your top-level package.

[[while importing from a different package]]
[[while importing from the same package]]
[[01_Knowledge/Software_Engineering/Programming_Languages/Python/setting the root path]]


